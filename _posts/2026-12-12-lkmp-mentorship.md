---
layout: post
title: "From zero open-source commits to ten upstream kernel patches"
date: 2026-12-12 09:00:00 +0100
topic: "Kernel"
description: "What the Linux Kernel Mentorship Program taught me about the kernel, the community, and getting started from Nigeria."
toc:
  - title: "Before the kernel"
    anchor: "before-the-kernel"
  - title: "Getting in"
    anchor: "getting-in"
  - title: "The first patch was a parser bug"
    anchor: "the-first-patch-was-a-parser-bug"
  - title: "Networking, and learning to read a hang"
    anchor: "networking-and-learning-to-read-a-hang"
  - title: "What the community taught me"
    anchor: "what-the-community-taught-me"
  - title: "How a patch reaches mainline"
    anchor: "how-a-patch-reaches-mainline"
  - title: "If you are starting in Nigeria"
    anchor: "if-you-are-starting-in-nigeria"
  - title: "What I am working on now"
    anchor: "what-i-am-working-on-now"
---

I had never contributed to an open-source project before this year. My only systems
background was an online MIT operating systems course built around xv6, a small teaching
kernel. Between September and December 2026, ten of my patches were accepted upstream, and
two more are under review. Five of them are kselftest fixes that went through net-next, two
are amdgpu display fixes in drm-next, and one is in the kernel-doc parser.

This is what I learned, what went wrong, and what I would tell anyone in Nigeria trying to
do the same.

## Before the kernel

I studied computer engineering and graduated in December 2025. I took courses on
microprocessor design, microcontrollers, embedded systems, robotics, even power
electronics, and the common thread was that I wanted to know how computers work
fundamentally — enough to solve problems systematically, at a scale where the solution
still holds.

AI research looked simple from a distance: matrix multiplication, the chain rule, gradient
descent. Up close it was not. Every time I tried to work on it, I found that my maths and
my coding were not strong enough to say anything empirical, and I lost steam. Blockchain
hackathons were also everywhere in Nigeria, in a way frontier AI research was not, so I
took the blockchain courses and competed. I did not win any of them, but I learned a lot
about organising people and evangelising a product.

Two things still nagged at me. The people winning those hackathons, and the people working
in the industry, seemed to understand the systems underneath — enough to recognise a
technological shift and quantify it, and to stay calm about their own vision. I was jumping
from trend to trend and burning out. And my coding intuition was not where I wanted it: I
looked things up too often, and simple concepts were not obvious to me the way they were to
the people around me.

So I decided to learn how the infrastructure actually works. I started with the Solana
virtual machine, which was the most interesting piece of distributed systems I could find,
and found that it looked a great deal like an operating system: the terminology, the
workflow, the shape of the stack, and the review culture, which is downstream of Linux
kernel development.

I took MIT 6.S081 and worked through xv6 — memory mapping, a larger page table, more inodes,
a character driver. Then I applied to the LFX mentorship programme, which I had stumbled on
while reading operating systems papers, and was accepted without a single accepted patch.

## Getting in

I arrived scared, because the kernel is enormous. My response was to hedge: I read a book
on the kernel module system, chapters of Robert Love's *Linux Kernel Development*, and
*Linux Device Drivers*, plus documentation and talks. I spent close to two months doing
that before I spoke to my mentor, Shuah Khan, about my approach. Her advice was blunt: stop
reading and start contributing.

That is the single most useful thing anyone told me during the programme. Reading had
become a way of avoiding the possibility of being wrong in public, and the kernel is not
learned that way.

## The first patch was a parser bug

Around that time I watched an older Kernel Recipes talk by Jonathan Corbet about the work
documentation maintainers do. I ran `make htmldocs` on the latest kernel, started fixing
warnings, and the warnings led somewhere more interesting than I expected.

One build failed with *"Cannot parse struct or union!"* on a struct wrapped in a macro.
That is not a documentation problem; it is a bug in `scripts/kernel-doc`, which turns
comments and declarations into documentation with a state machine. Reading the parser, I
could see that struct transforms were applied only to the member list and never to the whole
declaration, unlike function declarations, which already did the opposite. The fix adds a
struct transform for the macro and applies transforms before the declaration is split. I
verified it with the kdoc unit suite and by diffing the output with and without the change.

Two more kernel-doc parser patches are still in review.

The lesson generalises: a warning is a question, not a chore. Follow it down and you end up
somewhere with real logic.

## Networking, and learning to read a hang

My interests were concurrency, networking, NIC and PCIe drivers, so I spent a long stretch
on syzbot reports. The best one was `INFO: task hung in genl_rcv_msg`. Reading the stack of
every CPU at the moment of the hang showed a lock inversion: the registration path takes
`genl_mutex`, then `rtnl_mutex`, then each radio's `wiphy.mtx`, while a background Wi-Fi
worker already holding `wiphy.mtx` needs `rtnl_mutex`. Each waits forever on the other.

I wrote a patch that defers self-managed regulatory processing to per-wiphy work. Under
`#syz test` the original hang disappeared and lockdep stayed silent — but the reproducer, a
broad stress test, ran for eleven minutes and then tripped an unrelated hang in a small VM.
Closing that means touching core Wi-Fi locking that many drivers rely on, so I left the patch
in review and moved on.

