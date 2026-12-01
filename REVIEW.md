# Review guide

## What failure looks like here
- The user's database loses data: a migration that doesn't upgrade an existing `feeds.db`, an import/export that drops read state or settings, or an import that removes the backup before the new copy is known good.
- Read state goes wrong: articles marked read that weren't opened or marked, `m`/`A` acting on the wrong article or feed, Olästa dropping an article under the cursor.
- Two feedhatch processes fight: both fetch, neither fetches, or the socket handoff between daemon and TUI breaks.
- An install path (`install.sh`, packages, README "With Go") leaves a broken binary, launcher or user service.
- Docs that drift: a key in the README Keys table or the `?` help screen that the code doesn't have, or the reverse.
- A `-dev` or `-mock` run that touches the real database or socket.

## Always needs a human
- `internal/store/migrations/**`, `internal/store/transfer.go` (import/export)
- `install.sh`, `packaging/**`, `.goreleaser.yaml`, `.github/workflows/**`
- `go.mod` (module path and Go version affect `go install` and releases)
- `internal/server/**` (unix socket that other programs can send events to)

## Skip
- `bin/`, `dist/`, `go.sum`

## Accepted trade-offs
- The list footer drops hints from the end; `{/} kategori` is last, so it only shows from about 101 columns. `m läst/oläst` takes priority.
- Builds without `-X main.version` print the VCS version Go records (e.g. `v0.1.3-0.…+dirty`), not `dev`.
- The `.desktop` entry runs `feedhatch` from `PATH`, in `install.sh` and the README "With Go" section alike.
- README shell blocks are POSIX `sh`; fish users adapt them.

## Rules
- Every finding cites file:line; no guesses from names.
- Max 3 nits per review.
- No style or formatting findings; `make format-check` and `make lint` own those.
- UI text is Swedish; README and code comments are English.
- A changed key or footer hint needs the README Keys table and the help text in `internal/tui/view.go` checked too.
- A change to TUI behavior needs a test in `internal/tui/` (they drive the model with `press(...)` and `sizedModel`).

## Summary format
Start with the finding count. If nothing needs fixing, say so in one line.
