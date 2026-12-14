---
layout: post
title: "From zero open-source commits to ten upstream kernel patches"
date: 2026-12-12 09:00:00 +0100
topic: "Kernel"
description: "What the Linux Kernel Mentorship Program taught me about the kernel, the community, and getting started from Nigeria."
toc:
  - title: "The bug I was not looking for"
    anchor: "the-bug-i-was-not-looking-for"
  - title: "Ten patches, and where they landed"
    anchor: "ten-patches-and-where-they-landed"
  - title: "Where I started"
    anchor: "where-i-started"
  - title: "I arrived intimidated, so I read"
    anchor: "i-arrived-intimidated-so-i-read"
  - title: "A warning is a question"
    anchor: "a-warning-is-a-question"
  - title: "The one that did not close"
    anchor: "the-one-that-did-not-close"
  - title: "Running syzkaller locally on WSL2"
    anchor: "running-syzkaller-locally-on-wsl2"
  - title: "Eight versions of one line"
    anchor: "eight-versions-of-one-line"
  - title: "The review comment I did not understand"
    anchor: "the-review-comment-i-did-not-understand"
  - title: "If you are starting where I started"
    anchor: "if-you-are-starting-where-i-started"
  - title: "Habits, notes, and thanks"
    anchor: "habits-notes-and-thanks"
---

## The bug I was not looking for

I was inside a QEMU guest, running a lab I had built to chase a different bug. I had no RDMA
hardware, though the bug did not need any. I used RXE, the software implementation of RDMA
(remote direct memory access), on top of a veth pair (virtual Ethernet) in two network
namespaces that pretended to be two machines. The target was a syzbot warning in
`__rxe_cleanup`. RXE frees a queue pair (the object two RDMA endpoints send through) only
when the last reference to it is dropped, and on teardown it waits fifty seconds for that to
happen. When the reference never came back, the kernel warned and freed the object anyway,
leaving something able to touch freed memory later.

<figure class="fig">
  <div class="host">
    <p class="fig-label">WSL2 host</p>
    <div class="guest">
      <p class="fig-label">QEMU guest, lean kernel</p>
      <div class="lanes">
        <div class="lane">
          <p class="node">netns A</p>
          <p class="arrow">&darr;</p>
          <p class="node">veth0</p>
          <p class="arrow">&darr;</p>
          <p class="node">rxe0</p>
        </div>
        <div class="lane">
          <p class="node">netns B</p>
          <p class="arrow">&darr;</p>
          <p class="node">veth1</p>
          <p class="arrow">&darr;</p>
          <p class="node">rxe1</p>
        </div>
      </div>
      <p class="fig-note">The two veth ends are one virtual cable.</p>
    </div>
  </div>
  <figcaption><span class="fig-num">Figure 1.</span> The lab. Two namespaces inside one
  guest, each holding one end of a veth pair, with an RXE device on top of each end.</figcaption>
</figure>

I never reproduced that warning. What the lab gave me instead was a reason to read
`tools/testing/selftests/net/veth.sh`. My whole setup stood on veth, and I wanted to know
what I was standing on. Partway through the script I found this:

```bash
chk_channels() {
	...
	printf "%-60s" "$msg"
	if [ "$cur_rx" = "$rx" -a "$cur_tx" = "$tx" -a "$cur_combined" = "n/a" ]; then
		echo " ok "
	else
		echo " fail rx:$rx:$cur_rx tx:$tx:$cur_tx combined:n/a:$cur_combined"
	fi
}
```

It prints `fail` and never sets `ret`. The script ends with `exit $ret`, and every sibling
helper in the file sets `ret=1` when a check fails. A wrong channel count was printed on the
screen and the test still exited 0. I only knew to look in this file because of the lab.

The fix is one line:

```diff
 	else
 		echo " fail rx:$rx:$cur_rx tx:$tx:$cur_tx combined:n/a:$cur_combined"
+		ret=1
 	fi
```

That line took eight versions and about two weeks to land, and it taught me more about kernel
review than anything else I did. I will come back to it. First, how I got there.

Between mid-September and early December 2026, ten of my patches were accepted into upstream
trees, and several more are still in review. I had never contributed to open source before
this year. This post is for someone in that position: you know some C, you have taken an
operating systems course, and you suspect the kernel is beyond you. Here are the real bugs,
what I got wrong, and what I would do again.

## Ten patches, and where they landed