Three other reports I could not turn into patches. On one, I proved from the code that the
warning fires by design, reproduced it in QEMU and fixed it — then found on lore that someone
had posted the identical fix a week earlier. Another had a root cause I understood but a
KASAN build my machine could not finish. A third had no reproducer at all, so any fix would
have been a guess. Not every investigation ends in a patch, and a guess sent to a mailing
list is worse than silence.

Then Shuah pointed me at kselftest. By then I had been reading core networking code alongside
Rami Rosen's *Linux Kernel Networking*, so auditing test scripts and C programs went quickly.

The patch I am proudest of came out of a lab I built for a different bug. With no RDMA
hardware, I ran RXE (software RDMA) over veth pairs in two network namespaces inside QEMU.
Because the whole lab was veth, I read `veth.c` and `veth.sh` to understand what I was
standing on — and found that `chk_channels()` printed a failure but never set `ret = 1`.
I grepped the file, saw other functions did set it, and fixed it:

```diff
 	else
 		echo " fail rx:$rx:$cur_rx tx:$tx:$cur_tx combined:n/a:$cur_combined"
+		ret=1
 	fi
```

The reviewer then spotted three more sites with the same mistake, where a kernel that wrongly
accepted an invalid setting would print "fail" and the script would still exit 0. I fixed each
one following the file's own convention. The commit is `912e6e5`.

## What the community taught me

**From mentors, the direction that mattered.** Shuah's advice moved me from reading to
patching, and later from syzbot archaeology to kselftest, where my work could actually land.

**From maintainers, more than I paid for.** Every review comment was a free senior review,
and each cycle visibly improved the next patch. Moving from a one-line warning fix to a
parser change, and from a single patch to a version-eight series, is a skill that only comes
from being corrected in public.

**From other mentees, the reminder that everyone starts scared.** The people in the cohort
were not further along than me; they were asking the same questions a week earlier. Explaining
what I had just learned was usually the fastest way to find out whether I had understood it.

**From bots, leads rather than verdicts.** Automated review flagged a claim in my own test
series that turned out to be right for the wrong reason: the test assumed `nproc + 1` channels
must be invalid, but the kernel enforces `num_possible_cpus()`, so under `taskset` the
"invalid" value is valid and the test false-fails on a correct kernel. I checked every link of
that claim against the source before acting on it, and derived the bound from the kernel's own
maximum instead.

## How a patch reaches mainline

<figure class="flow">
  <p class="flow-row">
    <span class="flow-box">your tree</span>
    <span class="flow-box">public review</span>
    <span class="flow-box">maintainer tree</span>
    <span class="flow-box">linux-next</span>
    <span class="flow-box">mainline</span>
  </p>
  <figcaption>Nobody merges your patch for you. It moves one tree at a time, in public, and
  every step can send it back.</figcaption>
</figure>

The loop around each step is the part nobody warns you about: reproduce it, fix the smallest
thing that is actually wrong, run the tests, run `checkpatch.pl`, find the maintainers with
`get_maintainer.pl`, send with `git send-email`, then answer review until the thread goes
quiet. Most of my time went into proving the problem rather than writing the fix.

## If you are starting in Nigeria

The kernel documentation has a path for this, and it is worth reading in order rather than
guessing. Start at the [development process index](https://docs.kernel.org/process/index.html),
which links the six documents I used most: `howto`, `development-process`,
`submitting-patches`, `submit-checklist`, `coding-style` and `email-clients`. Then, by
subsystem:

- [How to write kernel documentation](https://docs.kernel.org/doc-guide/index.html) — the
  fastest route to a first patch, because warnings are plentiful and low-risk.
- [Kernel selftests](https://docs.kernel.org/dev-tools/kselftest.html) — tests that are allowed
  to be wrong, which means real bugs in them get fixed.
- [Networking](https://docs.kernel.org/networking/index.html) and
  [Core API](https://docs.kernel.org/core-api/index.html) — once you have a subsystem in mind.

Three habits made the difference for me. Read the code before the documentation when they
disagree, because the code is what runs. Reproduce everything in a virtual machine — QEMU with
a trimmed config and a BusyBox initramfs boots in seconds, and it removes the fear of breaking
something. And check lore before you write a patch; twice I was a week late, and both times
lore told me so.

Where the work is, roughly in order of how hard it is to start:

- Documentation build warnings (`make htmldocs`) and kernel-doc parser bugs — low risk,
  plentiful, and a real subsystem.
- kselftest fixes: assertions that are wrong for the right reason, failures that never reach
  the exit status, tests that print a diagnostic and carry on.
- syzbot triage, but only reports with a working reproducer, and only after checking lore.
- Then subsystem work proper: NIC drivers and netdev, DRM, tracing and eBPF, memory and CXL.

## What I am working on now

Kernel work pulled me toward the parts of the stack where memory and the network meet: NIC
drivers, PCIe, RDMA, and memory systems. I am building a simulator for remote memory and
KV-cache tiering, which lets me study placement policies across local DRAM and a remote
fabric inspired by CXL and RDMA without needing the hardware, and I keep one foot in AI
infrastructure through coursework in AI systems and fast.ai's deep learning course. The
question underneath all of it is the same one I started with: how does the machine actually
work, and how do you prove it.

I am grateful to Shuah Khan for the direction and the patience, to the maintainers who
reviewed my patches, and to the kernel community, which lets a stranger with no commits turn
up, be wrong in public, and eventually be right.
