# This fork

Branch `fixes`: glow v3.1.0 with three changes that are open upstream, for wrapped Markdown that reads as written
and for search in the TUI, and a fix of ours for help in the TUI. `main` is upstream's, unchanged.

| Change | Upstream | Here |
|---|---|---|
| Newlines preserved only with `-n` (the CLI renderer always preserved them) | [glow #985](https://github.com/charmbracelet/glow/pull/985) | merged, conflict with v3.1.0 resolved |
| Soft line breaks in list items collapsed unless preserving newlines | [glamour #580](https://github.com/charmbracelet/glamour/pull/580) | `third_party/glamour`, used through `go.mod`'s `replace`: one commit adds glamour as upstream (the commit v3.1.0 requires), the next applies the PR |
| Less/vim-style search in the TUI pager: `/`, `n`, `N`, Esc | [glow #1042](https://github.com/charmbracelet/glow/pull/1042) | merged, conflicts resolved, its tests updated to v3.1.0's API |
| Help (`?`) in the TUI pager shown on screen: v3.1.0 pads the document to the full screen, pushing the help off its bottom | ours, not upstream | its own commit, with a test |

Each merge's commit message says how its conflicts were resolved. All dependencies are vendored (`vendor/`).

## Build

With Go (e.g. `pixi exec -s go -- …`), nothing fetched:

```sh
CGO_ENABLED=0 GOFLAGS=-mod=vendor GOPROXY=off go build -o glow .
CGO_ENABLED=0 GOFLAGS=-mod=vendor GOPROXY=off GOOS=darwin GOARCH=arm64 go build -o glow-darwin-arm64 .
```

Static binaries (no cgo); `glow --version` says "unknown (built from source)".

## Onto a newer upstream release

```sh
git remote add upstream https://github.com/charmbracelet/glow
git fetch upstream --tags
git rebase --rebase-merges <tag>     # this branch onto the release; resolve conflicts as the merge messages describe
```

Then update `third_party/glamour` to the glamour commit the release requires: replace the directory with that
commit's files (as the commit adding it did), reapply the commit applying glamour #580 (`git cherry-pick`), and run
`go mod tidy && go mod vendor`. Once upstream has merged a change, its commit here is dropped; once all three are in a
release, this fork is no longer needed.
