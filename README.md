<div align="center">

<img src="./assets/icon.png" alt="Uplink app icon" width="96" height="96" />

# Uplink

**File transfer, refined.**<br />One calm workspace for SFTP, FTPS, FTP and S3, with diffs, rollbacks and a local MCP server.

<a href="https://github.com/cyberm00n-ger/uplink-releases/releases/latest"><img src="https://img.shields.io/github/v/release/cyberm00n-ger/uplink-releases?style=flat-square&color=7c3aed&label=release" alt="Latest release" /></a> <img src="https://img.shields.io/badge/macOS-signed%20%26%20notarized-18181b?style=flat-square&logo=apple&logoColor=white" alt="macOS, signed and notarized" /> <img src="https://img.shields.io/badge/Linux-AppImage%20%26%20.deb-18181b?style=flat-square&logo=linux&logoColor=white" alt="Linux, AppImage and .deb" />

[**Download**](#download) · [Features](#features) · [MCP server](#mcp-server) · [Security](#security) · [Website](https://cyberm00n-ger.github.io/uplink-releases/)

<br />

<img src="./assets/hero.webp" alt="Uplink uploading several files in parallel to a production server over SFTP" width="100%" />

</div>

## Download

| Platform | Works on | File |
| :--- | :--- | :--- |
| **macOS**, Apple Silicon | M1 and newer | [Uplink-0.9.3-arm64.dmg](https://github.com/cyberm00n-ger/uplink-releases/releases/download/v0.9.3/Uplink-0.9.3-arm64.dmg) |
| **macOS**, Intel | x86_64 | [Uplink-0.9.3.dmg](https://github.com/cyberm00n-ger/uplink-releases/releases/download/v0.9.3/Uplink-0.9.3.dmg) |
| **Linux**, AppImage | x86_64, updates itself | [Uplink-0.9.3.AppImage](https://github.com/cyberm00n-ger/uplink-releases/releases/download/v0.9.3/Uplink-0.9.3.AppImage) |
| **Linux**, .deb | Ubuntu, Debian, Mint, Pop!_OS | [uplink_0.9.3_amd64.deb](https://github.com/cyberm00n-ger/uplink-releases/releases/download/v0.9.3/uplink_0.9.3_amd64.deb) |

Older versions are on the [releases page](https://github.com/cyberm00n-ger/uplink-releases/releases).

<details>
<summary><b>Installation steps</b></summary>

**macOS:** Open the `.dmg` and drag Uplink into Applications. Later updates install from **Settings → Updates**.

**Linux, AppImage** (recommended, because it updates itself):

```bash
chmod +x Uplink-0.9.3.AppImage
./Uplink-0.9.3.AppImage
```

**Linux, .deb:**

```bash
sudo dpkg -i uplink_0.9.3_amd64.deb
```

</details>

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="./assets/diff.webp" alt="Changes view with a line-by-line diff of checkout.js" width="100%" />
      <h3>See the diff before you sync</h3>
      <p>Compare local and remote files line by line, then upload only what changed. Exclude filters work like a <code>.gitignore</code>.</p>
    </td>
    <td width="50%" valign="top">
      <img src="./assets/agents.webp" alt="Dialog asking to approve a file write requested by an AI agent" width="100%" />
      <h3>Your AI agent asks, you approve</h3>
      <p>Connect Claude Code, Cursor, Antigravity or Codex through the local MCP server. Every write or delete waits for your OK.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="./assets/rollbacks.webp" alt="Rollbacks panel listing file snapshots with Restore buttons" width="100%" />
      <h3>Undo a bad deploy</h3>
      <p>Uplink snapshots remote files before overwriting them. One click on Restore brings the old version back.</p>
    </td>
    <td width="50%" valign="top">
      <img src="./assets/lock.webp" alt="Uplink lock screen asking for the workspace password" width="100%" />
      <h3>Locked until it's you</h3>
      <p>Protect all saved servers with Touch ID or a passcode. Uplink can lock itself after inactivity or when your Mac sleeps.</p>
    </td>
  </tr>
</table>

### More features

| Area | What you get |
| :--- | :--- |
| **Protocols** | SFTP (password, SSH key, SSH agent, ProxyJump), FTPS, FTP, and S3 including Cloudflare R2 and MinIO |
| **Transfers** | Up to 6 parallel streams on SFTP and S3, bandwidth limits, resume, and a choice for every conflict: overwrite, skip, if newer or resume |
| **Production guard** | Tag servers as `DEV`, `STAGING` or `PROD`. Live servers get a red bar and an extra confirmation before deletes |
| **Editing** | Quick Editor (`Space`), or open files in VS Code, Cursor or Zed and upload on save |
| **Shell and search** | Run remote commands in the built-in SSH shell and search subfolders with `⌘⇧F` |
| **Import** | Bring servers over from `~/.ssh/config` and FileZilla (`sitemanager.xml`) |
| **Workspace** | Tabs, server folders, favorites, a `⌘K` command palette and a macOS menu bar icon, in English and German |

### 13 themes

<img src="./assets/themes.webp" alt="Uplink in four themes: Rift Violet, Nordic Fjord, Kyoto Mist and Hermes" width="100%" />

<p align="center"><sub>Rift Violet, Nordic Fjord, Kyoto Mist and Hermes</sub></p>

## MCP server

Turn it on in **Settings → AI / MCP**, click **Copy MCP Config** and paste the result into your client:

```json
{
  "mcpServers": {
    "uplink": {
      "url": "http://127.0.0.1:47321/mcp",
      "headers": {
        "Authorization": "Bearer <your-generated-token>"
      }
    }
  }
}
```

| Mode | Tools the agent can use |
| :--- | :--- |
| **Read-Only** (default) | `uplink_list_servers`, `uplink_list_files`, `uplink_read_file` |
| **Approve Writes** | The above, plus `uplink_write_file` and `uplink_delete_file`. Each call opens an approval dialog in Uplink |

- The server listens on `127.0.0.1` only and requires a 256-bit token.
- Agents never see passwords or SSH keys.
- Uplink takes a rollback snapshot before an approved write.
- While Uplink is locked, every request gets `423 Locked`.

## Security

- **Credentials** are encrypted through your OS keychain (macOS Keychain, GNOME Keyring or KWallet) and never leave the main process.
- **SSH host keys** are verified. Uplink shows you the fingerprint before the first connection.
- **The passcode** is stored as a salted `scrypt` hash, with a cooldown after failed attempts.
- **The app** runs with Electron's sandbox and context isolation on, Node integration off, and a strict CSP.
- **Crash reports** are off by default. If you turn them on, usernames, emails, IPs and tokens are removed first.

## Feedback

Found a bug or missing something? [Open an issue](https://github.com/cyberm00n-ger/uplink-releases/issues).

<div align="center">
  <br />
  <sub>Built by <a href="https://github.com/cyberm00n-ger">Sebastian Haas</a></sub>
</div>