<figure class="fig">
  <div class="fig-frame">
    <table class="patch-table">
      <thead>
        <tr><th scope="col">Patch</th><th scope="col">Tree</th><th scope="col">What it fixes</th></tr>
      </thead>
      <tbody>
        <tr>
          <td><a href="https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=5119c2114595b"><code>5119c211</code></a></td>
          <td>mainline</td>
          <td>amdgpu display: kernel-doc warnings in <code>amdgpu_display_manager</code></td>
        </tr>
        <tr>
          <td><a href="https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=2d72a4c09867a"><code>2d72a4c0</code></a></td>
          <td>mainline</td>
          <td>kernel-doc: parse <code>context_lock_struct()</code> as a struct declaration</td>
        </tr>
        <tr>
          <td><a href="https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=d037e9c1b40c2"><code>d037e9c1</code></a></td>
          <td>mainline</td>
          <td>9p: kernel-doc warning on <code>enum p9_session_flags</code></td>
        </tr>
        <tr>
          <td><a href="https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net-next.git/commit/?id=3873583557dc8"><code>38735835</code></a></td>
          <td>net-next</td>
          <td>kselftest: <code>arp_ndisc_evict_nocarrier</code> swallowed the last failure</td>
        </tr>
        <tr>
          <td><a href="https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net-next.git/commit/?id=9a3d44e379b60"><code>9a3d44e3</code></a></td>
          <td>net-next</td>
          <td>kselftest: <code>reuseport_addr_any</code> reported an <code>epoll_wait</code> timeout</td>
        </tr>
        <tr>
          <td><a href="https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net-next.git/commit/?id=020b1fd8f186b"><code>020b1fd8</code></a></td>
          <td>net-next</td>
          <td>kselftest: <code>sk_connect_zero_addr</code> named the wrong call</td>
        </tr>
        <tr>
          <td><a href="https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net-next.git/commit/?id=8c7c33b40c103"><code>8c7c33b4</code></a></td>
          <td>net-next</td>
          <td>kselftest: <code>veth.sh</code> took the invalid-tx value from <code>nproc</code></td>
        </tr>
        <tr>
          <td><a href="https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net-next.git/commit/?id=912e6e578d919"><code>912e6e57</code></a></td>
          <td>net-next</td>
          <td>kselftest: <code>veth.sh</code> <code>chk_channels</code> never set <code>ret</code></td>
        </tr>
        <tr>
          <td><a href="https://gitlab.freedesktop.org/drm/kernel/-/commit/d81650e6ca407"><code>d81650e6</code></a></td>
          <td>drm-next</td>
          <td>amdgpu display: unused CGS register typedefs</td>
        </tr>
        <tr>
          <td><a href="https://git.kernel.org/pub/scm/linux/kernel/git/docs/linux.git/commit/?id=f721dc58de57e"><code>f721dc58</code></a></td>
          <td>docs-next</td>
          <td>kernel-doc: the <code>struct_group_tagged()</code> regression</td>
        </tr>
      </tbody>
    </table>
  </div>
  <figcaption><span class="fig-num">Figure 2.</span> Ten accepted patches, by the tree each
  one is in today. Every one is a fix; none is a spelling or formatting change.</figcaption>
</figure>

The five kselftest patches are all networking-related. They fix issues in the tests themselves:
cases where failures were not reported correctly, diagnostics were misleading, or test inputs
did not reliably exercise the intended condition. They cover `arp_ndisc_evict_nocarrier`,
`reuseport_addr_any`, `sk_connect_zero_addr`, and two fixes in `veth.sh`.

