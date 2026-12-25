# darshana

> **दर्शन** — *viewing / showing / sight.* Shared TTY/raw-mode primitives for AGNOS first-party tools.

`darshana` owns the small slice of terminal control that any tool taking over the screen needs — termios raw mode (TCGETS/TCSETS via ioctl), ANSI escape helpers, cursor positioning, alt-screen enter/exit. The Sanskrit name **दर्शन** *darśana* means *viewing / showing / sight* and belongs to the same observational family as [chakshu](https://github.com/MacCracken/chakshu) (चक्षु — *the eye*) and the planned `drishti-*` codecs (दृष्टि — *vision*).

## What it is

The library that came out of cyim's private `src/tty.cyr` once a second consumer (chakshu) needed the same machinery. **It is not a TUI framework** — no widgets, no render loop, no event dispatch. Those belong in the consumer. darshana is the layer below: the syscalls and escape sequences that make raw-mode terminal I/O work.

Donor: [`cyim/src/tty.cyr`](https://github.com/MacCracken/cyim) (~207 lines, Linux-only). Adjacent prior art: [`cyrius-doom/src/input.cyr`](https://github.com/MacCracken/cyrius-doom).

## Status

**Stable. The API has been frozen since v1.0.0.** The current version is in [`VERSION`](VERSION). 29 functions and 37 constants at v1.0, and every symbol added since, enumerated in [ADR 0003](docs/adr/0003-v1-api-freeze.md) and machine-checked on every CI run. Breaking any of them requires a major bump; additive change (new symbols, new platform peers) stays a minor bump. Pin a `1.x` tag and take minor bumps without reading a diff.

Verified on **Linux/x86_64 and Linux/aarch64** on every CI run — smoke plus every suite, cross-built and executed — and on **AGNOS** by cross-build and, since 1.7.1, on a real agnos kernel in QEMU (`scripts/agnos-live.sh`; a release step from 1.5.0). Since v1.1.4 the emitted bytes are frozen by digest: `tests/identity.tcyr` drives every composer over its whole input domain and every fd-1 emitter, and its digests — twenty now, each frozen from the release that added it — are identical on x86_64, under qemu-aarch64 and on a real Raspberry Pi 4; the eleven from v1.0.0 have not moved on any release since the freeze. Assertion counts and the release history live in [`docs/development/state.md`](docs/development/state.md) and the [CHANGELOG](CHANGELOG.md).

The TTY surface works on Linux and on AGNOS: every syscall-touching entry point has an AGNOS form over the kernel's own calls, so consumers stay platform-blind on both. Echo-off, input flush and a per-fd `tty_isatty` need agnos ≥ 1.57.13, and a terminal emulator window's own size ≥ 1.57.17; on an older kernel those calls fail or fall back as their docstrings say. Raw mode is always refused there. What each call answers on AGNOS is in [`state.md`](docs/development/state.md) § Surface. macOS/BSD is deliberately out of scope.

Start from [`docs/examples/raw_loop.cyr`](docs/examples/raw_loop.cyr) — the full raw-mode / alt-screen / signalfd / restore-on-every-exit-path shape, runnable.

Consume it via `cyrius deps` against the `dist/darshana.cyr` bundle — no need to copy `cyim/src/tty.cyr` anymore. The bundle needs **cyrius ≥ 6.7.2** since 1.3.0 (it uses `const`), and **≥ 6.7.22** for an AGNOS build since 1.8.0; darshana itself is built and tested on the version pinned in [`cyrius.cyml`](cyrius.cyml). Bumping an existing dep: [`docs/guides/upgrading.md`](docs/guides/upgrading.md).

## Build

```sh
cyrius deps                                          # resolve stdlib
cyrius build programs/smoke.cyr build/darshana-smoke # compile-link smoke
cyrius distlib                                       # produce dist/darshana.cyr + .deps
cyrius test tests/darshana.tcyr tests/pty.tcyr tests/identity.tcyr
bash scripts/ci.sh all                               # every CI gate, exactly as CI runs it
```

Bare `cyrius test` is not the way to run the suites: it also picks up
`tests/agnos.tcyr`, which only builds `--agnos` (see
[getting-started](docs/guides/getting-started.md)).

## Consumers

- [cyim](https://github.com/MacCracken/cyim) — vim-like editor (the donor; extracted its `src/tty.cyr` into here)
- [chakshu](https://github.com/MacCracken/chakshu) — AI-augmented system monitor (drove the M2 TUI extensions)
- [anuenue](https://github.com/MacCracken/anuenue) — drove the truecolor / relative-cursor / color-mode helpers, and proposed the SGR scanner
- [bannermanor](https://github.com/MacCracken/bannermanor) — figlet-equivalent banner generator (drove the SGR color helpers)
- [kii](https://github.com/MacCracken/kii) — image → ANSI/ASCII converter (`tty_winsize` to size art to the terminal, every escape it writes from the SGR, 256-color and truecolor composers, `tty_has_ctl` as its filename check; asked for `tty_winsize_px` for its Sixel lane)
- [thoth](https://github.com/MacCracken/thoth) — rich-TUI agent shell (vendors the bundle by copy)
- [jalwa](https://github.com/MacCracken/jalwa) — raw mode, alt screen, cursor
- [darshini](https://github.com/MacCracken/darshini) — directory lister (SGR colors; `tty_sanitize_buf` on every filename it echoes)
- [agora](https://github.com/MacCracken/agora) — `tty_sgr_buf` composition and `tty_sanitize_buf` on every line of user text it sends

Per-consumer pins are in [`state.md`](docs/development/state.md) § Consumers.

## Scope

| In | Out |
|----|-----|
| Linux termios modes — raw, non-blocking raw, echo-off for passwords — their restore, and input flush | macOS BSD termios layout (deferred until a consumer asks) |
| ANSI escape helpers (alt-screen, clear, cursor, SGR color incl. compound `CSI a;b;c m`) | Widget toolkit / form controls |
| Cursor positioning, visibility, save/restore; scroll region | Render loop + frame scheduling |
| Mouse-reporting and bracketed-paste enable/disable | Decoding the reports they produce (input) |
| Window title (OSC 0, sanitized) and clipboard (OSC 52) | Color management: palettes, quantizers, `NO_COLOR`/`TERM` negotiation |
| Window-size query (`TIOCGWINSZ` on Linux; on AGNOS the console's grid, or a terminal emulator window's own size), and the window's pixel size where the terminal reports it (`tty_winsize_px`) | Event/input dispatch system |
| Signal delivery via `signalfd` — `tty_open_signalfd` / `tty_close_signalfd` / `tty_read_signal` + `TTY_SIGMASK_*` | Tab/window/pane management |
| Making untrusted text safe for the terminal — `tty_sanitize_buf`, UTF-8 or Latin-1, and the reject-only `tty_has_ctl` ([ADR 0004](docs/adr/0004-output-sanitization.md)) | |
| Reading SGR colour codes in text a program displays — `tty_sgr_len`, and `tty_sgr_strip_buf` to remove them in place, chunk by chunk ([ADR 0006](docs/adr/0006-sgr-scanner.md)) | |
| | Signal-*handler* installation (`sigaction`) — routed through `signalfd` instead; see [ADR 0002](docs/adr/0002-state-restore-posture.md) |
| | Key-input decoding, and an AGNOS raw-keyboard reader — ruled out 2026-10-12; see [roadmap § Out of scope](docs/development/roadmap.md) |

Render loops, widgets, and event loops belong in the consumer. darshana is the primitive layer.

## License

GPL-3.0-only.
