# Building large projects from source (CMake, CUDA builds)

How a big C++/CUDA project goes from git clone to a running binary: the build graph, CMake, dependencies, parallel jobs versus RAM, shared libraries, CUDA versions, pip-driven builds and triage.

Open source · Core · 11 lessons · about 150 minutes · https://devdump.katkode.com/courses/oss-building-from-source

Why it matters: Builds use compilers, linkers and CMake from the shell.

Prerequisites: [Learn C: pointers, memory and the toolchain](https://devdump.katkode.com/courses/study-learn-c-pointers-memory-the-toolchain.md), [Command line, shell and tooling: files, scripts, pipes and ssh](https://devdump.katkode.com/courses/study-command-line-shell-and-tooling.md)

## What you will learn

- Predict which object files rebuild after editing a header, from the include graph
- Explain what CMake does in configure, generate and build, and why cached settings stick
- Write a CMakeLists.txt with PUBLIC/PRIVATE targets, tests and presets, and diagnose link-order errors
- Bring in a dependency by submodule, system package, pkg-config, FetchContent or a package manager
- Compute a lower bound on build time from total work, job count, the critical path and RAM
- Fix a binary that builds but will not start: run paths, install prefix and C++ ABI versions
- Pick a CUDA architecture list and check toolkit, driver and host compiler compatibility
- Classify a failed build by phase, including pip-driven builds of Python packages with native code

## Lesson 1: A build is a graph: why one edit rebuilds 4 files, not 1 or 500

Recall the C toolchain: the compiler turns each `.cpp` file plus everything it `#include`s (one **translation unit**) into an object file `.o`, and the linker combines object files and libraries into an executable. A large project such as PyTorch (a deep learning library written in C++ and CUDA, NVIDIA's platform and C++ extension for programming GPUs) has thousands of translation units, so a full build takes a long time even on a big machine.

The naive approach, a shell script that recompiles everything, wastes almost all of that time after a one-line edit. The goal of a build system is to redo **only** the steps whose inputs changed.

To do that, the build system needs a **dependency graph**: a directed acyclic graph (DAG: edges have a direction and never form a cycle, so there is always an order in which to build) whose nodes are files and whose edges say "this output is made from these inputs". Our running example is a tiny project:

- headers `tensor.h`, `log.h`, and `ops.h` (which itself includes `tensor.h`)
- sources `tensor.cpp`, `log.cpp`, `add.cpp`, `matmul.cpp`, `main.cpp`
- static libraries `libcore.a` (tensor, log) and `libops.a` (add, matmul), linked into `app`

A static library (`.a`, also called an archive) is just a bundle of object files packed together by the `ar` tool. Each object file inside it is a member, and the linker copies the members it needs into the executable.

**Animation: The tiny project's dependency graph**
1. Each object file depends on its source (not drawn) and on every header it includes, directly or through another header. Libraries depend on their objects; app depends on main.o and both libraries.
2. Edit matmul.cpp: only matmul.o is recompiled. libops.a is re-archived and app is relinked. 1 of 5 compiles.
3. Edit log.h: tensor.o, log.o and main.o all include it, so 3 of 5 objects recompile. libcore.a is rebuilt, libops.a is untouched.
4. Edit tensor.h: it reaches add.o, matmul.o and main.o indirectly through ops.h. 4 of 5 objects recompile; only log.o survives. Widely included headers are expensive to touch.

How does the build tool know which headers a source file includes? It cannot read `#include` lines itself, because macros and include paths decide which files are really used. Ninja is a small build tool that runs exactly the commands listed in a graph file named `build.ninja`. The [Ninja manual](https://ninja-build.org/manual.html) explains the trick: the compiler reports them. Compiling with `gcc -MD -MF foo.o.d` writes a small **depfile** listing every header that was opened: `-MD` tells GCC to write dependency information as a side effect of the normal compile, and `-MF` names the file to write it to. The file uses the rule syntax of Make, the classic Unix build tool, where a line reads `target: inputs`. Ninja reads it after the compile (the setting `deps = gcc` in the compile rule asks for this) and stores it in its own database, so the next build knows the exact header edges.

**Predict:** You have never built the project. There are no depfiles yet, so the build tool does not know any header edges. Is that a correctness problem for the first build?

*Answer:* No. The Ninja manual points out that a file that has never been compiled must be built anyway, and the dependencies are produced as a side effect of that compile. Afterwards, any edit to a source file (even one that changes which headers it includes) triggers a rebuild of that file, which refreshes its depfile. So the graph is always exact for the *next* build.

Ninja then decides what is out of date by comparing file modification times along the graph: an output is dirty if it is missing or older than one of its inputs (its [log](https://ninja-build.org/manual.html) also records a hash of each command line, so a changed compiler flag reruns the step). Make works on the same timestamp idea; Ninja is deliberately minimal and expects a generator such as CMake to write its `build.ninja` file.

> **key:** Rebuild cost is decided by the include graph. Touching a header recompiles every translation unit that reaches it, directly or transitively. That is why big projects keep widely included headers small and stable.

> **warn:** A common misconception is that editing a `.h` file only affects the `.cpp` with the same name. The compiler pastes headers into every includer, so `tensor.h` here costs 4 recompiles, not 1.

**Quiz:** In the tiny project, you edit ops.h. Which objects recompile?
A. Only add.o and matmul.o, since ops.h declares their functions
B. add.o, matmul.o and main.o
C. All 5 objects, because ops.h includes tensor.h
D. None until you run a clean build

*Answer:* B. add.o, matmul.o and main.o. add.cpp, matmul.cpp and main.cpp include ops.h, so 3 of 5 objects recompile. The include edge tensor.h to ops.h points the other way: editing ops.h does not affect files that only include tensor.h, such as tensor.cpp.

**Quiz:** A colleague says: "Ninja must re-scan all #include lines before every build, so a no-op build (one where nothing changed) of 10,000 files is slow." What does Ninja actually do?
A. It runs the preprocessor on every file to find includes
B. It ignores headers and only tracks .cpp timestamps
C. It reuses header lists the compiler reported in earlier builds (depfiles), stored in its own database
D. It asks CMake to recompute header dependencies on every run

*Answer:* C. It reuses header lists the compiler reported in earlier builds (depfiles), stored in its own database. With deps = gcc, Ninja reads each depfile right after the compile and saves a compact form in an internal database, so a no-op build only has to stat files (ask the operating system for each file's modification time, without reading it), not preprocess them.

## Lesson 2: CMake in three phases: configure, generate, build

Nobody writes a 10,000-edge `build.ninja` by hand. **CMake** is a build system *generator*: you describe targets in `CMakeLists.txt`, and CMake writes the files a native build tool (Ninja, Make, Visual Studio, Xcode) executes. Every CMake build therefore has two commands: one that runs CMake, and one that runs the build tool. During configure CMake also runs `find_package`, the command that locates libraries already installed on the machine (lesson 3 shows how it searches).

```
git clone --recurse-submodules https://github.com/example/proj && cd proj
# configure + generate into a separate build directory
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=RelWithDebInfo
# build (CMake calls ninja for you)
cmake --build build -j 16
# see the exact compiler commands when something fails
cmake --build build -v
```
*The out-of-source workflow. -S names the source tree, -B the build tree (created if missing). Out-of-source means every generated file lands in the build tree, so the source tree stays clean. -G picks the generator, here Ninja. --recurse-submodules also fetches bundled code (lesson 5).*

**Animation: What each phase reads and writes**
1. Configure: CMake runs your CMakeLists.txt, detects the compilers, runs find_package, and records settings as cache entries in CMakeCache.txt inside the build directory.
2. Generate: from the configured targets CMake writes build.ninja. With CMAKE_EXPORT_COMPILE_COMMANDS=ON (Ninja and Makefile generators only) it also writes the exact compiler command for every translation unit.
3. Build: Ninja walks the graph and runs the compiler and linker for out-of-date steps only. CMake reruns only if a CMakeLists.txt or the cache changed, via a regeneration rule in build.ninja.
4. Second configure: CMake reads CMakeCache.txt first. Values you passed with -D last time are still there, even if you do not repeat them.

The **cache** is the part that surprises people. Per the [cmake(1) manual](https://cmake.org/cmake/help/latest/manual/cmake.1.html), `-D VAR=value` creates or updates a cache entry in `CMakeCache.txt`, and that entry stays for every later configure of that build tree. `-U glob` removes the entries whose names match a wildcard pattern such as `FOO_*`, and `--fresh` (CMake 3.24+) deletes `CMakeCache.txt` and `CMakeFiles/` and configures from scratch.

Some entries cannot be changed in place after the first configure. CMake picks each compiler on the first configure, from an environment variable (for C++, `CXX`) or a `-D`, and stores it as `CMAKE_<LANG>_COMPILER`, where LANG is C, CXX or CUDA. The docs for that variable say: once set, you can not change this variable. Switching from GCC to Clang means a new build directory (or `--fresh`): passing a different `-DCMAKE_CXX_COMPILER` to an existing one makes CMake delete the whole cache, including your other `-D` settings.

**Predict:** You configured with `cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug`. Later you run `cmake -S . -B build` with no -D flags and rebuild. Which build type do you get?

*Answer:* Still **Debug**. The first run stored `CMAKE_BUILD_TYPE` in `build/CMakeCache.txt`, and the second configure read it back. To change it you must pass `-DCMAKE_BUILD_TYPE=Release` explicitly (or start fresh). This is why "I changed nothing but the build is weird" often ends with deleting the build directory: a stale cache entry was still in effect.

**Build types.** With single-configuration generators (Ninja, Makefiles), one build tree holds one configuration, and `CMAKE_BUILD_TYPE` picks it at configure time. (Multi-configuration generators such as Visual Studio and Xcode instead pick it at build time with `--config`.) `CMAKE_BUILD_TYPE` takes one of the typical values Debug, Release, RelWithDebInfo (release with debug info) or MinSizeRel (minimum size release). Its default is often empty, which the docs call usually not desirable. For GCC, CMake's `Modules/Compiler/GNU.cmake` initializes the per-type flags as:

- Debug: `-g`
- Release: `-O3 -DNDEBUG`
- RelWithDebInfo: `-O2 -g -DNDEBUG`
- MinSizeRel: `-Os -DNDEBUG`

`-g` stores debug information (line numbers, variable names) for a debugger. `-O2` and `-O3` are optimization levels, 3 being more aggressive; `-Os` optimizes for small code size. `-DNDEBUG` defines the macro NDEBUG ("no debug").

When NDEBUG is defined, `assert()` expands to nothing, so an assert you rely on silently vanishes in three of the four types.

> **tip:** Keep several build directories side by side (`build-debug`, `build-release`) from the same source tree. Each has its own cache and graph, so switching between them costs no rebuild. Point clangd (the LLVM project's C++ language server, which gives editors completion and error checking) or your editor at `compile_commands.json`, the file `CMAKE_EXPORT_COMPILE_COMMANDS` writes, to get the exact flags and include paths the build uses.

> **key:** `cmake -S . -B build` configures and generates; `cmake --build build` runs the native tool. Settings live in `build/CMakeCache.txt` and persist until you change them, remove them, or use `--fresh`.

**Quiz:** After a first configure with GCC, you run `CXX=clang++ cmake -S . -B build`. The build still uses GCC. Why?
A. CMake only reads CXX on Windows
B. Ninja caches the compiler path in .ninja_log
C. clang++ must be passed with -G
D. The C++ compiler was fixed in CMakeCache.txt on the first configure and cannot be changed in that build tree

*Answer:* D. The C++ compiler was fixed in CMakeCache.txt on the first configure and cannot be changed in that build tree. CMAKE_CXX_COMPILER is chosen on the first configure of a build tree (from CXX or -D) and the docs say it cannot be changed afterwards. Use a new build directory or cmake --fresh.

**Quiz:** A crash only happens in your Release build, and you need a debugger with line numbers but the same optimization level class. Which build type is the best first try?
A. Debug, since it has -g
B. RelWithDebInfo, which keeps optimization (-O2 for GCC) and adds -g
C. MinSizeRel, since it keeps NDEBUG
D. An empty CMAKE_BUILD_TYPE

*Answer:* B. RelWithDebInfo, which keeps optimization (-O2 for GCC) and adds -g. Debug drops optimization (only -g) and keeps asserts on, which can hide an optimizer-dependent or NDEBUG-dependent bug. RelWithDebInfo is optimized, defines NDEBUG like Release, and keeps debug info. It is still -O2 rather than Release's -O3, so the bug may move, but it is the closest standard type.

## Lesson 3: Targets, PUBLIC vs PRIVATE, and why links fail

Modern CMake is organized around **targets**: things created by `add_library` and `add_executable`. A target has a *build specification* (how to compile it) and *usage requirements* (what anyone who uses it must also get: include directories, compile definitions (macros defined with `-D` on the compiler command line), options, and link libraries). The [cmake-buildsystem(7)](https://cmake.org/cmake/help/latest/manual/cmake-buildsystem.7.html) manual describes usage requirements as settings that propagate to consumers that link to the target via `target_link_libraries()`.

`target_link_libraries(T <scope> D)` takes one of three scope keywords:

- **PRIVATE**: T's implementation uses D, its headers do not. D's usage requirements apply to T only.
- **PUBLIC**: T's headers also use D (for example a class inherits from a D type). D's requirements apply to T *and* to anyone who links T.
- **INTERFACE**: only T's headers use D. Requirements go to T's consumers, not to T itself.

Mechanically, CMake reads the `INTERFACE_*` properties (named settings stored on each target) of dependencies (such as `INTERFACE_INCLUDE_DIRECTORIES`) and appends them to the consumer's matching properties.

**Animation: Tracing the manual's propagation example**
1. INTERFACE definitions are for consumers only: archive itself is compiled without USING_ARCHIVE_LIB, but anything that links archive gets it.
2. serialization likewise offers USING_SERIALIZATION_LIB to its consumers.
3. archiveExtras links both, so it compiles with both definitions. The PUBLIC edge also adds archive's requirement to archiveExtras' own interface.
4. consumer gets only USING_ARCHIVE_LIB: archive was PUBLIC, serialization was PRIVATE, so serialization's requirement stops at archiveExtras.

> **warn:** Choosing PRIVATE for a dependency that appears in your public headers compiles fine for you and breaks for your users: their code includes your header, which includes D's header, but D's include directory never reached them. The error shows up in *their* build as a missing header.

**Finding dependencies you did not build.** `find_package(Foo)` first tries *Module mode*, a `FindFoo.cmake` script, then *Config mode*, a `FooConfig.cmake` or `foo-config.cmake` file installed by the package itself ([find_package docs](https://cmake.org/cmake/help/latest/command/find_package.html)). Either way, the result is usually an *imported target* such as `PNG::PNG` for libpng, which you link like your own targets and which carries the package's include paths. Config mode searches a list of install prefixes (the root directory a package is installed under, such as `/usr/local`, with `include/` and `lib/` inside it) and records where it found the file in a cache entry `Foo_DIR`. When configure says it cannot find a package you know is installed, add its prefix to `CMAKE_PREFIX_PATH` (PyTorch's README does exactly this for conda and venv prefixes, the folders where these Python environment tools install packages) or set `Foo_DIR` to the folder holding the config file.

**Link order.** Static libraries add one more trap. ld is the GNU linker, the default on most Linux systems; LLVM's lld and Apple's linker search archives in any order, so a link that works on a Mac can still fail on Linux. The [GNU ld manual](https://sourceware.org/binutils/docs/ld/Options.html) says the linker searches an archive only once, at the position where it appears on the command line, and pulls out only members that define a symbol that is *already* undefined. In our project `main.o` needs `add`, `matmul` and `log`; `add.o` and `matmul.o` (in libops) need `tensor` from libcore.

**Animation: ld scanning: main.o libcore.a libops.a (wrong order)**
1. After reading main.o, three symbols are undefined (red). tensor is not needed yet (grey).
2. Scanning libcore.a: log is undefined, so log.o is pulled in. tensor.o is skipped because nothing needs tensor yet.
3. Scanning libops.a pulls add.o and matmul.o, which reference tensor. tensor is now undefined, but libcore.a has already been passed.
4. End of the line: undefined reference to tensor. Swapping to main.o libops.a libcore.a resolves everything in one pass.

If you write `target_link_libraries(ops PUBLIC core)` (or PRIVATE: a static library has no link step, so its dependencies still become link dependencies of whoever links it), CMake knows the edge ops then core and emits core after ops on every link line. The [target_link_libraries docs](https://cmake.org/cmake/help/latest/command/target_link_libraries.html) even show CMake repeating mutually dependent static libraries (`A B A B`). Most "undefined reference" errors in CMake projects come from a missing `target_link_libraries` edge, not from wrong flags. Shared libraries follow different rules: they are linked by name and found again by the loader every time the program starts, which lesson 7 covers.

> **key:** Declare every real dependency on the target that uses it, with the narrowest correct scope: PRIVATE if only the .cpp files use it, PUBLIC if your headers expose it, INTERFACE if only your headers do. CMake then derives include paths, definitions and link order for you.

**Quiz:** Library `img` uses libpng only inside img.cpp; its public header img.h never mentions png types. Which line is right?
A. target_link_libraries(img PUBLIC PNG::PNG)
B. target_link_libraries(img INTERFACE PNG::PNG)
C. target_link_libraries(img PRIVATE PNG::PNG)
D. include_directories(/usr/include/libpng) at the top level

*Answer:* C. target_link_libraries(img PRIVATE PNG::PNG). Only the implementation uses libpng, so PRIVATE. PUBLIC would leak png's include paths and definitions to every consumer; INTERFACE would not give them to img.cpp itself, so img would fail to compile. A global include_directories bypasses targets entirely.

**Quiz:** Configure succeeds, compile succeeds, then the link of `app` fails with: undefined reference to `tensor_new`, called from add.o in libops.a. What is the most likely fix?
A. Add target_link_libraries(ops PUBLIC core) (or PRIVATE) so the ops to core edge is declared
B. Add core's include directory to app
C. Rebuild with -DCMAKE_BUILD_TYPE=Debug
D. Delete the build directory, since the cache is stale

*Answer:* A. Add target_link_libraries(ops PUBLIC core) (or PRIVATE) so the ops to core edge is declared. The symbol is referenced from inside libops but defined in libcore. Without a declared ops to core edge, nothing guarantees core is searched after ops. Include paths affect compiling, not linking, and the cache is not involved.

## Lesson 4: Write the tiny project's CMakeLists.txt, end to end

The last two lessons described CMake in pieces: three phases, then targets and scopes. Here they come together in one file for the tiny project from lesson 1 (headers in `include/`, five sources in `src/`, plus one test in `tests/`), built for real. Everything that follows was really run, with CMake 4.4 and Apple Clang; long paths are shortened to `/work/tiny`.

The whole build description is about twenty lines:

```
cmake_minimum_required(VERSION 3.21)
project(tiny VERSION 0.1 LANGUAGES CXX)

option(APP_VERBOSE "Print log messages" OFF)

add_library(core STATIC src/tensor.cpp src/log.cpp)
target_include_directories(core PUBLIC include)
if(APP_VERBOSE)
  target_compile_definitions(core PRIVATE APP_VERBOSE)
endif()

add_library(ops STATIC src/add.cpp src/matmul.cpp)
target_link_libraries(ops PUBLIC core)   # ops.h includes tensor.h

add_executable(app src/main.cpp)
target_link_libraries(app PRIVATE ops)

enable_testing()
add_executable(test_ops tests/test_ops.cpp)
target_link_libraries(test_ops PRIVATE ops)
add_test(NAME ops.matmul_sum COMMAND test_ops)
```
*CMakeLists.txt for the tiny project. Each target lists only its own sources; the scopes say who else needs its settings.*

Line by line, from the [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html) and command docs:

- `cmake_minimum_required` states the oldest CMake the file supports and also sets *policies* (CMake's switches between old and new behavior) to match that version.
- `project(... LANGUAGES CXX)` names the project and enables only C++, so configure detects only a C++ compiler.
- `option(APP_VERBOSE ...)` creates a boolean cache entry, OFF unless given. Like any cache entry it sticks (lesson 2).
- `target_include_directories(core PUBLIC include)`: core's own files and everyone linking core get `-I include`.
- `target_link_libraries(ops PUBLIC core)`: PUBLIC because `ops.h` includes `tensor.h`, the rule from lesson 3. app uses ops only in `main.cpp`, so PRIVATE.
- `enable_testing()` then `add_test` registers a test for `ctest`; CMake only generates tests after `enable_testing()`.

**Animation: Each CMake command creates a node or an edge of the graph**
1. add_library creates the core target and its archive. target_include_directories(core PUBLIC include) attaches -I include to core and to everyone who links it.
2. A second add_library creates ops. On its own it knows nothing about core yet, so add.cpp could not even find tensor.h.
3. target_link_libraries(ops PUBLIC core) adds the edge ops needs core. It carries core's include directory to ops and puts libcore.a after libops.a on every link line.
4. add_executable creates app, and its PRIVATE link to ops pulls in core transitively. The generated link line was main.cpp.o, libops.a, libcore.a: exactly the order the link-order lesson needed.
5. enable_testing plus add_test registers test_ops with ctest. A test is just a program whose exit code 0 means pass.

```
$ cmake --preset debug          # = cmake -S . -B build-debug -DCMAKE_BUILD_TYPE=Debug ...
-- Build files have been written to: /work/tiny/build-debug
$ cmake --build --preset debug -j 2
[ 30%] Linking CXX static library libcore.a
[ 60%] Linking CXX static library libops.a
[ 90%] Linking CXX executable test_ops
[100%] Linking CXX executable app
$ ctest --preset debug
1/1 Test #1: ops.matmul_sum ...................   Passed    0.16 sec
100% tests passed out of 1
$ ./build-debug/app
c[3] = 6.0, dot = 14.0

# what the generator wrote (one of 6 entries in compile_commands.json):
"command": "/usr/bin/c++  -I/work/tiny/include -g -arch arm64
            -o CMakeFiles/ops.dir/src/add.cpp.o -c /work/tiny/src/add.cpp"
# and the link line for app (build-debug/CMakeFiles/app.dir/link.txt):
/usr/bin/c++ -g ... CMakeFiles/app.dir/src/main.cpp.o -o app  libops.a libcore.a
```
*Real run, trimmed. CMake used its default generator here, Unix Makefiles; with -G Ninja the same targets become build statements in build.ninja.*

The generated files make the usage requirements visible. `add.cpp` belongs to ops, yet its compile command has `-I/work/tiny/include`: that directory arrived through the PUBLIC edge to core. The link line for app ends with `libops.a libcore.a`, so the static-archive order from lesson 3 came out right without anyone writing it.

`compile_commands.json` holds one entry per translation unit (6 here: five sources plus the test). Editors and clangd read it for exact flags. (Optional, not needed here: the separate *Reading a large codebase* course shows how to use it, and how to get one with Bear for builds that are not CMake.)

**Predict:** You reconfigure with `cmake --preset release -DAPP_VERBOSE=ON`. Which of the 6 translation units are compiled with `-DAPP_VERBOSE`?

*Answer:* Only 2: `tensor.cpp` and `log.cpp`, the sources of core. The definition was added with `target_compile_definitions(core PRIVATE ...)`, and PRIVATE settings never travel along a link edge, so add.cpp, matmul.cpp, main.cpp and the test do not get it. A grep of the release build's compile_commands.json finds the flag exactly twice. The program still prints the log lines, because `log_msg` lives in core.

**Presets.** Long configure lines are easy to get wrong, so CMake 3.19 added [presets](https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html): named sets of generator, build directory and cache variables in JSON. `CMakePresets.json` holds project-wide presets and may be checked into version control; `CMakeUserPresets.json` holds one developer's local presets and the docs say it should NOT be checked in (add it to `.gitignore`). `cmake --list-presets` shows what exists, and configure, build and test presets map to `cmake --preset`, `cmake --build --preset` and `ctest --preset`.

```
{
  "version": 6,
  "configurePresets": [
    { "name": "base", "hidden": true,
      "binaryDir": "${sourceDir}/build-${presetName}",
      "cacheVariables": { "CMAKE_EXPORT_COMPILE_COMMANDS": "ON" } },
    { "name": "debug", "inherits": "base",
      "cacheVariables": { "CMAKE_BUILD_TYPE": "Debug" } },
    { "name": "release", "inherits": "base",
      "cacheVariables": { "CMAKE_BUILD_TYPE": "Release" } }
  ],
  "buildPresets": [ { "name": "debug", "configurePreset": "debug" } ],
  "testPresets": [ { "name": "debug", "configurePreset": "debug",
                     "output": { "outputOnFailure": true } } ]
}
```
*CMakePresets.json used for the run above. The hidden base preset is inherited by debug and release, which get separate build directories (build-debug, build-release), the side-by-side layout lesson 2 recommended. Presets version 6 needs CMake 3.25 or newer; version 3 fits the 3.21 minimum.*

> **key:** A good CMakeLists.txt is a list of targets plus edges: each target names its sources, its include directories and its dependencies with the narrowest scope. Flags, include paths and link order are derived from that, and presets record how to configure it.

> **warn:** Changing the default in `option(APP_VERBOSE ... ON)` does not change an existing build directory. The docs say option() does nothing if the variable is already set, and the first configure already stored it in the cache. Pass `-DAPP_VERBOSE=ON` or use a fresh build directory.

**Quiz:** test_ops.cpp includes ops.h, which includes tensor.h from include/. test_ops links only ops (PRIVATE). How does its compile command get -I include?
A. core's PUBLIC include directory travels to ops through the PUBLIC edge, and from ops to test_ops because test_ops links ops
B. add_test adds the project's include directories to every test
C. enable_testing() turns on a global include path
D. It does not; test_ops compiles only because tensor.h is in the same folder

*Answer:* A. core's PUBLIC include directory travels to ops through the PUBLIC edge, and from ops to test_ops because test_ops links ops. Usage requirements propagate along link edges. ops' interface contains core's PUBLIC include directory (ops linked core PUBLIC), and linking ops, with any scope, gives test_ops ops' interface. The PRIVATE on test_ops only stops it from passing the settings further.

**Quiz:** Your team wants everyone to configure the project the same way, and you also keep a personal preset pointing at a local CUDA install. Where does each go?
A. Both in CMakePresets.json, committed
B. Both in CMakeUserPresets.json, ignored by git
C. The team presets in CMakeCache.txt, committed
D. Team presets in CMakePresets.json (committed); your personal one in CMakeUserPresets.json (not committed)

*Answer:* D. Team presets in CMakePresets.json (committed); your personal one in CMakeUserPresets.json (not committed). The presets manual says CMakePresets.json is for project-wide details and may be checked in, while CMakeUserPresets.json is for a developer's own local details and should not be. CMakeCache.txt is generated inside a build directory and is never shared.

## Lesson 5: Getting dependencies: submodules, pkg-config, FetchContent, managers

Lesson 3 showed how `find_package` *looks* for a library. Before that can work, the library has to be on the machine, and "Could not find ..." during configure is the first wall most people hit when building a large project. Third-party code reaches a build by one of four routes: it is already inside the repository (often as a git submodule), it comes from the operating system's packages, CMake downloads it during configure (FetchContent), or a C++ package manager such as vcpkg or Conan supplies it.

**Submodules.** A [submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules) records another repository's exact commit as a directory entry (git file mode 160000), with its URL in `.gitmodules`. Pro Git notes that a plain `git clone` gives you the submodule directories *but none of the files within them*. `git clone --recurse-submodules` fills them in, and for an existing checkout `git submodule update --init --recursive` does the same, including nested submodules. PyTorch's README tells you to run exactly that (after `git submodule sync`) when updating a checkout. `git submodule status` prefixes an uninitialized submodule with `-`.

```
$ git clone https://github.com/you/proj && cd proj     # (no --recurse-submodules)
$ ls -A third_party/fmtlib | wc -l
       0
$ git submodule status
-eca7e73d8718294792637e9573fcb5864f75d1d3 third_party/fmtlib
$ cmake -S . -B build
CMake Error at CMakeLists.txt:3 (add_subdirectory):
  The source directory

    /work/clone1/third_party/fmtlib

  does not contain a CMakeLists.txt file.

$ git submodule update --init --recursive
Submodule path 'third_party/fmtlib': checked out 'eca7e73d8718294792637e9573fcb5864f75d1d3'
$ cmake -S . -B build && cmake --build build
[100%] Built target app
```
*Real run with a local two-repository project (URL and paths shortened). The configure error mentions a missing CMakeLists.txt, not submodules, which is why this one confuses people.*

**Predict:** Upstream bumps a submodule to a newer commit. You run `git pull`, rebuild, and get compile errors inside `third_party/`. The files in that folder did not change. What happened?

*Answer:* Pro Git: by default `git pull` fetches submodule changes but **does not update** the submodules. Your superproject (the outer repository) now records the new commit, while the submodule directory still has the old one checked out, so the code that uses it and the code inside it disagree. Run `git submodule update --init --recursive` after pulling (or `git pull --recurse-submodules`; setting `submodule.recurse` to true makes it the default).

**System packages and pkg-config.** On Linux the runtime library and the files you compile against are often split: [Debian policy](https://www.debian.org/doc/debian-policy/ch-sharedlibs.html) puts headers and the link-time library in a development package named `libraryname-dev` (for zlib, `zlib1g-dev`), so having a program that uses zlib installed does not mean you can build against it. Many libraries also install a **pkg-config** `.pc` file listing the compile and link flags; `pkg-config --cflags --libs zlib` prints them, and `PKG_CONFIG_PATH` adds directories to search. CMake's [FindPkgConfig](https://cmake.org/cmake/help/latest/module/FindPkgConfig.html) wraps it: `pkg_check_modules(ZPC REQUIRED IMPORTED_TARGET zlib)` creates a target `PkgConfig::ZPC`.

```
$ cmake -S . -B build          # CMakeLists.txt says find_package(Foo REQUIRED)
CMake Error at CMakeLists.txt:3 (find_package):
  By not providing "FindFoo.cmake" in CMAKE_MODULE_PATH this project has
  asked CMake to find a package configuration file provided by "Foo", but
  CMake did not find one.

  Could not find a package configuration file provided by "Foo" with any of
  the following names:

    Foo.cps
    foo.cps
    FooConfig.cmake
    foo-config.cmake

  Add the installation prefix of "Foo" to CMAKE_PREFIX_PATH or set "Foo_DIR"
  to a directory containing one of the above files.  If "Foo" provides a
  separate development package or SDK, be sure it has been installed.
```
*The real error for a package CMake cannot find. Read the last paragraph: the fix is to install the package (or its development package) or point CMAKE_PREFIX_PATH at its prefix, not to edit CMakeLists.txt. (.cps files use the Common Package Specification, a newer format CMake also reads.)*

**Animation: Four routes from third-party code to a target you can link**
1. Submodule: the code lives in your checkout and builds with your project via add_subdirectory. Nothing to install, but the directory is empty until you initialize it.
2. System package: the OS package manager installs the library and its headers; find_package or a pkg-config .pc file turns them into a target. Fast, but the version is whatever the machine has (1.2.12 here).
3. FetchContent: configure downloads a pinned commit into build/_deps and adds it to your build. Same version everywhere (1.3.1 here), but its sources compile in every fresh build directory.
4. Package manager: vcpkg or Conan builds or downloads the library for your exact settings and hands CMake a toolchain file, so the same find_package line finds the managed copy.

**FetchContent.** The [FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html) module (`FetchContent_MakeAvailable` since CMake 3.14) downloads a dependency *during configure* and adds it to your build as if it were a subdirectory, so you link its targets directly. Declare it with `GIT_REPOSITORY` plus `GIT_TAG`, or `URL` plus `URL_HASH`. The docs advise a commit hash for `GIT_TAG` when you do not control the server, since a hash is more secure and confirms you got what you expected; a branch name can move. Since 3.24, `FIND_PACKAGE_ARGS` lets MakeAvailable try `find_package` first and download only if that fails.

The worked example below builds the same 9-line program (it compresses a string and prints zlib's version) against zlib three ways.

```
set(ZLIB_FROM "system" CACHE STRING "system, pkgconfig or fetch")
if(ZLIB_FROM STREQUAL "system")
  find_package(ZLIB REQUIRED)                 # FindZLIB module
  set(Z ZLIB::ZLIB)
elseif(ZLIB_FROM STREQUAL "pkgconfig")
  find_package(PkgConfig REQUIRED)
  pkg_check_modules(ZPC REQUIRED IMPORTED_TARGET zlib)   # reads zlib.pc
  set(Z PkgConfig::ZPC)
else()
  include(FetchContent)
  FetchContent_Declare(zlib
    GIT_REPOSITORY https://github.com/madler/zlib.git
    GIT_TAG        51b7f2abdade71cd9bb0e7a373ef2610ec6f9daf)  # v1.3.1
  FetchContent_MakeAvailable(zlib)            # clones into build/_deps
  set(Z zlibstatic)                           # a target from zlib's own CMakeLists
endif()
add_executable(zver zver.cpp)
target_link_libraries(zver PRIVATE ${Z})

# real results (macOS):
#  system:    Found ZLIB: .../MacOSX.sdk/usr/lib/libz.tbd (found version "1.2.12")
#  pkgconfig: Found zlib, version 1.2.12
#  fetch:     zver prints "zlib 1.3.1", zlib compiled from source and linked statically
```
*One CMakeLists.txt, three routes, chosen with -DZLIB_FROM=... The system and pkg-config builds link the OS's shared zlib 1.2.12; the FetchContent build compiles the pinned 1.3.1.*

**Animation: Same program, three ways to get zlib (measured)**
1. Compile steps to build zver from an empty build directory: 1, 1 and 16. With FetchContent, zlib's 15 sources compile too (building all targets compiled 33 files, including zlib's examples).
2. Configure time in seconds, one run each: 0.69, 0.43 and 2.26. The FetchContent configure includes cloning zlib (an 11 MB checkout) and detecting a C compiler.

**Package managers.** [vcpkg](https://learn.microsoft.com/en-us/vcpkg/get_started/get-started) reads a manifest, `vcpkg.json`, that lists dependencies, plus a *baseline* (a pinned set of versions) that `vcpkg new` writes to `vcpkg-configuration.json`, builds them from source when needed, and can keep the results in a binary cache shared by machines and CI. CMake uses it through `CMAKE_TOOLCHAIN_FILE` set to vcpkg's `scripts/buildsystems/vcpkg.cmake`, after which ordinary `find_package` calls find the vcpkg copies. [Conan](https://docs.conan.io/2/tutorial/consuming_packages/build_simple_cmake_project.html) reads `conanfile.txt`; its `CMakeDeps` and `CMakeToolchain` generators write the files `find_package` needs plus `conan_toolchain.cmake`, and `conan install ... --build=missing` downloads prebuilt binaries where they exist for your settings and builds the rest.

```
# vcpkg
vcpkg new --application          # creates vcpkg.json (the manifest)
vcpkg add port zlib
cmake -S . -B build \
  -DCMAKE_TOOLCHAIN_FILE=$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake
# configure now builds or restores zlib, and find_package(ZLIB) finds it

# Conan 2
cat > conanfile.txt <<'EOF'
[requires]
zlib/1.3.1
[generators]
CMakeDeps
CMakeToolchain
EOF
conan profile detect --force
conan install . --output-folder=build --build=missing
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=build/conan_toolchain.cmake \
  -DCMAKE_BUILD_TYPE=Release
```
*The two managers' documented workflows for the zlib example.*

> **key:** Pick the route by what you need to control. System packages are fastest but give you the machine's version. FetchContent and submodules pin an exact version in your repo but compile it in every fresh build. Package managers pin versions and cache built binaries, at the cost of one more tool in the setup.

> **warn:** "It is installed, but CMake cannot find it" usually means the *development* files are missing (no headers, no .pc or Config file) or they live under a prefix CMake does not search. Install the -dev package or add the prefix to CMAKE_PREFIX_PATH; hard-coding include paths in CMakeLists.txt only moves the failure to other machines.

**Quiz:** A fresh clone fails to configure: `The source directory .../third_party/onnx does not contain a CMakeLists.txt file.` The repository's .gitmodules lists third_party/onnx. What is the fix?
A. Add third_party/onnx to CMAKE_PREFIX_PATH
B. Delete CMakeCache.txt and configure again
C. Run git submodule update --init --recursive (or clone with --recurse-submodules)
D. Install the onnx -dev package

*Answer:* C. Run git submodule update --init --recursive (or clone with --recurse-submodules). The directory exists but is empty because the submodule was never initialized; git submodule status would show it with a leading -. CMAKE_PREFIX_PATH and system packages are for find_package, which this project is not using for onnx, and the cache has nothing to do with missing files.

**Quiz:** Your CI must build bit-for-bit the same dependency version on every run. Which FetchContent declaration fits?
A. GIT_TAG main
B. GIT_TAG pointing at a full commit hash (or URL with URL_HASH)
C. GIT_TAG pointing at a release branch such as release-1.x
D. No GIT_TAG, so the default branch is used

*Answer:* B. GIT_TAG pointing at a full commit hash (or URL with URL_HASH). A commit hash names one exact tree and cannot move; URL_HASH makes CMake verify a downloaded archive. Branch names, including main and release branches, can point at different commits tomorrow, which the FetchContent docs warn about for servers you do not control.

## Lesson 6: Parallel builds: jobs, RAM and the critical path

Independent nodes of the graph can run at the same time. `cmake --build build -j N` (or the `CMAKE_BUILD_PARALLEL_LEVEL` environment variable) caps concurrent processes; if you omit N, the native tool's default is used, which for Ninja is the guess below but for Make means unlimited jobs (and Make with no -j at all runs one job at a time), so always give a number. Ninja's default, from `GuessParallelism()` in its source, is the number of logical CPUs (what the operating system counts as processors: cores times hardware threads per core) plus 2 (2 on a 1-CPU machine, 3 on 2 CPUs). With 16 logical CPUs that is 18 jobs; a 16-core machine with 2 hardware threads per core reports 32 and gets 34.

Worked example (a simplified model with made-up but internally consistent numbers): 8 translation units take 6, 5, 4, 4, 3, 3, 2 and 2 seconds to compile (named conv, attn, gemm, norm, io, log, util and main in the charts), 29 s of work in total, and then a 3 s link that must wait for all of them. With `-j N` Ninja keeps N slots, each running one job, and hands each next ready job to the first free slot.

**Animation: Same 8 compiles plus a link, at 1, 2 and 4 jobs**
1. -j 1: everything runs back to back. 29 s of compiling plus the 3 s link finishes at 32 s.
2. -j 2: compiles end at 15 s, link at 18 s. Close to half of 32, because the work splits evenly.
3. -j 4: compiles end at 8 s, total 11 s. The 6 s conv file plus the 3 s link already form a 9 s chain no number of jobs can shorten.

Where does the bound below come from? Two limits, each read off the schedule. First, j slots can do at most j seconds of compiling per second, so W seconds of work need at least W / j seconds. Second, one compile cannot be split across slots, so compiling cannot end before the longest single compile, t_max, does. Compiling therefore takes at least the larger of the two, and the link, which waits for every compile, adds t_link on top. The real schedule can be slower than the bound because jobs do not pack perfectly: at j = 4 the slots finish unevenly, at 8 s instead of 7.25 s.

$$
T(j) \;\ge\; \max\!\left(\frac{W}{j},\; t_{\max}\right) + t_{\text{link}}
$$
*W = total compile work, j = jobs, t_max = longest single compile. Example: j = 4 gives max(7.25, 6) + 3 = 10.25 s (actual 11); j = 8 gives max(3.6, 6) + 3 = 9 s, and 9 s is reached.*

So more jobs help until the **critical path** (the longest chain of dependent steps) dominates. Past that point the remaining fix is to make the long steps shorter: split giant translation units, use precompiled headers (a big header compiled once into a binary form that every translation unit reuses), or a faster linker. PyTorch's [CONTRIBUTING guide](https://github.com/pytorch/pytorch/blob/main/CONTRIBUTING.md) notes that in a tight edit loop linking dominates and recommends mold or lld (two fast linkers; lld is the LLVM project's) via `CMAKE_LINKER_TYPE` (CMake 3.29+).

Parallel jobs also share memory. Each compiler process holds its own working memory, so peak RAM (random-access memory) is the sum over the jobs running at the same moment. When that sum exceeds the machine's RAM, the operating system starts swapping (moving memory pages to disk, which makes everything far slower), and if it still runs out, Linux's out-of-memory killer ends a process, often a compiler, to free memory. The charts below also use core-minutes: 240 core-minutes is work that would take 240 minutes on one core. With 240 core-minutes of compiling, a 2 minute longest compile and a 1 minute link, the bound above gives max(240 / 8, 2) + 1 = 31 minutes at 8 jobs. Heavy template or CUDA files, compiled by nvcc (NVIDIA's CUDA compiler driver), need the most memory per job.

**Animation: Peak RAM of the same schedule (8 GB machine)**
1. Give each compile a peak memory (conv 3, attn 2.5, gemm and norm 2, io and log 1.5, util and main 1 GB). Peak RAM is the largest sum over jobs running at once.
2. On an 8 GB machine, -j 4 needs 9.5 GB and -j 8 needs 14.5 GB. The machine starts swapping, or the out-of-memory killer can end a compiler process and the build fails with a terse "killed" message.

**Animation: Build time lower bound versus jobs, with a RAM ceiling**
1. Simplified model: 240 core-minutes of work, a 2 minute longest compile, a 1 minute link. 8 jobs gives 31 min, 16 gives 16, 32 gives 8.5.
2. 64 GB of RAM at 2.5 GB per job allows about 25 jobs. Ninja's default of CPUs + 2 on a 64-CPU box (66 jobs) would need about 165 GB, so the build swaps or gets killed instead of reaching the faster times the curve shows past the line.
3. Heavy template or CUDA files can need far more per job. At 6 GB each the same machine fits only about 10 jobs, so the RAM line, not the core count, sets the build time.

Tools for the RAM ceiling:

- Pass a smaller `-j`. PyTorch's build and `torch.utils.cpp_extension` (its helper for compiling C++ and CUDA extensions) read a `MAX_JOBS` environment variable for this.
- Ninja **pools** cap one class of steps, for example "no more than 2 links at once", while compiles keep the full `-j`. CMake exposes them as the global `JOB_POOLS` property plus `CMAKE_JOB_POOL_COMPILE` / `CMAKE_JOB_POOL_LINK`. Ninja never exceeds the overall `-j`, whatever the pools say.

Tools for repeated work: **ccache** (compiler cache) hashes the compiler, its options and the source (or preprocessed source) and replays the stored object on a hit. With CMake you enable it via `CMAKE_<LANG>_COMPILER_LAUNCHER=ccache`, including for CUDA.

**Measured: what a rebuild costs.** A synthetic project with 25 translation units, each including `<map>`, `<string>` and `<regex>` (about 0.6 s of compiling each), 6 of them including a header `a.h`, built with CMake's Makefile generator at `-j2`. The rows below compare a clean build, a no-op build, touching `a.h`, editing one `.cpp`, and `rm -rf build` followed by a rebuild.

**Animation: Measured rebuild cost: 25 translation units, make -j2**
1. Seconds per build: 7.6, 0.17, 2.0, 0.85 and 7.7. Absolute times depend on the machine and its load, but the ratios held. A no-op build only checks timestamps.
2. Translation units recompiled: 25, 0, 6, 1 and 25. Touching a.h costs 6 of 25 compiles, the include-graph rule of lesson 1. Deleting the build directory throws all of that away.

The last bar is where **ccache** pays off. Switching branches and back, or deleting a build directory, makes the build tool recompile files whose inputs are byte-identical to an earlier compile. ccache's *direct mode* hashes the source file and compiler options, looks up a *manifest* that records the include files used last time with their hashes, and if they all still match returns the stored object without even running the preprocessor. `ccache -z` zeroes the statistics before a build and `ccache -s` shows hits and misses after it. The default cache is 5 GiB; PyTorch's CONTRIBUTING suggests `ccache -M 25Gi` and checking that a second clean build is substantially faster than the first.

```
# The experiment to repeat with ccache installed:
cmake -S . -B build -DCMAKE_CXX_COMPILER_LAUNCHER=ccache \
                    -DCMAKE_CUDA_COMPILER_LAUNCHER=ccache
ccache -z                      # zero the counters
cmake --build build            # cold cache: every compile is a miss
rm -rf build && cmake -S . -B build -DCMAKE_CXX_COMPILER_LAUNCHER=ccache
ccache -z && cmake --build build
ccache -s                      # warm cache: hits should be close to all compiles
grep LAUNCHER build/CMakeCache.txt   # PyTorch's check that ccache is wired in
```
*The experiment to repeat with ccache installed: the second clean build should be mostly cache hits, turning the last bar above into something close to the cost of linking.*

> **warn:** "Use all the cores" is not always right. A large C++ or CUDA build can need several GB per compiler process, so the safe `-j` is roughly RAM divided by peak per-job memory, which can be far below the core count. A compiler that dies with "killed" and no error text is usually the out-of-memory killer, not a code bug.

**Quiz:** In the 8-file example, going from -j 4 to -j 8 only improves the build from 11 s to 9 s. Why so little?
A. Ninja ignores -j above the number of CPUs
B. The longest compile (6 s) plus the link (3 s) is a 9 s critical path that more jobs cannot shorten
C. ccache was disabled
D. Linking runs once per job

*Answer:* B. The longest compile (6 s) plus the link (3 s) is a 9 s critical path that more jobs cannot shorten. With 8 slots every compile starts at time 0, so compiling ends when conv ends at 6 s, and the link adds 3 s. Total work divided by jobs (29 / 8 = 3.6 s) is no longer the bottleneck.

**Quiz:** A workstation with 32 logical CPUs and 32 GB of RAM keeps failing a Ninja-built CUDA build with a compiler process "killed" at random files. Each nvcc job peaks near 4 GB. What should you try first?
A. Raise -j to 64 so the build finishes before memory fills
B. Switch the build type to Debug
C. Limit parallelism to about 32 / 4 = 8 jobs (for example -j 8 or MAX_JOBS=8)
D. Delete CMakeCache.txt

*Answer:* C. Limit parallelism to about 32 / 4 = 8 jobs (for example -j 8 or MAX_JOBS=8). Ninja's default would run 34 jobs, about 136 GB at peak. Capping at RAM divided by per-job peak keeps the build alive. More jobs make it worse, and the cache is unrelated.

## Lesson 7: Shared libraries at run time: RPATH, install and loader errors

So far every library was static: archive members are copied into the executable at link time (the prerequisite course covered this). Most large projects also build **shared libraries** (`.so` on Linux, `.dylib` on macOS). The executable then stores only the library's *name*, and every time the program starts, the **dynamic loader** (the program `ld.so` on Linux) must find that file and map it into the process.

So a successful link proves nothing about whether the program will start. Tiny example: make libcore shared, and `app` runs from the build directory but fails once installed. To see why, follow the loader's search.

From [ld.so(8)](https://man7.org/linux/man-pages/man8/ld.so.8.html): a dependency name containing a slash is opened as a path. Otherwise the loader searches, in order:

1. `DT_RPATH` in the binary, only if it has no `DT_RUNPATH`
2. the `LD_LIBRARY_PATH` environment variable (ignored in secure-execution mode, such as setuid programs)
3. `DT_RUNPATH`, used only for the binary's own direct dependencies
4. `/etc/ld.so.cache`, a compiled list of libraries in the system directories, maintained by `ldconfig`
5. the default paths `/lib` then `/usr/lib` (`/lib64`, `/usr/lib64` on some 64-bit systems)

RPATH and RUNPATH are both called the *run path*: a list of directories written into the binary at link time. In them, the token ORIGIN (written with a leading dollar sign) expands to the directory containing the program or library, which makes relative run paths possible.

**Animation: The Linux loader looking for libcore.so (simplified)**
1. At startup the loader reads app's NEEDED entries. libcore.so has no slash in its name, so the loader must search for it instead of opening a path.
2. Simplified: DT_RPATH would be searched first only if the binary had no DT_RUNPATH, and this installed binary has neither. First stop: LD_LIBRARY_PATH, which is unset here.
3. The installed binary has no RUNPATH at all: CMake replaced the build-tree path with INSTALL_RPATH, which is empty by default.
4. Last, /etc/ld.so.cache and the default directories. libcore.so was installed under your own prefix, not /usr/lib, so the search fails and the program never reaches main.
5. Reinstalled with INSTALL_RPATH set to ORIGIN/../lib (ORIGIN expands to bin/, the program's own folder): the RUNPATH step now finds prefix/lib/libcore.so.

**What CMake does.** Per the [BUILD_RPATH](https://cmake.org/cmake/help/latest/prop_tgt/BUILD_RPATH.html) docs, binaries in the build tree get a run path with the directories CMake knows they need, so running from the build tree just works. That run path is *not* used after install: `cmake --install` replaces it with [INSTALL_RPATH](https://cmake.org/cmake/help/latest/prop_tgt/INSTALL_RPATH.html), which is **empty by default**.

Install goes under `CMAKE_INSTALL_PREFIX`, which defaults to `/usr/local` on UNIX, a directory that usually needs root. You do not need sudo: install to a prefix you own with `cmake --install build --prefix ~/.local`. CMake also adds a project's install prefix to its own `find_package` search paths, so projects configured with the same prefix find each other; otherwise add the prefix to `CMAKE_PREFIX_PATH`.

```
include(GNUInstallDirs)            # defines CMAKE_INSTALL_LIBDIR (lib) etc.
option(FIX_RPATH "Give installed binaries a relative RPATH" OFF)
if(FIX_RPATH)
  if(APPLE)
    set(CMAKE_INSTALL_RPATH "@loader_path/../${CMAKE_INSTALL_LIBDIR}")
  else()
    set(CMAKE_INSTALL_RPATH "$ORIGIN/../${CMAKE_INSTALL_LIBDIR}")
  endif()
endif()
add_library(core SHARED src/tensor.cpp src/log.cpp)    # was STATIC
target_include_directories(core PUBLIC include)
add_library(ops STATIC src/add.cpp src/matmul.cpp)
target_link_libraries(ops PUBLIC core)
add_executable(app src/main.cpp)
target_link_libraries(app PRIVATE ops)
install(TARGETS app core)          # app to bin/, libcore to lib/
```
*The tiny project (same cmake_minimum_required and project lines as before) with core made SHARED and install rules added (GNUInstallDirs provides the standard bin/ and lib/ names).*

```
$ cmake -S . -B build -DCMAKE_BUILD_TYPE=Release && cmake --build build
$ ./build/app                                   # from the build tree: works
c[3] = 6.0, dot = 14.0
$ otool -L build/app                            # macOS counterpart of ldd
	@rpath/libcore.dylib (compatibility version 0.0.0, current version 0.0.0)
$ otool -l build/app | grep -A2 LC_RPATH        # the build-tree RPATH
         path /work/shared/build (offset 12)

$ cmake --install build --prefix /work/shared/prefix
-- Installing: /work/shared/prefix/bin/app
-- Installing: /work/shared/prefix/lib/libcore.dylib
$ ./prefix/bin/app
dyld[8021]: Library not loaded: @rpath/libcore.dylib
  Referenced from: <E3D0...> /work/shared/prefix/bin/app
  Reason: no LC_RPATH's found                   # exit status 134

$ cmake -S . -B build -DFIX_RPATH=ON && cmake --build build
$ rm -rf prefix && cmake --install build --prefix /work/shared/prefix
$ otool -l prefix/bin/app | grep -A2 LC_RPATH
         path @loader_path/../lib (offset 12)
$ ./prefix/bin/app
c[3] = 6.0, dot = 14.0
```
*Real run on macOS, paths shortened. The macOS loader is dyld: @rpath in a library name means search the run path (LC_RPATH entries), and @loader_path plays the role of ORIGIN. The install step deleted the build-tree LC_RPATH and added nothing, exactly as the docs describe.*

**Predict:** After the fix, you move the whole `prefix/` folder somewhere else and run `bin/app` from there. Does it still start?

*Answer:* Yes. The run path is relative (`@loader_path/../lib` here, ORIGIN/../lib on Linux), so it is resolved from wherever `bin/app` currently lives and still points at the `lib/` next to it. In the real run, the moved copy printed `c[3] = 6.0, dot = 14.0`. An absolute run path such as `/home/you/prefix/lib` would have broken on the move, which is why relocatable installs use relative run paths.

```
# The same steps on Linux
$ readelf -d prefix/bin/app | grep -E 'NEEDED|RUNPATH|RPATH'
$ ldd prefix/bin/app            # an unresolvable entry prints as:
	libcore.so => not found
$ ./prefix/bin/app              # glibc's message format:
./prefix/bin/app: error while loading shared libraries: libcore.so:
cannot open shared object file: No such file or directory

# quick experiment, not a fix:
$ LD_LIBRARY_PATH=$PWD/prefix/lib ./prefix/bin/app
# the fix: a relative install RPATH, then reinstall
$ cmake -S . -B build -DCMAKE_INSTALL_RPATH='$ORIGIN/../lib'
$ cmake --build build && cmake --install build --prefix ~/.local
```
*The Linux equivalents. The two error strings are the formats in glibc's loader source (elf/rtld.c for ldd's 'not found', elf/dl-catch.c and dl-load.c for the startup error).*

**C++ ABI errors.** Two failures look like loader problems but are version mismatches in the C++ runtime. An *ABI* (application binary interface) is the binary-level contract between compiled pieces: symbol names, type layouts, calling conventions.

- **GLIBCXX versions.** GCC's C++ runtime keeps the file name `libstdc++.so.6` but adds a *symbol version* per release, listed in the [libstdc++ ABI table](https://gcc.gnu.org/onlinedocs/libstdc++/manual/abi.html). A binary built with a newer GCC can need a version an older system library lacks. glibc's loader then reports a message of the form version `GLIBCXX_3.4.31' not found (required by ./app).

**Animation: GLIBCXX symbol versions: what the runtime has vs what app needs**
1. libstdc++.so.6 keeps one file name but adds a symbol version with each GCC release (from the libstdc++ ABI table). A binary records which versions it uses.
2. A system whose libstdc++ came with GCC 12.1 provides versions up to GLIBCXX_3.4.30 (green).
3. Your app, built with GCC 13.1 and using a symbol first versioned there, needs GLIBCXX_3.4.31. The loader fails before main with: version `GLIBCXX_3.4.31' not found (required by ./app).
4. Fix by running against a libstdc++ at least as new as the compiler (ship it next to the app, or point RPATH at the toolchain's lib folder), or build with the oldest compiler you must support.

- **The dual ABI.** GCC 5.1 introduced new `std::string` and `std::list` implementations for C++11, placed in an inline namespace (`std::__cxx11::list`) so old and new can coexist. The macro `_GLIBCXX_USE_CXX11_ABI` picks one per source file; GCC's default is 1 (new). The [dual ABI page](https://gcc.gnu.org/onlinedocs/libstdc++/manual/using_dual_abi.html) says linker errors about undefined references involving `std::__cxx11` or `[abi:cxx11]` mean you are linking objects compiled with different values, often a prebuilt third-party library. PyTorch exposes its choice as `torch.compiled_with_cxx11_abi()`, and a C++ extension or library linked with torch must use the same value.

> **key:** Linking records names; the loader finds files at every start. CMake's build-tree run path makes things work in the build directory, and INSTALL_RPATH (empty by default) decides whether they work after install. Use a relative run path (ORIGIN/../lib on Linux, @loader_path/../lib on macOS) and install to a prefix you own.

> **warn:** Exporting LD_LIBRARY_PATH in your shell profile is not a fix. It applies to every program you start, can make them load the wrong copy of a library, is ignored in secure-execution mode, and is missing on the next machine. Use it for a one-off experiment, then fix the run path.

**Quiz:** `app` runs fine from `build/`, but after `cmake --install build --prefix ~/.local` it fails with `libcore.so: cannot open shared object file`. Why?
A. The install step deleted libcore.so
B. LD_LIBRARY_PATH is reset by cmake --install
C. The install prefix must be /usr/local
D. The build-tree run path was replaced by INSTALL_RPATH, which is empty unless you set it, and ~/.local/lib is not a default search path

*Answer:* D. The build-tree run path was replaced by INSTALL_RPATH, which is empty unless you set it, and ~/.local/lib is not a default search path. CMake gives build-tree binaries a run path to the build directories and rewrites it at install time to INSTALL_RPATH. With nothing set, the installed app has no run path, and the loader's cache and default paths do not include ~/.local/lib. Setting CMAKE_INSTALL_RPATH to ORIGIN/../lib fixes it.

**Quiz:** You ship a tarball with bin/tool and lib/libengine.so for users to unpack anywhere. Which run path should tool have?
A. ORIGIN/../lib (with the leading dollar sign), relative to the executable's folder
B. The absolute path of lib/ on the build machine
C. None; ask users to set LD_LIBRARY_PATH
D. /usr/local/lib

*Answer:* A. ORIGIN/../lib (with the leading dollar sign), relative to the executable's folder. ORIGIN expands to the directory containing the program, so ORIGIN/../lib finds lib/ wherever the tarball is unpacked. An absolute build-machine path does not exist on users' machines, /usr/local/lib is not where they unpacked it, and LD_LIBRARY_PATH pushes the problem onto every user.

**Quiz:** Linking your code against a prebuilt C++ library fails with: undefined reference to `parse(std::__cxx11::basic_string<char, ...> const&)`. The library exists and is on the link line. Most likely cause?
A. The library must be linked before your object files
B. A missing include directory
C. Your code and the library were compiled with different _GLIBCXX_USE_CXX11_ABI values
D. The run path is empty

*Answer:* C. Your code and the library were compiled with different _GLIBCXX_USE_CXX11_ABI values. The mangled name includes std::__cxx11, the new-ABI string type. Your objects ask for the new-ABI symbol, while the library (often built with an old GCC or with the macro set to 0) defines the old one. Rebuild one side with the matching macro. The run path matters only at run time, and include paths only at compile time.

## Lesson 8: CUDA builds: PTX, cubins and the architecture list

A `.cu` file mixes host C++ with GPU device functions. In CUDA the host is the CPU and its memory, and the device is the GPU. A **kernel** is a device function the host launches (starts) on the GPU, where many threads run it in parallel. Per the [nvcc documentation](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html), nvcc separates them: the device code is compiled to GPU code, the host code goes to an ordinary host compiler (GCC, Clang or MSVC, the Microsoft Visual C++ compiler), and the GPU code is embedded in the host object as a **fatbinary** (fatbin for short), "fat" because it can bundle several compiled versions of the same device code. Each version is called an image. At launch, the CUDA runtime (the library that loads and starts kernels) picks the image in the fatbinary that fits the GPU it is running on.

GPU code generation has **two stages**:

1. Source to **PTX**, the assembly language of a *virtual* architecture named `compute_XY`. PTX is text and describes features, not a chip.
2. PTX to a **cubin** (short for CUDA binary), real machine code for one *real* architecture `sm_XY` (sm stands for streaming multiprocessor, the GPU's core compute unit), produced by ptxas, the PTX optimizing assembler.

X.Y is the GPU's **compute capability** (CC): a version number NVIDIA gives each GPU to say which hardware features it has. The major number X is the architecture generation and the minor number Y a variant within it, for example 8.0 (A100), 8.6 (RTX 30 series), 8.9 (RTX 40 series), 9.0 (H100) and 12.0 (RTX 50 series). A fatbinary can hold several cubins and several PTX versions at once.

**Animation: One .cu file, two targets plus PTX**
1. nvcc splits kernel.cu into host code and device code. The host part becomes a normal object file compiled by your C++ compiler.
2. Stage 2 runs once per real target. This mirrors the docs' example --gpu-architecture=compute_80 --gpu-code=compute_80,sm_80,sm_86: one PTX pass, two cubins.
3. The fatbinary collects both cubins plus the PTX text (because compute_80 was also listed as a code target) and is embedded into kernel.o.

Which GPUs can run that fatbinary? The [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/cuda-platform.html) gives two rules:

- **Cubin**: within a major CC, a GPU whose minor version is greater than or equal to the cubin's can load it. An sm_86 cubin runs on CC 8.6 and 8.9, *not* on 8.0, and never on 9.0 (no compatibility across majors).
- **PTX**: the driver (NVIDIA's system software for the GPU) can **just-in-time (JIT) compile** PTX for any CC equal to or higher than the PTX's, for example compute_80 PTX on a CC 12.0 GPU. The cost is extra startup time (the driver can cache the result) and possibly less tuned code.

Both rules assume the CUDA runtime starts at all, which depends on a separate rule between toolkit and driver versions; lesson 9 covers it.

**Animation: Fatbin contents versus GPU (2 cubin, 1 PTX JIT, 0 fails)**
1. A single sm_80 cubin covers all CC 8.x GPUs (minor 0 is the lowest) but nothing with CC 9.0 or later: those launches fail with cudaErrorNoKernelImageForDevice.
2. Adding compute_80 PTX keeps the fast cubin path on 8.x and lets newer GPUs JIT compile the kernel. This is the forward-compatibility insurance.
3. The surprise: an sm_86 cubin alone fails on a CC 8.0 GPU, because the GPU's minor version is lower than the code's. Higher is not a superset in this direction.
4. A typical shipping list: native cubins for the GPUs you care about, plus PTX for the newest one so future GPUs still work via JIT.

**Choosing the list in CMake.** The `CUDA_ARCHITECTURES` target property (initialized from `CMAKE_CUDA_ARCHITECTURES`, or the `CUDAARCHS` environment variable) takes entries like `80`, `80-real` (cubin only) or `80-virtual` (PTX only). A bare `80` makes both: CMake's source turns it into `--generate-code=arch=compute_80,code=[compute_80,sm_80]`. Special values: `native` (the GPUs in this machine, CMake 3.24+), `all` (every real architecture the CUDA toolkit supports) and `all-major` (only the x.0 ones), both plus PTX for the highest major architecture (CMake 3.23+). The docs encourage setting it yourself because the default varies across compilers and versions.

PyTorch extensions use `TORCH_CUDA_ARCH_LIST` instead, written as CC numbers: `"8.0;8.6+PTX"` means cubins for 8.0 and 8.6 plus PTX for 8.6.

**Animation: Device images per CUDA file for four CMake lists**
1. Images in the fatbin (cubins + PTX). Every bare entry adds two images: 8, 5, 4 and 2. More images mean a bigger binary. The second list is 80-real;86-real;89-real;90.
2. Stage-1 passes per .cu file (one per distinct compute_XY): 4, 4, 2, 2. Build time grows with every architecture you add, for every CUDA file in the project.

**Predict:** You build with `CMAKE_CUDA_ARCHITECTURES=80-real;90-real` (2 images) to save time, and ship it. A user runs it on a new CC 12.0 GPU. What happens?

*Answer:* The kernels do not launch: there is no cubin the CC 12.0 GPU can load (cubins never cross majors) and no PTX to JIT compile, so the runtime reports **no kernel image available for the device** (`cudaErrorNoKernelImageForDevice`). Adding PTX for the newest arch (`90` or `90-virtual` instead of `90-real`) would have made it work, with a JIT delay on first launch.

> **tip:** For local development, build only for your own GPU (`CMAKE_CUDA_ARCHITECTURES=native` or a single number such as `TORCH_CUDA_ARCH_LIST="8.6"`). PyTorch's extension docs note that the more archs are included, the slower the build, as each gets its own kernel image. Release builds can then target the full list. `nvcc --threads N` can compile several architectures of one file in parallel, and `nvcc --dryrun` lists the sub-commands nvcc would run.

> **key:** Cubins run only on the same major CC with an equal or higher minor; PTX JIT compiles forward to any equal or higher CC. Ship cubins for the GPUs you target plus PTX for the newest one, and keep the list short for development builds, because every entry multiplies CUDA compile time.

**Quiz:** Your fatbin contains only an sm_86 cubin. On which GPU does the kernel load directly, with no JIT?
A. CC 8.0, since 8.0 is the base of the 8.x family
B. CC 9.0, since newer GPUs run older code
C. CC 8.9, since it has the same major and a higher minor
D. None, since sm_86 code always needs JIT

*Answer:* C. CC 8.9, since it has the same major and a higher minor. A cubin loads on GPUs with the same major CC and a minor version greater than or equal to its own, so 8.6 and 8.9 qualify. 8.0 has a lower minor; 9.0 is a different major, and without PTX nothing can be JIT compiled.

**Quiz:** A CUDA-heavy project takes 90 minutes to build with CMAKE_CUDA_ARCHITECTURES=all. You only need to test on your own CC 8.9 GPU. Which change cuts build time the most while still running locally?
A. Set CMAKE_CUDA_ARCHITECTURES=native (or 89)
B. Switch the generator from Ninja to Makefiles
C. Set CMAKE_BUILD_TYPE=MinSizeRel
D. Use 89-virtual so the driver compiles at startup

*Answer:* A. Set CMAKE_CUDA_ARCHITECTURES=native (or 89). With all, every .cu file is compiled for every supported real architecture plus PTX; a single native target removes nearly all of that repeated device compilation. 89-virtual also builds once, but then the first run (and any run that misses the driver's JIT cache) compiles all kernels at startup, which is slow for a large project.

## Lesson 9: CUDA versions: toolkit, driver and host compiler

A colleague builds a CUDA program with toolkit 13.4 and it runs on their workstation. On a shared server it fails before launching a single kernel, although the GPU is fine and the architecture list from the last lesson covers it. The missing piece is a second compatibility rule, between software versions.

Three version numbers are involved. The **toolkit** (nvcc, libraries, and the CUDA runtime `cudart` your program links) lives on the build machine. The **driver** (the user-mode `libcuda.so` plus a kernel module) lives on the machine that runs the program; since CUDA 13.4 the Linux driver is distributed separately from the toolkit. The **host compiler** is the GCC or Clang that nvcc uses for host code.

**Animation: Which version lives where**
1. On the build machine, nvcc compiles device code and hands host code to a host compiler, which nvcc checks against its supported version range.
2. The binary carries the CUDA runtime (cudart) of the toolkit it was built with, plus its cubins and PTX. That fixes the runtime version.
3. On the run machine, the runtime talks to the installed driver. The driver version must be compatible with the runtime version, or nothing launches.
4. Only then does the driver load a matching cubin or JIT compile PTX for the GPU, the architecture rules of the previous lesson.

[NVIDIA's compatibility guide](https://docs.nvidia.com/deploy/cuda-compatibility/minor-version-compatibility.html) defines three cases for an application that relies on the CUDA runtime:

- **Driver newer than the runtime**: backward compatibility, no requirements. Drivers have always run applications built with older toolkits.
- **Driver older, same major version** (CUDA 11 and later): *minor-version compatibility*, if the driver is at least the family's minimum (525 for 12.x, 580 for 13.x). Two caveats: the GPU code must be a cubin compiled for the target (nvcc with a real `-arch=sm_XX`), because PTX does not work on older drivers; and APIs whose features need the newer driver fail with `cudaErrorCallRequiresNewerDriver`.
- **Driver of an older major version**: only the *forward compatibility* package `cuda-compat-<major>-<minor>`, which ships newer driver libraries. It works only on data-center GPUs, select NGC (NVIDIA GPU Cloud) Server Ready RTX cards and Jetson boards, and it does not configure loading: you point `LD_LIBRARY_PATH` at it (lesson 7's loader search again).

**Animation: Build toolkit vs installed driver (2 runs, 1 with limits, 0 fails)**
1. Rules from NVIDIA's compatibility guide: CUDA 12.x needs a driver of at least 525 for minor-version compatibility, 13.x at least 580. So 525 is the 12.x floor, and 620 is the driver NVIDIA builds the 13.5 compat package from.
2. Backward compatibility: a driver at least as new as the runtime's own release always works (580 shipped with 13.0). 12.8 on 580 or 620, 13.0 on 580 or 620, 13.4 on 620.
3. Minor-version compatibility (CUDA 11 and later): an older driver of the same major family works, with limits. It needs cubins for the GPU (no PTX JIT), and features that need a newer driver return cudaErrorCallRequiresNewerDriver.
4. Across majors it fails: a 13.x runtime on a 12.x-family driver. The only escape is the forward-compatibility package, and only on data-center GPUs, select RTX server SKUs and Jetson boards.

**Predict:** Built with CUDA 13.4 using only `CMAKE_CUDA_ARCHITECTURES=90-virtual` (PTX, no cubin), the program runs on a server with driver 580 and an H100 (CC 9.0). The driver is in the 13.x family. Does it work?

*Answer:* No. Minor-version compatibility requires cubins (NVIDIA calls them SASS, the GPU's machine code); the guide says applications that compile device code to PTX will not work on older drivers. PTX from a 13.4 compiler is newer than what the 580 driver's JIT understands, and the runtime's error for this case, `cudaErrorUnsupportedPtxVersion`, names exactly that cause: PTX generated by a compiler newer than the driver supports. Add a real target (`90` or `90-real`) or upgrade the driver.

```
# The output below is NVIDIA's own example from the CUDA Compatibility guide.

$ nvidia-smi                      # driver side (on the machine that runs the code)
| NVIDIA-SMI 580.65.06    Driver Version: 580.65.06    CUDA Version: 13.0     |

$ nvcc --version                  # toolkit side (on the machine that builds)
# prints the release of the toolkit the build uses, here 13.4

$ ./deviceQuery                   # CUDA sample: what the program actually saw
  CUDA Driver Version / Runtime Version          13.0 / 13.4
  CUDA Capability Major/Minor version number:    7.5
Result = PASS

# the same program when the driver is below the toolkit's minimum:
cudaGetDeviceCount returned 3
-> initialization error
Result = FAIL
```
*How to read each version. NVIDIA's example shows that nvidia-smi's CUDA Version (13.0 here) is what the driver supports, while the program itself ran with runtime 13.4 under minor-version compatibility.*

**The host compiler.** nvcc does not compile host C++ itself; it calls GCC, Clang or MSVC. The [Linux installation guide](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html) lists a supported range per toolkit (for the current toolkit, GCC 6.x to 16.x and Clang 7.x to 22.x on x86_64), and nvcc checks the host compiler's *major* version against it. A distribution that ships a newer GCC than the toolkit knows makes nvcc refuse to compile; the guide's answer is a compatibility package with an older GCC, selected through the `NVCC_CCBIN` environment variable or nvcc's `-ccbin`.

In CMake, the same choice is [CMAKE_CUDA_HOST_COMPILER](https://cmake.org/cmake/help/latest/variable/CMAKE_LANG_HOST_COMPILER.html) (default from the `CUDAHOSTCXX` environment variable). Like `CMAKE_CXX_COMPILER` in lesson 2, it must be set before CUDA is enabled and is read-only afterwards, so changing it means a fresh build directory. CMake's docs add that making nvcc's host compiler match the ABI of your C++ compiler is the user's job, not the project's.

```
# Point nvcc at a supported host compiler, e.g. GCC 15 from a compat package:
export NVCC_CCBIN='g++-15'                 # plain nvcc: same as -ccbin g++-15

# CMake: set it before CUDA is enabled, so use a fresh build directory
CUDAHOSTCXX=g++-15 cmake -S . -B build-cuda -DCMAKE_CUDA_ARCHITECTURES=native
# or: cmake -S . -B build-cuda -DCMAKE_CUDA_HOST_COMPILER=/usr/bin/g++-15

# Last resort; nvcc's docs warn of compile failures or wrong results:
#   nvcc -allow-unsupported-compiler ...
```
*Selecting a host compiler. The nvcc docs describe -allow-unsupported-compiler as disabling the version check, at your own risk, with possible compilation failure or incorrect run time execution.*

> **key:** Check three versions, not one: the toolkit (`nvcc --version`) on the build side, the driver (`nvidia-smi`) on the run side, and the host compiler nvcc uses. A driver at least as new as the toolkit always works; an older driver of the same major works only with cubins and the family's minimum driver.

> **warn:** A common misreading: the "CUDA Version" in nvidia-smi's header is not the installed toolkit. It comes from the driver. A machine can show 13.0 there and still run a 13.4-built program (minor-version compatibility), or have no toolkit installed at all.

**Quiz:** You build with CUDA 13.4 and copy the program to a lab server with driver 535 and a consumer RTX card. It fails at the first CUDA call. What is the realistic fix?
A. Install the cuda-compat-13-4 forward-compatibility package
B. Upgrade the server's driver to a 13.x-family one (580 or newer), or rebuild with a 12.x toolkit
C. Add PTX to the architecture list so the driver can JIT compile
D. Set -allow-unsupported-compiler

*Answer:* B. Upgrade the server's driver to a 13.x-family one (580 or newer), or rebuild with a 12.x toolkit. 535 is a 12.x-family driver (between the 525 floor and 580), an older major than the 13.4 runtime, so neither backward nor minor-version compatibility applies. The forward-compatibility package works only on data-center GPUs, select server RTX SKUs and Jetson, not a consumer card. PTX does not help: older drivers cannot run newer PTX. The host-compiler flag is unrelated.

**Quiz:** On a new Linux release, configuring a CUDA project fails because nvcc rejects the system's newest GCC as unsupported. Which change is the supported fix?
A. Pass -allow-unsupported-compiler in CMAKE_CUDA_FLAGS and ship the result
B. Set CMAKE_CXX_COMPILER to nvcc
C. Reconfigure the existing build directory with -DCMAKE_CUDA_HOST_COMPILER=g++-15
D. Install a supported GCC (for example the distribution's compat package) and configure a fresh build directory with CUDAHOSTCXX or CMAKE_CUDA_HOST_COMPILER pointing at it

*Answer:* D. Install a supported GCC (for example the distribution's compat package) and configure a fresh build directory with CUDAHOSTCXX or CMAKE_CUDA_HOST_COMPILER pointing at it. NVIDIA's guide recommends a supported compiler from a compat package, selected via NVCC_CCBIN or the CMake host-compiler variable. CMake reads that variable only before CUDA is enabled, so an existing build directory will not pick it up. The unsupported-compiler flag skips the check at the risk of miscompiled code.

## Lesson 10: Python packages with native code: how pip drives a native build

Most ML engineers never type `cmake` when they build PyTorch: they type `pip install`. pip does not compile anything itself. Per [pip's build system interface](https://pip.pypa.io/en/stable/reference/build-system/), a `pyproject.toml` names the **build requirements** (`build-system.requires`, from PEP 518) and a **build backend** (`build-backend`, from PEP 517), a Python package with a `build_wheel` hook. pip creates an isolated environment, installs the requirements into it, generates metadata, and calls the hook. The backend runs the compilers and returns a *wheel* (a zip archive of files ready to install), which pip installs.

Tiny example: a package `fastsum` with one C function, built with the setuptools backend.

```
# pyproject.toml
[build-system]
requires = ["setuptools>=64"]              # PEP 518: what the build needs
build-backend = "setuptools.build_meta"    # PEP 517: who runs the build

[project]
name = "fastsum"
version = "0.1"

# setup.py: one C extension module, fastsum._core
from setuptools import setup, Extension
setup(ext_modules=[Extension("fastsum._core", ["src/fastsum/core.c"])],
      packages=["fastsum"], package_dir={"": "src"})
```
*The whole package: these two files plus src/fastsum/core.c (a 10-line C file using Python's C API) and an __init__.py that imports it.*

**Animation: What pip install . actually runs for a package with native code**
1. pip reads [build-system] from pyproject.toml, creates a temporary isolated environment and installs the listed build requirements into it.
2. pip calls the backend's build_wheel hook. pip itself never runs a compiler; the backend decides how native code is built.
3. scikit-build-core runs CMake and the build tool (the configure, generate, build phases of lesson 2). setuptools instead calls the compiler itself, as in the run above.
4. The result is one shared library per extension module, named with the interpreter's tag (cpython-312) so another Python version does not pick it up by mistake.
5. The files are packed into a wheel and installed into site-packages. An editable install (-e) instead leaves the Python files in your checkout.

```
$ pip install --no-index .                  # default: isolated build env
  Installing build dependencies: finished with status 'error'
      ERROR: Could not find a version that satisfies the requirement setuptools>=64 (from versions: none)

$ pip install --no-index --no-build-isolation -v .
  running build_ext
  building 'fastsum._core' extension
  clang ... -DNDEBUG -g -O3 -Wall -I/work/venv/include -I.../include/python3.12
        -c src/fastsum/core.c -o build/temp.macosx-14.5-arm64-cpython-312/src/fastsum/core.o
  clang -bundle -undefined dynamic_lookup ... -o
        build/lib.macosx-14.5-arm64-cpython-312/fastsum/_core.cpython-312-darwin.so
Successfully installed fastsum-0.1

$ python -c "import fastsum; print(fastsum.total(2, 3))"
5
# the extension landed in the venv's site-packages:
/work/venv/lib/python3.12/site-packages/fastsum/_core.cpython-312-darwin.so
```
*Real run in a virtual environment (Python 3.12, setuptools already installed, --no-index so pip cannot download anything; paths shortened).*

**Predict:** The machine already has setuptools 84 installed, yet the first command failed with "Could not find a version that satisfies the requirement setuptools>=64". Why, and why did --no-build-isolation fix it?

*Answer:* With build isolation, pip installs build-time dependencies into a **temporary** directory and ignores what is installed in your environment, so setuptools had to be downloaded, and `--no-index` forbade that. `--no-build-isolation` disables the temporary environment; pip's docs say the PEP 518 build dependencies must then already be installed, and here they were. Isolation is the safe default; turning it off means you manage build dependencies yourself, which is what PyTorch's `pip install --group dev` step does before its `--no-build-isolation` build.

**CMake-based backends.** [scikit-build-core](https://scikit-build-core.readthedocs.io/en/latest/) is a backend that runs CMake: you set `build-backend = "scikit_build_core.build"`, write an ordinary CMakeLists.txt, and `install()` destinations are relative to site-packages. It requires cmake and ninja automatically when the system versions are not sufficient. PyTorch's current `pyproject.toml` uses this backend with `build-dir = "build"`, so `pip install` of PyTorch is the three CMake phases from lesson 2 running in `build/`.

```
# scikit-build-core's minimal example
# pyproject.toml
[build-system]
requires = ["scikit-build-core"]
build-backend = "scikit_build_core.build"

[project]
name = "scikit_build_simplest"
version = "0.0.1"

# CMakeLists.txt
cmake_minimum_required(VERSION 3.15...4.4)
project(scikit_build_simplest LANGUAGES C)
find_package(Python COMPONENTS Interpreter Development.Module REQUIRED)
Python_add_library(_module MODULE src/module.c WITH_SOABI)
install(TARGETS _module DESTINATION scikit_build_simplest)  # relative to site-packages
```
*scikit-build-core's minimal example from its docs. Python_add_library(... WITH_SOABI) gives the module the interpreter-tagged file name seen above.*

**Steering PyTorch's build.** PyTorch's [EnvVarForwarding.cmake](https://github.com/pytorch/pytorch/blob/main/cmake/EnvVarForwarding.cmake) forwards environment variables whose names start with `BUILD_`, `USE_` or `CMAKE_` (plus an allow-list) into CMake cache variables of the same name, so knobs from earlier lessons are environment variables here:

- `MAX_JOBS` is aliased to `CMAKE_BUILD_PARALLEL_LEVEL`, the RAM-limited `-j` of lesson 6
- `TORCH_CUDA_ARCH_LIST` is the architecture list of lesson 8
- `USE_CUDA=0`, `BUILD_TEST=0`, `USE_DISTRIBUTED=0` switch features off
- `DEBUG=1` and `REL_WITH_DEB_INFO=1` map to the Debug and RelWithDebInfo build types

The README sets `CMAKE_PREFIX_PATH` to the active venv or conda prefix (lesson 3). With an editable install (`-e`), edits to `.py` files take effect directly, while C++ or CUDA edits need the install command again.

```
# Building PyTorch from source, per its README and CONTRIBUTING
git clone https://github.com/pytorch/pytorch && cd pytorch
git submodule sync
git submodule update --init --recursive        # lesson 5
pip install --group dev                        # build deps into YOUR env first
export CMAKE_PREFIX_PATH="${VIRTUAL_ENV}:${CMAKE_PREFIX_PATH}"   # lesson 3

# knobs are environment variables, forwarded to CMake:
MAX_JOBS=8 \
TORCH_CUDA_ARCH_LIST="8.9" \
USE_DISTRIBUTED=0 BUILD_TEST=0 \
python -m pip install --no-build-isolation -v -e .
```
*The documented developer workflow, trimmed.*

**Small extensions without the whole build.** For your own C++ or CUDA operator, [torch.utils.cpp_extension](https://docs.pytorch.org/docs/stable/cpp_extension.html) offers two paths. `CppExtension`/`CUDAExtension` plus `BuildExtension` build ahead of time from `setup.py`. `load()` builds just in time: it writes a Ninja build file, compiles the sources into a shared library and imports it into the running process, by default under a per-user cache folder (`~/.cache/torch_extensions/<python and CUDA tag>/<name>` on Linux; `TORCH_EXTENSIONS_DIR` or `build_directory` override it). `.cu` files go to nvcc. Because the extension is a shared library loaded into a process that already holds libtorch, it must match torch's C++ ABI (lesson 7: `torch.compiled_with_cxx11_abi()`).

```
# JIT and ahead-of-time paths
from torch.utils.cpp_extension import load

# JIT: writes a build.ninja, compiles, links a shared library, imports it.
# Build dir: ~/.cache/torch_extensions/<py/cuda tag>/my_ops unless TORCH_EXTENSIONS_DIR
# or build_directory= is given. CXX picks the compiler.
my_ops = load(name="my_ops",
              sources=["my_ops.cpp", "my_ops_kernel.cu"],   # .cu goes to nvcc
              extra_cflags=["-O3"], verbose=True)

# Ahead of time with setup.py instead:
#   ext_modules=[CUDAExtension("my_ops", ["my_ops.cpp", "my_ops_kernel.cu"])],
#   cmdclass={"build_ext": BuildExtension}
# Both use Ninja with #CPUs + 2 workers by default; MAX_JOBS caps it.
# Default arch list: the GPUs visible at build time plus PTX;
# TORCH_CUDA_ARCH_LIST="8.0 8.6" overrides it.
```
*The JIT and ahead-of-time paths, per the cpp_extension docs.*

> **key:** `pip install .` is a pipeline: pip reads pyproject.toml, prepares an (isolated) build environment, and a backend such as setuptools or scikit-build-core runs the compiler or CMake. Every CMake lesson still applies; the knobs just arrive as environment variables.

> **warn:** PyTorch's forwarding module says a forwarded environment variable overrides the cache on *every* configure, unlike a plain `-D`, which sticks (lesson 2). An `export USE_CUDA=0` left in your shell from an experiment silently gives you a CPU-only build next week. Put one-off settings in front of the command instead of exporting them.

**Quiz:** On an air-gapped build server, `pip install .` of a project with a C++ extension fails with `No matching distribution found for scikit-build-core`, although `pip list` shows scikit-build-core installed. What do you change?
A. Install build requirements into the environment yourself and run pip install --no-build-isolation .
B. Run pip install -e . instead
C. Delete the build/ directory
D. Set MAX_JOBS=1

*Answer:* A. Install build requirements into the environment yourself and run pip install --no-build-isolation .. Build isolation installs build-system.requires into a temporary environment and ignores your installed copy, so it needs a package index. With --no-build-isolation pip uses the current environment, which must already contain the build requirements. An editable install still uses isolation by default, and the other two do not affect dependency resolution.

**Quiz:** Building a CUDA extension with `torch.utils.cpp_extension.load()` on a 16 GB laptop, the compile is killed partway with no error message. What should you try first?
A. Set TORCH_EXTENSIONS_DIR to a bigger disk
B. Remove the .cu files from sources
C. Set MAX_JOBS to a small number such as 2, since the Ninja backend defaults to CPUs + 2 parallel jobs
D. Pass -allow-unsupported-compiler

*Answer:* C. Set MAX_JOBS to a small number such as 2, since the Ninja backend defaults to CPUs + 2 parallel jobs. A silent kill is usually the out-of-memory killer (lesson 6). cpp_extension's Ninja backend runs #CPUs + 2 workers by default, and its docs point to MAX_JOBS to reduce that. The build directory location and the host-compiler check do not change memory use, and removing the CUDA sources removes the extension.

## Lesson 11: Diagnosing a failed build, and the other build systems you will meet

Each lesson so far ended with one kind of failure. Faced with an unknown one in a 2,000-line log, use a method:

1. **Find the first error.** With `-j`, several commands print at once, and after the first failure Make prints `Waiting for unfinished jobs` while others finish; the last lines are rarely the cause.
2. **Re-run narrowly.** `cmake --build build -j1 -v` prints each full command in order. To see every independent failure in one pass, keep going: Make's `-k`, or Ninja's `-k 0` (its help text: keep going until N jobs fail, 0 means infinity; the default is 1).
3. **Classify by phase** (configure, compile, link, load), because each phase has a small set of causes. The command that failed tells you the phase: cmake, the compiler with `-c`, the linker, or your own program.

**Animation: Triage: classify the first error by phase**
1. Start from the first error, not the last line. Later errors are often consequences, and with parallel jobs the log interleaves several commands.
2. Configure: CMake cannot find a package or a check failed. CMakeConfigureLog.yaml holds each try_compile's real compiler output.
3. Compile: a missing header means a missing -dev package, an uninitialized submodule, or a missing include directory on the target.
4. Link: an undefined symbol is usually a missing target_link_libraries edge (lesson 3). std::__cxx11 in the name points to an ABI mismatch (lesson 7).
5. Load: the build succeeded but the program will not start. The loader could not find a shared library: fix the run path or install layout.
6. Killed with no compiler message: the out-of-memory killer. Lower the job count. (On a GPU, no kernel image or driver errors go back to lessons 8 and 9.)

```
# Compile phase (make stops after the first failing job; -j makes logs interleave)
/work/broken/src/matmul.cpp:1:10: fatal error: 'zstd.h' file not found
make[2]: *** [CMakeFiles/ops.dir/src/matmul.cpp.o] Error 1
make[1]: *** Waiting for unfinished jobs....

# Keep going to see every independent failure: Makefiles take -k,
# Ninja takes -k 0 ("keep going until N jobs fail, 0 means infinity")
$ cmake --build build -j1 -- -k
.../src/log.cpp:1:10: fatal error: 'lz4.h' file not found
.../src/matmul.cpp:1:10: fatal error: 'zstd.h' file not found

# Link phase (ops no longer links core). macOS ld wording; GNU ld says
# "undefined reference to `tensor_new(unsigned long)'"
Undefined symbols for architecture arm64:
  "tensor_new(unsigned long)", referenced from:
      add(Tensor const&, Tensor const&) in libops.a[2](add.cpp.o)
ld: symbol(s) not found for architecture arm64

# Configure phase: the failed check is in build/CMakeFiles/CMakeConfigureLog.yaml
    kind: "try_compile-v1"
      variable: "HAVE_ZSTD"
        .../CheckIncludeFile.cxx:1:10: fatal error: 'zstd.h' file not found
```
*Real failures from the tiny project, deliberately broken (paths shortened). The configure-log excerpt is from a project whose check_include_file_cxx(zstd.h ...) failed.*

Two places hold detail the console hides. For configure, CMake 3.26+ writes a [configure log](https://cmake.org/cmake/help/latest/manual/cmake-configure-log.7.html), `build/CMakeFiles/CMakeConfigureLog.yaml`, recording events such as each `try_compile` (a tiny test program CMake compiles to probe the toolchain) with the compiler's real output. For compile and link, the verbose flag shows the exact command, which you can paste into a shell and change one flag at a time. If the whole toolchain looks broken, PyTorch's CONTRIBUTING suggests first compiling a one-line hello world, then deleting the build directory (`rm -rf build`) to rule out stale cached state.

**Predict:** Classify each first error and name the fix: (a) `fatal error: 'zstd.h' file not found`, (b) `Could not find a package configuration file provided by "Foo"`, (c) `Undefined symbols ... "tensor_new(unsigned long)", referenced from ... libops.a`, (d) `dyld: Library not loaded: @rpath/libcore.dylib`.

*Answer:* (a) **Compile**: install the zstd development package, or add the include directory through the target that provides it. (b) **Configure**: install Foo, or add its install prefix to `CMAKE_PREFIX_PATH` (or set `Foo_DIR`). (c) **Link**: the symbol is used inside libops but defined in libcore, so add `target_link_libraries(ops PUBLIC core)`. (d) **Load**: the program built fine; the installed binary has no run path to libcore, so set `INSTALL_RPATH` (here `@loader_path/../lib`).

**Other build systems.** The same ideas (a graph, a configure step that probes the machine, an install prefix) recur everywhere:

- **Autotools**: `autoconf` turns `configure.ac` (a mix of m4 macros and shell) into a POSIX shell script `configure` that tests the build environment ([Autotools Mythbuster](https://autotools.info/autoconf/index.html)). Then `./configure --prefix=DIR && make && make install`; failed checks are explained in `config.log`. A checkout with only `configure.ac` and `Makefile.am` needs `autoreconf --install` first.
- **Meson**: `meson setup builddir` configures and writes build files for its default Ninja backend, then `meson compile`, `meson test` and `meson install` ([quick guide](https://mesonbuild.com/Quick-guide.html)).
- **Bazel**: targets are declared in `BUILD` files (Starlark); Bazel builds an action graph, caches work by tracking file contents and commands, can sandbox actions for hermetic builds, and can share outputs through a [remote cache](https://bazel.build/remote/caching) ([intro](https://bazel.build/about/intro)).

```
# Autotools (real run: autoconf 2.72, tiny configure.ac)
$ autoconf                                   # configure.ac to ./configure
$ ./configure --prefix=/work/ac/inst
checking for gcc... gcc
checking for zlib.h... yes
config.status: creating Makefile
$ make && make install
$ ./inst/bin/hello
zlib 1.2.12
# a failed check prints the reason, details are in config.log:
configure: error: zstd.h not found: install the zstd development package

# Meson
meson setup builddir --prefix ~/.local       # configure
meson compile -C builddir && meson test -C builddir
DESTDIR=/stage meson install -C builddir

# Bazel
bazel build //src:app                        # targets come from BUILD files
bazel test //...
```
*The Autotools lines come from a real run with a six-line Makefile.in (two rules); the Meson and Bazel lines are the documented workflows.*

> **key:** Read the first error, decide which phase produced it, and fix the cause for that phase: packages and prefixes for configure, headers for compile, target edges and ABI for link, run paths for load, job count for a silent kill.

> **warn:** Deleting the build directory fixes stale-cache problems (lesson 2) but nothing else. If the same error comes back after a clean configure, it is a real missing dependency, edge or path, and the log is telling you which.

**Quiz:** A 64-job build ends with 40 lines of `make[1]: *** ... Error 2` and a template error deep in an unrelated file. Fifty lines earlier there is `fatal error: 'cudnn.h' file not found`. What do you do first?
A. Fix the template error, since it is the last real error
B. Switch to Ninja, which produces cleaner output
C. Delete the build directory and rebuild with the same -j
D. Treat the missing cudnn.h as the first error: install the cuDNN development files or fix its include path, then re-run (with -j1 -v if the log is still confusing)

*Answer:* D. Treat the missing cudnn.h as the first error: install the cuDNN development files or fix its include path, then re-run (with -j1 -v if the log is still confusing). The earliest compiler error is the most likely root cause; Error 2 lines are Make reporting failed sub-makes, and the template error may come from another job or be a consequence. A clean rebuild with the same inputs fails the same way.

**Quiz:** You need to build a C library that ships `configure.ac` and `Makefile.am` but no CMakeLists.txt, and install it under ~/.local without root. Which commands match its build system?
A. cmake -S . -B build && cmake --install build --prefix ~/.local
B. ./configure --prefix=$HOME/.local && make && make install (generating ./configure with the autotools first if it is not shipped)
C. meson setup builddir --prefix ~/.local
D. pip install --no-build-isolation .

*Answer:* B. ./configure --prefix=$HOME/.local && make && make install (generating ./configure with the autotools first if it is not shipped). configure.ac and Makefile.am mark an Autotools project. ./configure takes the install prefix, make builds and make install copies into that prefix, which you own, so no sudo is needed. CMake and Meson need their own build files, and pip needs a pyproject.toml (or a setup.py).

## Sources

- [CMake: cmake-buildsystem(7) manual (targets, usage requirements)](https://cmake.org/cmake/help/latest/manual/cmake-buildsystem.7.html)
- [CMake: cmake(1) manual (-S, -B, -D, --fresh, --build, -j)](https://cmake.org/cmake/help/latest/manual/cmake.1.html)
- [CMake: target_link_libraries](https://cmake.org/cmake/help/latest/command/target_link_libraries.html)
- [CMake: find_package](https://cmake.org/cmake/help/latest/command/find_package.html)
- [CMake: CUDA_ARCHITECTURES target property](https://cmake.org/cmake/help/latest/prop_tgt/CUDA_ARCHITECTURES.html)
- [CMake: Modules/Compiler/GNU.cmake (default per-config flags)](https://github.com/Kitware/CMake/blob/master/Modules/Compiler/GNU.cmake)
- [The Ninja build system manual](https://ninja-build.org/manual.html)
- [GNU ld: command-line options (archive search order)](https://sourceware.org/binutils/docs/ld/Options.html)
- [NVIDIA: NVCC compiler driver documentation](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html)
- [NVIDIA: CUDA Programming Guide, the CUDA platform (binary and PTX compatibility)](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/cuda-platform.html)
- [ccache manual](https://ccache.dev/manual/latest.html)
- [PyTorch CONTRIBUTING.md (build tips: ninja, ccache, linkers)](https://github.com/pytorch/pytorch/blob/main/CONTRIBUTING.md)
- [CMake: cmake-presets(7) manual](https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html)
- [CMake: FetchContent module](https://cmake.org/cmake/help/latest/module/FetchContent.html)
- [Pro Git: Git Tools, Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
- [ld.so(8): the Linux dynamic loader and its search order](https://man7.org/linux/man-pages/man8/ld.so.8.html)
- [CMake: INSTALL_RPATH target property](https://cmake.org/cmake/help/latest/prop_tgt/INSTALL_RPATH.html)
- [GCC libstdc++ manual: Dual ABI](https://gcc.gnu.org/onlinedocs/libstdc++/manual/using_dual_abi.html)
- [NVIDIA: CUDA Compatibility, minor version compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/minor-version-compatibility.html)
- [NVIDIA: CUDA Installation Guide for Linux (host compiler support)](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)
- [pip: Build System Interface](https://pip.pypa.io/en/stable/reference/build-system/)
- [PyTorch: torch.utils.cpp_extension](https://docs.pytorch.org/docs/stable/cpp_extension.html)
- [PyTorch README (building from source)](https://github.com/pytorch/pytorch/blob/main/README.md)
- [CMake: cmake-configure-log(7) manual](https://cmake.org/cmake/help/latest/manual/cmake-configure-log.7.html)