The two amdgpu patches concern the display driver, while the two kernel-doc patches fix issues
in the tooling that parses kernel source and generates documentation. The 9p patch,
[`d037e9c1b40c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=d037e9c1b40c2),
fixes a kernel-doc warning in `fs/9p/v9fs.h`. That was another contribution I found by
investigating documentation warnings, much like the parser work.

Of the ten patches, three have reached Linus's mainline tree. The remaining seven have been
accepted into subsystem maintainer trees and are queued for upstream integration. Several other
patches are still under review, including a Wi-Fi locking fix I describe below.

## Where I started

I graduated with a degree in Computer Engineering, having taken courses in microprocessors,
embedded systems, AI, and robotics. I had some exposure to operating systems, but mostly at a
theoretical level. I wanted to build enough low-level and systems knowledge to reason
empirically about distributed systems, articulate technical ideas clearly, and follow deeper
systems conversations with experienced engineers. I knew there were fundamental systems
concepts I needed to get comfortable with first.

I spent some time exploring AI and blockchain, taking courses and participating in hackathons.
I learned a lot, but became increasingly interested in the infrastructure underneath these
applications. I wanted to understand the systems themselves and was becoming less interested
in simply building on top of them.

I initially tried contributing to the Solana Virtual Machine (SVM), which I considered a
particularly interesting project for studying modern distributed systems. A few weeks in, I
started recognising concepts from operating systems: isolated execution environments, virtual
memory, bytecode verification, system-call boundaries, resource limits, and concurrency around
shared state. Solana's sBPF, for instance, belongs to the same eBPF family used by the Linux
kernel. These parallels pushed me to understand operating-system primitives and the ecosystem
more seriously.

I started with [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/), then
explored concurrency and synchronization through Mara Bos's
[*Rust Atomics and Locks*](https://marabos.nl/atomics/) and
[Jon Gjengset's TCP-from-scratch livestream](https://youtu.be/bzja9fQWzdA). I eventually
attempted [my own TCP stack](https://github.com/ENuel20/trust) using the relevant RFCs. From
there, I moved to MIT's 6.S081 operating systems course, where I worked on
[xv6](https://github.com/ENuel20/xv6-6s081), extending its memory-mapping capabilities,
implementing copy-on-write using page faults, and writing a character device driver, among
other things.

After the course, I applied to the Linux Kernel Mentorship Program (LKMP), which I had
discovered while studying operating systems. I was accepted despite having no previous
open-source contributions, let alone an accepted Linux kernel patch.

<figure class="flow">
  <p class="flow-row">
    <span class="flow-box">Solana VM</span>
    <span class="flow-box">sockets &amp; locks</span>
    <span class="flow-box">TCP from the RFCs</span>
    <span class="flow-box">6.S081 / xv6</span>
    <span class="flow-box">LKMP</span>
  </p>
  <figcaption><span class="fig-num">Figure 3.</span> The chain of prerequisites. Each step
  only became legible because of the one before it.</figcaption>
</figure>

## I arrived intimidated, so I read

Stepping into the upstream Linux kernel repository was intimidating. Early in the mentorship, I
leaned heavily on reading. I started with a book on Linux kernel modules, then worked through
parts of Robert Love's
[*Linux Kernel Development*](https://www.informit.com/store/linux-kernel-development-9780672329463)
and [*Linux Device Drivers*](https://lwn.net/Kernel/LDD3/) by Greg Kroah-Hartman and others. I
never finished any of them cover to cover. Shuah Khan eventually advised me to stop reading
endlessly and start getting my hands dirty by fixing real issues.

Around the same time, I watched an
[older Kernel Recipes talk by Jonathan Corbet](https://youtu.be/UHbq1SzmfUE) about the work
involved in maintaining the kernel documentation subsystem and how he had reshaped it after
becoming its maintainer. Although my main interests were networking and Direct Rendering
Manager (DRM), the talk got me looking into `scripts/kernel-doc` and investigating
documentation build warnings. That eventually led to my first patch.

There was also the less glamorous business of getting the contribution workflow working. I
spent a surprising amount of time setting up my email client, NeoMutt, with the kernel's own
[email client documentation](https://docs.kernel.org/process/email-clients.html) open beside
me. Looking back, I wonder what made it so difficult; I eventually got around some of the
configuration using [Luke Smith's mutt-wizard scripts](https://github.com/LukeSmithxyz/mutt-wizard).

Sending patches was another learning curve. I started with [`b4`](https://b4.docs.kernel.org/),
which was useful, then found
[a VS Code extension](https://github.com/FlorentRevest/vscode-git-send-email) that let me send
patches through a graphical interface. Eventually, I settled on `git send-email`, which I now
find pretty convenient. Getting comfortable with the tools took time, but it became part of the
routine.

## A warning is a question

My first accepted patch, [`5119c211`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=5119c2114595b), fixed kernel-doc warnings in `amdgpu_display_manager`:
four struct members with no description, and one description naming a member that no longer
existed. I added the missing `@member` lines, renamed the stale one, and re-ran kernel-doc
until it printed nothing.

The second was more interesting. The docs build failed with `Cannot parse struct or union!`
on `struct debugfs_cancellation` after it had been wrapped in the `context_lock_struct()`
macro. Reading the warning, I suspected the problem wasn't in the documentation itself but in
`scripts/kernel-doc`, the script responsible for extracting kernel documentation from source
comments. It reads source files line by line, using a state-machine-like approach: it first
gathers a declaration, applies an ordered sequence of transformations to rewrite
kernel-specific macros, and then extracts the documentation structure. Reading the parser, I
saw that struct transforms were applied to the member list but never to the whole declaration,
while function and variable declarations did the opposite. I added a transform that expands
`context_lock_struct()` into a plain struct, and applied struct transforms to the whole
declaration before splitting. I checked it with the kdoc unit tests
(`tools/unittests/run.py`), a clean run on the header, and a diff of the output with and
without my change to make sure nothing else moved. That became
[`2d72a4c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=2d72a4c09867a).

<figure class="flow">
  <p class="flow-row">
    <span class="flow-box">source</span>
    <span class="flow-box">state machine</span>
    <span class="flow-box">macro transforms</span>
    <span class="flow-box">parser</span>
    <span class="flow-box">output</span>
  </p>
  <figcaption><span class="fig-num">Figure 4.</span> The kernel-doc pipeline. The parser
  never runs the C preprocessor, so every kernel macro has to be rewritten by hand, in
  order, before a declaration can be read.</figcaption>
