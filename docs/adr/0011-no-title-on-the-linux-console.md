# 0011 — `tty_title` sends nothing on the Linux console

**Status**: Accepted
**Date**: 2026-12-24
**Deciders**: project owner

## Context

`tty_title` sanitizes its text so that a title cannot end its own escape early
and run something else ([ADR 0005](0005-candidates-ahead-of-second-consumer.md)).
The 1.8.1 audit found one terminal where it could. The Linux virtual console
reads the inside of an OSC as raw bytes, not UTF-8. Byte 0x9B is a CSI there, and
it is part of 1,934 characters of the BMP and of more outside it: `ś` is C5 9B,
`Л` is D0 9B, `Û` is C3 9B, and the emoji U+1F61B is F0 9F 98 9B. Whoever chose the
title text could run one control sequence.

On a real console (Linux 7.3.9 in QEMU, the screen read back from `/dev/vcsu1`),
1.8.0 let one title print "Password for root:" over the program's own line, and
another clear the screen.

That console has no window title. It throws a title away at best.

## Decision

**On Linux, `tty_title` asks whether fd 1 is a virtual console, and if it is, sends
nothing and answers 0.** Everywhere else it sends the bytes it always sent. A
length out of range is still -1 first.

The question is `ioctl(1, KDGKBTYPE)`, "what keyboard is this?", which the kbd
tools use for the same purpose. It changes nothing, needs no privilege and no
controlling terminal, and only a virtual console answers it. Measured in the same
guest: yes for `/dev/tty1` (write-only too), `/dev/tty0`, `/dev/tty`, and a
`/dev/console` that is one; no for a pty, a serial line, a file, a pipe, a socket,
`/dev/null` and `/dev/vcs1`.

**The answer is 0, not -1.** The program asked for a title on a terminal that has
none, which was always a success that showed nothing.

**It is a patch.** [ADR 0003](0003-v1-api-freeze.md) freezes emitted bytes, and also
says that a fix which makes behaviour match its documentation is a patch. The
documentation said the text cannot end the title early. On this one terminal the
only way to keep that and lose nothing is to send no title.

## Consequences

**Positive**

- A program that puts a file name or a song title in the window title no longer
  hands its author a control sequence on that console.
- No title changes on any terminal that shows one.

**Negative**

- One more system call per title.
- `tty_title` is the first emitter whose bytes depend on where fd 1 goes. The rest
  still emit without asking
  ([architecture note 002](../architecture/002-no-libc-raw-syscalls-only.md)), and
  this is no start on capability negotiation: it asks about a hazard, not a feature.

**What it does not cover**

- **A console behind a relay.** Under ssh, script(1) or a multiplexer fd 1 is a pty,
  and nothing on this side says what screen the bytes reach. `TERM=linux` usually
  does, and darshana does not read the environment, so the docstring leaves that
  check to the caller.
- **`tty_title_buf`.** It writes to a buffer and cannot know where that will go. Its
  docstring says not to send the result to that console.

## Alternatives considered

- **Replace every character whose UTF-8 holds 0x9B with `?` in `tty_title_buf`.** It
  closes the relay and the composer as well, but it damages ordinary Polish, Czech,
  Cyrillic, CJK and emoji titles on every terminal that shows them correctly, and
  moves frozen bytes there.
- **Leave it documented.** A warning in a docstring does not stop a file name.
- **Read `TERM`.** It would see through ssh, but it is a name the user can set, and
  it would be the first thing darshana reads from the environment.
