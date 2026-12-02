# graft

![Vibe-Coded](https://img.shields.io/badge/Pure-vibe%20coded-FFD60A?style=for-the-badge&labelColor=222)

A small Rust CLI that downloads **only a subfolder** of a GitHub repository into a target directory.

## Usage

CLI mode:

```bash
graft <owner/repo> <subpath> [dest] [--ref <ref>] [--list] [--token <token>]
```

- `owner/repo` — e.g. `vercel/next.js`
- `subpath` — folder inside the repo, e.g. `examples`
- `dest` — where to extract (defaults to repo name)
- `--ref` — branch/tag/commit (default `HEAD`)
- `--list` — print entries instead of downloading
- Auth for private repos: `--token`, `GITHUB_TOKEN`, `GH_TOKEN`, or automatically the
  stored token from `gh auth login` (via `gh auth token`). No setup needed if the GitHub CLI is logged in.

Interactive mode (double-click the exe, or run with no args): prompts for repo, subpath, destination, ref.

## Build

```bash
cargo build --release
# binary at target/release/graft.exe
```

## "install" equivalent

There is no `npm install`. Dependencies are managed by Cargo:

```bash
cargo build          # fetches crates + compiles
cargo run -- <args>  # build + run
```

## Installation

1. Download the binary (.exe) from the [Releases](https://github.com/fazle-rabbi-dev/graft/releases/tag/v0.1.0) page on GitHub.
2. Place `graft.exe` somewhere on your machine, e.g. `D:\Tools\graft\graft.exe`.
3. You can double-click `graft.exe` to run it interactively — it will prompt you for repo, subpath, destination, and ref.

## Make `graft` available globally (run from any terminal)

To run `graft` from any command prompt or PowerShell without typing the full path:

1. Press `Win`, type **"Edit the system environment variables"**, and press Enter.
2. Click **Environment Variables**.
3. Under **System variables**, select **Path**, then click **Edit**.
4. Click **New**, paste the folder containing `graft.exe` (e.g. `C:\Tools\graft`), then click **OK**.
5. Click **OK** on all open dialogs.
6. **Restart any open terminal** windows for the change to take effect.

You can now run `graft` from any terminal window.
