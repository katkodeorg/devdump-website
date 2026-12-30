# Browser security internals: architecture, sandboxes and patch gaps

How Chromium, Firefox and WebKit split the browser into sandboxed processes, why Spectre forced site isolation, where IPC and JIT bugs break through, and how fixes race n-days.

Security · Advanced · 15 lessons · about 194 minutes · https://devdump.katkode.com/courses/browser-security-internals

Why it matters: Browser vendors and endpoint security; niche.

Prerequisites: [The browser security model](https://devdump.katkode.com/courses/web-security-model.md), [Exploit mitigations: ASLR, DEP, canaries and CFI](https://devdump.katkode.com/courses/exploit-mitigations.md)

## What you will learn

- Map Chromium's browser, renderer, GPU, network and utility processes and compare them with Firefox Fission and WebKit
- Explain site isolation's process locks, jail and citadel checks, and why Spectre made them necessary
- Review an IPC or Mojo handler for trusted-origin and handle bugs and write the browser-side fix
- Explain how isolated worlds, permissions, Manifest V3 and message checks constrain extensions, and set ExtensionSettings policy
- Explain JIT type confusion and bounds-check elimination bugs and the V8 sandbox, pointer cage and JIT policy
- Apply the Rule of 2 and explain MiraclePtr, Rust components and RLBox as memory-safety strategy
- Read in-the-wild cases (CVE-2023-4863, CVE-2021-30551, CVE-2025-2783) for bug class, boundary and fix
- Compute patch gaps and check Chrome, Electron and WebView versions against fixed releases

## Lesson 1: A browser runs hostile code all day: the threat model

Plain idea: every web page you open is a program written by a stranger, and your browser runs it. Most programs are attacked only when someone finds a way in; a browser is handed attacker-written HTML, images, fonts and JavaScript on every click. So browser vendors start from an unusual assumption: some of that content **will** find a memory bug, and the design must decide what the attacker gets when it does.

Tiny example: you open a news page with an advert in a frame. If the advert's script finds a bug in the code that parses a WebP image, that script now runs machine code of its choosing inside the browser. The rest of this course is about where that code is running, what it can reach next, and how vendors and defenders shrink both.

Recall two things from the prerequisites. From **The browser security model**: the same-origin policy is enforced by checks inside the browser's own code, and site isolation puts different sites in different operating-system processes as a second wall. From **OS security, privilege and isolation**: Chromium's sandbox uses a **broker** (the privileged browser process) and **targets** (sandboxed processes), and its design document says to treat sandboxed code as malicious once it is past a few early calls in `main()`.

This course opens those walls up. A **renderer** is the process that turns a page into pixels (it *renders* it): it parses HTML and CSS, decodes images and runs JavaScript. A **compromised renderer** is one where attacker code already runs. The browser's whole design asks: what can a compromised renderer still not do?

The numbers explain the assumption. The Chromium project reports that about 70% of its high-severity security bugs are memory-safety problems, counted over [912 high or critical bugs affecting Stable since 2015](https://www.chromium.org/Home/chromium-security/memory-safety/), and that half of those are use-after-free bugs. Samuel Gross of the V8 team (V8 is Chrome's JavaScript engine) wrote in [the V8 sandbox announcement](https://v8.dev/blog/sandbox) that every Chrome exploit caught in the wild from 2021 to 2023 started with memory corruption in a renderer, and 60% of those bugs were in V8.

Two words for the rest of the course. A **0-day** is a bug attackers use before the vendor has shipped a fix. An **n-day** is, in the Chrome team's words, the [exploitation of a known and patched security issue](https://security.googleblog.com/2023/08/an-update-on-chrome-security-updates.html) against people who have not yet installed the fix.

**Animation: The attacker's ladder inside a browser**
1. The pieces: an attacker's page, the sandboxed renderer that runs it, the privileged processes it talks to, and the operating system underneath.
2. Step one is free: any page runs its script in a renderer. Nothing has gone wrong yet; this is the web working as designed.
3. A memory bug in the renderer (a JIT bug, an image decoder overflow) gives code execution inside the sandbox. Chromium rates this High.
4. The renderer can only ask other processes for things over IPC (inter-process communication). A bug in how the browser, GPU or network process handles those requests is a sandbox escape.
5. Outside the sandbox the attacker has the user's privileges. A kernel bug can go further still. Each rung is a separate bug, and a separate chance to stop or detect them.

Chromium writes this ladder into its [security severity guidelines](https://chromium.googlesource.com/chromium/src/+/main/docs/security/severity-guidelines.md), which decide how fast a bug must be fixed:

- **Critical**: lets an attacker read or write arbitrary resources with the user's privileges, for example memory corruption in the browser process reachable from web content *without* first compromising the renderer, or a full chain from web content to code outside the sandbox. Target: patch deployed to all users in under 30 days.
- **High**: code execution inside the sandbox (a renderer bug); a sandbox escape that needs a compromised renderer first; or a site isolation bypass, such as two sites unexpectedly sharing a renderer. Target: under 60 days.
- **Medium** and **Low**: limited reads or writes, or bugs with strong mitigating factors.

If there is evidence of exploitation in the wild, the bug is treated as top priority whatever its rating, with a target of 7 days or less.

```
# Toy triage helper modelled on Chromium's severity guidelines
def severity(process, needs_bad_renderer, effect):
    if effect == "code_exec":
        if process == "renderer":
            return "High: code runs inside the sandbox"
        if needs_bad_renderer:
            return "High: sandbox escape, needs a renderer bug first"
        return "Critical: privileged process reached from a web page"
    if effect == "cross_site_data":
        return "High: one site reads another site's data"
    return "Medium or Low: depends on scope"

bugs = [
    ("JIT type confusion", "renderer", False, "code_exec"),
    ("Broker trusts a renderer handle", "browser", True, "code_exec"),
    ("Browser overflow from page data", "browser", False, "code_exec"),
    ("Two sites share one renderer", "renderer", False, "cross_site_data"),
]
for name, proc, pre, effect in bugs:
    print(f"{name:33} {severity(proc, pre, effect)}")
```
*A toy triage helper that encodes the guideline's main cases. Real triage weighs many more factors.*

```
JIT type confusion                High: code runs inside the sandbox
Broker trusts a renderer handle   High: sandbox escape, needs a renderer bug first
Browser overflow from page data   Critical: privileged process reached from a web page
Two sites share one renderer      High: one site reads another site's data
```
*Output of python3 l1_triage.py.*

> **warn:** Misconception: "a sandbox escape is worse than a renderer bug, so it must be Critical." Chromium rates a renderer sandbox escape **High** because it needs the precondition of a compromised renderer. Critical is reserved for bugs that reach privileged code straight from a web page, or full chains.

**What this course covers, and what it leaves out.** You will see how Chromium, Firefox and WebKit split the browser into processes; how site isolation and the IPC boundary hold against a compromised renderer; how extensions are isolated and constrained; why JavaScript engines are the favourite target and how vendors contain them; the memory-safety strategy behind new code; real in-the-wild cases at the level of vendor advisories and root-cause analyses; and the patch gap that turns every public fix into an n-day race. How attackers turn a bug into a working exploit is deliberately out of scope; the course **Advanced memory exploitation concepts: ROP, heap and kernel** discusses exploit chains conceptually.

**Quiz:** A memory-corruption bug lets a malicious page run code inside Chrome's sandboxed renderer, but nothing more. How does Chromium's severity guideline rate it?
A. Low, because the sandbox contains it
B. Critical, because any code execution is Critical
C. High: code execution within the confines of the sandbox
D. Medium, because it needs JavaScript

*Answer:* C. High: code execution within the confines of the sandbox. The guideline's High examples include memory corruption in the renderer: arbitrary code inside the sandbox. Critical needs privileged code reached from web content or a full chain out of the sandbox. Low is for bugs with extreme mitigating factors.

**Quiz:** Why do browser vendors design as if the renderer is already compromised?
A. Because renderers parse attacker-controlled content in large C++ code bases, and memory bugs there keep being found and exploited
B. Because renderers run with administrator rights
C. Because the same-origin policy is not enforced in renderers
D. Because JavaScript cannot be sandboxed

*Answer:* A. Because renderers parse attacker-controlled content in large C++ code bases, and memory bugs there keep being found and exploited. Renderers handle hostile input all day, and Chromium's own data shows memory-safety bugs dominate high-severity issues, with all 2021 to 2023 in-the-wild Chrome exploits starting in a renderer. Renderers run with fewer rights, not more.

## Lesson 2: Chromium's processes: browser, renderer, GPU, network, utility

Plain idea: instead of one big program, Chromium runs many cooperating processes, each with only the rights its job needs. Early browsers ran everything in one process, so [one misbehaving page or plug-in could crash every tab](https://www.chromium.org/developers/design-documents/multi-process-architecture/). Chromium's multi-process architecture fixed stability first; the same walls then limit what a compromised renderer can reach.

Tiny example: open three tabs on three sites. Your operating system's process list now shows one browser process, a GPU process, a few utility processes and (at least) three renderers. Each one was launched at the browser process's request, with a command line that says what it is.

The main roles, from Chromium's design documents:

- **Browser process**: runs the user interface (address bar, tabs, downloads) and manages all other processes. For each renderer it keeps a `RenderProcessHost`, and for each document a `RenderFrameHost`: browser-side objects that hold the trusted state about that renderer and frame.
- **Renderer processes**: run Blink (Chromium's rendering engine) and V8 for web content. They are sandboxed; their network access goes through the network service, and their access to files, display and input is restricted.
- **GPU process**: talks to graphics drivers for every renderer.
- **Network service**: does the HTTP, cookies and caching work, usually in its own utility process.
- **Utility processes**: everything else that can be split out, such as audio or decoding untrusted data. Chrome calls this direction [servicification](https://developer.chrome.com/blog/inside-browser-part1): each part of the browser runs as a service that can live in its own process, or be combined on low-memory devices.

**Animation: Who talks to whom in Chromium**
1. The browser process starts everything and keeps the trusted state about each child process.
2. Renderers run page code. They reach the outside world only by asking: the browser for permissions and navigation, the network service for fetches, the GPU process for drawing.
3. The GPU process receives command streams from every renderer and must validate each command before it reaches a driver. One GPU process serves many sites, which makes it a tempting escape target.
4. Utility processes such as the network and audio services run with their own sandbox types, tighter or looser depending on what the job needs.

**Sandbox types.** Each child process is launched with a named sandbox type. Chromium's [sandbox type list](https://chromium.googlesource.com/chromium/src/+/main/sandbox/policy/mojom/sandbox.mojom) has over 30 entries; a few matter here:

- `kRenderer`: hosts untrustworthy web content and blocks as much operating-system access as possible (it still allows dynamic code, which a JIT needs).
- `kService`: "computation only" services with very limited OS access; the preferred choice when it works.
- `kUtility`: generic utilities, which may be less locked down than `kService` on some platforms.
- `kGpu`: hosts the GPU service, which must talk to drivers and other OS interfaces.
- `kNetwork`: the network service. Its sandbox may be disabled by policy.
- `kNoSandbox`: runs with the same rights as the browser; the list says it is usually needed for stability, to host code that interacts with third-party code in another process.

The lesson: "sandboxed" is not one level. A renderer is far more locked down than the GPU or network process, which is why bugs in those processes count as escapes.

**The GPU process as a boundary.** Chromium's [command buffer design](https://www.chromium.org/developers/design-documents/gpu-command-buffer/) has a renderer write graphics commands into shared memory and tell the GPU process where they end; the GPU process then checks each command, its arguments and whether they fit the current graphics state before calling the real driver. Its rule for developers: assume the client can go rogue, and never design a command that requires the client to be well behaved.

**Seeing the processes as a defender.** Every child is started with `--type=` on its command line: `renderer`, `gpu-process`, or `utility` plus a `--utility-sub-type=` naming the service and a `--service-sandbox-type=`. Most of these switch names are defined in Chromium's [content switches](https://chromium.googlesource.com/chromium/src/+/main/content/public/common/content_switches.cc); a network service helper's command line carries, for example, `--utility-sub-type=network.mojom.NetworkService --service-sandbox-type=network`. Endpoint tools record the same command lines.

```
# Classify Chromium child processes from command lines (synthetic
# listing; the switch names are real Chromium switches).
import re

LISTING = """\
101 1 /Applications/Chrome.app/Contents/MacOS/Chrome
102 101 Chrome Helper (GPU) --type=gpu-process --seatbelt-client=31
103 101 Chrome Helper --type=utility --utility-sub-type=network.mojom.NetworkService --service-sandbox-type=network
104 101 Chrome Helper --type=utility --utility-sub-type=audio.mojom.AudioService --service-sandbox-type=audio
105 101 Chrome Helper (Renderer) --type=renderer --renderer-client-id=7
106 101 Chrome Helper (Renderer) --type=renderer --renderer-client-id=9
107 105 /bin/zsh"""

procs = {}
for line in LISTING.splitlines():
    pid, ppid, cmd = line.split(" ", 2)
    m = re.search(r"--type=(\S+)", cmd)
    kind = m.group(1) if m else ("browser" if "Chrome" in cmd else "other")
    sub = re.search(r"--utility-sub-type=(\S+)", cmd)
    if sub:
        kind += ":" + sub.group(1).split(".")[0]
    procs[pid] = (ppid, kind)
    print(f"pid {pid:>3}  parent {ppid:>3}  {kind}")

for pid, (ppid, kind) in procs.items():
    parent = procs.get(ppid, (None, ""))[1]
    if kind == "other" and parent != "browser":
        print(f"ALERT: pid {pid} ({kind}) started by a {parent} process")
```
*Classifies a synthetic process listing by Chromium's --type switch and flags a non-browser child of a renderer.*

```
pid 101  parent   1  browser
pid 102  parent 101  gpu-process
pid 103  parent 101  utility:network
pid 104  parent 101  utility:audio
pid 105  parent 101  renderer
pid 106  parent 101  renderer
pid 107  parent 105  other
ALERT: pid 107 (other) started by a renderer process
```
*Output of python3 l2_procs.py.*

> **key:** A sandboxed renderer should never be the parent of a shell or any other ordinary program. A process tree where a renderer (or the GPU or network process) starts something new is one of the clearest endpoint signals that a sandbox has failed.

**Quiz:** Why is a bug in the GPU process treated as a possible sandbox escape, while the same bug class in a renderer is not?
A. The GPU process runs JavaScript
B. The GPU process has no IPC
C. GPU bugs cannot be patched
D. The GPU process runs with a looser sandbox, serves many renderers and talks to drivers, so reaching code there gets an attacker out of the renderer's tighter box

*Answer:* D. The GPU process runs with a looser sandbox, serves many renderers and talks to drivers, so reaching code there gets an attacker out of the renderer's tighter box. Renderers get the tightest sandbox type. The GPU process needs driver and OS access, so code execution there is a step outside the renderer's jail. That is why the command buffer validates every command from a client it assumes may go rogue.

**Quiz:** On an EDR (endpoint detection and response: security software that records process and file activity on each computer) console you see the process tree: Chrome browser process, then a Chrome Helper with `--type=renderer`, then `/bin/zsh`. What is the best reading?
A. Normal: renderers often open shells to run scripts
B. A likely renderer compromise plus sandbox failure; treat it as an incident
C. A network service crash
D. Normal for extensions

*Answer:* B. A likely renderer compromise plus sandbox failure; treat it as an incident. Renderers ask the browser process for everything; they do not start ordinary programs. A shell under a renderer means the sandbox did not hold, either through a sandbox escape or a misconfiguration, and deserves incident handling.

## Lesson 3: Firefox Fission and WebKit: the same idea, different shapes

Plain idea: all three major engines (Chromium's Blink, Mozilla's Gecko, Apple's WebKit) converged on the same design: a privileged parent process plus sandboxed content processes. They differ in how finely they split content, and that difference decides what a compromised content process can read.

Tiny example, from Mozilla's [Project Fission page](https://wiki.mozilla.org/Project_Fission): a blog on `example.com` embeds a Facebook like button and a Twitter button, each in a frame. Without site isolation the whole page, frames included, runs in one process, so a Firefox bug that lets the blog reach into the frames lets its owner act as the user on Facebook and Twitter. With site isolation the page runs in three sandboxed processes, one per site.

**Firefox and Fission.** *Fission* is Mozilla's name for its site isolation project: pages and frames run in processes dedicated to their site. Before it, Firefox already split content into several sandboxed content processes, but unrelated sites could share one. The [Firefox 95 release notes](https://www.mozilla.org/en-US/firefox/95.0/releasenotes/) (December 2021) record that, to protect users against side-channel attacks such as Spectre, site isolation was enabled for all Firefox 95 users, which matches what you recalled from **The browser security model**.

Firefox names each content process by a **remoteType**. Its [process model documentation](https://firefox-source-docs.mozilla.org/dom/ipc/process_model.html) lists, among others:

- the **parent** process: browser UI, launches and brokers all other processes, not sandboxed;
- `webIsolated=<site>`: web content tied to one site (Fission);
- `webCOOP+COEP=<site>`: cross-origin isolated pages that may use `SharedArrayBuffer`;
- `file`: pages from `file://` URLs, less sandboxed than other content processes;
- `extension`, plus GPU, **RDD** (remote data decoder: media decoders in their own sandboxed process) and utility processes.

```
# Group Firefox content processes by remoteType (synthetic list; the
# remoteType formats come from Firefox's process model documentation).
remote_types = [
    "webIsolated=https://bank.example",
    "webIsolated=https://news.example",
    "webIsolated=https://ads.example",
    "webCOOP+COEP=https://editor.example",
    "extension",
    "file",
    "web",
]
for rt in remote_types:
    kind, _, site = rt.partition("=")
    if kind == "webIsolated":
        note = "one site per process (Fission)"
    elif kind == "webCOOP+COEP":
        note = "cross-origin isolated: may use SharedArrayBuffer"
    elif kind == "file":
        note = "file:// pages, weaker sandbox than web content"
    elif kind == "web":
        note = "shared web content, not isolated"
    else:
        note = "elevated extension APIs"
    print(f"{kind:13} {site or '-':28} {note}")
```
*Reads remoteType strings in the documented formats. The list itself is synthetic.*

```
webIsolated   https://bank.example         one site per process (Fission)
webIsolated   https://news.example         one site per process (Fission)
webIsolated   https://ads.example          one site per process (Fission)
webCOOP+COEP  https://editor.example       cross-origin isolated: may use SharedArrayBuffer
extension     -                            elevated extension APIs
file          -                            file:// pages, weaker sandbox than web content
web           -                            shared web content, not isolated
```
*Output of python3 l3_ff.py.*

**WebKit.** WebKit's [architecture documentation](https://docs.webkit.org/Deep%20Dive/Architecture/WebKit2.html) describes a UI process (the app), one **WebContent** process per web page, and a shared **network process** that does network access, the disk cache and storage APIs such as IndexedDB. WebContent processes are "tightly sandboxed" because they JIT-compile JavaScript from the internet: no file system access unless the user grants it, no direct clipboard, microphone or camera; the UI process mediates those requests.

Note the unit: *per page*, not per site. WebKit's [site isolation document](https://docs.webkit.org/Deep%20Dive/SiteIsolation.html) defines a site as protocol plus registrable domain, and represents a cross-site frame living in another process as a `RemoteFrame`. As of January 2025 the document described the project as being on step 2 of 3 (fixing what the split breaks; step 3 is performance). It does not say the feature is on by default, so do not assume a cross-site iframe in Safari has its own process.

**Animation: How much of the web gets its own process, by platform**
1. Chromium's own table: desktop Chrome isolates every site; Chrome for Android isolates some sites (logins and similar) on devices with about 2 GB of RAM or more.
2. Chromium's documentation lists low-memory Android, Android WebView and Chrome for iOS (built on WebKit) with no site isolation at all. Apps that embed a WebView inherit that.
3. Desktop Firefox isolates every site with Fission (on for all users since Firefox 95). WebKit's site isolation is documented as work in progress, so it is shown as not shipped by default.

> **warn:** Misconception: "every modern browser isolates every site." Coverage depends on product and device. Android WebView and low-memory Android have no site isolation in Chromium's documentation, and WebKit's is still being built. A risk assessment for an app that embeds web content must check the actual engine and platform.

**Quiz:** In Mozilla's Fission example, a blog embeds Facebook and Twitter frames. Without site isolation, what is the risk if a Firefox bug lets page code read its own process's memory?
A. None: frames are always separate processes
B. The blog's code shares a process with the Facebook and Twitter frames, so it may read their data or act as the user in them
C. Only the blog's own cookies are exposed
D. The parent process crashes

*Answer:* B. The blog's code shares a process with the Facebook and Twitter frames, so it may read their data or act as the user in them. Without Fission the page and its cross-site frames run in one process, so a bug (or a Spectre-style read) in that process crosses sites. With Fission each site gets its own sandboxed process and that data is simply not there.

**Quiz:** A mobile banking app shows its login page in an embedded Android WebView next to third-party ad frames. What does Chromium's process model documentation say about site isolation there?
A. Full site isolation, the same as desktop Chrome
B. Isolation only for login pages
C. No site isolation for Android WebView
D. Isolation only on devices with 8 GB of RAM

*Answer:* C. No site isolation for Android WebView. The documentation lists Android WebView among the configurations with no site isolation. Defence there has to come from not mixing untrusted content with sensitive content in the same WebView and from keeping the WebView provider updated.

## Lesson 4: Site isolation in depth: process locks, jail and citadel checks

Plain idea: site isolation is two promises. First, a process only ever **holds** documents from one site. Second, the browser process only ever **gives** that process data belonging to that site, even if the process lies about who it is. The first promise defeats reading memory you share; the second defeats asking for memory you do not.

Tiny example: a renderer for `ads.example` is compromised. Under the first promise, `bank.example` pages are not in its memory at all. Under the second, when it asks the browser for `bank.example`'s cookies, the browser checks which site that process is locked to and refuses.

**Why Spectre forced it.** Spectre (2018) let ordinary code infer memory in its own process through the CPU's speculative execution; the mechanics are taught in **Side channels and hardware security** (lesson "Spectre variant 1: speculating past a bounds check"). Ben Titzer and Jaroslav Sevcik of the V8 team wrote in [A year with Spectre](https://v8.dev/blog/spectre) (April 2019) that mitigating every Spectre leak in software was infeasible: putting speculation barriers (such as Intel's LFENCE) on every critical branch and retpolines (*return trampolines* that keep indirect branches from being speculated) on indirect branches made code 2 to 3 times slower on the Octane JavaScript benchmark. Their conclusion: "The only effective mitigation is to move sensitive data out of the process's address space." Meanwhile Chrome cut `performance.now()` resolution from 5 to 100 microseconds and added jitter, and browser vendors switched off `SharedArrayBuffer`, which returned only for cross-origin isolated pages (the COOP and COEP headers you met in the prerequisite).

**What a site is.** Chromium's [process model document](https://chromium.googlesource.com/chromium/src/+/main/docs/process_model_and_site_isolation.md) defines a site as scheme plus **eTLD+1**: the effective top-level domain plus one more label. The effective TLD comes from the [Public Suffix List](https://publicsuffix.org/), an initiative of Mozilla listing suffixes under which anyone can register names, such as `com`, `co.uk` and `github.io`. So `login.news.co.uk` and `news.co.uk` are one site, while `alice.github.io` and `bob.github.io` are two, and `http://news.co.uk` differs from `https://news.co.uk`.

**Process locks.** When a renderer is assigned a site, the browser records a **ProcessLock** for it; locks can be per site, per origin, per scheme (for example `file://`) or "allow any site" where isolation is off. Once a site lock is set it lasts for the life of that process host. A cross-site iframe gets its own process too: an **out-of-process iframe** (OOPIF).

```
# Toy site isolation: site = scheme + eTLD+1, one locked process per site
from urllib.parse import urlsplit

PUBLIC_SUFFIXES = {"com", "example", "co.uk", "github.io"}  # tiny toy list

def site_of(url):
    u = urlsplit(url)
    labels = u.hostname.split(".")
    for i in range(len(labels)):            # longest suffix wins
        if ".".join(labels[i:]) in PUBLIC_SUFFIXES:
            return f"{u.scheme}://" + ".".join(labels[max(i - 1, 0):])
    return f"{u.scheme}://{u.hostname}"

locks = {}                                   # process id -> site lock
def process_for(url):
    site = site_of(url)
    for pid, lock in locks.items():
        if lock == site:
            return pid
    pid = 100 + len(locks)
    locks[pid] = site
    return pid

frames = ["https://news.co.uk/today", "https://ads.example/banner",
          "https://login.news.co.uk/", "https://alice.github.io/",
          "https://bob.github.io/", "http://news.co.uk/old"]
for url in frames:
    print(f"{url:28} site {site_of(url):24} process {process_for(url)}")

def can_access_data_for(pid, url):           # the browser-side "jail" check
    return locks.get(pid) == site_of(url)

print("renderer 101 asks for news.co.uk cookies:",
      can_access_data_for(101, "https://news.co.uk/"))
```
*Toy model: sites from a tiny suffix list, one locked process per site, and a browser-side check keyed on the lock.*

```
https://news.co.uk/today     site https://news.co.uk       process 100
https://ads.example/banner   site https://ads.example      process 101
https://login.news.co.uk/    site https://news.co.uk       process 100
https://alice.github.io/     site https://alice.github.io  process 102
https://bob.github.io/       site https://bob.github.io    process 103
http://news.co.uk/old        site http://news.co.uk        process 104
renderer 101 asks for news.co.uk cookies: False
```
*Output of python3 l4_site.py.*

**Enforcement in the browser process.** The same document describes two kinds of browser-side check on what a renderer asks for (for example in `ChildProcessSecurityPolicy::CanAccessDataForOrigin`):

- **Jail checks**: a process locked to a site may only access data belonging to that site. If every process is locked, this is enough.
- **Citadel checks**: an *unlocked* process may not access data for sites that require a dedicated process. This matters where full isolation is not available, such as Android, where only some sites get locked processes.

Plus **network response limits**: a locked renderer receives HTML, XML and JSON responses only from its own site, using CORB (Cross-Origin Read Blocking) or its successor ORB (Opaque Response Blocking, recalled from the prerequisite), which delivers a cross-site response body only if it is recognised as an image, media, script or stylesheet.

**Animation: A compromised ads renderer meets the jail check**
1. Normal case: the news renderer asks for its own cookies. The browser looks up the lock it set when it created that process, not anything the renderer says.
2. The ads renderer is compromised and asks for bank cookies. Its lock says ads.example, so the jail check fails.
3. A lying renderer is evidence of compromise, so the browser does not just refuse: it terminates the process (a bad-message kill).
4. A fresh ads renderer fetches bank JSON directly. The network service sees a JSON response for another site and withholds the body (ORB), so it never enters that process.

**What it costs, and where it stops.** Chromium's [site isolation page](https://www.chromium.org/Home/chromium-security/site-isolation/) reports about 10 to 13% more memory on desktop when isolating all sites with many tabs (Chrome 67), and 3 to 5% on Android when isolating sites users log into (Chrome 77). Because processes cost memory, desktop Chrome has a soft process limit; above it Chromium tries to reuse a process *of the same site*, never mixing sites in a locked process. Charles Reis, Alexander Moshchuk and Nasko Oskov of Google describe the design in [their USENIX Security 2019 paper](https://www.usenix.org/conference/usenixsecurity19/presentation/reis), which says it "locks each renderer process to documents from a single site".

Defenders can see it: `chrome://process-internals` shows whether a Site Isolation mode is on and how documents map to processes. Enterprises can force it with the `SitePerProcess` or `IsolateOrigins` policies; when a policy enables it, users cannot turn it off.

> **key:** Site isolation keeps other sites' data out of a compromised renderer and refuses its forged requests. It does not stop that renderer from attacking the browser process through the IPC it is allowed to use. That boundary is the next two lessons.

**Quiz:** Which pair of URLs would Chromium put in the same site, and so possibly the same locked process?
A. https://login.news.co.uk and https://news.co.uk
B. https://alice.github.io and https://bob.github.io
C. http://news.co.uk and https://news.co.uk
D. https://news.co.uk and https://news.com

*Answer:* A. https://login.news.co.uk and https://news.co.uk. Site is scheme plus eTLD+1. co.uk is a public suffix, so news.co.uk is the registrable part and login.news.co.uk shares it. github.io is itself a public suffix, so alice and bob are different sites; a different scheme or TLD is also a different site.

**Quiz:** Android Chrome locks only some sites to dedicated processes. Which check stops an unlocked renderer from asking for cookies of a site that should have a dedicated process?
A. The jail check
B. Opaque Response Blocking
C. The same-origin policy inside the renderer
D. The citadel check

*Answer:* D. The citadel check. Jail checks constrain locked processes to their own site. Citadel checks constrain unlocked processes from touching sites that require isolation, which is exactly the partial-isolation case. ORB limits network responses, and in-renderer SOP checks are what a compromised renderer bypasses.

**Quiz:** Why did the V8 team conclude that site isolation, not compiler changes, was the real Spectre defence?
A. Software mitigation of every possible Spectre leak was infeasible and costly, so the only effective fix was to keep sensitive data out of the attacker's address space
B. Compiler barriers were too hard to write
C. Spectre only affects the browser process
D. Site isolation also fixes the CPU

*Answer:* A. Software mitigation of every possible Spectre leak was infeasible and costly, so the only effective fix was to keep sensitive data out of the attacker's address space. Titzer and Sevcik found full software mitigation infeasible, with barriers costing 2 to 3 times on Octane. If another site's data is not in the process, there is nothing for a speculative read to find.

## Lesson 5: IPC and Mojo: the renderer asks, the browser decides

Plain idea: a sandboxed renderer can do almost nothing on its own, so it sends requests to more privileged processes: "store this cookie", "open a file picker", "start a download". Each request arrives as a message, and the receiving code must treat every field in it as written by an attacker, because after a renderer bug it is.

Tiny example: a storage service in the browser process offers `read(origin)`. If it reads whatever origin the renderer names, a compromised renderer for `evil.example` simply asks for `bank.example`. Site isolation kept bank data out of the renderer's memory; this one parameter hands it back over IPC.

**IPC** (inter-process communication) is any way for processes to exchange data. Chromium's modern IPC system is **Mojo**, which its [README](https://chromium.googlesource.com/chromium/src/+/main/mojo/README.md) describes as runtime libraries providing a platform-neutral abstraction of IPC primitives, a message IDL format and a bindings library. The pieces:

- A **message pipe** is a two-ended channel; messages written at one end arrive at the other. Pipes can also carry operating-system **handles** (references to kernel objects such as open files) from one process to another.
- **Mojom** is Mojo's IDL (interface definition language): a file declares an interface and its methods, and code generators produce bindings for C++, JavaScript, Java and Rust.
- A `mojo::Remote` is the calling end of an interface and a `mojo::Receiver` the implementing end.

Each frame gets a `BrowserInterfaceBroker` through which it requests browser interfaces, and Chromium's [Mojo security guidance](https://chromium.googlesource.com/chromium/src/+/main/docs/security/mojo.md) notes that each such broker is strongly associated with an origin. Underneath Mojo, Chrome now uses a library called [ipcz](https://chromium.googlesource.com/chromium/src/+/main/third_party/ipcz/README.md), integrated directly into Mojo's core, to move the messages.

The guidance turns the trust rule into design rules:

- "Do not trust less privileged processes": treat their data as if a malicious adversary generated it, and validate on the more privileged side.
- The browser "must not (fully) trust the renderer's claims about origins"; it already knows which origin a frame has committed (`RenderFrameHost::GetLastCommittedOrigin()`). A method that needs the renderer to send its own origin "has a conceptual error".
- If an origin must cross IPC anyway, check it with `ChildProcessSecurityPolicy` (the jail and citadel checks from lesson 4) and, if it fails, reject the message with `mojo::ReportBadMessage()`, which terminates the renderer. It "does not stop execution of the current function", so the code must `return` right after.
- Use specific types: `url.mojom.Origin` rather than a URL, and certainly not a string; an interface rather than a raw pipe; `mojo_base.mojom.File` rather than a raw descriptor.
- "Policy should be controlled solely by the browser process."

```
# Toy browser-side storage service. Each renderer connection is created
# by the browser, which knows which site the renderer is locked to.
STORE = {"https://bank.example": "balance=1200",
         "https://evil.example": "nothing"}

class BadMessage(Exception):
    pass

class VulnerableStorageHost:
    def __init__(self, locked_site):
        self.locked_site = locked_site
    def read(self, origin):                  # origin comes from the renderer
        return STORE[origin]

class FixedStorageHost:
    def __init__(self, locked_site):
        self.locked_site = locked_site       # set by the browser, not the renderer
    def read(self):                          # no origin parameter at all
        return STORE[self.locked_site]

class CheckedStorageHost(FixedStorageHost):
    def read_for(self, origin):              # if an origin must cross IPC
        if origin != self.locked_site:
            raise BadMessage(f"kill renderer: asked for {origin}")
        return STORE[origin]

# A compromised renderer locked to evil.example sends a forged origin.
print("vulnerable:", VulnerableStorageHost("https://evil.example").read("https://bank.example"))
print("fixed:     ", FixedStorageHost("https://evil.example").read())
try:
    CheckedStorageHost("https://evil.example").read_for("https://bank.example")
except BadMessage as e:
    print("checked:   ", e)
```
*A toy storage host three ways: trusting the renderer's origin, deriving it from browser-side state, and checking a sent origin against the process lock.*

```
vulnerable: balance=1200
fixed:      nothing
checked:    kill renderer: asked for https://bank.example
```
*Output of python3 l5_broker.py.*

**Animation: The same request against a trusting host and a checking host**
1. The browser created this host for a renderer locked to evil.example and stored that fact in the host object.
2. Vulnerable design: the method takes an origin argument and believes it. A compromised renderer names bank.example and gets bank data.
3. Fixed design: the method takes no origin. The host uses the lock it already holds, so the renderer can only ever read its own data.
4. Checked design: an origin arrives, does not match the lock, and the host reports a bad message. The browser kills the lying renderer.

Chromium's older [security tips for IPC](https://www.chromium.org/Home/chromium-security/education/security-tips-for-ipc/) add traps that still apply to Mojo:

- `DCHECK` (debug check) is compiled out of release builds, so using it to validate renderer input gives "a false sense of security". Lesson 6 shows a real escape with exactly this shape.
- Do not use `CHECK` (which crashes the browser) on untrusted input either; ignore it or disconnect the sender.
- Prefer allowlists and narrow types (enums, integer IDs) over strings.
- Send limited capabilities (an already-opened read-only file) rather than letting the renderer name a path for the browser to open.
- Never send pointers, and assume IDs can be spoofed: a compromised process can name another valid ID that belongs to someone else.

> **key:** Ask of every IPC method: which argument identifies *who is asking*, and does the privileged side get that from its own state or from the message? Identity must come from the browser's state. Everything in the message is attacker input to be range-checked, type-checked and allowlisted.

> **tip:** Defender view: a renderer killed by `ReportBadMessage` disappears like a crashed renderer (the user sees a crashed tab). A cluster of such terminations on one site in your crash telemetry is worth a look, because honest renderers do not send impossible messages.

**Quiz:** A new Mojo method is proposed: `SetPermission(url.mojom.Origin origin, bool allowed)`, called by the renderer for its frame. What is the core problem?
A. It should use a string instead of url.mojom.Origin
B. Booleans cannot cross Mojo
C. It lets the renderer name the origin whose permission changes; the browser should use the frame's committed origin from its own state
D. It needs a DCHECK on the origin

*Answer:* C. It lets the renderer name the origin whose permission changes; the browser should use the frame's committed origin from its own state. Mojo's guidance says a method that needs the renderer to send its origin has a conceptual error. The browser already knows the frame's committed origin. A string would be worse, and a DCHECK vanishes in release builds.

**Quiz:** A browser-side handler finds that a renderer sent an origin it is not allowed to access. It calls `mojo::ReportBadMessage()`. What must the next line be?
A. Nothing: ReportBadMessage stops the function
B. A return, because ReportBadMessage does not stop execution of the current function
C. A CHECK to crash the browser
D. A retry of the request

*Answer:* B. A return, because ReportBadMessage does not stop execution of the current function. The guidance stresses that ReportBadMessage does not stop the current function. Without an immediate return, the handler would go on to perform the forbidden action anyway. CHECK on untrusted input would crash the browser instead of the renderer.

## Lesson 6: Sandbox escapes at the IPC boundary: CVE-2025-2783 and CVE-2020-16010

Plain idea: a sandbox escape does not need a memory bug in the sandbox. It needs the privileged side to do something powerful on behalf of the sandboxed side that it should have refused. Two in-the-wild Chrome escapes show the two common shapes: a logic error in what the broker hands back, and a memory bug in how the broker processes data the renderer sent.

Background term: on Windows a **handle** is a number that refers to an object the kernel manages for a process (a file, a thread, another process). `DuplicateHandle` copies a handle from one process into another. Windows also has **pseudo handles**: special constants returned by `GetCurrentProcess()` (-1) and `GetCurrentThread()` (-2) that the kernel interprets as "the calling process" or "the calling thread".

**CVE-2025-2783 (March 2025).** The security company Kaspersky detected a wave of infections in mid-March 2025 and named it [Operation ForumTroll](https://securelist.com/operation-forumtroll/115989/): personalised, short-lived links in phishing emails inviting recipients to the "Primakov Readings" forum, sent to media outlets, educational institutions and government organisations in Russia. Opening the link in Chrome was enough. Kaspersky captured the sandbox escape; the renderer exploit that should have preceded it was not obtained. Boris Larin and Igor Kuznetsov of Kaspersky reported it on 20 March, and [Chrome 134.0.6998.177/.178 for Windows](https://chromereleases.googleblog.com/2025/03/stable-channel-update-for-desktop_25.html) fixed it on 25 March as "Incorrect handle provided in unspecified circumstances in Mojo on Windows", noting an exploit existed in the wild.

Kaspersky's later Securelist write-up, "Mem3nt0 mori: The Hacking Team is back!" (27 October 2025; cited by name and not linked, because it walks through the exploit's steps), gives the root cause: Chrome's IPC code already rejected the pseudo handle -1, but not -2. When the broker passed a -2 received from the renderer to `DuplicateHandle`, the kernel read it as the broker's own current thread, so the renderer was handed a real handle to a thread in the privileged process.

```
# Toy model of a broker relaying OS handles for a sandboxed renderer.
# Toy OS rule: small negative values are "pseudo handles" that mean the
# CALLER's own process (-1) or own thread (-2), not the sender's.
def os_duplicate(caller, source_table, value):
    if value == -1:
        return f"process:{caller}"
    if value == -2:
        return f"thread:{caller}"
    return source_table[value]

renderer_handles = {4: "file:upload.png (read-only)"}

def relay_vulnerable(value):
    if value == -1:                        # only one pseudo value blocked
        raise ValueError("rejected -1")
    return os_duplicate("browser", renderer_handles, value)

def relay_fixed(value):
    if value not in renderer_handles:      # only real handles the sender owns
        raise ValueError(f"bad message: {value}, terminate renderer")
    return os_duplicate("browser", renderer_handles, value)

for relay in (relay_vulnerable, relay_fixed):
    for value in (4, -1, -2):
        try:
            print(f"{relay.__name__:17} {value:>2} -> {relay(value)}")
        except ValueError as e:
            print(f"{relay.__name__:17} {value:>2} -> {e}")
```
*A toy relay with the same shape: the vulnerable version blocks one pseudo value; the fixed version accepts only handles the sender really owns.*

```
relay_vulnerable   4 -> file:upload.png (read-only)
relay_vulnerable  -1 -> rejected -1
relay_vulnerable  -2 -> thread:browser
relay_fixed        4 -> file:upload.png (read-only)
relay_fixed       -1 -> bad message: -1, terminate renderer
relay_fixed       -2 -> bad message: -2, terminate renderer
```
*Output of python3 l6_handles.py.*

**Animation: How a pseudo handle turned into the broker's own thread**
1. Normal relay: the renderer sends handle 4, a file it owns. The broker duplicates it and the kernel resolves it in the renderer's table.
2. The broker rejects -1, the known pseudo handle for 'current process'.
3. But -2 means 'current thread', and the kernel resolves pseudo handles relative to the caller: the broker. The renderer receives a real handle to a broker thread.
4. Fix shape: accept only handles that exist in the sender's own handle set, and report any other value as a bad message.

**One bug, two browsers.** Two days later Mozilla shipped [Firefox 136.0.4 (MFSA 2025-19, a Mozilla Foundation Security Advisory)](https://www.mozilla.org/en-US/security/advisories/mfsa2025-19/): after the Chrome escape, Firefox developers "identified a similar pattern in our IPC code", where a compromised child process could make the parent return "an unintentionally powerful handle". It was CVE-2025-2857, Windows only. That is **variant analysis**: when a bug class is published, look for the same pattern in your own code. Kaspersky later linked the toolset to Dante, commercial spyware from the Italian company Memento Labs (formerly Hacking Team, a vendor of surveillance software to governments), and called the pattern a whole class "worth hunting for" in other software. Its stated lesson: if a privileged process accepts a handle from a less privileged one, it must return an error for any pseudo handle.

**CVE-2020-16010 (November 2020).** [Chrome 86.0.4240.185 for Android](https://chromereleases.googleblog.com/2020/11/chrome-for-android-update.html) fixed a heap buffer overflow in UI on Android, reported by Maddie Stone, Mark Brand and Sergei Glazunov of Project Zero (Google's vulnerability research team) and exploited in the wild. Project Zero's [root-cause analysis](https://googleprojectzero.github.io/0days-in-the-wild/0day-RCAs/2020/CVE-2020-16010.html) explains it: browser-side code converting a Skia bitmap (Skia is Chrome's 2D graphics library) into an Android Java bitmap handled only some pixel formats. For an unsupported one it hit `NOTREACHED()`, which then "has no effect in release builds" (it now crashes), and fell back to 32 bits per pixel. A renderer-supplied bitmap in a 64-bit-per-pixel format then got a destination buffer half the size of its pixels, and the copy used the input size. The analysis says to check every input parameter before converting and to check the destination size before the copy. It was chained with a renderer bug, CVE-2020-15999 (lesson 11).

```
/* Toy browser-side code converting a bitmap that a renderer sent. */
#include <assert.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
enum Format { RGB565 = 2, ARGB8888 = 4, RGBA_F16 = 8 };  /* bytes/pixel */

static int output_bpp(enum Format f) {
  switch (f) {
    case RGB565: return 2;
    case ARGB8888: return 4;
    default: assert(!"unsupported"); /* gone when built with -DNDEBUG */
             return 4;                /* silent fallback */
  }
}

static int convert_vulnerable(const void *px, int w, int h, enum Format f) {
  unsigned char *out = malloc((size_t)w * h * output_bpp(f));
  memcpy(out, px, (size_t)w * h * f);   /* copies INPUT size */
  free(out);
  return 1;
}

static int convert_fixed(const void *px, int w, int h, enum Format f) {
  if (f != RGB565 && f != ARGB8888) return 0;   /* reject, report bad IPC */
  size_t n = (size_t)w * h * output_bpp(f);
  if (n != (size_t)w * h * f) return 0;         /* sizes must agree */
  unsigned char *out = malloc(n);
  memcpy(out, px, n);
  free(out);
  return 1;
}

int main(int argc, char **argv) {
  static unsigned char px[4 * 4 * 8];           /* 4x4 RGBA_F16 from renderer */
  printf("fixed, ARGB8888: %d\n", convert_fixed(px, 4, 4, ARGB8888));
  printf("fixed, RGBA_F16: %d\n", convert_fixed(px, 4, 4, RGBA_F16));
  fflush(stdout);
  if (argc > 1) printf("vulnerable, F16: %d\n", convert_vulnerable(px, 4, 4, RGBA_F16));
  return 0;
}
```
*A toy with the CVE-2020-16010 shape in C: an assert that disappears with -DNDEBUG, a silent fallback, and a copy sized from the input.*

```
fixed, ARGB8888: 1
fixed, RGBA_F16: 0

$ ./l6_bitmap vulnerable 2>&1 | grep -E 'ERROR|SUMMARY'
==75404==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x606000000300 at pc 0x0001056d2cc4 ...
SUMMARY: AddressSanitizer: heap-buffer-overflow l6_bitmap.c:19 in convert_vulnerable
```
*Built with clang -g -O0 -DNDEBUG -fsanitize=address on macOS. The fixed path rejects the 64-bit format; the vulnerable path writes 128 bytes into a 64-byte buffer, which AddressSanitizer reports.*

> **tip:** Defender view for both cases: patch within days (CISA, the US Cybersecurity and Infrastructure Security Agency, put CVE-2025-2783 in its Known Exploited Vulnerabilities catalog on 27 March 2025 with a 21-day deadline for US federal agencies), inventory every Chromium-based browser and Electron app (apps that embed Chromium; lesson 13), and alert on a browser child process loading unexpected DLLs or starting programs. Kaspersky's October 2025 write-up cites a rule for a DLL load in a Chrome process started from Outlook.

**Quiz:** In the CVE-2025-2783 pattern, why did checking only for -1 fail?
A. -1 is a valid handle on Windows
B. Mojo encrypts handles
C. The renderer could not send negative numbers
D. Windows has other pseudo handles, including -2 for the current thread, and the kernel resolves them relative to the process that calls DuplicateHandle, which was the broker

*Answer:* D. Windows has other pseudo handles, including -2 for the current thread, and the kernel resolves them relative to the process that calls DuplicateHandle, which was the broker. Kaspersky's analysis: GetCurrentThread returns -2, there was no check for -2 or other undocumented pseudo handles, and DuplicateHandle in the broker turned it into a real handle to the broker's own thread. A denylist of one value missed the class; an allowlist of the sender's real handles does not.

**Quiz:** The CVE-2020-16010 code had a debug-only assertion for unsupported formats. What made that insufficient?
A. Assertions are slow
B. The assertion was in Java
C. The renderer could disable assertions
D. Debug-only checks (DCHECK, assert, and NOTREACHED as it worked in 2020) do nothing in release builds, so release code silently took the fallback path

*Answer:* D. Debug-only checks (DCHECK, assert, and NOTREACHED as it worked in 2020) do nothing in release builds, so release code silently took the fallback path. Project Zero noted that NOTREACHED had no effect in release builds at the time (Chromium has since made it crash in every build), the same trap Chromium's IPC tips warn about for DCHECK. Validation of data from a less privileged process must be a real runtime check that rejects the input.

## Lesson 7: Extensions: isolated worlds, permissions and Manifest V3

Plain idea: an extension is code the user chose to install, and the browser gives it powers no web page has: reading and changing pages on many sites, seeing tabs, changing network requests. That makes it a target from two sides. Hostile pages try to steer an extension into using those powers for them, and whoever controls the extension itself (its author, a new owner, someone holding a stolen publisher account) gets the powers on every machine where it is installed.

Tiny example: a coupon extension with access to every site runs a script on your bank's page to look for discount fields. If the page can steer that script, or if next week's update is written by someone else, the same access reads your balance. This lesson places extension code in the process model from lessons 2 to 5 and asks what stops each side.

**Where extension code runs.** Chromium's [process model document](https://chromium.googlesource.com/chromium/src/+/main/docs/process_model_and_site_isolation.md) splits an extension in two:

- **Extension documents and workers** (the background service worker, the popup, the options page, all served from the extension's own `chrome-extension://` origin) "are semi-privileged and run in dedicated renderer processes" on desktop, and Chromium ensures extensions do not share a process with each other or with web pages.
- **Content scripts**, the part that reads and changes web pages, "run within the same unprivileged web renderer process as the pages they modify, and thus Chrome Extensions need to treat content scripts as less trustworthy".

The same document says the browser process "makes an effort to enforce" that each renderer uses only the extension APIs it is entitled to, much like the jail checks of lesson 4. A compromised web renderer therefore gets the content script's data and its few direct APIs, not the service worker's powers.

**Manifest V3** is the current version of Chrome's extension platform. Chrome's [overview](https://developer.chrome.com/docs/extensions/develop/migrate/what-is-mv3) names three changes that matter here:

- **Service workers instead of background pages.** V2's long-lived background page becomes a service worker that runs "only when needed".
- **declarativeNetRequest instead of blocking webRequest.** Blocking `webRequest` ran extension code on every request, which "required extensions to proxy all network traffic". With [declarativeNetRequest](https://developer.chrome.com/docs/extensions/reference/api/declarativeNetRequest) the extension hands the browser rules, and the browser modifies requests "without intercepting them and viewing their content". The [`webRequestBlocking`](https://developer.chrome.com/docs/extensions/reference/api/webRequest) permission is now only for extensions installed by enterprise policy.
- **No remotely hosted code.** An extension "can only execute JavaScript that is included within its package and subject to review by the Chrome Web Store".

That last rule has two limits. Chromium's [extensions security FAQ](https://chromium.googlesource.com/chromium/src/+/main/extensions/docs/security_faq.md) calls it "a policy requirement" of the Web Store that "is not enforced by the Chromium browser": the browser cannot stop an extension that ships an interpreter for remotely fetched JSON commands. And the store's [remotely hosted code guide](https://developer.chrome.com/docs/extensions/develop/migrate/remote-hosted-code) counts JavaScript and Wasm as code but not "data or things like JSON or CSS", so an extension can still change what it does from a configuration file it downloads.

Version 2 is gone from Chrome. The [Manifest V2 support timeline](https://developer.chrome.com/docs/extensions/develop/migrate/mv2-deprecation-timeline) makes Chrome 138 the last version that can run V2 extensions (and only with an enterprise policy), and on 31 August 2026 the Web Store removed all remaining V2 extensions. Copies still installed on Chrome 138 or earlier keep running but get no updates.

**Content scripts and isolated worlds.** Chrome's [content scripts guide](https://developer.chrome.com/docs/extensions/develop/concepts/content-scripts) defines an **isolated world** as "a private execution environment that isn't accessible to the page or other extensions". Each world has its own JavaScript globals, invisible to the other. They share the **DOM**: every element, attribute and form value. A content script can call only a few extension APIs directly (`storage`, `i18n`, `dom` and the messaging parts of `runtime`); for anything else it messages the rest of the extension.

The security FAQ is blunt about what the isolation is for. It is "not intended as a security boundary to protect the main page from the extension" but "a soft boundary in the other direction", mostly preventing variable collisions. It names two ways it fails: **process-based attacks** (Spectre or a renderer compromise reads the whole process, both worlds included) and **shared-variable attacks**, where page content tricks a content script that reads it.

**Animation: Isolated worlds and the message channels around them**
1. The pieces: the page's script and the content script run in the same web renderer, in separate JavaScript worlds. The service worker runs in the extension's own process.
2. Shared DOM, separate globals. Both worlds read and write the same elements, but neither sees the other's variables. Anything the content script reads from the DOM may have been written by the page.
3. A page reaches its content script only through the shared DOM, for example with window.postMessage. Whatever arrives this way is page data, whatever label it carries.
4. The content script asks the service worker over extension messaging. The listener gets the message plus a sender object: the tab, frame, URL and origin of the context that sent it.
5. Only the service worker calls powerful APIs, with all of the extension's host permissions. If it does whatever a message says, the page has borrowed those permissions.
6. A compromised renderer controls both worlds at once: it reads the content script's data and can send any message the content script could. The service worker's checks are the real boundary.
7. Web pages can message the extension directly only if its manifest lists them under externally_connectable (other extensions can by default). Each external message needs its sender checked too.

**Messages are the trust boundary.** Chrome's [messaging guide](https://developer.chrome.com/docs/extensions/develop/concepts/messaging) offers one-time messages (`runtime.sendMessage`, `tabs.sendMessage`) and long-lived ports (`runtime.connect`, `tabs.connect`). Its security section begins: "Content scripts are less trustworthy than the extension service worker", since "a malicious web page might be able to compromise the rendering process that runs the content scripts". So validate every message, limit the privileged actions a message can trigger, assume data sent to a content script "might leak to the web page", and never feed message data to `eval()` or `innerHTML`.

Each listener gets a [`MessageSender`](https://developer.chrome.com/docs/extensions/reference/api/runtime) with the sender's tab, `frameId`, `url` and `origin`. Decide *who is asking* from `sender`, never from a field in the message body: the rule from lesson 5, one layer up. Web pages can message an extension only if its manifest lists them under `externally_connectable`; other extensions can by default.

```
# Toy extension service worker. The extension has host access to every
# site, so a fetch it makes can carry the user's cookies for that site.
PAGES = {"https://bank.example/account": "balance=1200",
         "https://mail.example/api/unread": "unread=3"}
ACTIONS = {"unread_count": "https://mail.example/api/unread"}  # worker-built URLs
SERVED = {"https://mail.example"}          # sites this feature is meant for

def fetch_with_cookies(url):
    return PAGES.get(url, "404")

def vulnerable(msg, sender):
    return fetch_with_cookies(msg["url"])   # the message picks the URL

def fixed(msg, sender):
    if sender["origin"] not in SERVED:      # who is asking: from sender
        return "rejected: not a served site"
    url = ACTIONS.get(msg.get("action"))    # what to do: from an allowlist
    if url is None:
        return "rejected: unknown action"
    return fetch_with_cookies(url)

# A hostile page posted this; the content script relayed it unchanged.
evil = {"action": "fetch", "url": "https://bank.example/account"}
ads = {"origin": "https://ads.example", "frameId": 0}
mail = {"origin": "https://mail.example", "frameId": 0}
print("vulnerable, from ads: ", vulnerable(evil, ads))
print("fixed, from ads:      ", fixed(evil, ads))
print("fixed, evil from mail:", fixed(evil, mail))
print("fixed, real request:  ", fixed({"action": "unread_count"}, mail))
```
*A toy service worker two ways: one fetches whatever URL a relayed message names, the other takes the site from sender and the URL from an allowlist.*

```
vulnerable, from ads:  balance=1200
fixed, from ads:       rejected: not a served site
fixed, evil from mail: rejected: unknown action
fixed, real request:   unread=3
```
*Output of python3 l7_ext_worker.py.*

**Predict:** Chrome's content scripts guide shows a relay: the content script listens for window message events, ignores any where event.source !== window, and forwards FROM_PAGE messages to the extension. Does that check stop a hostile page from sending commands to the extension?

*Answer:* No. The check drops messages posted from *other* windows, such as an iframe, but the page's own scripts post to the same window, so for them `event.source === window` is true. Everything the relay forwards is page-controlled data, including from any third-party script the page loads. [MDN's content scripts page](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Content_scripts) adds the warning: "hostile web pages can easily trick them into accessing those capabilities". The fix belongs on the receiving side, as in the toy: a short list of actions, URLs built by the worker, and `sender.origin` checked against the sites the feature is for.

**Permissions.** The manifest declares what an extension may touch ([declare permissions](https://developer.chrome.com/docs/extensions/develop/concepts/declare-permissions)): `permissions` (APIs such as `cookies`), `host_permissions` (site patterns; `<all_urls>` is every site), `content_scripts.matches`, and optional versions "granted by the user at runtime". **activeTab** is the least-privilege choice for tools the user invokes: "temporary access to the currently active tab when the user invokes the extension", ending when they leave or close the tab, so a compromised extension "would need to wait for the user to invoke the extension" (Chrome's activeTab page).

**Updates.** If an update adds a permission that shows a warning, the extension "will be disabled until the user accepts the new permission" ([warning guidelines](https://developer.chrome.com/docs/extensions/develop/concepts/permission-warnings)). An update that requests nothing new needs no consent: new code reusing an old `<all_urls>` grant arrives silently. What an extension already holds bounds what a bad update can do.

**Extension Content Security Policy.** Extension pages and the service worker get their CSP from the manifest key `content_security_policy.extension_pages` ([reference](https://developer.chrome.com/docs/extensions/reference/manifest/content-security-policy)). The default is `script-src 'self'; object-src 'self';`: only scripts packaged with the extension, no inline script, no evaluating strings. Chrome enforces a minimum, roughly `script-src 'self' 'wasm-unsafe-eval'; object-src 'self';`, that "cannot be relaxed": adding `'unsafe-eval'` fails at install. Pages declared as `sandbox` may evaluate strings but have no access to extension APIs. Content scripts in isolated worlds get a similar policy, while a script injected into the page's main world runs under the page's CSP.

Two caveats from the FAQ: extensions may bypass a site's own CSP, because they count as more privileged than the pages they run on, and the extension CSP "is not meant to be a guaranteed deterrent". It stops careless injection, not a hostile author.

**The store review model.** The [Chrome Web Store review process](https://developer.chrome.com/docs/webstore/review-process) combines manual and automated systems, and every submission, new item or update, goes through the same review. Signals that draw a closer look include new developers, new extensions, dangerous permission requests and significant code changes; broad host permissions take longer, since they let an extension "scrape data from banking websites" or "harvest credentials", and obfuscation is not allowed. Published items are re-reviewed periodically and after user reports. An item found to contain malware is disabled on every user's device and cannot be re-enabled.

The limits follow from what review sees: the package. It does not see the configuration a server sends later, and it judges the code, not whether the account submitting it still belongs to the developer users trusted. Review lowers the rate of bad extensions; it does not make an installed one trustworthy.

**Failure classes, at mechanism level.**

- **Over-broad permissions.** An extension with host access to every site is, in effect, a trusted script on every site, so any bug in it or any bad update reaches every site at once. Least privilege bounds the damage of all the other failures.
- **Malicious update after an ownership change.** The Great Suspender, a tab-suspending extension with about two million users, was handed to an unidentified new maintainer in June 2020. In October the new owner shipped a Web Store version that did not match its GitHub source and ran analytics code fetched from an unrelated site (remotely hosted code, which V3 policy now forbids), as the [CNCF supply-chain compromise catalog](https://tag-security.cncf.io/community/catalog/compromises/2020/thegreatsuspender/) records. On 4 February 2021 it was forcibly removed from users' browsers as malware. [LWN's account](https://lwn.net/Articles/846272/) points at the mechanism: the store listing and its update channel belong to whoever holds the account, and can be sold.

- **Content scripts trusting page data.** The page writes the DOM and the relay messages a content script reads. In the FAQ's shared-variable class, even an undeclared variable can resolve to a frame of that name on the page. Treat page data as input.
- **Compromise of a developer account.** Chrome's [security guidance](https://developer.chrome.com/docs/extensions/develop/security-privacy/stay-secure) warns that then "an attacker could push malicious code directly to all users". Cyberhaven's extension (December 2024) is the worked case: a phished publisher account shipped a version that passed review and took its target site from a command server. It is taught in full in **XSS, CSRF and client-side attacks** (lesson "Browser extensions: someone else's code in every page").

**Defences for an organisation.** The [ExtensionSettings policy](https://chromium.googlesource.com/chromium/src/+/main/components/policy/resources/templates/policy_definitions/Extensions/ExtensionSettings.yaml) is the main control. Set `installation_mode` to `blocked` for the default scope `*`, then allow reviewed extension IDs one at a time (`allowed`, or `force_installed` for tools everyone needs). Per extension, `blocked_permissions` refuses extensions that require a permission such as `cookies` (they will not install, or stop loading), and `runtime_blocked_hosts` stops extensions from injecting scripts, reading cookies or changing requests on hosts you name, such as single sign-on (SSO) and admin consoles ([Google's ExtensionSettings guide](https://support.google.com/chrome/a/answer/9867568?hl=en)).

One trap from the policy definition: a per-ID entry inherits only `installation_mode` and `update_url` from `*`, and "will not inherit any other properties". Host and permission blocks must be repeated in every allowed entry, as below.

```
{
  "ExtensionSettings": {
    "*": {
      "installation_mode": "blocked",
      "blocked_install_message": "Ask IT to review this extension."
    },
    "abcdefghijklmnopabcdefghijklmnop": {
      "installation_mode": "force_installed",
      "update_url": "https://clients2.google.com/service/update2/crx",
      "blocked_permissions": ["debugger", "nativeMessaging"],
      "runtime_blocked_hosts": ["*://sso.corp.example", "*://*.admin.corp.example"]
    },
    "bcdefghijklmnopabcdefghijklmnopa": {
      "installation_mode": "allowed",
      "blocked_permissions": ["cookies", "debugger"],
      "runtime_blocked_hosts": ["*://sso.corp.example", "*://*.admin.corp.example"]
    }
  }
}
```
*An ExtensionSettings sketch: deny by default, force-install one reviewed tool, allow another, and repeat the permission and host blocks in each entry. The IDs are placeholders.*

**For developers**, least privilege is the design: `activeTab` or optional host permissions instead of `<all_urls>`, narrow `content_scripts.matches`, no `externally_connectable` unless needed, every message checked as in the toy, and publisher accounts protected with two-factor authentication, "preferably with a security key", plus minimal member roles. Two-factor sign-in did not stop the Cyberhaven consent phish, so also limit which third-party apps can reach publisher accounts.

**Monitoring**: inventory every extension by ID, version, permissions and host access across the fleet (lesson 14 has an audit script); alert when a widely installed extension changes permissions, version or publisher; and when a takedown or advisory lands, find the affected versions and end the sessions on sites they could reach. The FAQ says why the last step matters: uninstalling an extension does not delete data it already sent out, and cookies it changed stay changed.

**Firefox and Safari** (per MDN):

- Firefox content scripts see a clean DOM through [Xray vision](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Content_scripts), a different mechanism from isolated worlds with the same aim; Firefox also has an `extension` process type (lesson 3).
- Firefox has no `background.service_worker`, so its V3 extensions use background scripts; Safari supports both.
- MDN documents [blocking `webRequest`](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/webRequest) for Firefox extensions with `webRequestBlocking`, which Chrome V3 keeps for policy-installed ones.
- Firefox shows host permissions at install from version 127 but not when an update adds new ones; Safari does not show them at install ([host_permissions](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/host_permissions)).
- A CSP allowing remote scripts gets an extension rejected from addons.mozilla.org.

> **warn:** Misconception: "content scripts run in an isolated world, so what they send is safe." The isolated world separates JavaScript variables, not processes. The page shares the DOM with the content script, and a compromised renderer controls both worlds. The boundary is the extension's own process: the service worker must check every message as if the page wrote it, and the manifest's permissions decide how much a mistake costs.

**Quiz:** An extension's content script runs on every site and forwards `{action, url}` messages from the page to its service worker, which fetches `url` using the extension's access to all sites and returns the body. Which change closes the hole?
A. Inject the content script into the page's main world so the page cannot tamper with it
B. Have the service worker accept only a fixed list of actions, build URLs itself, and check sender.origin against the sites the feature serves
C. Check event.source === window in the content script before forwarding
D. Tighten the extension pages' CSP to default-src 'self'

*Answer:* B. Have the service worker accept only a fixed list of actions, build URLs itself, and check sender.origin against the sites the feature serves. The bug is that page data chooses what the privileged side fetches (a confused deputy: privileged code acting on someone else's orders). Only the service worker can fix that. The main world gives the page more reach, not less; the event.source check passes for the page's own scripts; and CSP limits which scripts run, not which URLs a worker fetches.

**Quiz:** Your fleet allows a PDF tool with `<all_urls>` host access. Its publisher account is phished and a new version adds code but no new permissions. What happens on managed Chrome, and which control limits the damage most?
A. Chrome disables the extension until each user accepts the update, so nothing runs
B. Web Store review reliably catches injected code in updates, so the version never ships
C. Manifest V3 makes the browser refuse code that was not in the original package
D. It auto-updates with no prompt; runtime_blocked_hosts, repeated in that tool's own ExtensionSettings entry, keeps it off your SSO and admin hosts

*Answer:* D. It auto-updates with no prompt; runtime_blocked_hosts, repeated in that tool's own ExtensionSettings entry, keeps it off your SSO and admin hosts. Chrome only disables an update that adds warning permissions. Cyberhaven's malicious version passed review. The remote-code rule is store policy, and an update is a new package anyway. A per-ID entry inherits only installation_mode and update_url from *, so host blocks must sit in the tool's own entry.

## Lesson 8: JavaScript engines: tiers, shapes and stale assumptions

Plain idea: a JavaScript engine is a compiler that takes its input from strangers and has to guess the types of everything to run fast. When a guess or a cached decision stays in use after the page has changed the facts, the engine reads one kind of value as another. That is a **type confusion**. CISA's Known Exploited Vulnerabilities catalog (November 2026 edition) lists 41 V8 entries, 20 of them named as type confusions.

Tiny example: the engine decides "property `a` lives in slot 0" and is about to write there. Before it writes, page script runs and moves `a` to slot 1. The engine writes slot 0 anyway, over whatever lives there now.

**Tiers.** V8 runs code in stages, according to the [Maglev announcement](https://v8.dev/blog/maglev) (December 2023): every function is first compiled to bytecode and run by **Ignition**, the interpreter; hot functions are turned into machine code by **Sparkplug**, a fast baseline compiler added in 2021; hotter ones by **Maglev**, an optimizing compiler that produces "good enough code, fast enough" (shipped in Chrome M117); and the hottest by **TurboFan**, the optimizing compiler aimed at peak speed. A **JIT** (just-in-time) compiler is one that generates machine code while the program runs, just before it is needed.

**Shapes.** JavaScript objects behave like dictionaries, but V8 gives every object a **hidden class** describing its shape. [V8's write-up on fast properties](https://v8.dev/blog/fast-properties) explains that the hidden class maps property names to their positions in the object, giving the engine a fast way to identify an object's shape; objects built the same way share one. Optimized code checks the hidden class once and then reads fields at fixed offsets. Every such check is an assumption the engine must keep true or throw away.

**CVE-2021-30551 (June 2021).** Google's Threat Analysis Group (TAG) found this V8 type confusion exploited on Chrome 91.0.4472.77; [Chrome 91.0.4472.101](https://chromereleases.googleblog.com/2021/06/stable-channel-update-for-desktop.html) fixed it on 9 June 2021. TAG's [account of the campaign](https://blog.google/threat-analysis-group/how-we-protect-users-0-day-attacks/) says targets were believed to be in Armenia and received one-time links by email; the attackers fingerprinted each visitor before deciding to deliver the exploit. TAG assessed that a commercial surveillance vendor built and sold the exploits, and Citizen Lab (a research lab at the University of Toronto's Munk School) later tied the activity to the spyware vendor Candiru.

Root cause, from Project Zero's analysis by Sergei Glazunov (not linked here because the page includes trigger code): a DOM object type, `HTMLEmbedElement`, has a property *interceptor*, a hook that runs on property access and can run page JavaScript. During a property store V8 consulted the interceptor, the page's script defined the same property on the object meanwhile, and V8 then added a *second* property with that name, leaving the object corrupted. The fix, V8 commit [Fix handling of interceptors](https://chromium.googlesource.com/v8/v8/+/f9857fdf743eeb263aec3944259ad811f564291b) by Igor Sheludko, restarts the lookup after the interceptor so changes made by user code are seen.

**Animation: A toy store whose decision goes stale**
1. The object's shape (its hidden class, in the toy a dict) says a is a number in slot 0 and b is an object reference in slot 1, pointing at an Array.
2. store looks up a: slot 0, kind num. The kind check passes. The decision 'write slot 0' is now made.
3. Page code runs in the middle of the store (in V8's case, an interceptor). It swaps the layout: b now lives in slot 0.
4. The store writes the number 0x2000 into slot 0, which the shape now says holds b, an object reference.
5. Optimized code loads b, sees kind obj, and treats 0x2000 as an object address. A number the page chose is now read as an object: type confusion.
6. With the fix (the recheck in the full toy below), the lookup is redone after the callback, as V8's patch restarts its lookup. The write lands in a's new slot and b still points at the Array.

```
# Toy engine: a shape maps property -> (slot, kind). Slots hold raw
# numbers; kind says whether the number is a value or a heap address.
HEAP = {0x1000: "Array(len=2)", 0x2000: "another object's bytes"}

class Obj:
    def __init__(self):
        self.shape = {"a": (0, "num"), "b": (1, "obj")}
        self.slots = [7, 0x1000]

def relayout(o):              # page script that runs inside the store
    o.shape = {"b": (0, "obj"), "a": (1, "num")}
    o.slots = [o.slots[1], o.slots[0]]

def store(o, name, raw, kind, callback, recheck):
    slot, k = o.shape[name]            # look up and check kind once
    if k != kind:
        raise TypeError("kind mismatch")
    callback(o)                        # user code runs here
    if recheck:                        # the fix: look up again
        slot, k = o.shape[name]
        if k != kind:
            raise TypeError("kind mismatch")
    o.slots[slot] = raw

def load_b(o):                         # optimized code trusts the shape
    slot, kind = o.shape["b"]
    return HEAP.get(o.slots[slot], "?") if kind == "obj" else o.slots[slot]

for recheck in (False, True):
    o = Obj()
    store(o, "a", 0x2000, "num", relayout, recheck)
    print(f"recheck={recheck!s:5} slots={[hex(s) for s in o.slots]} b -> {load_b(o)}")
```
*The full toy, with the fix as a recheck flag. Toy model: real engines use maps, descriptors and compiled code, not Python dicts.*

```
recheck=False slots=['0x2000', '0x7'] b -> another object's bytes
recheck=True  slots=['0x1000', '0x2000'] b -> Array(len=2)
```
*Output of python3 l8_interp.py.*

> **key:** The recurring root cause: the engine makes a decision (a slot, a type, "this check is redundant"), then lets user JavaScript run (a getter, a setter, an interceptor, a valueOf call), then acts on the old decision. Fixes either re-validate after any point where user code can run, or make that point impossible.

> **warn:** Misconception: "rewrite the engine in a memory-safe language and this goes away." The V8 sandbox post points out that when a compiler is part of the attack surface, a memory-safe implementation language cannot guarantee the code it *generates* is safe. That is why V8 adds containment (lesson 10) instead of relying on the language alone.

**Quiz:** In the toy, which change fixes the bug without slowing every store by much?
A. Look the property up again after the callback has run, and re-check its kind
B. Remove the kind check
C. Run the callback after the write
D. Make slots a tuple

*Answer:* A. Look the property up again after the callback has run, and re-check its kind. Re-validating after user code runs is the fix pattern the V8 patch follows. Running the callback after the write changes behaviour JavaScript relies on, and removing checks makes things worse.

**Quiz:** Why is a V8 type confusion rated High rather than Critical by default?
A. V8 bugs cannot corrupt memory
B. Type confusions are never exploited
C. Code execution from it stays inside the sandboxed renderer unless another bug escapes
D. V8 runs in the browser process

*Answer:* C. Code execution from it stays inside the sandboxed renderer unless another bug escapes. V8 runs in the renderer, so even a fully exploited type confusion gives code execution inside the sandbox, the guideline's High case. It becomes part of a Critical chain only with an escape like those in lesson 6.

## Lesson 9: Bounds-check elimination: when the optimizer proves the wrong thing

Plain idea: checking `0 <= i < length` before every array access costs time, so optimizing compilers try to prove the check can never fail and delete it. The proof comes from **range analysis**: tracking the smallest and largest value each variable can hold. If the range analysis is wrong for one corner case, the compiler deletes a check that was needed, and an out-of-bounds read or write appears in the generated code even though the source was correct.

Tiny example: the compiler reasons "`abs(x)` is never negative, so `abs(x) >> 28` is between 0 and 7, and the array has 8 elements, so no check is needed." In 32-bit arithmetic `abs(-2147483648)` is still -2147483648, because +2147483648 does not fit. Shift it right by 28 and you get -8.

In TurboFan the range analysis is done by the **typer**, which assigns every value a type that includes a numeric range, and a later phase removed `CheckBounds` nodes whose index range was provably inside the array. That made typer mistakes valuable to attackers: one wrong range became a missing bounds check.

V8's response in February 2019 was a hardening change rather than a single bug fix. Jaroslav Sevcik's commit [Introduce aborting bounds checks](https://chromium.googlesource.com/v8/v8/+/7bb6dc0e06fa158df508bc8997f0fce4e33512a5) stopped eliminating bounds checks based on types; instead the compiler keeps an *aborting* bounds check that crashes the process rather than deoptimizing (falling back to slower code). A wrong range can no longer silently delete a bounds check: that access now crashes (a denial of service) instead of reading out of bounds.

```
# Toy optimizer: drop a bounds check when range analysis "proves" it.
def i32(x):                              # wrap to a 32-bit signed int
    x &= 0xFFFFFFFF
    return x - (1 << 32) if x & 0x80000000 else x

def abs32(x):                            # what 32-bit machine code does
    return i32(-x) if x < 0 else x

# Range analysis (the "typer"): abs32 returns [0, 2**31-1], so
# abs32(x) >> 28 is in [0, 7]. Wrong: abs32(-2**31) is still -2**31.
TYPER_RANGE = (0, 7)

MEMORY = ["neighbour"] * 8 + [f"a[{i}]" for i in range(8)]  # a starts at 8
A_BASE, A_LEN = 8, 8

def load(i, keep_check):
    lo, hi = TYPER_RANGE
    proven = 0 <= lo and hi < A_LEN      # compiler: check is redundant
    if keep_check or not proven:
        if not 0 <= i < A_LEN:
            return "abort: index out of bounds"
    return MEMORY[A_BASE + i]

for x in (5, 1 << 30, -(1 << 31)):
    i = abs32(x) >> 28                   # Python >> is arithmetic, like sar
    print(f"x={x:>11}  i={i:>2}  eliminated: {load(i, False):11}"
          f"  hardened: {load(i, True)}")
```
*A toy optimizer with a wrong range rule, run with the check eliminated and with a hardened aborting check. Memory is a flat list: a neighbouring object, then the 8-element array.*

```
x=          5  i= 0  eliminated: a[0]         hardened: a[0]
x= 1073741824  i= 4  eliminated: a[4]         hardened: a[4]
x=-2147483648  i=-8  eliminated: neighbour    hardened: abort: index out of bounds
```
*Output of python3 l9_bce.py.*

**Animation: Where the eliminated access lands**
1. Memory in the toy: a neighbouring object in cells 0 to 7, the array a in cells 8 to 15. Index i is added to the array base, 8.
2. x = 5 gives i = 0: the access reads a[0]. With or without the check this is fine.
3. x = 2^30 gives i = 4: still inside, as the range analysis predicted.
4. x = -2^31: abs overflows and stays negative, i = -8. The check was eliminated, so base 8 plus -8 reads cell 0: the neighbour's data.
5. With the hardened aborting check the same index stops the program before any access. A typer bug becomes a crash instead of a read.

**Predict:** Hardening keeps the aborting check. Does that mean the wrong range rule in the typer no longer matters?

*Answer:* No. The wrong range is still a bug and still gets fixed. Other optimizations use the same range facts (for example to pick a faster integer operation or remove another check), so a bad range can still cause wrong behaviour elsewhere. Hardening limits the worst outcome of one known pattern. It is defence in depth, not a replacement for a correct typer, and Chromium's severity guideline lists "V8 correctness issues where different compiler tiers return different results" as Medium-severity bugs for that reason.

**How these bugs get found.** Because each tier must compute the same result, a powerful test is **differential testing**: run the same JavaScript in the interpreter and in the optimizing tiers and flag any difference. That is why Chromium rates mismatches between tiers as security-relevant even when no memory corruption is shown. Fuzzers that generate JavaScript programs and compare tiers are covered in **Fuzzing and vulnerability research**.

**Defender view.** You will not see a bounds-check bug in logs; the defence is speed of patching and reducing JIT exposure where it is not needed (lesson 10 covers the JIT policy). Aborting checks and other hardening crash the renderer, so crash spikes for one site in crash telemetry can be the only trace of probing.

> **key:** Optimizers turn proofs into deleted checks. When the proof can be wrong, keep a cheap check that crashes. A crash costs availability; a missing check costs memory safety.

**Quiz:** Why is a bug in range analysis more dangerous in an optimizing JIT than in an ordinary static compiler?
A. JITs do not do range analysis
B. The JIT compiles attacker-written code on the victim's machine, so the attacker can write exactly the program that hits the wrong range and removes a needed check
C. Static compilers never remove bounds checks
D. JIT code runs in the kernel

*Answer:* B. The JIT compiles attacker-written code on the victim's machine, so the attacker can write exactly the program that hits the wrong range and removes a needed check. A static compiler's input is the developer's trusted source. A browser JIT's input is any page's JavaScript, so a single unsound rule becomes something an attacker can trigger on demand.

**Quiz:** What does V8's 2019 'aborting bounds check' change trade?
A. A small run-time cost and possible crashes for the guarantee that a wrong type does not silently remove a bounds check
B. Memory safety for speed
C. Correctness for compatibility
D. Nothing: it only renamed a node

*Answer:* A. A small run-time cost and possible crashes for the guarantee that a wrong type does not silently remove a bounds check. The commit replaced type-based check elimination with a check that crashes instead of deoptimizing. That costs a little speed and turns typer bugs into crashes, but removes them as a silent route to out-of-bounds access.

## Lesson 10: Containing the engine: pointer cages, the V8 sandbox and JIT policy

Plain idea: if V8 bugs will keep happening, make the memory a V8 bug can corrupt smaller. Instead of letting a corrupted field point anywhere in the process, store fields so that, however they are corrupted, they can only point into one reserved region. A bug then corrupts V8's own heap but cannot directly reach the rest of the renderer.

Tiny example: a field holds a full 64-bit address, and an attacker overwrites it with the address of some other library's data. If the field instead holds a 40-bit *offset* from a fixed base, the worst the attacker can write still lands inside the reserved region.

**Step 1: pointer compression.** Igor Sheludko and Santiago Aboy Solanes described it in [March 2020](https://v8.dev/blog/pointer-compression): V8 allocates all of a heap's objects inside one 4 GB region and stores pointers as 32-bit offsets from its base. It was done to save memory (V8 heap size down by up to 43%, renderer memory by up to 20% on desktop), but it created the idea of a **cage**: a region all heap references are relative to.

**Step 2: the V8 sandbox.** Samuel Gross's [April 2024 post](https://v8.dev/blog/sandbox) extends the idea to a 1 TB reserved region. Every field that could reach outside memory is replaced: pointers into the sandbox become 40-bit offsets from its base, and references to objects outside it (owned by Blink, for example) go through a **pointer table**, so in-sandbox data holds only an index. The V8 sandbox's [design notes](https://chromium.googlesource.com/v8/v8.git/+/refs/heads/main/src/sandbox/README.md) state the attacker model plainly: the attacker can arbitrarily and concurrently modify any memory inside the sandbox. Objects that must not be corrupted, such as bytecode containers and metadata for JIT code, are moved to a **trusted space** outside the sandbox and reached through another table indirection, with a dedicated **code pointer table** for machine-code pointers.

```
# Toy V8-style sandbox: a 64 KiB region (real V8: 1 TB, 40-bit offsets).
SANDBOX_BASE = 0x7F0000000000
OFFSET_BITS = 16
SIZE = 1 << OFFSET_BITS

def decode_raw_pointer(field):            # before: field is a full address
    return field

def decode_sandboxed(field):              # after: field is an offset
    return SANDBOX_BASE + (field & (SIZE - 1))

# Pointers to objects outside the sandbox go through a table of
# (type tag, address); in-sandbox data holds only an index.
EXTERNAL_TABLE = [("FileHandle", 0x5551000), ("AudioBuffer", 0x5552000)]

def decode_external(index, expected_type):
    tag, addr = EXTERNAL_TABLE[index % len(EXTERNAL_TABLE)]
    if tag != expected_type:              # wrong tag: unusable pointer
        return addr | 0xFFFF000000000000  # faults if dereferenced
    return addr

corrupted = 0x00005551000             # attacker overwrote a field in the sandbox
print("raw pointer     ->", hex(decode_raw_pointer(corrupted)))
addr = decode_sandboxed(corrupted)
print("sandboxed offset->", hex(addr),
      "inside" if SANDBOX_BASE <= addr < SANDBOX_BASE + SIZE else "OUTSIDE")
print("external, right ->", hex(decode_external(1, "AudioBuffer")))
print("external, wrong ->", hex(decode_external(0, "AudioBuffer")))
```
*Toy: a corrupted raw pointer reaches anywhere; the same bits decoded as a sandbox offset land inside; an external-table entry with the wrong type tag decodes to an unusable pointer.*

```
raw pointer     -> 0x5551000
sandboxed offset-> 0x7f0000001000 inside
external, right -> 0x5552000
external, wrong -> 0xffff000005551000
```
*Output of python3 l10_cage.py.*

**Animation: One corrupted field, before and after the sandbox (simplified)**
1. Simplified address space: the V8 sandbox is a reserved block (SB), with Blink's heap, libraries, the external pointer table (EPT) and trusted space outside it.
2. Without the sandbox, a heap field holds a full address. After a V8 bug overwrites it, it can point at Blink's heap or a library: corruption spreads beyond V8.
3. With the sandbox, the same field is an offset from the sandbox base. Whatever value is written, base plus offset lands inside SB.
4. Objects outside the sandbox are reached by index through the EPT, whose entries carry a type tag. A swapped index with the wrong tag yields an invalid pointer that faults if used.
5. Bytecode containers and JIT metadata live in trusted space, outside the attacker-writable region. To escape, an attacker now needs a second bug: a sandbox bypass.

**Does it hold?** The post reports an overhead of around 1% or less on typical workloads, says the sandbox had been on by default on 64-bit Chrome builds for about two years, and treats Chrome 123 as a kind of beta release of its security guarantees. The attacker model is testable: V8 can be built with `v8_enable_memory_corruption_api`, which emulates arbitrary read and write inside the sandbox, so researchers can try to escape without first finding a V8 bug. The sandbox entered Chrome's Vulnerability Reward Program, and Google's [2024 VRP review](https://blog.google/security/vulnerability-reward-program-2024-in/) records dedicated V8 Sandbox Bypass rewards launched that year.

The same table design appears in V8's source: each [external pointer table](https://chromium.googlesource.com/v8/v8.git/+/refs/heads/main/src/sandbox/external-pointer-table.h) entry stores the pointer together with a type tag, and if the tag the reader expects does not match, "the resulting pointer will be invalid and cannot be dereferenced".

**JIT policy: removing the compiler from the attack surface.** Recall W^X from **Exploit mitigations: ASLR, DEP, canaries and CFI**: a JIT must write machine code and then make it executable. V8 can also run with no JIT at all. The [jitless mode](https://v8.dev/blog/jitless) (V8 7.4, March 2019) allocates no executable memory at run time and interprets everything with Ignition. Its measured cost: Speedometer 2.0 about 40% slower and the Web Tooling Benchmark about 80% slower, but only about 6% slower JavaScript in a simulated YouTube TV session.

Chrome exposes this to administrators as the [`DefaultJavaScriptJitSetting`](https://chromium.googlesource.com/chromium/src/+/main/components/policy/resources/templates/policy_definitions/ContentSettings/DefaultJavaScriptJitSetting.yaml) policy (since Chrome 93), with `JavaScriptJitAllowedForSites` and `JavaScriptJitBlockedForSites` for exceptions. Its description says disabling the JIT may make rendering slower and may disable parts of JavaScript including WebAssembly, and "may allow" Chrome to render content in a more secure configuration.

> **tip:** A practical pattern for high-risk users: block the JIT by default and allow it only for the business web apps that need speed. Every unknown site then runs through the interpreter, removing the optimizing compilers (where bugs like lesson 9's live) from what a drive-by page can reach.

**Quiz:** An attacker has a V8 bug that lets them overwrite any field inside V8's heap. With the V8 sandbox on, what do they still need to corrupt memory outside it, such as Blink objects?
A. A second bug: a sandbox bypass, because in-sandbox fields are offsets or table indices that cannot name outside memory
B. Nothing: the sandbox only slows them down
C. Administrator rights
D. A Spectre gadget

*Answer:* A. A second bug: a sandbox bypass, because in-sandbox fields are offsets or table indices that cannot name outside memory. The sandbox's attacker model already assumes arbitrary writes inside it. Fields that point out are offsets or table indexes with type tags, so escaping requires a separate bypass bug, which Chrome's VRP pays for separately.

**Quiz:** What does blocking the JavaScript JIT with enterprise policy trade?
A. Nothing: it is free
B. Site isolation for speed
C. Speed (large on JavaScript-heavy benchmarks) and possibly WebAssembly support, for a smaller attack surface
D. It disables JavaScript entirely

*Answer:* C. Speed (large on JavaScript-heavy benchmarks) and possibly WebAssembly support, for a smaller attack surface. The policy description says pages may render more slowly and parts of JavaScript including WebAssembly may be disabled. Jitless measurements show large benchmark slowdowns but small ones on lighter sites. JavaScript still runs, in the interpreter.

## Lesson 11: Memory safety strategy: the Rule of 2, MiraclePtr, Rust and RLBox

Plain idea: you cannot fix memory bugs one at a time fast enough, so decide *where* memory-unsafe code is allowed to meet attacker data, and reduce how much such code there is. Chromium writes the first half down as a rule every new feature must pass.

Tiny example: a feature wants to decode PNG images sent by web pages, in C, inside the browser process. That is attacker input, an unsafe language and high privilege at once. Move the decoding into a sandboxed process, or use a memory-safe decoder, and one of the three goes away.

**The Rule of 2.** Chromium's [Rule of 2](https://chromium.googlesource.com/chromium/src/+/main/docs/security/rule-of-2.md) names three properties: untrustworthy inputs; an unsafe implementation language (one that lacks memory safety, including at least C, C++ and assembly); and high privilege. "Pick no more than 2." Ways to comply, from the document:

- **Lower the privilege**: launch a sandboxed utility process to handle the data. Its example: converting a PNG to Skia's bitmap type in a sandboxed process, so the high-privilege side only receives a simple, safe format (this is **normalisation**).
- **Use a safe language**: Rust for third-party libraries (its example is a QR code generator), Java on Android, Swift on iOS.
- **Trust the source**: data from a verified trusted source may be parsed at high privilege in an unsafe language.

The reason, from Chromium's [memory safety page](https://www.chromium.org/Home/chromium-security/memory-safety/): of 912 high or critical security bugs affecting Stable since 2015, about 70% were memory-safety bugs, and half of those were use-after-free.

```
# Rule of 2 review: untrustworthy input, unsafe language, high privilege.
# Pick no more than two. (Inventory is a made-up design review.)
components = [
    # name,                        untrusted, unsafe, privileged
    ("image decoder in renderer",   True,  True,  False),
    ("image decoder in browser",    True,  True,  True),
    ("font parser rewritten in Rust", True, False, False),
    ("settings page (browser UI)",  False, True,  True),
    ("JSON parser in Rust, browser", True,  False, True),
]
for name, untrusted, unsafe, privileged in components:
    n = untrusted + unsafe + privileged
    verdict = "VIOLATES Rule of 2" if n == 3 else "ok"
    fixes = []
    if n == 3:
        fixes = ["move to a sandboxed utility process",
                 "rewrite in a memory-safe language",
                 "normalise input in a sandbox first"]
    print(f"{name:31} {n}/3 {verdict}")
    for f in fixes:
        print(f"{'':35}- {f}")
```
*A design-review helper that counts the three properties for each component.*

```
image decoder in renderer       2/3 ok
image decoder in browser        3/3 VIOLATES Rule of 2
                                   - move to a sandboxed utility process
                                   - rewrite in a memory-safe language
                                   - normalise input in a sandbox first
font parser rewritten in Rust   1/3 ok
settings page (browser UI)      2/3 ok
JSON parser in Rust, browser    2/3 ok
```
*Output of python3 l11_rule2.py.*

**Animation: Rule of 2: count the properties, never all three**
1. Rows are components from the toy review; a 1 means the component has that property. Untrusted input in an unsafe language is fine in a sandboxed renderer.
2. The same decoder in the browser process scores 3: one bug there is a sandbox escape with no renderer bug needed.
3. Rewriting the parser in Rust drops the unsafe-language column; a JSON parser in Rust may even run privileged.
4. Browser UI code is unsafe and privileged but does not take untrusted input, so it passes. Each row is allowed at most two of the three.

**MiraclePtr.** Recall from **Exploit mitigations: ASLR, DEP, canaries and CFI**: MiraclePtr (BackupRefPtr) quarantines freed memory that protected `raw_ptr` fields still refer to, turning many use-after-free bugs in the browser process into unexploitable ones. Chrome treats a way around it as a vulnerability in its own right: the 2024 VRP review lists a MiraclePtr Bypass Reward raised to USD 250,128, and the year's top Chrome award (USD 100,115) went to a MiraclePtr bypass.

**Fonts and Rust: a case for replacing a parser.** Fonts are programs as much as data: TrueType hinting and CFF charstrings need small virtual machines to run. CVE-2020-15999 was a heap overflow in FreeType, the font library Chrome used, fixed in [Chrome 86.0.4240.111](https://chromereleases.googleblog.com/2020/10/stable-channel-update-for-desktop_20.html) on 20 October 2020 after an in-the-wild report by Sergei Glazunov. Project Zero's [analysis](https://googleprojectzero.github.io/0days-in-the-wild/0day-RCAs/2020/CVE-2020-15999.html): `Load_SBit_Png` truncated an embedded PNG's width and height to 16 bits when sizing a buffer, but passed the full 32-bit values to libpng, so images wider or taller than 65535 overflowed it. It was chained with a Windows kernel bug and, on Android, with CVE-2020-16010 from lesson 6.

Chrome's answer was to replace FreeType for web fonts. Dominik Röttsches, Rod Sheeter and Chad Brokaw describe [Fontations](https://developer.chrome.com/blog/memory-safety-fonts) (March 2025), a family of Rust font libraries whose Skrifa component replaces the parts of FreeType Skia used. Keeping up with FreeType fuzzing findings cost at least a quarter of an engineer; fuzzing Skrifa had found 39 bugs, none security critical. Rollout: Chrome 128 for less common formats, Chrome 133 for all web fonts on Linux, Android and ChromeOS, system fonts on Linux and Android in Chrome 136, and FreeType removed from Blink in Chrome 145.

**RLBox: sandboxing inside the process.** Some components are too small or entangled for their own process. Mozilla's answer is RLBox, built with researchers from UC San Diego, Stanford and UT Austin and described in [Retrofitting Fine Grain Isolation in the Firefox Renderer](https://www.usenix.org/conference/usenixsecurity20/presentation/narayan) (USENIX Security 2020). A C library is compiled to WebAssembly, so it cannot touch memory outside its own region, and RLBox's C++ types make every crossing explicit. The paper sandboxes libjpeg, libpng, libtheora, libvpx, libvorbis and zlib in experiments, and reports the Graphite font-shaping library sandboxed this way in production Firefox; the [Firefox 95 release notes](https://www.mozilla.org/en-US/firefox/95.0/releasenotes/) say RLBox was then enabled on all platforms. The [RLBox documentation](https://rlbox.dev/) states the rule: every value from the sandboxed library must be validated before Firefox uses it, because a compromised library could otherwise abuse Firefox code. RLBox enforces this by marking such values **tainted**.

> **warn:** Misconception: "a sandbox makes a memory bug harmless." It makes it worth less. A sandboxed decoder bug still gives code execution inside that sandbox, which is why Chromium still fixes and rewards such bugs as High, and why the Rule of 2 prefers removing the unsafe language when it can.

**Quiz:** A team wants to parse a new image format sent by web pages, in C++, inside the browser process, to show a preview in the address bar. Which change does NOT satisfy the Rule of 2?
A. Decode in a sandboxed utility process and pass a simple bitmap to the browser
B. Use a memory-safe Rust decoder in the browser process
C. Only decode images from a verified trusted source
D. Keep it in the browser process but add extra fuzzing

*Answer:* D. Keep it in the browser process but add extra fuzzing. Fuzzing finds bugs but leaves all three properties in place: untrusted input, unsafe language, high privilege. The other options each remove one property: privilege, unsafe language, or untrusted input.

**Quiz:** Why does RLBox mark values returned by a sandboxed library as tainted?
A. To speed up WebAssembly
B. Because the library may already be compromised, so its outputs (lengths, pointers, indexes) are attacker-controlled until checked
C. Because WebAssembly cannot return integers
D. To log them

*Answer:* B. Because the library may already be compromised, so its outputs (lengths, pointers, indexes) are attacker-controlled until checked. The RLBox documentation: values from the sandboxed library must be validated before use, because a compromised library could otherwise abuse Firefox code. Tainted types force the host to check, for example, that a length is in range. It is the in-process version of the IPC rule from lesson 5.

## Lesson 12: Case: CVE-2023-4863, one image library inside everything

Plain idea: the code that decodes an image format is usually one open-source library, and every browser, chat app and operating system that shows that format carries its own copy. A single bug in it is therefore a bug in thousands of products, each of which has to ship its own fix.

**WebP** is Google's [image format for the web](https://developers.google.com/speed/webp), with lossy and lossless modes; **libwebp** is its reference library. Lossless WebP compresses pixels with **Huffman coding**: frequent symbols get short bit strings, rare ones long strings, and no code is a prefix of another (a *prefix code*), so a decoder can read bits until it recognises a symbol. For speed, decoders expand the code into a **lookup table** indexed by the next few input bits.

The arithmetic that matters: in a table indexed by $n$ bits, a symbol whose code has length $L \le n$ fills $2^{n-L}$ slots. A **complete** prefix code fills the table exactly: $\sum_s 2^{-L_s} = 1$ (the Kraft equality). If the lengths are *over-subscribed* ($\sum_s 2^{-L_s} > 1$), they are not a valid code at all, and filling the table writes more than $2^n$ slots.

libwebp sized its Huffman tables in advance: the [source comment](https://chromium.googlesource.com/webm/libwebp/+/refs/heads/main/src/dec/vp8l_dec.c) explains that the fixed sizes were computed as the worst case for valid codes with the `enough` tool by Mark Adler (co-author of the zlib compression library). The overflow class follows directly: if invalid input can reach the table-building step before it is rejected, it can write past a buffer sized only for valid input. The [fix](https://chromium.googlesource.com/webm/libwebp/+/902bc9190331343b2017211debcec8d2ab87e17a) by Vincent Rabaud (7 September 2023), "Fix OOB write in BuildHuffmanTable", builds in two steps: first check that the code data is valid, and only if it is (and the table is too small) allocate more memory and build.

```
/* Toy prefix-code lookup table, sized for the worst VALID input. */
#include <stdio.h>
#include <stdlib.h>
#define ROOT_BITS 3
#define TABLE_SIZE (1 << ROOT_BITS)

/* A symbol with code length L fills 2^(ROOT_BITS-L) table slots. */
static int build_vulnerable(const int *len, int n, unsigned char *t) {
  int pos = 0;
  for (int s = 0; s < n; s++)
    for (int k = 0; k < 1 << (ROOT_BITS - len[s]); k++)
      t[pos++] = (unsigned char)s;   /* writes before validating */
  return pos == TABLE_SIZE;          /* checked only at the end */
}

static int slots_needed(const int *len, int n) {
  int total = 0;
  for (int s = 0; s < n; s++) total += 1 << (ROOT_BITS - len[s]);
  return total;
}

static int build_fixed(const int *len, int n, unsigned char *t) {
  if (slots_needed(len, n) != TABLE_SIZE) return 0;  /* pass 1 */
  return build_vulnerable(len, n, t);                /* pass 2 */
}

int main(int argc, char **argv) {
  int valid[] = {1, 2, 3, 3};   /* 4 + 2 + 1 + 1 = 8 slots */
  int bad[]   = {1, 1, 2, 2};   /* 4 + 4 + 2 + 2 = 12 slots */
  unsigned char *t = malloc(TABLE_SIZE);
  printf("fixed, valid lengths: %d\n", build_fixed(valid, 4, t));
  printf("fixed, bad lengths:   %d\n", build_fixed(bad, 4, t));
  if (argc > 1)
    printf("vulnerable, bad:      %d\n", build_vulnerable(bad, 4, t));
  free(t);
  return 0;
}
```
*A toy in C with the same shape: a table sized for the worst valid code, filled before validation; the fix validates in a first pass.*

```
$ clang -g -O0 -fsanitize=address -o l12_table l12_table.c
$ ./l12_table
fixed, valid lengths: 1
fixed, bad lengths:   0
$ ./l12_table vulnerable 2>&1 | grep -E 'ERROR|WRITE|located|SUMMARY'
==92513==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x6020000000d8 at pc 0x000104750cb0 ...
WRITE of size 1 at 0x6020000000d8 thread T0
0x6020000000d8 is located 0 bytes after 8-byte region [0x6020000000d0,0x6020000000d8)
allocated by thread T0 here:
SUMMARY: AddressSanitizer: heap-buffer-overflow l12_table.c:12 in build_vulnerable
```
*Real output on macOS. AddressSanitizer (a compiler tool that puts poisoned guard bytes around allocations) catches the first write past the 8-byte table.*

**Animation: Filling an 8-slot table with valid and over-subscribed lengths**
1. The table has 8 slots (3 index bits) and the heap allocation right after it belongs to something else.
2. Valid lengths 1, 2, 3, 3: symbol 0 fills 4 slots, symbol 1 two, symbols 2 and 3 one each. Exactly 8: the Kraft sum is 1.
3. Over-subscribed lengths 1, 1, 2, 2 need 4 + 4 + 2 + 2 = 12 slots. The vulnerable builder fills slots 0 to 7 with the first two symbols...
4. ...then keeps writing: symbols 2 and 3 land in the neighbouring allocation. Validity is only checked after the loop, too late.
5. The fixed builder counts first (12 is not 8), rejects the input, and never writes. Valid input still decodes exactly as before.

**What happened.** Apple's Security Engineering and Architecture team (SEAR) and Citizen Lab reported the bug to Chrome on 6 September 2023. On 7 September Citizen Lab [published BLASTPASS](https://citizenlab.ca/2023/09/blastpass-nso-group-iphone-zero-click-zero-day-exploit-captured-in-the-wild/): a zero-click chain (no tap needed) delivering NSO Group's Pegasus spyware to an up-to-date iPhone (iOS 16.6) of someone at a Washington DC civil society organisation, through PassKit (Apple Wallet pass) attachments containing malicious images sent over iMessage. Apple's [iOS 16.6.1](https://support.apple.com/en-us/106361) the same day fixed CVE-2023-41064, a buffer overflow in its image framework ImageIO, and Citizen Lab said Lockdown Mode (Apple's optional hardened mode for people at high risk) blocked the attack. Apple's advisory does not mention libwebp; the shared reporters and timing led many to link the two CVEs, but Apple has not confirmed it.

[Chrome 116.0.5845.187](https://chromereleases.googleblog.com/2023/09/stable-channel-update-for-desktop_11.html) followed on 11 September, rating CVE-2023-4863 Critical with an exploit in the wild. Mozilla fixed Firefox and Thunderbird on 12 September ([MFSA 2023-40](https://www.mozilla.org/en-US/security/advisories/mfsa2023-40/)), noting the bug had also been tracked as CVE-2023-5129.

> **key:** A bug in a shared parsing library is a supply-chain event. Inventory where the library is linked (browsers, Electron apps, image tools, mobile apps), not just which browser version users run. CISA's catalog entry for this CVE says it "can affect applications that use the WebP Codec".

**Quiz:** In the toy and in libwebp's fix, why validate the whole code before building the table instead of adding a bounds check on each write?
A. Bounds checks are not allowed in C
B. The table size is unknown
C. It rejects invalid codes before any write, and once a code is known valid the table can be sized for it, so valid streams still decode with the build loop unchanged
D. Validation makes the image smaller

*Answer:* C. It rejects invalid codes before any write, and once a code is known valid the table can be sized for it, so valid streams still decode with the build loop unchanged. A per-write bounds check would also be memory-safe. The libwebp fix runs the builder first to check validity and, if a valid code needs a bigger table, allocates more memory before filling it, so valid (even unbalanced) streams still decode. The key error in the vulnerable code was writing before knowing the input was valid.

**Quiz:** A decoder with a 3-bit (8-slot) table receives code lengths 1, 2, 2, 3. How many slots would building the table need, and what does that say about the input?
A. 9: over-subscribed, so the input is invalid and an unchecked builder writes one slot past the table
B. 8: a complete, valid code
C. 7: incomplete but harmless
D. 12: twice the table

*Answer:* A. 9: over-subscribed, so the input is invalid and an unchecked builder writes one slot past the table. Length 1 fills 4 slots, each length 2 fills 2, length 3 fills 1: 4 + 2 + 2 + 1 = 9. The Kraft sum is 1/2 + 1/4 + 1/4 + 1/8 = 9/8, more than 1, so no valid prefix code has these lengths. A builder that writes before validating overflows by one slot.

## Lesson 13: The patch gap: from upstream fix to every Chromium in every app

Plain idea: a security fix is also a map to the bug. Once a fix is public, anyone can read it, work out what it repairs and attack users who have not installed it yet. The time between a fix becoming visible and reaching users is the window for **n-day** exploitation, and it is longest for the products furthest downstream.

Tiny example: Chromium is open source, so a fix lands in a public repository. Chrome Stable users get it at the next Stable update. An Electron app gets it when Electron ships a release *and* the app's vendor ships an update built on it *and* each user installs that.

Amy Ressler of the Chrome Security Team explained the Chrome side in [August 2023](https://security.googleblog.com/2023/08/an-update-on-chrome-security-updates.html). Chromium fixes land in the public source repository and are discoverable; the time between a patch landing and shipping in a Stable update is the **patch gap**. Chrome ships a new milestone every four weeks with Stable updates in between. Before Chrome 77 the patch gap averaged 35 days; moving to two-weekly Stable updates cut it to around 15 days; from Chrome 116 Stable updates became weekly, shipping fixes 3.5 days sooner on average. Chrome treats all Critical and High bugs as if they will be exploited.

Chrome Releases posts also note that access to bug details "may be kept restricted until a majority of users are updated", and kept restricted if the bug is in a third-party library other projects depend on but have not yet fixed. The fix itself, though, is public from the moment it lands.

**Animation: CVE-2023-4863 from report to downstream releases (day 0 = 6 Sep 2023)**
1. Day 0: Apple SEAR and Citizen Lab report the bug to Chrome. Day 1: the libwebp fix is committed and Apple ships iOS 16.6.1 for its own ImageIO bug, CVE-2023-41064.
2. Day 5: Chrome 116.0.5845.187. Day 6: Firefox 117.0.1 and Electron 26.2.1, which moved to the fixed Chromium build.
3. Day 7: libwebp tags 1.3.2, Electron backports the fix to 22, 24 and 25, and CISA adds the CVE to its catalog with a deadline on day 28.
4. Then the long tail: each app built on Electron or libwebp ships its own update, on its own schedule, and each user installs it. That window, not Chrome's, is where most n-day exposure lives.

**Electron and embedded WebViews.** **Electron** is a framework for building desktop apps from JavaScript, HTML and CSS: each app embeds its own copy of Chromium plus Node.js (the JavaScript runtime used outside browsers), so it carries its own browser engine and its own patch gap. Electron hardening is covered in **JavaScript and Node.js security**. Its [release timeline](https://www.electronjs.org/docs/latest/tutorial/electron-timelines) ships a major version every 8 weeks, targets even-numbered Chromium versions, and supports the latest three stable majors; the oldest gets only security fixes. Its release notes show fast work on both cases in this course: Electron 26.2.1 moved to the fixed Chromium on 12 September 2023, and 22.3.24, 24.8.3 and 25.8.1 backported the CVE-2023-4863 fix on 13 September; 35.1.2, 34.4.1 and 33.4.8 backported the CVE-2025-2783 fix on 27 March 2025. An app pinned to an unsupported Electron major gets neither.

On Android, the system WebView has been an [updatable component since Lollipop](https://chromium.googlesource.com/chromium/src/+/main/android_webview/docs/webview-providers.md), delivered as a separate package, so its fixes do not wait for a full OS update; recall from lesson 3 that it has no site isolation.

```
# CVE-2023-4863: days from the upstream fix (libwebp commit, 7 Sep 2023)
# to each downstream release, from the public advisories and release notes.
from datetime import date

upstream = date(2023, 9, 7)
releases = {
    "Chrome 116.0.5845.187": date(2023, 9, 11),
    "Firefox 117.0.1":       date(2023, 9, 12),
    "Electron 26.2.1":       date(2023, 9, 12),
    "libwebp 1.3.2 tag":     date(2023, 9, 13),
    "Electron 22.3.24":      date(2023, 9, 13),
}
for name, day in releases.items():
    print(f"{name:22} +{(day - upstream).days} days")

# Which installed builds still lack the fix? (synthetic inventory)
def ver(s):
    return tuple(int(p) for p in s.split("."))

FIXED_CHROMIUM = {116: "116.0.5845.187"}   # first fixed build per major
inventory = {"laptop-17 Chrome": "116.0.5845.179",
             "laptop-22 Chrome": "116.0.5845.188",
             "ChatApp (Electron 25)": "114.0.5735.289",
             "Kiosk (old WebView)": "112.0.5615.136"}
for host, v in inventory.items():
    major = ver(v)[0]
    fixed = FIXED_CHROMIUM.get(major)
    if fixed and ver(v) >= ver(fixed):
        status = "patched"
    elif fixed:
        status = f"VULNERABLE, update to {fixed}+"
    else:
        status = "no fixed build listed for this major: check the vendor"
    print(f"{host:23} Chromium {v:16} {status}")
```
*Computes days from the upstream fix to each release, then checks a synthetic inventory against the first fixed Chromium build.*

```
Chrome 116.0.5845.187  +4 days
Firefox 117.0.1        +5 days
Electron 26.2.1        +5 days
libwebp 1.3.2 tag      +6 days
Electron 22.3.24       +6 days
laptop-17 Chrome        Chromium 116.0.5845.179   VULNERABLE, update to 116.0.5845.187+
laptop-22 Chrome        Chromium 116.0.5845.188   patched
ChatApp (Electron 25)   Chromium 114.0.5735.289   no fixed build listed for this major: check the vendor
Kiosk (old WebView)     Chromium 112.0.5615.136   no fixed build listed for this major: check the vendor
```
*Output of python3 l13_gap.py.*

**Predict:** The inventory says ChatApp embeds Chromium 114.0.5735.289 from Electron 25. Electron 25.8.1 backported the libwebp fix. Is ChatApp vulnerable?

*Answer:* You cannot tell from the Chromium version. Electron backports security fixes into its supported majors without moving them to a newer Chromium major, so a patched Electron 25 still reports a Chromium 114 version string. The check must use the **Electron** version (25.8.1 or later is fixed) or the app vendor's advisory. This is why the script reports "check the vendor" instead of guessing, and why version-only scanners give false answers for embedded Chromium.

> **warn:** Misconception: "we run the latest Chrome, so we are patched." A typical laptop also runs several Electron apps (chat, editors, meeting clients), each with its own Chromium, plus WebViews inside mobile apps. Each has its own patch gap, and the attacker picks the slowest.

**Quiz:** Why does an open-source browser have an n-day problem that a closed-source one has less of?
A. Open-source browsers have more bugs
B. Security fixes land in a public repository before most users have the update, so the fix itself points attackers at the bug
C. Open-source code cannot be signed
D. Closed-source browsers never patch

*Answer:* B. Security fixes land in a public repository before most users have the update, so the fix itself points attackers at the bug. Chrome's team says exactly this: fixes are publicly discoverable once landed, and attackers can develop exploits for users who have not updated yet. Closed-source fixes can still be found by diffing patched binaries, but only once the update ships. Shorter release cycles shrink the window.

**Quiz:** Chrome's average patch gap went from about 35 days to about 15. What changed?
A. Bug bounties increased
B. Site isolation was enabled
C. Fixes stopped being public
D. Stable updates went from roughly one between milestones to every two weeks, starting with Chrome 77

*Answer:* D. Stable updates went from roughly one between milestones to every two weeks, starting with Chrome 77. The Chrome security blog attributes the drop to biweekly Stable updates from Chrome 77, with weekly updates from Chrome 116 cutting a further 3.5 days on average.

## Lesson 14: Defending a fleet: policies, extensions and detection

Plain idea: as a defender you cannot fix browser bugs, but you control four things: how fast fixes reach every browser and embedded copy, which hardening settings are forced on, which extensions get in, and what you watch for when a sandbox fails.

Tiny example: on one laptop, Chrome auto-updated yesterday, but a coupon extension with access to every site was installed last week, site isolation was switched off by a stale policy, and a chat app runs a two-year-old Electron. Each is a separate gap, and each is visible from management data you can collect.

**Policies that matter for this course** (Chrome's policies are documented in Chromium's [policy definitions](https://chromium.googlesource.com/chromium/src/+/main/components/policy/resources/templates/policy_definitions/Extensions/ExtensionInstallBlocklist.yaml)):

- **Site isolation**: `SitePerProcess` (all sites) or `IsolateOrigins` (a list). When a policy enables it, users cannot disable it. On Android the equivalents end in `Android`.
- **JIT**: `DefaultJavaScriptJitSetting` with per-site allow and block lists (lesson 10).
- **Extensions**: `ExtensionInstallBlocklist` set to `*` blocks all extensions by default; `ExtensionInstallAllowlist` then admits reviewed ones, and blocked extensions already installed are disabled.

**Extensions** (lesson 7 has the full model). Content scripts share the page's renderer, so Chrome's guidance on [staying secure](https://developer.chrome.com/docs/extensions/develop/security-privacy/stay-secure) says their messages "might have been crafted by an attacker", and the service worker must validate each one and its sender. The fleet risk is the update channel: a sold or phished publisher account ships new code to every install, and Manifest V3's ban on remotely hosted code is Web Store policy that the browser does not enforce. The allowlist is the control you own; `ExtensionSettings` (lesson 7) expresses it per extension, with host and permission blocks.

```
# Audit exported browser policies and extensions per device (synthetic).
fleet = {
    "dev-laptop-04": {"policies": {"SitePerProcess": True,
                                   "ExtensionInstallBlocklist": ["*"]},
                      "extensions": {"pwmanager": ["https://*/*"]}},
    "sales-laptop-11": {"policies": {"SitePerProcess": False},
                        "extensions": {"coupon-finder": ["<all_urls>"],
                                       "pwmanager": ["https://*/*"]}},
    "kiosk-02": {"policies": {"DefaultJavaScriptJitSetting": 2,
                              "ExtensionInstallBlocklist": ["*"]},
                 "extensions": {}},
}
ALLOWED = {"pwmanager"}           # reviewed extensions only

for host, d in fleet.items():
    p, findings = d["policies"], []
    if "*" not in p.get("ExtensionInstallBlocklist", []):
        findings.append("no deny-by-default extension policy")
    for ext, hosts in d["extensions"].items():
        if ext not in ALLOWED:
            findings.append(f"unreviewed extension {ext} on {hosts}")
    if p.get("SitePerProcess") is False:
        findings.append("site isolation switched off by policy")
    if p.get("DefaultJavaScriptJitSetting") == 2:
        findings.append("JIT blocked (hardened, slower)")
    print(host, "->", "; ".join(findings) or "baseline met")
```
*Audits a synthetic export of per-device policies and installed extensions against a baseline.*

```
dev-laptop-04 -> baseline met
sales-laptop-11 -> no deny-by-default extension policy; unreviewed extension coupon-finder on ['<all_urls>']; site isolation switched off by policy
kiosk-02 -> JIT blocked (hardened, slower)
```
*Output of python3 l14_fleet.py.*

**Animation: Defender controls around a browser fleet**
1. The fleet is every browser and every embedded Chromium: managed Chrome, Firefox, Electron apps, WebViews.
2. Prevent: an update pipeline that forces relaunch after security updates, and policies that keep site isolation on and limit JIT where speed is not needed.
3. Prevent: deny extensions by default and allow reviewed ones. An extension with broad host permissions is a trusted script on every site.
4. Detect: EDR process trees (a renderer or GPU process starting programs or loading odd DLLs) and crash telemetry (renderer kills and crash spikes on one site).
5. Respond: track vendor advisories and the CISA KEV catalog, map each CVE to every product that embeds the component, and push updates within the deadline.

**Detection signals that come from the internals in this course:**

- **Process ancestry.** Renderers, GPU and network processes do not start programs (lesson 2). A child process under any of them, or an unsigned DLL loaded into them, is high-signal. Remember Chrome's helpers are identified by `--type=` on the command line.
- **Version drift.** Inventory Chrome, Edge and other Chromium browsers, Firefox, and every Electron app with its *Electron* version (lesson 13). Compare against the first fixed version in each vendor advisory.
- **Crash patterns.** Hardening turns many failed exploitation attempts into renderer crashes (aborting bounds checks, bad-message kills, sandbox violations). Crash spikes tied to one site or one link in email deserve triage.
- **Delivery.** The two campaigns in this course with public delivery details used emailed links: one-time links (CVE-2021-30551) and personalised, short-lived invitations (CVE-2025-2783); BLASTPASS instead used iMessage attachments. Mail and proxy logs of who clicked what, and when, make it possible to scope an incident after an advisory lands.

**Response** follows the advisory: update every affected product, force a relaunch (an update does not protect a browser that keeps running the old binary), and for confirmed compromise treat the host as an endpoint incident, since a sandbox escape means code ran with the user's privileges.

> **key:** The defender's three questions for every browser CVE: which of our products embed this component, which versions contain the fix, and how many hosts are still running an older build right now (not just installed it)?

**Quiz:** Your EDR shows a Chromium helper process with `--type=gpu-process` loading a DLL from a user's temp folder. What is the best first reading?
A. Normal GPU driver behaviour
B. An extension update
C. Possible sandbox escape or injection into a privileged child; collect the DLL, the parent tree and the browser version, and check recent advisories
D. A Site Isolation process swap

*Answer:* C. Possible sandbox escape or injection into a privileged child; collect the DLL, the parent tree and the browser version, and check recent advisories. The GPU process is a known escape target and loads drivers from system locations, not from a temp folder. Treat it as possible compromise: preserve evidence, identify the browser build, and check whether a known in-the-wild CVE fits.

**Quiz:** An extension's service worker performs privileged actions when a content script sends `{action: 'export', site: ...}`. What should it do with that message?
A. Treat it as possibly attacker-crafted: validate the sender and the request against what that tab is allowed to do
B. Trust it, because content scripts run in an isolated world
C. Forward it to the page
D. Evaluate it with eval

*Answer:* A. Treat it as possibly attacker-crafted: validate the sender and the request against what that tab is allowed to do. Chrome's guidance: content scripts are the most exposed part of an extension and their messages may be crafted by an attacker. It is the same rule as Mojo in lesson 5, one layer up.

## Lesson 15: Who finds browser bugs: bounties, in-the-wild 0-days and practice

Plain idea: browser bugs are found by three groups with different incentives. Vendor teams and their fuzzers find many internally (Chrome Releases posts credit "internal audits, fuzzing and other initiatives"); outside researchers report them for bug bounties; and attackers (often commercial spyware vendors) find or buy them to use as 0-days. Defenders mostly learn about the third group from advisories saying "an exploit exists in the wild".

Tiny example: Chrome's 2024 bounty programme received 337 valid security bug reports and paid 137 outside researchers. Separately, Chrome Releases posts mark individual fixes with "Google is aware that an exploit for CVE-... exists in the wild". Those are the ones attackers found first, and each went through the same process you have seen: report, fix, Stable update, and a race against the patch gap.

**Bounty economics.** Google's [2024 review](https://blog.google/security/vulnerability-reward-program-2024-in/) of its Vulnerability Reward Program (VRP) reports, for Chrome: 337 reports of unique, valid security bugs; 137 researchers rewarded; USD 3.4 million paid. The top Chrome award, USD 100,115, was for a MiraclePtr bypass. Chrome restructured rewards that year to push research toward the deepest targets: up to USD 250,000 for demonstrating code execution in the browser or another non-sandboxed process, the MiraclePtr Bypass Reward raised to USD 250,128, and the first V8 Sandbox Bypass rewards. The rules live in the [Chrome VRP rules](https://bughunters.google.com/about/rules/chrome-friends/5745167867576320/chrome-vulnerability-reward-program-rules).

Read the structure as a defender: the highest rewards go to breaking the containment layers (sandbox, MiraclePtr, V8 sandbox), because those layers are what turn a renderer bug into "only" High.

**Animation: Chrome VRP reward reference points, 2024 (USD thousands)**
1. The single largest Chrome award paid in 2024: a MiraclePtr bypass.
2. The ceiling for showing code execution outside the sandbox, in the browser or another non-sandboxed process.
3. The MiraclePtr Bypass Reward after 2024's restructuring. Breaking a containment layer is paid like breaking the sandbox.

**Two more in-the-wild cases, at advisory level.**

- **CVE-2019-5786** (March 2019): a use-after-free in [FileReader](https://developer.mozilla.org/en-US/docs/Web/API/FileReader), the web API that lets a page read the contents of files and blobs, reported by Clement Lecigne of TAG on 27 February and fixed in [Chrome 72.0.3626.121](https://chromereleases.googleblog.com/2019/03/stable-channel-update-for-desktop.html) on 1 March. Google's [disclosure post](https://security.googleblog.com/2019/03/disclosing-vulnerabilities-to-protect.html) says it was exploited together with a Windows bug: a NULL pointer dereference in the `win32k.sys` kernel driver, a privilege escalation usable as a sandbox escape, which Google believed exploitable only on Windows 7 because of mitigations in newer Windows.

- **CVE-2024-4671** (May 2024): a use-after-free in Chrome's Visuals component, reported anonymously on 7 May and fixed two days later in [Chrome 124.0.6367.201/.202](https://chromereleases.googleblog.com/2024/05/stable-channel-update-for-desktop_9.html), with Google aware of an in-the-wild exploit. Few details are public; CISA's catalog describes heap corruption via a crafted HTML page affecting multiple Chromium-based browsers.

TAG counted [33 in-the-wild 0-days disclosed in the first half of 2021](https://blog.google/threat-analysis-group/how-we-protect-users-0-day-attacks/) across all products, 11 more than in all of 2020.

```
# Remediation windows CISA gave US federal agencies (KEV catalog JSON).
import json
from datetime import date

kev = json.load(open("known_exploited_vulnerabilities.json"))
wanted = ["CVE-2023-4863", "CVE-2024-4671", "CVE-2025-2783"]
for v in kev["vulnerabilities"]:
    if v["cveID"] in wanted:
        added = date.fromisoformat(v["dateAdded"])
        due = date.fromisoformat(v["dueDate"])
        print(f'{v["cveID"]}  added {added}  due {due}  '
              f'({(due - added).days} days)  {v["vulnerabilityName"]}')
```
*Reads CISA's Known Exploited Vulnerabilities catalog (the public JSON feed) and prints the remediation window for three browser CVEs from this course.*

```
CVE-2025-2783  added 2025-03-27  due 2025-04-17  (21 days)  Google Chromium Mojo Sandbox Escape Vulnerability
CVE-2024-4671  added 2024-05-13  due 2024-06-03  (21 days)  Google Chromium Visuals Use-After-Free Vulnerability
CVE-2023-4863  added 2023-09-13  due 2023-10-04  (21 days)  Google Chromium WebP Heap-Based Buffer Overflow Vulnerability
```
*Output of python3 l15_kev.py on the catalog downloaded in November 2026.*

**Where to practise, legally.** Only test software you own or have written permission to test; anything else can be a crime under laws such as the US Computer Fraud and Abuse Act and the UK Computer Misuse Act.

- **Your own browser**: open `chrome://process-internals` to see the Site Isolation mode and how frames map to processes, and match your OS process list to the `--type=` switches from lesson 2.
- **Read advisories weekly**: follow [Chrome Releases](https://chromereleases.googleblog.com/) and [Mozilla security advisories](https://www.mozilla.org/en-US/security/advisories/), and run this course's version checker against your own machines and Electron apps.
- **Memory bugs hands-on**: [pwn.college](https://pwn.college/) and [CyLab Security Academy](https://cylabacademy.org/) teach memory-corruption bugs and mitigations in provided labs.
- **Reading code**: Chromium's [Rule of 2](https://chromium.googlesource.com/chromium/src/+/main/docs/security/rule-of-2.md) and [Mojo security guidance](https://chromium.googlesource.com/chromium/src/+/main/docs/security/mojo.md) are short; review an open-source IPC handler against them as an exercise.

- **Reporting**: if you do find a browser bug, report it through the vendor's programme (the Chrome VRP rules above, or Mozilla's bug bounty) rather than publishing it.

> **key:** Across every case in this course the pattern is the same: one bug class (type confusion, use-after-free, a stale check, a trusted value from a less privileged process), one boundary it crossed, and one fix that either corrects the logic or moves the boundary. Defenders win the n-day race by knowing which of their products sit behind which boundary.

**Quiz:** Why does Chrome pay as much for a MiraclePtr bypass as for code execution outside the sandbox?
A. MiraclePtr bugs are easier to find
B. A bypass would make a whole class of contained bugs exploitable again, so Chrome prices it like the outcome the layer prevents
C. MiraclePtr runs in the kernel
D. It is a typo in the reward table

*Answer:* B. A bypass would make a whole class of contained bugs exploitable again, so Chrome prices it like the outcome the layer prevents. MiraclePtr turns many browser-process use-after-frees into unexploitable bugs. A bypass would undo that for a whole class, which is why Google says it restructured rewards in 2024 to encourage this deeper research.

**Quiz:** CISA added CVE-2023-4863, CVE-2024-4671 and CVE-2025-2783 to its KEV catalog. How long did US federal agencies get to remediate each, per the catalog data?
A. 7 days
B. 14 days
C. 60 days
D. 21 days

*Answer:* D. 21 days. The script's output shows dateAdded and dueDate 21 days apart for all three. Chromium's own target for in-the-wild bugs is 7 days or less; its 60-day target is for High bugs without exploitation evidence.

## Sources

- [Chromium: Multi-process architecture](https://www.chromium.org/developers/design-documents/multi-process-architecture/)
- [Chromium: Process model and site isolation](https://chromium.googlesource.com/chromium/src/+/main/docs/process_model_and_site_isolation.md)
- [Chromium: Site Isolation](https://www.chromium.org/Home/chromium-security/site-isolation/)
- [Reis, Moshchuk, Oskov: Site Isolation (USENIX Security 2019)](https://www.usenix.org/conference/usenixsecurity19/presentation/reis)
- [Mozilla: Project Fission (site isolation in Firefox)](https://wiki.mozilla.org/Project_Fission)
- [Firefox source docs: Process model](https://firefox-source-docs.mozilla.org/dom/ipc/process_model.html)
- [WebKit docs: WebKit2 multi-process architecture](https://docs.webkit.org/Deep%20Dive/Architecture/WebKit2.html)
- [Chromium: Mojo security guidance](https://chromium.googlesource.com/chromium/src/+/main/docs/security/mojo.md)
- [Chromium: Security tips for IPC](https://www.chromium.org/Home/chromium-security/education/security-tips-for-ipc/)
- [Chromium: The Rule of 2](https://chromium.googlesource.com/chromium/src/+/main/docs/security/rule-of-2.md)
- [Chromium: Memory safety](https://www.chromium.org/Home/chromium-security/memory-safety/)
- [Chromium: Security severity guidelines](https://chromium.googlesource.com/chromium/src/+/main/docs/security/severity-guidelines.md)
- [V8 blog: The V8 Sandbox (Gross, 2024)](https://v8.dev/blog/sandbox)
- [V8 blog: Pointer compression in V8 (2020)](https://v8.dev/blog/pointer-compression)
- [V8 blog: A year with Spectre (Titzer, Sevcik, 2019)](https://v8.dev/blog/spectre)
- [Narayan et al.: Retrofitting Fine Grain Isolation in the Firefox Renderer (RLBox, USENIX Security 2020)](https://www.usenix.org/conference/usenixsecurity20/presentation/narayan)
- [Chrome for Developers: Memory safety for web fonts (2025)](https://developer.chrome.com/blog/memory-safety-fonts)
- [Chrome Releases: Stable update fixing CVE-2023-4863 (11 Sep 2023)](https://chromereleases.googleblog.com/2023/09/stable-channel-update-for-desktop_11.html)
- [libwebp: Fix OOB write in BuildHuffmanTable](https://chromium.googlesource.com/webm/libwebp/+/902bc9190331343b2017211debcec8d2ab87e17a)
- [Citizen Lab: BLASTPASS (2023)](https://citizenlab.ca/2023/09/blastpass-nso-group-iphone-zero-click-zero-day-exploit-captured-in-the-wild/)
- [Kaspersky: Operation ForumTroll, Chrome zero-day exploit chain (March 2025)](https://securelist.com/operation-forumtroll/115989/)
- [Mozilla: MFSA 2025-19, CVE-2025-2857](https://www.mozilla.org/en-US/security/advisories/mfsa2025-19/)
- [Google Security Blog: Chrome security updates and the patch gap (2023)](https://security.googleblog.com/2023/08/an-update-on-chrome-security-updates.html)
- [Electron: Release timelines and support](https://www.electronjs.org/docs/latest/tutorial/electron-timelines)
