# Open source licenses, CLAs and the DCO

What makes a license open source, what licenses permit and require, when copyleft obliges you to share source, which licenses combine, how relicensing works, CLAs and the DCO sign-off, and license compliance.

Open source · Foundation · 8 lessons · about 100 minutes · https://devdump.katkode.com/courses/oss-licenses-cla-dco

Why it matters: CLAs and DCO sign-off are part of a project's contribution rules.

Prerequisites: [Contribution norms: CONTRIBUTING, issues, conduct, governance, email](https://devdump.katkode.com/courses/oss-contribution-norms.md)

## What you will learn

- Explain why code without a license cannot be reused, and list what MIT and Apache-2.0 require on redistribution
- Test a license against the Open Source Definition and tell open source from source-available licenses such as BSL and ELv2
- Predict when GPL, LGPL and AGPL obligations trigger, including static versus dynamic linking of an LGPL library
- Decide whether code under one license can be combined into a project under another, and explain why GPLv2 and GPLv3 conflict
- Explain inbound=outbound, CLAs and copyright assignment, and who can relicense a project
- Explain what each DCO clause certifies, and fix a failing DCO or CLA check on a pull request
- Inventory dependencies, evaluate SPDX expressions against a policy and write the required notices

## Lesson 1: No license means no permission: what a license grants

Code is a creative work, so it is under **exclusive copyright** the moment it is written. Without a license, nobody else can copy, distribute or modify it without risking a takedown or a lawsuit ([choosealicense.com, a license guide maintained by GitHub: No License](https://choosealicense.com/no-permission/)). Publishing a public repository on GitHub only grants what GitHub's terms say: others may view and fork it there.

An **open source license** is the copyright holder's written permission to use, copy, modify and redistribute the code, given to everyone, usually with conditions attached.

**Predict:** You find a useful public GitHub repository with no LICENSE file. Can your company copy one of its functions into a product it ships?

*Answer:* **No.** No license means the default applies: all rights reserved. The GitHub terms let people view and fork the repository on GitHub, which is not permission to ship the code elsewhere. The fix is to ask the author to add a license (choosealicense even shows how to suggest one politely), or to write your own code.

Every license can be read as three lists, which is how choosealicense.com presents them:

- **Permissions**: what you may do (commercial use, distribution, modification, private use, sometimes patent use).
- **Conditions**: what you must do *if* you exercise a permission, such as keep the copyright notice.
- **Limitations**: what the license does not give you (no warranty, no liability, sometimes no trademark rights).

The conditions are where licenses differ most, so count them first.

The chart below compares six licenses by their short names. **MIT** is named after the Massachusetts Institute of Technology, where it was first used. **Apache-2.0** is the Apache License, version 2.0, written by the Apache Software Foundation (ASF). **MPL-2.0** is the Mozilla Public License. The last three come from the Free Software Foundation (FSF): **GPL-3.0**, **LGPL-3.0** and **AGPL-3.0** are version 3 of the GNU General Public License, the GNU Lesser General Public License and the GNU Affero General Public License. GNU (a recursive acronym for "GNU's Not Unix") is the free operating system project Richard Stallman announced in 1983; Stallman founded the FSF in 1985 to support it, and the GPL was written for its software.

They fall into two families. **Permissive** licenses ask little more than keeping the notices. **Copyleft** licenses (a play on the word copyright) also require that people you pass the code on to get it under the same license, with its source.

**Animation: Conditions listed per license on choosealicense.com**
1. Count of conditions each license page lists. MIT has one: keep the license and copyright notice. Apache-2.0 adds 'state changes' (mark files you modified).
2. Permissive licenses (MIT, Apache-2.0) stop at notices. Choosealicense says works using them 'may be distributed under different terms and without source code'.
3. Copyleft licenses add 'disclose source' and 'same license'. MPL-2.0 scopes that to files, LGPL-3.0 to the library, GPL-3.0 to the whole work, and AGPL-3.0 adds network use. The copyleft lesson covers when these trigger.

**MIT** is a few sentences: permission to "use, copy, modify, merge, publish, distribute, sublicense, and/or sell" the software, on one condition: "The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software." The rest is a warranty disclaimer.

**Apache-2.0** section 4 asks four things when you redistribute: (a) give recipients a copy of the license, (b) make modified files carry prominent notices that you changed them, (c) keep the copyright, patent, trademark and attribution notices, and (d) pass on the attribution notices from a `NOTICE` file if the project has one. You may license your own modifications, or the larger work as a whole, under different terms.

Apache-2.0 also has an **express patent grant** (section 3). A patent protects an invention, such as a method a program carries out, separately from the copyright in the code's text, so a copyright license alone does not clearly cover it; express means the license states the patent grant outright instead of leaving it to be implied. Each contributor licenses any of their patents that their contribution necessarily infringes. If you sue anyone claiming the Work infringes a patent, the patent licenses you received for that Work terminate on the day you file. MIT has no such clause, which is why the FSF recommends Apache-2.0 over other permissive licenses for substantial programs.

> **warn:** Public is not the same as open source. Code you can read on GitHub with no license file is all rights reserved, and so is a snippet whose license you never checked.

> **key:** A license is permission plus conditions. The conditions only apply when you do the thing they attach to, which for most licenses means distributing the code.

**Quiz:** You modify two files of an Apache-2.0 library and ship it inside a closed-source desktop app. Which of these does Apache-2.0 require?
A. Publish the source of your app, since it contains Apache code
B. Nothing, because Apache-2.0 has no conditions on binaries
C. Include the license, mark the two files as changed, keep the existing notices and the NOTICE attributions
D. Get written permission from the Apache Software Foundation

*Answer:* C. Include the license, mark the two files as changed, keep the existing notices and the NOTICE attributions. Section 4 lists exactly these conditions. Apache-2.0 is permissive: section 4 lets you put the larger work under your own terms, and nothing requires releasing source. The conditions do apply to binaries too: recipients must get a copy of the license.

**Quiz:** Your company uses an Apache-2.0 library and later files a patent suit claiming that library infringes one of its patents. What happens under section 3?
A. The patent licenses your company received for that library terminate as of the filing date
B. The copyright license terminates and you must stop using the code
C. Nothing, because Apache-2.0 only covers copyright
D. The library's contributors lose their own patents

*Answer:* A. The patent licenses your company received for that library terminate as of the filing date. Section 3 grants a patent license from each contributor, and it terminates for anyone who starts patent litigation alleging the Work infringes. The copyright license in section 2 is not what terminates.

## Lesson 2: What counts as open source: the OSD, four freedoms, source-available

Three repositories all show their code on GitHub. One has an MIT license, one has the Business Source License, and one has no license file. All three are *public*, but only the first is **open source**. The term has a written definition, and a license either meets it or does not.

The definition is the **Open Source Definition (OSD)**, kept by the Open Source Initiative (OSI), the nonprofit that reviews and approves open source licenses. It opens bluntly: "Open source doesn't just mean access to the source code."

The OSD (version 1.9) has ten criteria a license must meet. The five that rule out most licenses in practice:

- **1 Free redistribution**: the license may not stop anyone from selling or giving the software away, and may not demand a royalty for that.
- **2 Source code**: source must be included or easy to get, in "the preferred form in which a programmer would modify the program", not obfuscated.
- **3 Derived works**: modifications must be allowed and may be distributed under the same terms.
- **5 No discrimination against persons or groups.**
- **6 No discrimination against fields of endeavor**: "it may not restrict the program from being used in a business, or from being used for genetic research."

The others cover patch-only modification (4), the license applying to everyone downstream without extra paperwork (7), not being tied to one product (8), not restricting other software on the same medium (9) and technology neutrality (10). The OSD was derived from the Debian Free Software Guidelines.

The Free Software Foundation (FSF), whose GPL you met in the last lesson, uses a different test with the same core. Its guide to GPLv3 lists "four freedoms that every user should have: the freedom to use the software for any purpose, the freedom to change the software to suit your needs, the freedom to share the software with your friends and neighbors, and the freedom to share the changes you make."

The FSF calls software with these freedoms **free software**: free as in freedom, not price: free software may be sold. The two groups differ in philosophy, but both put use for any purpose, changing the code and sharing it at the centre. A license that forbids a kind of use fails both.

**Animation: Six license situations against four OSD criteria (1 = meets it)**
1. Permissive licenses grant redistribution, source and derived works with no limit on who uses them or for what. All three rows are on the OSI's approved list.
2. No license file means no grant at all: copyright's default, all rights reserved, so no criterion is met even though the code is visible.
3. BSL 1.1 lets you copy, modify and redistribute, but only for non-production use unless the licensor adds a grant. Restricting production use fails criterion 6.
4. Elastic License 2.0 forbids offering the software to others as a managed service. The OSI said of Elastic's 2021 relicensing that its stated aim, restricting cloud providers from offering its software as a service, violates criterion 6.
5. Simplified: four of the ten criteria, and one cell can sink a license. Source-available licenses usually pass 1 to 3 and fail on use, which is why they look open at first glance.

Licenses that publish the code but limit its use are called **source-available**. The most common ones:

- **Business Source License 1.1 (BSL or BUSL)**, written by MariaDB. It grants the right to "copy, modify, create derivative works, redistribute, and make non-production use". The licensor may add an **Additional Use Grant** allowing some production use. On the **Change Date**, or the fourth anniversary of a version's first public release if that comes first, that version switches to a named **Change License**, which must be GPL-compatible. MariaDB's own notice says: "The Business Source License ... is not an Open Source license."
- **Elastic License 2.0 (ELv2)** allows use, copying, distribution and derived works with three limits: no providing the software to others as a managed service, no circumventing license keys, no removing notices.

- **Server Side Public License (SSPL)**, written by MongoDB, is GPLv3 with a new section 13: anyone offering the program as a service must release the "Service Source Code", which includes management, monitoring, backup, storage and hosting software. The OSI says SSPL was submitted for approval and withdrawn "when it became clear that the license would not be approved."
- **Non-commercial clauses** fail too. The FSF calls the Commons Clause nonfree because "it forbids selling copies of the program, and even running the program as part of implementing any commercial service", which is OSD criteria 1 and 6 at once.

**Predict:** A database is released under BSL 1.1 with Additional Use Grant "None" and Change License Apache-2.0. Version 3.0 is first published in March 2026 with a Change Date of March 2031. Can your company run version 3.0 in production now, and what changes later?

*Answer:* **Not now.** With no Additional Use Grant, the BSL only allows non-production use, so production needs a commercial license from the licensor.

The switch happens on the Change Date **or** the fourth anniversary of first publication, whichever comes first: March 2030, not 2031. From then, version 3.0 is under Apache-2.0 and open source. Each later version has its own date, so version 3.1 stays under BSL for its own four years.

A few permissive licenses the earlier chart skipped, so you recognise them in a LICENSE file:

- **BSD-2-Clause** keeps notices in source and binary copies. **BSD-3-Clause** adds a third clause: you may not use the names of the copyright holder or contributors "to endorse or promote products derived from this software without specific prior written permission." The FSF lists it as permissive and compatible with the GPL.
- **ISC**: choosealicense calls it "functionally equivalent to the BSD 2-Clause and MIT licenses"; the FSF lists it as free and GPL-compatible.
- **Unlicense** and **CC0** are public domain dedications: the author gives up copyright, with a fallback permissive license where that is not legally possible. The FSF lists both as GPL-compatible.

**Creative Commons (CC)** licenses are made for creative works such as text, images and music. [Creative Commons itself](https://creativecommons.org/faq/) recommends against using them for software: they have no terms about distributing source code, they do not address patents, and they are "not compatible with the major software licenses." The exception is CC0, which CC says is "acceptable for software"; CC BY-SA 4.0 is also one-way compatible with GPLv3. CC licenses are fine for documentation and for separate art such as game music.

> **warn:** Source-available is not open source. A license can publish every line of code and allow changes, and still fail the OSD by limiting who may use it or for what. Read the license, not the word "open" on the project's website: the same goes for AI model weights, whose licenses (such as Meta's Llama license) restrict use, so the OSI says they are not open source.

> **tip:** This course teaches how licenses work so you can read them and ask good questions. It is not legal advice: for a real decision about shipping a product or changing a license, ask the project's maintainers or a lawyer.

> **key:** Open source means the license passes the OSD: anyone may use the code for any purpose, read and change it, and share it and their changes. BSL, ELv2, SSPL and non-commercial licenses limit use, so they are source-available.

**Quiz:** A new license allows use, modification and redistribution, but forbids using the software for military purposes. Which OSD criterion does it fail?
A. Criterion 2, because the source must be shipped with every binary
B. None, because it allows modification and redistribution
C. Criterion 3, because derived works cannot be military
D. Criterion 6: it restricts use in a field of endeavor

*Answer:* D. Criterion 6: it restricts use in a field of endeavor. The OSD's sixth criterion forbids restricting "a specific field of endeavor", with business and genetic research as examples. Granting the other rights does not rescue it: one failed criterion is enough.

**Quiz:** Which of these is open source in the OSD sense?
A. A project under the Unlicense
B. A project under BSL 1.1 with no Additional Use Grant
C. A project under Elastic License 2.0
D. A public GitHub repository with no license file

*Answer:* A. A project under the Unlicense. The Unlicense dedicates the work to the public domain with a permissive fallback and is on the OSI list. BSL and ELv2 restrict use, and no license file grants nothing.

## Lesson 3: Copyleft: when you must share source, and with whom

**Copyleft** licenses let you do everything a permissive license does, on one bigger condition: when you pass the software on, you pass on the same freedoms, including the source code. GPLv3 (version 3 of the GPL, written GPL-3.0 in the charts) section 5(c) says you must "license the entire work, as a whole, under this License to anyone who comes into possession of a copy."

The key word is **convey**. GPLv3 defines it as "any kind of propagation that enables other parties to make or receive copies" and adds: "Mere interaction with a user through a computer network, with no transfer of a copy, is not conveying."

So the obligations hang on what you do with the code:

- **Use and modify privately** (one person or a whole company in-house): not conveying, so no obligation. The FSF's GPL FAQ says an organization "can make a modified version and use it internally without ever releasing it outside the organization."
- **Ship a binary** (app download, device firmware): conveying. Section 6 requires the machine-readable *Corresponding Source* (GPLv3 section 1: all the source code needed to build, install and run that binary and to modify it, including the scripts that control those steps) alongside, or a written offer, or access from the same place; GPLv2, still the Linux kernel's license, has the same core duty, with a written offer valid for at least three years.
- **Run it as a service**: not conveying under the GPL. The AGPL closes this gap in section 13: if you *modify* the program, users who interact with it remotely must be offered your version's source.

**Animation: Must you provide source? (1 = yes)**
1. Using or modifying code privately triggers no source duty under MIT, Apache-2.0 or GPL-3.0, since nothing is conveyed. AGPL-3.0 is an edge case: section 13 covers all remote users of a modified version, which can include staff.
2. Shipping a binary is conveying. MIT and Apache-2.0 need only notices; GPL-3.0 and AGPL-3.0 need the Corresponding Source for recipients (GPLv3 section 6).
3. A web service conveys no copy, so GPL-3.0 adds no duty. AGPL-3.0 section 13 does, for a modified version: remote users must be offered its source.
4. Simplified: rules encoded from the license texts. Real cases also hinge on what counts as one combined work, covered next.

Who receives the source? Only the people you convey to, not the whole world, though you may not stop them from sharing it further. The GPL FAQ: "if you release the modified version to the public in some way, the GPL requires you to make the modified source code available to the program's users." Copyleft also does not forbid selling: choosealicense lists commercial use as a permission of GPL-3.0.

What does the "whole work" include? GPLv3 separates a combined program from an **aggregate**: separate, independent works placed on the same medium. Including a GPL program in an aggregate "does not cause this License to apply to the other parts."

The line between two programs and one program with two parts is ultimately legal, but the FSF's stated view is concrete: modules in the same executable, or designed to run linked in a shared address space, are one program; pipes, sockets and command-line arguments normally connect separate programs.

**Animation: One combined work or two separate programs?**
1. Your code links a GPL-3.0 library into one executable. In the FSF's view that is one program, so shipping it means licensing the whole thing under GPL-3.0.
2. Instead, your code starts a separate GPL tool and talks to it over a pipe. Pipes and arguments normally connect two separate programs.
3. Shipping both side by side on one medium forms an aggregate: the tool keeps its GPL terms and your code keeps yours (GPLv3 section 5).
4. Simplified: the FSF criterion also weighs what data the parts exchange, and courts decide edge cases. Weak copyleft (LGPL, MPL) narrows the scope instead.

**Weak copyleft** narrows what "the work" means. LGPL-3.0: a larger work that uses the library through the library's interfaces may be distributed under different terms and without its own source, as long as users can still replace the library with a modified version (LGPL-3.0 section 4). MPL-2.0 is file-level: modified MPL files stay MPL and their source must be available, while files you add to a larger work may use other terms.

Worked example. A closed-source photo editor uses `libspell`, an [LGPL-3.0](https://raw.githubusercontent.com/spdx/license-list-data/main/text/LGPL-3.0-only.txt) library it does not modify. LGPL-3.0 calls the editor the **Application** and the shipped result the **Combined Work**. Section 4 lets you ship it under your own terms if those terms do not forbid modifying the library or reverse engineering to debug such changes, and if you:

- (a) say prominently that the library is used and is under the LGPL,
- (b) include copies of the GPL and the LGPL,
- (c) list the library's copyright notice if the app shows notices,
- (d) let users swap in a modified library, by route 0 or route 1,
- (e) for consumer devices, give the Installation Information GPLv3 section 6 would require.

Route 1 is **dynamic linking**: a shared library mechanism that uses a copy of the library on the user's system at run time and works with a modified, interface-compatible version. If you ship the `.so` or `.dll` yourself, you are conveying the library's object code, so its source must be offered too.

**Predict:** To ship one self-contained binary, the team switches to **static linking**: `libspell` is compiled into the editor's executable. Users can no longer drop in a new library file. What must the team now provide?

*Answer:* Route 0 of section 4(d): the **Minimal Corresponding Source** (the library's source, not the app's) plus the **Corresponding Application Code**, meaning the app's object code and/or source, "in a form suitable for ... the user to recombine or relink the Application with a modified version" of the library.

In practice: ship the editor's object files and link instructions with the library source. The editor's own source can stay closed, since object files are enough to relink. What is not allowed is a static binary with no way to relink; Go and Rust link their own packages statically by default, so an LGPL dependency there usually means this route.

**Predict:** A startup modifies an AGPL-3.0 database and offers it to customers as a hosted service; it never ships the code. Would anything change if the database were GPL-3.0 instead?

*Answer:* Yes. Under **GPL-3.0** nothing is owed: serving users over a network is not conveying. Under **AGPL-3.0** section 13, the modified version must "prominently offer all users interacting with it remotely" a way to get its Corresponding Source from a network server at no charge. That one clause is why some companies ban AGPL dependencies in hosted products.

> **warn:** Two common myths: copyleft does not make internal use public (only conveying triggers it), and it does not ban commercial use (you may charge for copies). What it controls is the terms you pass on, and courts enforce such terms: in 2008, in Jacobsen's case against Katzer, a US appeals court held that an open source license's conditions limit the permission, so ignoring them can be copyright infringement.

> **key:** Copyleft obligations trigger on conveying: giving someone a copy. AGPL is the exception that also counts remote network use of a modified version.

**Quiz:** A bank modifies a GPL-3.0 command-line tool and runs it on internal servers only. An employee asks for the modified source to publish on GitHub. What does the license require?
A. The bank must publish the source within a reasonable time
B. Nothing: in-house use is not conveying, so no source obligation arises
C. The bank must give the source to that employee only
D. The bank must switch to the AGPL

*Answer:* B. Nothing: in-house use is not conveying, so no source obligation arises. Using a program inside one organization is not conveying, and the GPL FAQ confirms an organization can use a modified version internally without releasing it. Obligations start only when copies go to others.

**Quiz:** Which change to a proprietary app is most likely to pull it under GPL-3.0 terms when shipped?
A. Calling a GPL-3.0 command-line tool through a pipe
B. Putting a GPL-3.0 tool on the same installer as a separate program
C. Statically linking a GPL-3.0 library into the app's executable
D. Reading a file format that a GPL-3.0 program also reads

*Answer:* C. Statically linking a GPL-3.0 library into the app's executable. Code in the same executable is one program in the FSF's view, and GPLv3 section 5(c) then covers the whole work. Pipes and aggregates keep programs separate, and a file format is not code you copied.

## Lesson 4: License compatibility: can these two pieces of code be combined?

When you copy code into your project, or link it into one program, you need to satisfy **both** licenses at once. The FSF's GPL FAQ defines it: two licenses are compatible if they permit combining the programs into a larger work; "if there is no way to satisfy both licenses at once, they are incompatible." Installing two programs side by side needs no compatibility, because nothing is combined.

Start small. Four project licenses, eight sources of code. For each pair ask: can the combined work be distributed as a whole under the project's license, with every piece's conditions still met? The rules come from the license texts and the two organizations that wrote them:

- MIT allows anything as long as the notice travels with it.
- Apache-2.0 section 4 lets a larger work use other terms. The FSF lists Apache-2.0 as compatible with GPLv3 but not GPLv2, citing patent termination and indemnification requirements; the ASF agrees the one-way direction. Indemnification is Apache-2.0 section 9: if you offer users a warranty or support for the code, you must agree to cover any liability or claims that brings on the original contributors.
- GPL code requires the whole to be GPL, and GPLv2 and GPLv3 are not compatible with each other. A GPL notice either names one version, written GPL-2.0-only, or says "version 2 of the License, or (at your option) any later version", written GPL-2.0-or-later, which lets the recipient choose.

**Animation: Can row code go into a work shipped under the column license?**
1. MIT and BSD-3-Clause code fit everywhere: every target can carry their notices. GPLv3 section 7(d) even allows BSD's no-endorsement clause as an additional term.
2. Apache-2.0 code fits MIT, Apache and GPL-3.0 projects, but not GPL-2.0-only: its patent termination and indemnification terms are further restrictions GPLv2 does not allow.
3. 0.5 means 'as separate files or a library that keep their own license'. MPL files stay MPL inside an MIT or Apache project; MPL section 3.3 lets them go under GPL 2.0 or later.
4. LGPL-3.0 fits a permissive project only as a replaceable library (section 4). It is GPLv3 plus permissions, so the FSF says it is not compatible with GPLv2 by itself.
5. GPL code only fits a project under that same GPL version (GPLv3 and AGPLv3 are the exception: section 13 of each lets them be combined). GPL-2.0-only and GPL-3.0-only code cannot be combined in either direction.
6. 'GPL-2.0-or-later' code lets the recipient pick v2 or v3, so it fits both GPL projects. That one clause is why many projects avoid 'only'.
7. Simplified: 1 assumes you also meet the source's own conditions (notices, NOTICE file), and MPL code marked 'Incompatible With Secondary Licenses' cannot use section 3.3. Read columns as 'what this project can accept'.

Read the matrix as a contributor: before you paste code from Stack Overflow (its posts are under CC BY-SA, so treat anything beyond a trivial line as copied code), a blog or another repository into a project, check its license against the project's column. The Linux kernel is a concrete case. Its licensing rules say the kernel is under "GPL-2.0" (version 2 only) with a syscall exception, and individual files may use other licenses only if they are compatible with GPL-2.0, such as GPL-2.0+ (the older spelling of GPL-2.0-or-later) or a dual license with a permissive one. The syscall exception is a note in the kernel's license: user programs that use the kernel through normal system calls are not derived works, so the GPL does not reach them. A dual-licensed file is offered under two licenses, and the recipient picks one.

Projects make licenses machine-readable with **SPDX identifiers** (SPDX stands for Software Package Data Exchange, a Linux Foundation standard for describing software and its licenses), short standard names from the SPDX License List such as `MIT`, `Apache-2.0` and `GPL-2.0-or-later`. The kernel requires one on the first possible comment line of each file:

- C source: `// SPDX-License-Identifier: GPL-2.0` (C headers use `/* SPDX-License-Identifier: GPL-2.0 */`)
- scripts (second line, after the shebang, the first line, which starts with a hash sign and an exclamation mark, or bang, and names the interpreter): `# SPDX-License-Identifier: GPL-2.0`

The kernel's `GPL-2.0` is the older SPDX spelling of `GPL-2.0-only`. A dual-licensed file joins two identifiers with `OR`, as in `MIT OR Apache-2.0`.

Why are [GPLv2](https://raw.githubusercontent.com/spdx/license-list-data/main/text/GPL-2.0-only.txt) and GPLv3 incompatible? Each one demands the whole combined work be licensed under *its own* terms (GPLv2 section 2(b), GPLv3 section 5(c)), and GPLv2 section 6 adds: "You may not impose any further restrictions." GPLv3, published in 2007, added terms GPLv2 does not have:

- an explicit **patent license** from every contributor (section 11), and loss of the license for anyone who sues over patents in the program (sections 10 and 8);
- **Installation Information** for consumer devices (section 6): the keys or steps needed to run modified software on the device. The FSF calls blocking that **tivoization**;
- a **cure period** (section 8): a first-time violator who fixes the problem within 30 days of notice gets their license back, where GPLv2 section 4 ended it at once;
- **additional terms** (section 7), such as requiring indemnification, which is how Apache-2.0 fits.

No license meets both texts at once, so the combination cannot be shipped.

**Predict:** A GPL-3.0 project wants to vendor (copy into its own repository) a 300-line helper licensed GPL-2.0-or-later. A second helper is GPL-2.0-only. Which ones can it take?

*Answer:* The **GPL-2.0-or-later** helper is fine: "or any later version" lets the project use it under GPLv3. The **GPL-2.0-only** helper is not: the combined work would have to be under GPLv2 alone and under GPLv3 alone at the same time, and GPLv3's extra terms (patent license, Installation Information) are further restrictions that GPLv2 section 6 forbids. Asking its authors to relicense is the only clean fix.

> **tip:** When you open a PR, the project's license is the column. Code you wrote yourself is fine; code you copied needs a row that is 1 in that column, with its notices kept.

> **key:** Compatibility is about combining code into one work. Permissive code flows into almost anything; copyleft code only flows into the same copyleft, and version clauses like 'only' and 'or later' decide which.

**Quiz:** You want to copy an Apache-2.0 function into a Linux kernel driver (GPL-2.0-only). Which is correct?
A. Allowed, Apache-2.0 is permissive so it fits any project
B. Allowed, if you keep the NOTICE file
C. Not allowed as is: the FSF does not consider Apache-2.0 compatible with GPLv2
D. Allowed, because the kernel has a syscall exception

*Answer:* C. Not allowed as is: the FSF does not consider Apache-2.0 compatible with GPLv2. Apache-2.0 is compatible with GPLv3 only. Its patent termination and indemnification terms are restrictions GPLv2 does not permit, so a GPL-2.0-only work cannot absorb it. The syscall exception concerns user programs calling the kernel, not code inside it.

**Quiz:** Which pair can be combined into one distributed program?
A. GPL-2.0-only code inside a GPL-3.0-only project
B. MIT code inside a GPL-2.0-only project
C. GPL-3.0 code inside an Apache-2.0 project that stays Apache-2.0
D. Apache-2.0 code inside a GPL-2.0-only project

*Answer:* B. MIT code inside a GPL-2.0-only project. MIT is GPL-compatible: its only condition is keeping the notice, which any GPL version allows. The other three either mix incompatible GPL versions, need the whole to become GPL, or add restrictions GPLv2 forbids.

**Quiz:** A GPL-2.0-only project wants to copy in a file from an MPL-2.0 library whose notice has no 'Incompatible With Secondary Licenses' line. Which is right?
A. Allowed: MPL-2.0 section 3.3 lets the file be distributed under GPL 2.0 as a Secondary License, while it also stays available under the MPL
B. Not allowed: MPL-2.0 is copyleft, and two copyleft licenses never mix
C. Allowed only if the whole project switches to MPL-2.0
D. Not allowed: only GPL-3.0 projects can take MPL code

*Answer:* A. Allowed: MPL-2.0 section 3.3 lets the file be distributed under GPL 2.0 as a Secondary License, while it also stays available under the MPL. MPL-2.0 names GPL 2.0, LGPL 2.1, AGPL 3.0 and later versions as Secondary Licenses. Unless the author opted out with the Exhibit B notice, a Larger Work combining MPL files with GPL code can be distributed under the GPL.

## Lesson 5: Inbound licensing: inbound=outbound and contributor agreements

So far we looked at **outbound** licensing: the terms a project gives its users. When you send a pull request, the reverse question appears. Under what terms does the project receive *your* code? That is **inbound** licensing, and a maintainer needs a clear answer before they can ship your change under the project's license.

The default answer is **inbound=outbound**: you contribute under the same license the project uses. Apache-2.0 writes this into section 5: unless you explicitly state otherwise, a contribution you intentionally submit "shall be under the terms and conditions of this License." GitHub's Terms of Service do the same for any repository with a license notice (section D.6), adding that a separate agreement such as a contributor license agreement supersedes it.

A **contributor license agreement (CLA)** is that separate agreement, signed once before your first contribution is accepted. The Apache ICLA (Individual Contributor License Agreement) and Google's Individual CLA share the same core:

1. A perpetual, worldwide, royalty-free, irrevocable **copyright license** (it never expires, costs nothing and cannot be withdrawn) to the project owner and to recipients of its software.
2. A **patent license** for your patent claims that your contribution necessarily infringes, terminated for anyone who sues claiming it infringes.
3. **Representations** (statements of fact you vouch for): you are legally entitled to grant this, and if your employer has rights to your work, it gave permission or signed a corporate CLA.

You keep ownership: both say you "reserve all right, title, and interest" in your contributions.

**Animation: Who grants what to whom when you contribute**
1. Outbound: the project licenses the software to users, say under Apache-2.0. This is the license you see in the LICENSE file.
2. Inbound=outbound: your PR is licensed to the project under that same license (Apache-2.0 section 5, GitHub terms D.6). No paperwork.
3. With a CLA you sign once, granting copyright and patent licenses to the owner and its recipients. You still own your code.
4. If your employer owns what you write, your representations depend on it: it must permit you or sign a corporate CLA (CCLA) naming who may contribute.

Projects differ in when they require it. The ASF: small contributions arrive under clause 5 of Apache-2.0, but project maintainers (including committers, contributors given write access to the repository) and contributors of large contributions must sign an ICLA, and a corporate CLA "does not remove the need for every developer to sign their own ICLA." Google: it checks every contribution and will not accept one without a CLA on file. Under a Google CCLA, your organization lists authorized contributors by email in a Google Group, so commit with that email (`git config user.email`) and add it to your GitHub account.

**Animation: First PR to a project that requires a CLA**
1. You open a pull request. The project's CLA check looks up the commit email against agreements on file.
2. No agreement matches, so the check fails and the PR cannot be accepted yet. The project will not accept it until the check passes.
3. You sign the individual CLA once (or your employer adds your email to its CCLA group).
4. On recheck the email now matches, the check passes, and normal review begins. Later PRs from the same email pass directly.

> **warn:** The most common CLA failure is an email mismatch: the commits use a personal or unregistered address while the agreement (or the employer's group) lists another. Either add that address to your account or your employer's group, or fix the author email and rewrite the commits.

> **key:** Outbound is what users get; inbound is what the project gets from you. Inbound=outbound needs no paperwork; a CLA is a one-time signed grant, often with an explicit patent license and a statement about your employer.

**Quiz:** Your employer signed Google's corporate CLA, yet the CLA check on your PR fails. What is the most likely cause?
A. Corporate CLAs only cover Google employees
B. Your commit email is not in the employer's authorized contributor group or not linked to your GitHub account
C. The project uses inbound=outbound, so CLAs are ignored
D. You must also assign copyright to Google

*Answer:* B. Your commit email is not in the employer's authorized contributor group or not linked to your GitHub account. Google maps contributions to a CCLA through the email addresses in the organization's group, and asks contributors to use that address in git and on GitHub. The CLA grants a license; you keep ownership.

**Quiz:** A one-line typo fix to an Apache project arrives from someone with no ICLA. Under what terms does the ASF receive it?
A. It cannot be accepted until an ICLA is signed
B. Under Apache-2.0 section 5, as small contributions are
C. Under no terms: the ASF must rewrite it
D. Under the contributor's employer's license

*Answer:* B. Under Apache-2.0 section 5, as small contributions are. The ASF states that small contributions are made under clause 5 of Apache-2.0; ICLAs are required from project maintainers, committers included, and for large contributions.

## Lesson 6: Relicensing: who can change a project's license, and why CLAs matter

A company runs a popular database under an open source license. Three hundred people have contributed. One day the company announces that the next version will be source-available. Is that allowed? It depends on one question from the last lesson: under what inbound terms did those 300 people contribute?

A license is permission from a **copyright holder**. Without a CLA or assignment, each contributor still holds the copyright in their own lines, and the project only received the license they contributed under. The Linux kernel's license note says the kernel is "copyrighted by me and others who actually wrote it" (Linus Torvalds) and that "the only valid version of the GPL as far as the kernel is concerned is _this_ particular version": version 2.

Three inbound models give three different answers:

- **Inbound=outbound with a copyleft license** (the kernel): shipping the whole under new terms needs every holder's permission, or rewriting their code. With thousands of authors that is practically impossible, so the kernel stays GPL-2.0-only.
- **Inbound=outbound with a permissive license**: anyone, the company included, may ship a larger work under other terms while keeping the notices (Apache-2.0 section 4 allows terms "for any such Derivative Works as a whole"). But the code already released stays under the permissive license for everyone.
- **A CLA with a sublicense grant**: the Apache ICLA, Google's CLA and the Redis CLA all grant a license to "reproduce, prepare derivative works of, publicly display, publicly perform, sublicense, and distribute" your contribution. To **sublicense** is to pass those rights on to others under terms the owner chooses, so the owner may ship your code under a different license.

A fourth model goes further. **Copyright assignment** transfers ownership itself. The FSF asks for it on FSF-copyrighted GNU packages and says why: "only the copyright holder or someone having assignment of the copyright can enforce the license", and with many authors, "successful enforcement depends on having the cooperation of all authors." So the FSF's stated reason is enforcing the GPL, not relicensing.

Compare this with the CLAs from the earlier lesson, which say you "reserve all right, title, and interest": you keep ownership and grant a broad license.

Two case studies, from the companies' own announcements:

- **HashiCorp** announced on 10 August 2023 that future releases of its products would move from MPL-2.0 to BSL 1.1, while APIs, SDKs and almost all libraries stayed MPL-2.0. Terraform 1.6.0 (October 2023) was the first BSL release. Its license allows production use except competing hosted or embedded offerings, with a Change Date four years after each version's release and Change License MPL 2.0. On 20 September 2023 the Linux Foundation [announced OpenTofu](https://www.linuxfoundation.org/press/announcing-opentofu), an open source alternative forked from the last MPL-licensed Terraform.
- **Redis** announced on 20 March 2024 that from Redis 7.4 it would be dual-licensed under RSALv2 and SSPLv1, no longer BSD-3-Clause. On 28 March 2024 the Linux Foundation [announced Valkey](https://www.linuxfoundation.org/press/linux-foundation-launches-open-source-valkey-community), continuing from Redis 7.2.4 under BSD-3-Clause. On 1 May 2025 Redis added AGPLv3 as a third option, starting with Redis 8.

**Animation: License changes and forks, months from January 2023**
1. Start of 2023: Terraform is MPL-2.0 and Redis is BSD-3-Clause. Both are open source, both run by one company.
2. From 1.6.0 (October 2023, month 9) Terraform is BSL 1.1. OpenTofu (September 2023) forks the last MPL code, which stays MPL for everyone.
3. March 2024 (month 14): Redis 7.4 onward is RSALv2 or SSPLv1. Valkey continues from 7.2.4, the latest BSD release then, within days.
4. May 2025 (month 28): Redis 8 adds AGPLv3, an OSI-approved license, as a third choice. A copyleft option, not a return to BSD.
5. Simplified: months are rounded. The pattern: a license change applies to new versions, old versions keep the license they shipped under, and forks start there.

Redis's own LICENSE file for version 8 shows both halves of the mechanism. It says "Redis Open Source 7.2 and prior releases remain subject to the BSDv3 clause license", which is what Valkey builds on, and that new contributions are "governed by the updated Redis Software Grant and Contributor License Agreement", whose grant includes the right to sublicense. Elastic followed the same arc: Elasticsearch moved from Apache-2.0 to ELv2 or SSPL in 2021, and in August 2024 announced AGPL as a third option, added to the code that September; AWS had forked the last Apache-2.0 version in 2021 as OpenSearch, which stays Apache-2.0.

**Predict:** Project A is GPL-3.0-only with 400 outside contributors and no CLA. Project B is Apache-2.0, also with no CLA. Project C is AGPL-3.0 and every contributor signed a CLA with a sublicense grant. Each owner wants its next release to be source-available. Which can, and what can a fork take?

*Answer:* - **A** cannot, short of getting all 400 contributors to agree or rewriting their code: the GPL requires the whole to stay GPL, and the company holds only its own copyrights.
- **B** can ship a new version under other terms, because Apache-2.0 allows different terms for derivative works as a whole. But every released version stays Apache-2.0, so a fork can take the last one.
- **C** can, because the CLA lets it sublicense every contribution. Released AGPL versions stay AGPL, so a fork takes the last of those.

In all three, a license change affects future versions, not what was already released.

> **warn:** Signing a CLA with a sublicense grant can mean the project's owner may later ship your code under terms you would not choose, including source-available ones. That is often fine, but read the grant before you sign, and know that the DCO grants nothing beyond the project's license.

> **tip:** This is a simplified model, not legal advice. Real relicensing also depends on who employs each contributor, which files are affected and what each agreement says.

> **key:** Only copyright holders, or those they gave the right to sublicense, can change the license of code. With inbound=outbound and many contributors, a copyleft project is effectively locked in. A CLA or assignment gives one owner that power. Released versions keep their license, so forks start from the last open one.

**Quiz:** A company wants the option to relicense its open source project later. Which contribution policy gives it that option most directly?
A. The DCO, because every commit carries a sign-off
B. Inbound=outbound under GPL-3.0-only
C. A CLA in which contributors grant the company a copyright license that includes the right to sublicense
D. Copyleft with an 'or later' clause

*Answer:* C. A CLA in which contributors grant the company a copyright license that includes the right to sublicense. A sublicensable grant lets the owner pass rights on under terms it chooses. The DCO only certifies origin and grants nothing beyond the project's license, and 'or later' only lets recipients choose newer versions of the same license family.

**Quiz:** A project's 5.0 release moves from BSD-3-Clause to a source-available license. You want to fork it as open source. What can you start from?
A. Version 5.0, because the code was open source before
B. The last BSD-3-Clause release, which stays under BSD-3-Clause
C. Nothing, because the owner revoked the BSD license on all versions
D. Only versions older than four years, as with the BSL

*Answer:* B. The last BSD-3-Clause release, which stays under BSD-3-Clause. A license change applies to new releases. Code already released under BSD-3-Clause stays available under it, which is how Valkey forked Redis 7.2.4. Version 5.0 is under the new license only.

## Lesson 7: The DCO: certifying every commit with Signed-off-by

The **Developer Certificate of Origin (DCO)** is the lightweight alternative to a CLA. Nothing is signed in advance and no rights are granted beyond the project's license (inbound=outbound still applies). Instead, each commit carries a line certifying where the code came from. Its text is copyright the Linux Foundation, and the git-commit docs name it as the one the Linux kernel and Git projects use.

DCO 1.1 says that by making a contribution, I certify that:

- **(a)** I created it, in whole or in part, and have the right to submit it under the open source license indicated in the file; or
- **(b)** it is based on previous work that, to the best of my knowledge, is under an appropriate open source license that lets me submit it with my changes under that same license (unless I am permitted to use a different one); or
- **(c)** someone who certified (a), (b) or (c) gave it to me directly and I did not modify it.
- **(d)** I understand and agree that the project and the contribution are public, and that a record of it, including my sign-off and personal details, is kept indefinitely and may be redistributed.

You certify this by adding a Signed-off-by trailer (a `Key: value` line at the very end of a commit message, which Git can parse): the key Signed-off-by followed by your name and your email in angle brackets, as in `Signed-off-by: Your Name <you@example.org>`. `git commit -s` (`--signoff`) adds it using your configured name and email. The kernel adds: use a known identity, "no anonymous contributions."

What each clause means when you open a PR:

- **(a)** covers code you wrote. "In whole or in part" lets you include small pieces from elsewhere, as long as you have the right to submit them.
- **(b)** covers code adapted from existing open source. You are vouching that its license lets you submit it under the project's license, which is the compatibility check from the earlier lesson.
- **(c)** covers relaying someone else's certified patch unchanged, as kernel maintainers do when forwarding patches. Change it and you are back to (a) or (b).
- **(d)** is consent to a public record. Your name and email stay in the history and every copy of it for good, so pick the identity you want to be known by.

The DCO certifies; it grants no new rights. The git commands for adding sign-offs (`git commit -s`, `git rebase --signoff`) and for cryptographic signing with `-S` and SSH keys are covered in the course *Git workflow for pull requests*, lesson "Sign-off, the DCO, and how your commits land upstream".

On GitHub, many DCO projects use the DCO app (Probot DCO, a GitHub App built with Probot, a framework for writing GitHub Apps). Per its README it requires every commit in a PR to contain a `Signed-off-by` line "with an email address that matches the commit author," skipping bots and merges, and blocks the PR until fixed. The trace below re-implements that core rule and runs it on a real three-commit branch.

**Animation: A minimal DCO check, run on three commits**
1. List commits on the branch with author email and the Signed-off-by values Git parses from each message's trailers.
2. Commit 1ed77f0 was made with git commit -s, so its sign-off email equals the author email.
3. Commit 787b49b was made without -s. No trailer at all, so the check fails.
4. Commit fa021d0 was signed off by hand with a work address that differs from the author email. A sign-off exists but does not match, so it fails too.
5. Any failure gives a non-zero exit, which CI shows as a failed check. Simplified: the real app also handles bots, merges and remediation commits (a follow-up commit that adds a missing sign-off).

A failing DCO check has two fixes. The usual one rewrites the branch so each commit carries a matching sign-off, then force-pushes (the git course shows the commands). Some projects also accept a **remediation commit**, which adds a sign-off without rewriting history. A maintainer must turn it on by adding this to `.github/dco.yml` on the default branch:

```
allowRemediationCommits:
  individual: true
```

Then the failing commit's author pushes a new signed-off commit whose message contains a line the app recognises: `I, Name <email>, hereby add my Signed-off-by to this commit: <full SHA>`. The app's source checks that this name and email match the original commit's author and the remediation commit's author, ignoring case. Setting `thirdParty: true` as well lets someone else sign off for an author with a line starting `On behalf of Name <email>, I, ...`.

```
$ git log --format='%h %s%n%b---' main..HEAD
5b32927 DCO remediation
I, Ada Dev <ada@example.org>, hereby add my Signed-off-by to this commit: 36c71259231fe455df11270a49ca89fc04bb6c7e

Signed-off-by: Ada Dev <ada@example.org>
---
36c7125 Add parser
---
```
*Real branch: 36c7125 was committed without -s; 5b32927 is an empty commit made with -s whose body names the full SHA. Made with git 2.39.5.*

**Predict:** Run a local port of the app's matching rules on that branch, first with remediation off, then with `individual: true`. Which commits pass in each run?

*Answer:* Remediation off: `36c7125 FAIL`, `5b32927 PASS`. The remediation commit has its own valid sign-off, but the first commit still has none.

Remediation on: both PASS. The port finds the line in `5b32927` that names `36c71259...` with the same name and email as its author, and counts it as that commit's sign-off. History was not rewritten, so the hashes did not change and no force-push was needed. (Simplified: a short Python port of the app's rules, run on the real repository.)

**Animation: One branch, two DCO app configurations**
1. Remediation off: the first commit has no sign-off and fails. The second carries its own sign-off and passes, but one failure blocks the PR.
2. With individual: true, the app reads the remediation line in 5b32927, which names the first commit's full SHA and matches its author.
3. Both commits now pass, and their hashes are unchanged: nothing was rewritten or force-pushed. Results from running a port of the app's rules on this branch.

Sign-offs also record the route a patch took. In the kernel the first `Signed-off-by` is the author; later ones are people who handled and forwarded it, and the last must be the person submitting it. Each `Co-developed-by:` must be followed immediately by that co-author's own `Signed-off-by:`, and reverts need a sign-off too.

A sign-off is a typed statement, not a cryptographic signature; the git course shows how the two differ.

Because the DCO is a personal certification, only a person can make it. The kernel's guide for AI coding assistants says AI agents "MUST NOT add Signed-off-by tags": the human submitter reviews the code, checks licensing and adds their own sign-off. How projects ask you to disclose tool use differs and changes over time. The kernel dropped its Assisted-by tag in October 2026: the commit that removed it says how tools were used belongs in the cover letter rather than the changelog, while its tool-generated content guidelines still ask for transparency in cover letters and changelogs. QEMU, for example, declined AI-generated code from 2025 over clauses (b) and (c), and in December 2026 relaxed that to allow small, disclosed AI-assisted changes. The course *Contribution norms* covers those policies.

> **warn:** A sign-off you add without reading the DCO is still a legal statement about provenance. Copying code you cannot trace (a gist without a license, generated output in a project that bans it) and signing off is exactly what the DCO exists to prevent.

> **key:** CLA: one signed agreement per person or company, granting rights up front. DCO: no agreement, just a per-commit certification of origin via Signed-off-by, checked mechanically against the commit's author name and email.

**Quiz:** A DCO-checked PR has three commits. Which one fails?
A. Author ada@example.org, trailer Signed-off-by: Ada Dev <ada@example.org>
B. A merge commit from the main branch with no trailer
C. Author ada@example.org, trailer Signed-off-by: Ada Dev <ada@work.example>
D. Author ada@example.org with two trailers, one of them ada@example.org

*Answer:* C. Author ada@example.org, trailer Signed-off-by: Ada Dev <ada@work.example>. The DCO app requires a sign-off whose name and email match the commit author (or committer), ignoring case. A mismatched address fails even though a sign-off exists. The app skips merge commits by default, and an extra trailer does not hurt if one matches.

**Quiz:** A project wants contributor provenance with minimal friction for drive-by contributors, and does not need any rights beyond its license. Which fits best?
A. A corporate CLA with each contributor's employer
B. The DCO with a sign-off check on every commit
C. An individual CLA signed before any PR is reviewed
D. No policy, since inbound=outbound needs no record at all

*Answer:* B. The DCO with a sign-off check on every commit. The DCO adds one trailer per commit and no paperwork, while still recording a certification of origin. CLAs suit projects that want an explicit, signed grant (often including patents); no policy leaves no record of who certified the code's origin.

**Quiz:** A project's DCO app has individual remediation turned on. Your commit `a1b2c3d` lacks a sign-off. Which follow-up commit fixes the check without rewriting history?
A. A commit with the message "Fix DCO" and no sign-off
B. A comment on the PR saying you agree to the DCO
C. A commit signed with -S but no Signed-off-by trailer
D. A signed-off commit, authored by you, containing "I, Your Name <your email>, hereby add my Signed-off-by to this commit: " and a1b2c3d's full SHA

*Answer:* D. A signed-off commit, authored by you, containing "I, Your Name <your email>, hereby add my Signed-off-by to this commit: " and a1b2c3d's full SHA. The app looks for that exact sentence naming the failing commit's SHA, with name and email matching both commits' author. A PR comment is not in any commit, and a cryptographic signature is not a sign-off.

## Lesson 8: Compliance in practice: inventory, SPDX expressions, notices, scanners

You add one JSON library to an MIT-licensed app, and the package manager pulls in more packages you never chose: its own dependencies, and theirs. These are **transitive dependencies**. Every package that ships inside your app brings its own conditions. **License compliance** is the routine that keeps that under control: list what ships, check each license against your project's policy, and pass on the notices the licenses require. It is checklist work, done before release and before you add a dependency to someone else's project.

**Step 1, inventory.** Package metadata is the first source: `Cargo.toml` and `package.json` have a `license` field, as do Python's `pyproject.toml` (an SPDX expression, per PEP 639) and Maven's `pom.xml` (a `<licenses>` list). GitHub's dependency graph shows, for each dependency, "the version, license information, the manifest file which included it", and for transitive ones the path that brought it in. It can also export an **SBOM** (software bill of materials), a machine-readable inventory, in the SPDX format. The other common SBOM format, [CycloneDX](https://cyclonedx.org/), also carries SPDX license identifiers. Here we only use their license fields.

**Step 2, read the license expression.** The SPDX specification gives a small grammar:

- `A OR B`: a choice, you comply with either one.
- `A AND B`: you must comply with both, as when one binary is built from files under two licenses.
- `A WITH exception`: a license plus an exception that grants extra permissions, as in the kernel's `GPL-2.0 WITH Linux-syscall-note`, which marks headers user programs may include.
- `A+`: this version or any later one.

Precedence runs `+`, then `WITH`, then `AND`, then `OR`, like multiplication before addition. So `LGPL-2.1-only OR BSD-3-Clause AND MIT` means LGPL-2.1-only, or both BSD-3-Clause and MIT.

```
import re

ALLOW = {"MIT", "Apache-2.0", "BSD-2-Clause", "BSD-3-Clause", "ISC", "Unlicense"}
REVIEW = {"LGPL-2.1-only", "LGPL-3.0-only", "MPL-2.0"}

def parse(s):
    toks = re.findall(r"\(|\)|[A-Za-z0-9.+-]+", s)
    def expr(i, ops):            # ops: precedence, loosest first
        if not ops:
            if toks[i] == "(":
                v, i = expr(i + 1, ["OR", "AND", "WITH"])
                return v, i + 1
            return toks[i], i + 1
        left, i = expr(i, ops[1:])
        while i < len(toks) and toks[i] == ops[0]:
            right, i = expr(i + 1, ops[1:])
            left = (ops[0], left, right)
        return left, i
    return expr(0, ["OR", "AND", "WITH"])[0]

RANK = {"allow": 0, "review": 1, "deny": 2}
def verdict(t):
    if isinstance(t, str):
        return "allow" if t in ALLOW else "review" if t in REVIEW else "deny"
    op, a, b = t
    if op == "WITH":             # an exception only adds permissions
        return verdict(a)
    va, vb = verdict(a), verdict(b)
    pick = min if op == "OR" else max   # OR: best choice, AND: worst part
    return pick(va, vb, key=RANK.get)

```
*Toy policy for an MIT project that ships binaries: an allow list, a review list, deny for the rest. OR takes the best branch, AND the worst. Runnable with Python 3.*

```
deps = {
    "fast-json":  "MIT OR Apache-2.0",
    "httpkit":    "Apache-2.0",
    "imgcodec":   "BSD-3-Clause",
    "libspell":   "LGPL-3.0-only",
    "plotgpl":    "GPL-3.0-only",
    "syncd":      "AGPL-3.0-only",
    "legacy-fmt": "LGPL-2.1-only OR BSD-3-Clause AND MIT",
}
for name, e in deps.items():
    print(f"{name:11} {e:40} {verdict(parse(e))}")

# output:
# fast-json   MIT OR Apache-2.0                        allow
# httpkit     Apache-2.0                               allow
# imgcodec    BSD-3-Clause                             allow
# libspell    LGPL-3.0-only                            review
# plotgpl     GPL-3.0-only                             deny
# syncd       AGPL-3.0-only                            deny
# legacy-fmt  LGPL-2.1-only OR BSD-3-Clause AND MIT    allow
```
*Seven made-up dependencies run through the policy above. legacy-fmt parses as ('OR', 'LGPL-2.1-only', ('AND', 'BSD-3-Clause', 'MIT')), so choosing the right branch passes.*

**Animation: The app's dependency tree, toned by the policy verdict**
1. A made-up app: its manifest names three direct dependencies. Their licenses look fine: two permissive, one with a permissive choice.
2. The lockfile, which pins every installed package, shows four more pulled in transitively. None of them was chosen by the app's authors, but all of them ship.
3. Policy verdicts: green allow, amber review, red deny. Both deny verdicts come from transitive dependencies, which is why checking only the manifest is not enough.
4. Decisions: replace syncd, drop the optional GPL plugin, keep libspell only as a replaceable shared library (LGPL-3.0 section 4). Pick BSD-3-Clause AND MIT for legacy-fmt.

**Step 3, pass the notices on.** Each kept dependency adds lines to a third-party notices file shipped with the app: MIT needs its copyright and permission notice in all copies; BSD-3-Clause clause 2 asks binary distributions to reproduce the notice "in the documentation and/or other materials"; Apache-2.0 section 4(d) needs a readable copy of the dependency's `NOTICE` attributions, in a NOTICE file, the docs, or wherever the app shows third-party notices. LGPL-3.0 section 4 adds the notice that the library is used and copies of the GPL and LGPL texts.

```
THIRD-PARTY NOTICES for photo-app 2.4.0

== fast-json 1.8.2 (used under MIT; offered as MIT OR Apache-2.0)
Copyright (c) <years> <fast-json authors>
<full MIT license text>

== httpkit 0.9.1 (Apache-2.0)
<full Apache-2.0 text>
NOTICE file contents:
<attribution lines copied from httpkit's NOTICE>

== libspell 3.1.0 (LGPL-3.0-only)
This app uses libspell, covered by the GNU LGPL v3.
The GPL v3 and LGPL v3 texts are in licenses/.
Source for libspell: <where the user can get it>
```
*Skeleton of a notices file; angle brackets mark text you copy from each package. Tools such as ORT's reporter can generate one from scan results.*

**Step 4, label your own files.** The [SPDX project](https://spdx.dev/learn/handling-license-info/) suggests one line per file, such as `SPDX-License-Identifier: MIT`, because a line inside the file "follows that file into downstream projects", unlike a top-level LICENSE. The **REUSE** specification, from the Free Software Foundation Europe, builds on it: each file gets an `SPDX-FileCopyrightText` and an `SPDX-License-Identifier` header; every license used goes in a `LICENSES/` folder named by its identifier, such as `LICENSES/MIT.txt`; files that cannot hold comments, such as images, get a sidecar like `cat.jpg.license`; and a `REUSE.toml` file can cover whole directories.

**Step 5, automate it in CI.** Tools turn the policy into a check that fails the build:

- [cargo-deny](https://embarkstudios.github.io/cargo-deny/checks/licenses/index.html) for Rust evaluates each crate's SPDX expression against your allowed licenses. Its docs name its limits: it trusts package metadata, so it does not catch "Absences" (a crate not reflecting the license of code it is linked with) or "Mismatches" (a `Cargo.toml` expression that differs from the license files).
- [ORT](https://github.com/oss-review-toolkit/ort) (OSS Review Toolkit) runs stages: an Analyzer finds dependencies, a Downloader fetches their source, a Scanner detects license and copyright findings in that source, an Evaluator applies policy rules, and a Reporter produces reports, open source notices and bills of materials.

**Predict:** A crate declares `license = "MIT"` in `Cargo.toml`, but one vendored file inside it carries a GPL-3.0 header. Does cargo-deny's license check flag it? Would ORT?

*Answer:* **cargo-deny: no.** It takes the crate's declared expression in good faith, and its docs list such cases ("Absences" of licensing data, such as a crate not reflecting the license of code it is linked with, and "Mismatches" between the Cargo.toml expression and the actual license files) as ones it cannot catch.

**ORT can**, if its Scanner stage runs: it reads the downloaded source and reports license findings from the files themselves, so the GPL header shows up and an Evaluator rule can flag it. Metadata checks are fast; source scans catch what metadata misses.

> **warn:** The manifest is not the inventory. Transitive dependencies ship too, as does every package inside a container image, and a package's declared license can be wrong. Check the lockfile's full tree and scan the source for anything you vendor or copy.

> **tip:** Write the decision down. When you keep a dependency on the review list, such as an LGPL library linked dynamically, record why and what the license requires in the repository (a short note next to the policy file), so the next release, or the next maintainer, does not have to redo the analysis.

> **key:** Compliance is a loop: inventory everything that ships, evaluate each SPDX expression against the project's policy, replace what fails, pass on every required notice, label your own files, and let CI rerun the check on every dependency change.

**Quiz:** A dependency is labelled `GPL-2.0-only OR MIT AND Apache-2.0`. Your MIT project wants to use it in a binary it ships. What must you do?
A. Comply with GPL-2.0-only, because the first license listed applies
B. Choose MIT AND Apache-2.0, and meet the conditions of both
C. Comply with all three licenses, because every listed license applies
D. Choose MIT alone, since OR applies to every license after it

*Answer:* B. Choose MIT AND Apache-2.0, and meet the conditions of both. AND binds tighter than OR, so the expression is GPL-2.0-only OR (MIT AND Apache-2.0). Taking the second branch means keeping MIT's notice and meeting Apache-2.0's section 4 conditions together.

**Quiz:** Your app ships an Apache-2.0 dependency whose release includes a NOTICE file. Where may its attribution notices go?
A. In a NOTICE file shipped with the app, in the docs or source shipped with it, or in the app's usual third-party notices display
B. Nowhere; NOTICE files are only for the original project's website
C. Only in the app's source code, which you must publish
D. Only in your own LICENSE file, replacing your license

*Answer:* A. In a NOTICE file shipped with the app, in the docs or source shipped with it, or in the app's usual third-party notices display. Section 4(d) lists those places and adds that NOTICE contents are informational and do not modify the license. Apache-2.0 never requires publishing your own source.

## Sources

- [choosealicense.com: Licenses (GitHub)](https://choosealicense.com/licenses/)
- [Apache License 2.0 (full text)](https://www.apache.org/licenses/LICENSE-2.0.txt)
- [GNU GPL v3.0 text (SPDX license list data)](https://raw.githubusercontent.com/spdx/license-list-data/main/text/GPL-3.0-only.txt)
- [GNU AGPL v3.0 text (SPDX license list data)](https://raw.githubusercontent.com/spdx/license-list-data/main/text/AGPL-3.0-only.txt)
- [ASF: Apache License v2.0 and GPL compatibility](https://www.apache.org/licenses/GPL-compatibility.html)
- [ASF: Contributor License Agreements](https://www.apache.org/licenses/contributor-agreements.html)
- [Google CLA: About](https://cla.developers.google.com/about)
- [Developer Certificate of Origin 1.1](https://developercertificate.org/)
- [Linux kernel: Submitting patches (Sign your work)](https://www.kernel.org/doc/html/latest/process/submitting-patches.html)
- [Linux kernel licensing rules (SPDX identifiers)](https://www.kernel.org/doc/html/latest/process/license-rules.html)
- [Probot DCO app (dcoapp/app)](https://github.com/dcoapp/app)
- [GitHub Terms of Service (D.6 Contributions Under Repository License)](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service)
- [Open Source Initiative: The Open Source Definition](https://opensource.org/osd)
- [FSF: A Quick Guide to GPLv3 (four freedoms, GPLv3 changes)](https://web.archive.org/web/20261117082232/http://www.gnu.org/licenses/quick-guide-gplv3.html)
- [FSF: Various Licenses and Comments about Them](https://web.archive.org/web/20261118021016/https://www.gnu.org/licenses/license-list.html)
- [MariaDB: Business Source License 1.1](https://mariadb.com/bsl11/)
- [Elastic: Introducing Elastic License v2](https://www.elastic.co/blog/elastic-license-v2)
- [OSI: The SSPL is Not an Open Source License](https://opensource.org/blog/the-sspl-is-not-an-open-source-license)
- [FSF: Why the FSF Gets Copyright Assignments](https://web.archive.org/web/20261103070155/http://www.gnu.org/licenses/why-assign.html)
- [HashiCorp adopts the Business Source License](https://www.hashicorp.com/en/blog/hashicorp-adopts-business-source-license)
- [Redis: Redis adopts dual source-available licensing](https://redis.io/blog/redis-adopts-dual-source-available-licensing/)
- [Redis: AGPLv3 added with Redis 8](https://redis.io/blog/agplv3/)
- [SPDX specification 2.3.1: License expressions](https://spdx.github.io/spdx-spec/v3.0.1/annexes/spdx-license-expressions/)
- [REUSE Specification 3.3](https://reuse.software/spec-3.3/)