</figure>

### The regression that taught me the most

The patch for that regression, [`f721dc58`](https://git.kernel.org/pub/scm/linux/kernel/git/docs/linux.git/commit/?id=f721dc58de57e), is the one I would show another engineer.

It helps to understand how `kernel-doc` works. You might expect it to run the C preprocessor,
expand kernel macros, and then extract documentation from the resulting source. It doesn't.
Instead, it reads the source and uses a series of transformations to recognise
kernel-specific constructs before parsing their declarations. This means the transformations
must preserve enough of the original C structure for the parser to understand it.

I ran into a regression involving `struct_group_tagged()`, a macro used to expose the same
structure members through two views: an anonymous structure and a named group.

For example:

```c
struct page_pool_params {
    struct_group_tagged(page_pool_params_fast, fast,
        unsigned int order;
        unsigned int pool_size;
    );
};
```

Conceptually, this gives you two ways to access the same fields:

```c
pp->order;       /* Anonymous view */
pp->fast.order;  /* Named view */
```

The named group also gives you a structure type that can be used independently:

```c
sizeof(struct page_pool_params_fast);
```

The problem was that `kernel-doc` wasn't preserving this named group correctly. In
`struct page_pool_params`, the documentation describes both `@fast` and the members inside it.
But the parser had effectively discarded the group name, so it couldn't associate the
documentation with the declaration. The build reported:

```text
WARNING: ./include/net/page_pool/types.h:105
Excess struct member 'fast' description in 'page_pool_params'
```

This was actually an old bug that had been fixed in the previous Perl implementation. When
`kernel-doc` was rewritten in Python and the group macros were simplified to an anonymous
`struct { MEMBERS };`, the group name was lost and the regression returned.

I traced the problem to two places in the parser. The fix required two changes:

First, in `xforms_lists.py`, I changed the transformation for `struct_group_tagged()` to
preserve both the structure tag and the group name:

```python
(CMatch("struct_group_tagged"), r"struct \1 { \3+ } \2;")
```

This meant the parser could retain the named group instead of reducing everything to an
anonymous structure.

But that exposed another issue. The parser now recorded members using their fully qualified
names, such as `fast.order`. Existing kernel documentation, however, often refers to the member
simply as `@order`. So I also changed parameter validation in `kdoc_parser.py` to accept a
documented member name when it matches the end of a qualified name:

```python
if param_name in parameterlist or \
    any(actual.endswith('.' + param_name) for actual in parameterlist):
```

Both changes were necessary. I verified this by testing the first change independently: it left
eleven warnings, including suggestions that `@order` should be `@fast.order`. With both changes
applied, `kernel-doc -v` reported zero warnings for `page_pool/types.h`.

I added a regression test based on `page_pool_params`. Randy Dunlap had originally reported the
issue, Takano Mitsuhiro tested the fix, and Jonathan Corbet applied it.

A [separate series](https://lore.kernel.org/all/20261023130444.26270-1-emmaonana18@gmail.com/)
to move tracepoint and syscall macro handling toward the token-aware `CMatch` helper is still
under review, following Mauro Carvalho Chehab's feedback that these transformations should use
`CMatch` rather than introduce more regular expressions.

What I took from this was that documentation warnings are not necessarily documentation
problems. Sometimes they expose mistakes in the tooling that understands the source code. You
don't need to start by understanding the entire kernel: you can follow one warning, trace how
the relevant code is parsed, and find a real bug.

## The one that did not close

The kernel's automated bug reporter is syzbot. It runs the syzkaller fuzzer on a fleet of
VMs, and when something crashes it files a [report](https://syzkaller.appspot.com/bug?extid=2ad5f42cd6ca88f0107c)
with stack traces and often a reproducer. Anyone can pick one up. I spent a long stretch on
them, mostly in networking and wireless, because I wanted to understand concurrency.

The report that taught me the most was `INFO: task hung in genl_rcv_msg`. A hung task report
tells you who is waiting, not who is holding. So I read the stack of every CPU at the moment
of the hang and found a lock inversion in cfg80211, the kernel's wireless configuration
layer. It sits between userspace, through the nl80211 netlink interface, and Wi-Fi drivers,
and it owns the regulatory rules about which channels a radio may use. Each radio is a
`wiphy`, and each has its own mutex, `wiphy.mtx`.

The ABBA lock inversion is such that one task holds the big network lock and wants a radio's
lock, while another holds the radio's lock and wants the big network lock. Neither can move.

<figure class="fig">
  <div class="fig-frame">
    <div class="lanes">
      <div class="lane">
        <p class="fig-label">Registration path</p>
        <p class="node">holds rtnl_mutex</p>
        <p class="arrow">&darr; wants</p>
        <p class="node">wiphy.mtx</p>
        <p class="arrow">&darr; held by the workqueue</p>
      </div>
      <div class="lane">
        <p class="fig-label">Wi-Fi workqueue</p>
        <p class="node">holds wiphy.mtx</p>
        <p class="arrow">&darr; wants</p>
        <p class="node">rtnl_mutex</p>
        <p class="arrow">&darr; held by registration</p>
      </div>
    </div>
  </div>
  <figcaption><span class="fig-num">Figure 5.</span> The ABBA cycle. Each lane waits for a
  lock the other already holds, so neither can finish.</figcaption>
</figure>

In the kernel it looked like this:

- On registration, `reg_process_self_managed_hints()` runs under `rtnl_mutex` (and usually
  the generic netlink lock). It walks every radio in the system and takes each radio's
  `wiphy.mtx`, even a radio with nothing to process.
- Meanwhile, a background Wi-Fi worker already holds one radio's `wiphy.mtx` and needs
  `rtnl_mutex` to shut down or adjust interfaces.

Both wait forever. The task syzbot reported, stuck in `genl_rcv_msg`, was a victim queued
behind them, not the cause. An earlier commit by Johannes Berg,
[`f4e72e375807`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f4e72e3758072),
had moved channel checks into per-wiphy workers to shorten how long RTNL is held. That helped,
but it did not remove this inversion.

[My patch](https://lore.kernel.org/all/20261009223123.10536-1-emmaonana18@gmail.com/), which I
submitted regardless, hoping it fixes the deadlock that `f4e72e375807` had recreated, stops
taking each radio's lock inside the RTNL loop. Radios with nothing pending are skipped, and the
rest get a per-wiphy work item that runs later holding only the radio's lock:

```c
for_each_rdev(rdev) {
	bool has_hint;

	spin_lock(&reg_requests_lock);
	has_hint = !!rdev->requested_regd;
	spin_unlock(&reg_requests_lock);

	if (!has_hint)
		continue;

	wiphy_work_queue(&rdev->wiphy, &rdev->reg_self_managed_wk);
}
```

After the `#syz test` run I audited what I had submitted and found three problems in my own
patch. I had changed `is_wiphy_all_set_reg_flag()` in a way that altered behaviour for radios
with no interfaces. I was calling `reg_check_channels()` unconditionally, which arms a
60-second timer even when no hint was applied. And I was not cancelling the queued work in
`wiphy_regulatory_deregister()`. I fixed all three, and I also corrected the commit named in my
`Fixes:` tag, which was wrong.

Running `#syz test` on the corrected patch, the original hang never appeared and lockdep
stayed silent. About eleven minutes in, the run died on a different report, `INFO: task hung
in addrconf_dad_work`. Both victim tasks were waiting for RTNL. There was no lockdep cycle, and
the console showed a bridge packet storm: thousands of suppressed rate-limit callbacks every
five seconds on a two-CPU VM. My reading is that the test VM was drowning, not that my patch
had recreated the deadlock. But that is a reading, and the bug stayed open. Closing it properly
means touching core Wi-Fi locking that many drivers rely on, so I stepped back. The patch is
still in review, and I do not know yet whether it is right.

### Kernel C is not userspace C

The Linux kernel is written in C, but reading its source can feel like learning a different
language. The language itself is the same, but the kernel combines standard C with GNU C
extensions, compiler attributes, macros, kernel-defined types and APIs, and
architecture-specific facilities. It currently uses the GNU C11 dialect, so not everything you
encounter is part of ISO C.

Most of the syntax is still ordinary C. Consider this protocol registration in
`net/ipv4/af_inet.c`:

```c
static const struct net_protocol icmp_protocol = {
        .handler =      icmp_rcv,
        .err_handler =  icmp_err,
        .no_policy =    1,
};
```

The structure and function pointers are standard C. What makes them meaningful is the
networking API that registers the protocol and uses those callbacks. Around them, you
encounter kernel-specific types and annotations such as `__le16`, `u8`, `__packed` and
`__init`, as well as macros like `struct_group_tagged()`. During my kernel-doc work, I had to
account for one of these macros because the parser reads source without running the C
preprocessor.

The APIs also introduce rules that C itself cannot express. An allocation's flags determine
whether it can sleep; locks and workqueues impose restrictions on where and how functions can
run. My cfg80211 investigation showed how a deadlock can emerge from the order two execution
paths acquire locks, while `__rxe_cleanup` made me reason about who still held references to an
object and how long it remained alive.

When I encounter something unfamiliar, I trace it back to its definition and uses. `git grep`
is a good starting point: inspect a macro's expansion, a type's representation, or a function's
implementation and callers. When compiler behaviour matters, check the relevant compiler
headers and build command (`make V=1`).

The syntax is still C. What takes time to learn is the language's extensions, the kernel's
abstractions, and the rules governing how everything works together.

I am considering writing a separate post on this.

## Running syzkaller locally on WSL2

I set up [syzkaller locally](https://www.youtube.com/watch?v=50XmhnJO5p8&t=2054s) using WSL2
and QEMU. Getting it running taught me almost as much about kernel testing infrastructure
as it did about fuzzing.

My first guests booted, but SSH kept timing out because systemd's predictable network interface
naming assigned the virtual Ethernet adapter `ens4` instead of the `eth0` expected by the guest
image. Booting with `net.ifnames=0` fixed that. I also had to rebuild my kernel with the
necessary networking options enabled, including TUN, veth and bridge support, before syzkaller
could properly exercise the networking stack.

Even then, I ran into `SYZFAIL: failed to recv rpc` during smoke tests. Initially, it looked
like a kernel crash, but there was no kernel stack trace. The problem was in the test
environment: the executor was failing, partly because of conflicts between namespace sandboxing
and systemd's cgroup management, and partly because of a coverage-filter configuration.

I never found a confirmed kernel bug through my local fuzzing. But the experience taught me to
distinguish failures in the fuzzer, its executor, the guest configuration and the kernel
itself.

My setup also shaped how I approached kernel development generally. With an Intel i5-8350U and
16 GB of RAM, I kept builds and virtual machines lean, used trimmed kernel configurations and
BusyBox initramfs images, and relied on virtme-ng and QEMU for testing. I also wrote a small
script to free memory between builds.

Running syzkaller locally is useful for understanding the tooling and learning how to reproduce
failures. But for finding bugs as a beginner without specialised hardware or substantial compute
resources, public [syzbot](https://syzkaller.appspot.com/) reports gave me a much more practical
starting point.

## Eight versions of one line

I sent the one-line fix on November 15. Then the real education started.

### The wrong Fixes tag

I initially tagged the patch with the commit I thought introduced the bug. Sashiko, which is a
review bot on the kernel mailing list, pointed out that the commit with the missing `ret=1` was
an earlier one,
[`1ec2230fc721`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=1ec2230fc721e),
which added the original `chk_channels()`.

I checked it myself, which is good practice, to confirm that Sashiko was correct, and it was. I
had used a shallow clone of the mainline kernel, due to my WSL setup, to generate the patch. In
a shallow clone the oldest commit has no parent, so `git show` makes the whole file look like
it was added there, and `git log -G` points at it. Tianyi Gao, who wrote the commit I had
blamed, confirmed the bug had been there since v5.15.

The rule I took away is that in a shallow clone, the boundary commit tells you nothing about
who introduced a line.

### Three more swallowed failures

Tianyi read the file and found three more checks with the same defect: the bad setting tests
print `fail - set operation successful ?!?` and never set `ret`. I proved it with a harness
that extracts the real function from the file and stubs `ip` and `ethtool` to always succeed,
which simulates a kernel that wrongly accepts the invalid setting. Three fail lines, exit 0.

### A Sashiko finding I had to verify

Sashiko also pointed out that once failures propagate, one test could fail on a
correct kernel. The test asserts that `nproc + 1` TX channels is invalid, but the kernel
enforces `num_possible_cpus()`. Under `taskset` or a cpuset, `nproc` is smaller than the real
limit, so the "invalid" value is actually valid, the set succeeds, and the test now fails. I
walked each link of that claim through the source: `veth_get_num_queues()` returns the
possible CPU count, `veth_set_channels()` has no upper bound of its own, and the ethtool core
rejects only values above `max_tx`. Then I proved it in a guest. The real `ethtool -l` output,
trimmed:

```text
Pre-set maximums:
RX:             4
TX:             4
Current hardware settings:
RX:             1
TX:             1
```

The fix derives the invalid value from the kernel's own maximum instead of from `nproc`:

```bash
MAX_TX=`ip netns exec $NS_DST ethtool -l veth$DST |\
	grep TX: | head -n 1 | awk '{print $2}'`
ip netns exec $NS_DST ethtool -L veth$DST tx $((MAX_TX + 1)) 2>/dev/null
```

Under `taskset -c 0` on a 4-CPU guest, the old logic failed on a correct kernel and the new
logic passed. Tianyi ran it independently on arm64 and saw the same.

### Testing the test

A green run proves nothing if the test cannot fail. So I corrupted one expectation on
purpose and ran the fixed and unfixed scripts side by side:

| Script | Expectation | Exit status |
|---|---|---:|
| Fixed | Correct | 0 |
| Fixed | Deliberately wrong | 1 |
| Unfixed | Deliberately wrong | 0 |

The last row prints the identical fail line and still exits 0.

### Review shaped the series

When I first sent the series, I put the patch that fixed the missing failure checks before the
one that corrected the invalid `nproc` test value. Tianyi Gao pointed out that the order should
be reversed. The reason was subtle but important: the first patch in a series should leave the
test in a valid state on its own. With my original ordering, the test could still fail on a
perfectly correct kernel until the second patch was applied. Every intermediate commit in a
series should be correct, not just the final result.

Hangbin Liu also questioned why I had split the changes into two patches when they addressed the
same test. I agreed and squashed them. Jakub Kicinski asked me to target `net-next` and remove
the `Fixes:` tags. Since these changes only affected selftests, there was no reason to backport
them to older kernel releases. A `Fixes:` tag could have encouraged exactly that.

Finally, Willem de Bruijn asked me to rebase the series after upstream changes to `veth.sh`
landed, while preserving the existing `Reviewed-by` and `Tested-by` tags.

The two commits eventually landed in net-next:
[`8c7c33b`](https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net-next.git/commit/?id=8c7c33b40c103)
and
[`912e6e5`](https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net-next.git/commit/?id=912e6e578d919).

This was a useful lesson in treating a patch series as a sequence of independently valid
changes, rather than just a collection of fixes that work when applied together.

<figure class="fig">
  <div class="fig-frame">
    <table>
      <thead>
        <tr><th scope="col">Version</th><th scope="col">What changed</th></tr>
      </thead>
      <tbody>
        <tr><td>v1</td><td>one-line fix sent, wrong <code>Fixes:</code> tag</td></tr>
        <tr><td>v2</td><td>tag corrected after Sashiko's review</td></tr>
        <tr><td>v3</td><td>three more swallowed failures, found by Tianyi</td></tr>
        <tr><td>v4</td><td><code>nproc</code> bound derived from the kernel max, commits reordered</td></tr>
        <tr><td>v5</td><td>retargeted to net-next, <code>Fixes:</code> tags dropped</td></tr>
        <tr><td>v6</td><td>squashed into two patches</td></tr>
        <tr><td>v7</td><td>subject numbering repaired after a slip of mine</td></tr>
        <tr><td>v8</td><td>rebased, review tags kept, merged</td></tr>
      </tbody>
    </table>
  </div>
  <figcaption><span class="fig-num">Figure 6.</span> One line, eight versions, sixteen days.
  Most of the versions changed the proof, not the fix.</figcaption>
</figure>

### My own mistakes

I lost a net subject prefix on one patch in v4 and the `1/2` numbering on another in v6. Both
times I had regenerated a single patch instead of the whole series. After the second time, I
wrote a small script that checks subject prefixes and numbering across every file, runs
checkpatch, and confirms each patch applies. I run it before every send.

Another mistake came from my RXE-over-veth RDMA lab. For hours, `grep` in my test guest seemed
to be trying to resolve hostnames over the network. The actual problem was that I had used
`cp -a` to copy the host's `ping` binary into the guest. The destination was a BusyBox symlink,
and the copy overwrote the BusyBox binary itself. Since BusyBox uses one binary to provide
multiple commands through symlinks, even `grep` was now running `ping`. I eventually noticed
that both binaries were exactly 89,800 bytes.

I am saying this to say: debugging the test environment is part of the job.

## The review comment I did not understand

One of my amdgpu patches removed some unused typedefs from `cgs_common.h`. Christian König
reviewed it and said that I should nuke all the typedefs from the file. I agreed, but I wasn't
sure what to do with the kernel-doc comments attached to them. They contained descriptions of
the MMIO and indirect-register operations, including their arguments and return values.

I brought the question to Shuah Khan during office hours. She offered some suggestions, but I
still wasn't completely clear on the best approach. Arnaud Bonnet, another mentee who had also
raised the question during our mentorship meeting, offered to help me work through it after the
session.

He followed up by email with a detailed explanation. He suggested that the comments might be
leftovers from when CGS was introduced and could simply be deleted. If I wanted to preserve
them, he thought the macros were the natural place. Another option was to document the members
of `struct cgs_ops` directly. He even sent code sketches showing what that would look like.

I tested the macro approach against `scripts/kernel-doc`. It introduced a different problem:
the macros take arguments named `dev` and `offset`, while the existing comments referred to
`cgs_device`. The result was new parameter warnings instead of a clean fix.

I eventually chose to document the members of `struct cgs_ops`, preserving the descriptions of
the operations alongside the structure that exposed them. I also documented the members of
`struct cgs_firmware_info`. Christian reviewed the revision, Arnaud tested it, and Alex Deucher
merged it as [`d81650e6`](https://gitlab.freedesktop.org/drm/kernel/-/commit/d81650e6ca407).

## If you are starting where I started

Start by understanding how the kernel community works before worrying about finding a patch.
Read the kernel's [development process documentation](https://docs.kernel.org/process/index.html),
particularly the guides on [getting started](https://docs.kernel.org/process/howto.html),
[how development works](https://docs.kernel.org/process/development-process.html),
[submitting patches](https://docs.kernel.org/process/submitting-patches.html), the
[submission checklist](https://docs.kernel.org/process/submit-checklist.html),
[coding style](https://docs.kernel.org/process/coding-style.html), and
[email clients](https://docs.kernel.org/process/email-clients.html). The mailing-list workflow
is part of kernel development, and ignoring it will come back to stall you.

Once you understand the process, pick an area that interests you:

- **Documentation:** Start with the
  [kernel documentation guide](https://docs.kernel.org/doc-guide/index.html). Build warnings
  and kernel-doc issues can be a manageable entry point into the source, and sometimes reveal
  bugs in the tooling itself.
- **Kernel selftests:** Bugs in the tests themselves — missed failures, false positives, or
  misleading diagnostics — need fixing just like bugs in the kernel.
- **Networking and core APIs:** Explore the
  [networking documentation](https://docs.kernel.org/networking/index.html) and
  [Core API](https://docs.kernel.org/core-api/index.html) if these are closer to your
  interests.

In my experience, the work tends to become more involved roughly in this order:

1. Documentation build warnings and kernel-doc parser issues.
2. Selftest fixes, such as incorrect assertions, failures not propagated to the exit status,
   and misleading diagnostics.
3. Reproducing and investigating [syzbot reports](https://syzkaller.appspot.com/), preferably
   ones with a reproducer. Search the kernel mailing-list archives (lore) first to see whether
   someone is already working on the issue.
4. Subsystem development, such as NIC drivers and networking, DRM, tracing and eBPF, or memory
   management.

This is not a strict ranking. A documentation bug can require serious debugging, while a
subsystem patch can be relatively small. The point is to find a concrete problem, understand
the code around it, and work through the review process. You do not need to understand the
entire kernel before making your first contribution.

## Habits, notes, and thanks

A few habits helped me along the way. Read the code when the documentation leaves you uncertain;
the code is what actually runs. Reproduce problems in a virtual machine, where breaking things
is cheap. Write a minimal failing test before attempting a fix. Then learn the review loop:
reproduce the issue, fix the smallest thing that is actually wrong, run the relevant tests and
`checkpatch.pl`, identify the maintainers with `get_maintainer.pl`, send the patch with
`git send-email`, and keep responding to review until the discussion is resolved.

I did all this during the mentorship on a mid-range Windows laptop running WSL2, with plenty of
friction along the way. If you have the option of working on native Linux, take it. My working
notes are available at [github.com/ENuel20/notes](https://github.com/ENuel20/notes). They are
written for me, by agents, so expect them to be rough.

Ultimately, the most important skill I learned through this six-month journey was patience. You
have to be patient with the review process, and also patient with growing your understanding of
this complex and enormous beast which is the Linux kernel. Progress comes from staying with a
problem long enough to understand it, accepting corrections, and gradually getting better.

Thank you to Shuah Khan for her hands-off approach to mentorship and for steering me toward
kselftest when syzbot was not working out. Thank you to Jonathan Corbet and Randy Dunlap, who
made the documentation work feel welcome. Thank you to Christian König and Alex Deucher on the
amdgpu side, and to Arnaud Bonnet for taking the time to explain a review comment I could not
quite understand. Thank you to Tianyi Gao, Hangbin Liu, Jakub Kicinski, and Willem de Bruijn for
their patience through eight versions of a one-line fix; to Mauro Carvalho Chehab for the
`CMatch` guidance; and to Takano Mitsuhiro for testing my work.

Finally, thank you to the maintainers and reviewers I have not named. You made room for a young
Nigerian with no open-source commits to show up, make mistakes in public, learn from them, and
eventually contribute something useful.

If any of this overlaps with your area of work, or you would simply like to talk, my contact
details are on this site.

{% comment %}
LINKS THE AUTHOR WILL SUPPLY. Paste the URL beside each line and I will place it in the text.
  1. LKMP mentee blog collection page (the wiki page listing mentee posts).
  2. LKMP programme page for the 2026 cohort.
  3. LFD103 course page. NOTE: the rewritten "Where I started" no longer mentions LFD103.
  4. MIT 6.S081 course page (the xv6 repo is already linked to your own work).
  5. Rami Rosen, Linux Kernel Networking. NOTE: no longer mentioned in the body, since the
     rewritten reading section dropped it. Say if you want the sentence back.
  6. A title for the kernel-modules book, if you want it named and linked.
  7. syzkaller / syzbot documentation page.
  8. Sashiko, the review bot named above.
  9. Public lore thread for the cfg80211 patch, if it has been posted.
 10. A contact link or email for the closing paragraph, if you want one.
{% endcomment %}
