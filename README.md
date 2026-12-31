# ACT3 MCP Server

MCP (Model Context Protocol) server for **ACT3 AI Filmmaking**. It lets Claude
Code — and any other MCP client — drive your ACT3 productions in natural
language: create projects, inspect scenes and shots, edit cast blocking and
cinematography, and regenerate video.

> Ask Claude Code: *"For scenes 3 through 20, if Alex is in the shot and it's an
> exterior, seat him when he isn't speaking and have him running when he is."*
> Claude uses the ACT3 tools to walk the shots and apply the change.

## Two ways to connect

**1. By web address, with nothing to install.** In ChatGPT, Claude, Cursor or any other
app that can add an MCP server, add this address, sign in to ACT3 in the browser and
press **Allow**:

```
https://api.act3ai.com/mcp
```

In Claude Code: `claude mcp add --transport http act3 https://api.act3ai.com/mcp -s user`,
then `/mcp` to sign in. Disconnect any time in ACT3 under **Settings › API Keys**.

**2. With the program in this repo.** Choose this one when you want ACT3 to read and
write files on your own disk: scripts, photos, finished videos.

The program runs locally on your machine, authenticates to ACT3 on your behalf,
and proxies tool calls to the ACT3 backend. New capabilities added to ACT3 show
up automatically — no upgrade required.

---

## Requirements

- An ACT3 account (<https://app.act3ai.com>)

That's it. This repo ships **prebuilt binaries** — there is no runtime to
install, nothing to compile, and no Node.js, Python, or Go toolchain needed.

## Install

Clone this repo and run the installer for your platform.

**macOS / Linux**

```bash
git clone https://github.com/ACT3ai/mcp.git
cd mcp
./install.sh
```

**Windows** (PowerShell)

```powershell
git clone https://github.com/ACT3ai/mcp.git
cd mcp
.\install.ps1
```

The installer detects your operating system and CPU, copies the matching binary
onto your PATH, and runs it once to confirm it works. It then signs you in to
ACT3 (opens your browser, skipped if already signed in), registers the server
with Claude Code for all your projects, and runs a final status check.

Prefer to do those steps yourself? `ACT3_SKIP_LOGIN=1 ACT3_SKIP_CLAUDE=1
./install.sh` (Windows: `.\install.ps1 -SkipLogin -SkipClaude`) copies the
binary only.

<details>
<summary>Installing by hand instead</summary>

The binaries live under `bin/`, one directory per platform. Pick the one that
matches your machine and copy it anywhere on your PATH:

| Your machine | Binary |
| --- | --- |
| Mac, Apple Silicon (M1–M4) | `bin/Mac-Apple_Silicon/act3-mcp` |
| Mac, Intel | `bin/Mac-Intel_CPU/act3-mcp` |
| Linux, x86-64 | `bin/linux-amd64/act3-mcp` |
| Linux, ARM | `bin/linux-arm64/act3-mcp` |
| Windows, x86-64 | `bin/windows-amd64/act3-mcp.exe` |
| Windows, ARM | `bin/windows-arm64/act3-mcp.exe` |

Not sure which Mac you have? Click the Apple menu → About This Mac. If it lists a
**chip** (M1, M2, M3, M4), it is Apple Silicon; if it lists a **processor**
(Intel Core), it is Intel. Every Mac sold since late 2020 is Apple Silicon.

On Linux, run `uname -m` — `x86_64` is the x86-64 build, `aarch64` is the ARM
one. On Windows, check `$env:PROCESSOR_ARCHITECTURE`.

The Linux builds are statically linked, so they run on any distribution without
worrying about glibc versions.

</details>

### Where the installer puts it

| Platform | Default location |
| --- | --- |
| macOS / Linux | `/usr/local/bin` if writable, otherwise `~/.local/bin` |
| Windows | `%LOCALAPPDATA%\Programs\act3-mcp` |

Override it with `ACT3_INSTALL_DIR=~/bin ./install.sh`, or
`.\install.ps1 -InstallDir C:\tools\bin`. The installer never asks for `sudo` or
administrator rights; if it can't write to a system directory it falls back to a
per-user one.

## Log in

```bash
act3-mcp login
```

This opens your browser to `app.act3ai.com` and asks you to approve this computer
(no password on that screen). The credential is stored at `~/.act3/credentials.json`
(file mode `0600`) — and when the Claude Code CLI (`claude`) is installed, login
finishes the job by **registering the server with Claude Code automatically**,
for all your projects. Run `/mcp` in Claude Code and `act3` is there.

Check the connection any time with:

```bash
act3-mcp status
```

## Connect it to Claude Code

Normally nothing to do — `act3-mcp login` registers the server for you (and
leaves an existing registration untouched). To do it by hand, or on a machine
where you skipped that:

```bash
claude mcp add act3 -s user -- act3-mcp serve
```

> Without `-s user` the server is registered for the current directory only and
> will not appear in `/mcp` anywhere else.

Or add it by hand to `.mcp.json` / your Claude Code config:

```json
{
  "mcpServers": {
    "act3": {
      "command": "act3-mcp",
      "args": ["serve"]
    }
  }
}
```

Then in Claude Code, run `/mcp` to confirm `act3` is connected. That's it — ask
for the filmmaking changes you want.

### Claude Desktop

Same block, added to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "act3": { "command": "act3-mcp", "args": ["serve"] }
  }
}
```

---

## CLI reference

| Command            | What it does                                              |
| ------------------ | -------------------------------------------------------- |
| `act3-mcp serve`   | Run the MCP server on stdio (default; clients launch this)|
| `act3-mcp login`   | Authenticate and store credentials                        |
| `act3-mcp logout`  | Remove stored credentials                                 |
| `act3-mcp status`  | Show auth + backend connectivity and tool count           |
| `act3-mcp help`    | Full help                                                 |

## Configuration

All optional — defaults work for production.

| Variable          | Default                     | Purpose                                     |
| ----------------- | --------------------------- | ------------------------------------------- |
| `ACT3_MODE`       | `production`                | Which ACT3 to talk to. This build has one mode, `production` |
| `ACT3_API_URL`    | `https://api.act3ai.com`    | Backend base URL                            |
| `ACT3_APP_URL`    | derived from `ACT3_API_URL` | Dashboard base URL, where the login screen lives |
| `ACT3_API_KEY`    | —                           | API key override (skips stored creds; good for CI) |
| `ACT3_CONFIG_DIR` | `~/.act3`                   | Where credentials are stored                |
| `ACT3_LOG_LEVEL`  | `info`                      | `error` \| `warn` \| `info` \| `debug` (logs to stderr) |
| `ACT3_SET_ID`     | —                           | The 4D set a request means when it names none: a set id (or a plain-ASCII set name). Sent with every call |

