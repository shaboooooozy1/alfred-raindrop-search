# AGENTS.md

## Cursor Cloud specific instructions

### What this is
Single product: the **"Search Raindrop.io" Alfred workflow** — a macOS [Alfred](https://www.alfredapp.com) workflow written in **Go** using the [`deanishe/awgo`](https://github.com/deanishe/awgo) (AwGo) library. It is a **CLI-style binary** (`raindrop_alfred`) that Alfred invokes with a command as the first arg (`search`, `local_search`, `refresh_cache`, `browse`, `select_collection`, `save_bookmark`, `authserver`, `logout`, ...). There is **no server, database, or container** to stand up; the only external dependency is the third-party **Raindrop.io** REST API + OAuth.

### Build / lint / test / run
- Dependencies: `go mod download` (resolves `go.mod`/`go.sum`). This is the only install step and is the update script.
- **Build (real targets):** the production target is macOS only. `build.sh` cross-compiles `darwin/amd64` + `darwin/arm64` and merges them with `lipo`. `go build` for the darwin targets works from Linux; verify with:
  `GOOS=darwin GOARCH=amd64 go build -o /tmp/rd raindrop_main.go raindrop_common.go client_code.go raindrop_authserver.go raindrop_search.go raindrop_add.go raindrop_local.go`
- **Lint:** `GOOS=darwin GOARCH=amd64 go vet ./...`
- **Tests:** there are **no `*_test.go` files**; `go test ./...` reports "no test files".

### Non-obvious gotchas
- **`build.sh` does NOT run on Linux**: it calls `lipo` (an Apple/Xcode tool) which is not present on Linux. Use plain `go build` (per-arch, no `lipo`) to compile-check; only macOS can produce the merged universal binary.
- **macOS-only at runtime**: the OAuth token is stored in the **macOS Keychain** via AwGo, which shells out to `/usr/bin/security`. On Linux that binary is absent, so token reads fail and any auth-requiring command (`search`, `logout`, etc.) returns the "not authenticated" / "Failed to remove token from Keychain" Alfred item. This is expected — true end-to-end use requires macOS + Alfred 5 + a Raindrop.io account.
- **OAuth credentials are blank in source**: `client_code.go` ships with empty `client_id`/`client_secret`. To exercise the full auth flow you must register an app at https://app.raindrop.io/#/settings/apps/dev and fill them in. (The authorize URL in `raindrop_common.go` hardcodes a fallback `client_id`, but token exchange still needs the values from `client_code.go`.)
- **Running the binary directly** (for a quick smoke test on Linux) requires the Alfred env vars AwGo expects, e.g. `alfred_workflow_bundleid`, `alfred_workflow_cache`, `alfred_workflow_data`, `alfred_version`. With those set, `./raindrop_alfred search` emits valid Alfred feedback JSON.
- End-user install/usage is documented in `README.md`; build prerequisites are in the header comments of `build.sh`.
