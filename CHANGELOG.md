# Changelog

## 0.1.9

### Internal

- **Cargo dependencies updated.** `axum-extra`, `mimalloc`.

## 0.1.8

### Internal

- **Cargo dependencies updated.** `tokio`.
- **Cargo dependencies updated.** `askama_datastar`, `jiff`, `rusqlite`.

## 0.1.7

### Internal

- **Shared release tasks.** `changelog`, `release` and a new `unreleased` (what is waiting to be released; exit 1 when nothing is) come from radiosilence/repo-tools at a pinned commit, in place of copies that had drifted.
- **Shared tasks from repo-tools' main.** `changelog`, `unreleased`, `release`, `fmt`, `audit` and `setup:hooks` come from radiosilence/repo-tools as a whole directory, so new shared tasks arrive without a change here; a task of the same name here still wins.
- **Pull requests run the checks and build nothing.** The release binaries and the container image are built on `main` alone, where they were already built again after every merge, so a pull request no longer holds the arm64 runners.
- **Dependencies are updated.** Every crate moves to its newest compatible release that is at least three days old.
- **Pull requests skip the security audit.** Pull requests run formatting, lint and tests; the security audit runs on `main`.
- **Git hooks shared from repo-tools.** `hk.pkl` replaces `lefthook.yml` and amends the hooks every Rust repository uses, so a fix to them reaches this one without a pull request. Commits now set unstaged changes aside while formatting, and check staged workflows and scripts with actionlint and shellcheck. Run `mise run setup:hooks` to install them.
- **The README begins with the logo.** It is the application's own icon, so the repository can be told by it on GitHub.
- **Templates are formatted with askama-analyzer 0.9.0, and CI requires it.** The check was advisory until they were.

## 0.1.6

### Internal

- **Cargo dependencies updated.** `cargo update` moves 7 crate(s) to their newest releases: `getrandom`, `hyper`, `memchr`, `r-efi`, `serde_json`, `signal-hook-registry`, `sync_wrapper`.

## 0.1.5

### Internal

- **Cargo dependencies updated.** `cargo update` moves 40 crate(s) to their newest releases: `anyhow`, `async-compression`, `brotli`, `brotli-decompressor`, `bytes`, `cc`, `compression-codecs`, `crc32fast`, `datastar`, `errno`, `find-msvc-tools`, `flate2`, `form_urlencoded`, `hashbrown`, `http`, `hyper`, `itoa`, `jiff`, `jiff-core`, `jiff-static`, `jiff-tzdb`, `mime`, `mio`, `pin-project-lite`, `rand`, `regex-automata`, `regex-syntax`, `rustc-hash`, `smallvec`, `sqlite-wasm-rs`, `syn`, `winnow`, `zlib-rs`, `zstd`, `zstd-safe`, `zstd-sys`.

## 0.1.4

### Changed

- **mimalloc is the global allocator.** It is faster than musl's allocator under concurrent load and returns freed memory to the system.

### Internal

- **askama-analyzer formats the templates.** `just fmt` runs its formatter, and CI runs `askama-analyzer fmt --check` as an advisory step until a later change formats the templates and makes it blocking. mise installs the latest release with its release-age wait off for this tool alone, since it is maintained alongside these projects and CI should run the release the editor runs.
- **séanced's name.** The documentation names séanced, slsk-mcp's new name, and links its repository at radiosilence/seanced.

## 0.1.3

### Changed

- **askama_datastar 0.1.2.** Fragment answers sent as `Html` vary on `Datastar-Request`, so a browser's cache keeps them apart from the page at the same address.

## 0.1.2

### Security

- **cookie 0.18.3.** RUSTSEC-2026-0594 found that private cookie nonces can repeat in a process that forks; the game's cookie is a plain one, so the advisory does not reach it, but the patched release clears the audit.

### Changed

- **Datastar 1.0.5, through askama_datastar.** The game's patches, its POST guard and Datastar's script come from the shared crate rather than code of the game's own, and Datastar moves from 1.0.4 to 1.0.5, which fixes reconnecting after a tab returns to the foreground.

### Fixed

- **Fonts are cached for good.** The stylesheet named them by bare URLs, which browsers rechecked every hour; it now names each by a fingerprinted URL, kept until a release changes it.
- **An overloaded or misbehaving request no longer takes others down with it.** Requests had no bounds; a body over 8 KiB is now refused, a request still going after 10 s ends with a 503, a panicking handler answers 500 instead of dropping the connection, and past 64 requests at once the surplus is turned away with a 503 rather than queued.
- **Deploys no longer stall for half a minute.** The server ignored the SIGTERM a rollout sends, as PID 1 in a scratch image has no default handler, so each restart waited out the grace period; it now keeps serving for five seconds while the ingress lets go, then finishes what is in flight and exits.

### Internal

- **The advisory audit runs `cargo audit` directly.** `rustsec/audit-check` reported through a check run it created and then updated, and the update sometimes came back 404, failing the job after a clean audit; `cargo audit`'s exit code is now the gate, as in koan.

## 0.1.1

### Changed

- **Brotli and zstd compression.** Pages, assets and fragment responses are now compressed with brotli or zstd when the browser accepts them, falling back to gzip; previously only gzip was built in.

## 0.1.0

### Added

- **Server-driven Tubele.** A port of Tubele to Rust (axum, askama, Datastar, Tailwind). The schedule, every board and every player's record live on the server, so no answer reaches the browser before its board is finished. Gameplay, clues, search, sharing and the Stories card match the original.