Every variable except `ACT3_API_KEY` and `ACT3_SET_ID` also has a flag form — `--mode`,
`--api-url`, `--app-url`, `--config-dir`, `--log-level` — given **after** the
subcommand (`act3-mcp status --api-url …`). A flag beats the environment
variable.

URLs must be `https://`. The one exception is `http://` to this machine
(`localhost`, `127.0.0.1`, `::1`); anything else is refused at startup so a
credential is never sent in cleartext.

The server does not read a `.env` file. Export the variables in your shell, or
hand them to Claude Code with `-e` (see below) so they are set when it launches
the server. [.env.example](./.env.example) lists them all with comments.

### Using a local backend

`ACT3_MODE` accepts one value, `production`, and it is the default. You point
the server at a different ACT3 — say a backend running on this machine — with
the URL variables, not with a mode.

Set the URLs, log in against that backend, then register a second server entry
that carries the same variables. Give it its own `ACT3_CONFIG_DIR`: a credential
is bound to the backend that issued it, so a local login would otherwise
overwrite your production credential (and vice versa).

```bash
export ACT3_API_URL=http://localhost:8080    # the backend API
export ACT3_APP_URL=http://localhost:8081    # its dashboard, when on a different host or port
export ACT3_CONFIG_DIR=~/.act3-local         # keep this login apart from production

act3-mcp login       # browser opens at ACT3_APP_URL; or: act3-mcp login --api-key
act3-mcp status      # the Backend / App lines confirm where you are
```

`act3-mcp login` registers the server with Claude Code for **production** only
(and leaves an existing registration alone), so register the local one by hand,
under its own name, with the variables attached. Both entries can coexist:

```bash
claude mcp add act3-local -s user \
  -e ACT3_API_URL=http://localhost:8080 \
  -e ACT3_APP_URL=http://localhost:8081 \
  -e ACT3_CONFIG_DIR=~/.act3-local \
  -- act3-mcp serve
```

Or in `.mcp.json` / `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "act3-local": {
      "command": "act3-mcp",
      "args": ["serve"],
      "env": {
        "ACT3_API_URL": "http://localhost:8080",
        "ACT3_APP_URL": "http://localhost:8081",
        "ACT3_CONFIG_DIR": "~/.act3-local"
      }
    }
  }
}
```

When only `ACT3_API_URL` is set, the dashboard URL is derived from it
(`api.` becomes `app.`; a `localhost` URL is used as-is). Set `ACT3_APP_URL`
whenever the login screen lives somewhere else.

## Updating

```bash
git pull && ./install.sh
```

(Windows: `git pull; .\install.ps1`. Re-running is safe — it skips the login
and Claude Code steps when they are already done.)

## Troubleshooting

- **`act3-mcp: command not found`** — the install directory isn't on your PATH.
  The installer prints the exact line to add to your shell profile; add it and
  open a new terminal.
- **`Not authenticated`** — run `act3-mcp login` (or set `ACT3_API_KEY`).
- **`ACT3 rejected the credentials (401/403)`** — your key was revoked or is for
  a different environment. Run `act3-mcp login` again.
- **`Cannot reach ACT3 backend`** — check `ACT3_API_URL` and your network.
- **`refusing to use http://… — ACT3 credentials must not be sent in cleartext`**
  — the URL is plain `http://` to a host that is not this machine. Use
  `https://`, or `localhost` / `127.0.0.1` for a backend running locally.
- **`saved for …, but you are in production mode (…)`** — the stored credential
  was issued by a different backend than the one you are pointing at. Run
  `act3-mcp login` again with the same variables set, or keep the two apart
  with `ACT3_CONFIG_DIR` (see [Using a local backend](#using-a-local-backend)).
- **`Unknown ACT3_MODE`** — this build has one mode, `production`. Unset
  `ACT3_MODE`, and use `ACT3_API_URL` to point at a different backend.
- **Claude Code shows no tools** — run `act3-mcp status`; it prints the number
  of tools the backend exposes.
- **macOS: *"cannot be opened because the developer cannot be verified"*** —
  clear the quarantine flag: `xattr -d com.apple.quarantine $(which act3-mcp)`.
- **Windows: *"running scripts is disabled on this system"*** — allow the
  installer for this session only:
  `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`.

## License

MIT — see [LICENSE](./LICENSE).
