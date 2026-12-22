<div align="center">

<img src="./assets/icon.png" alt="Uplink Logo" width="112" height="112" />

# Uplink

**The modern, Touch-ID-locked SFTP, FTPS, FTP & S3 workspace built for the AI era.**  
Fast dual-pane file transfers, Git-style inline diffs, 1-click rollbacks, and a built-in local MCP server — for **macOS** & **Linux**.

<p>
  <a href="https://github.com/cyberm00n-ger/uplink-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/cyberm00n-ger/uplink-releases?style=for-the-badge&color=a78bfa&label=Latest%20Release" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/macOS-Apple%20Silicon%20%26%20Intel-18181b?style=for-the-badge&logo=apple&logoColor=white" alt="macOS Apple Silicon & Intel" />
  <img src="https://img.shields.io/badge/Linux-AppImage%20%26%20.deb-18181b?style=for-the-badge&logo=linux&logoColor=white" alt="Linux AppImage & deb" />
  <img src="https://img.shields.io/badge/Apple-Signed%20%26%20Notarized-10b981?style=for-the-badge" alt="Apple Signed & Notarized" />
  <img src="https://img.shields.io/badge/MCP-Built--in%20AI%20Gateway-7c3aed?style=for-the-badge" alt="Built-in MCP Server" />
</p>

<br />

### Download Uplink

<table>
  <tr>
    <td align="center" width="25%">
      <strong>macOS (Apple Silicon)</strong><br />
      <sub>M1 / M2 / M3 / M4 · Signed & Notarized</sub><br /><br />
      <a href="https://github.com/cyberm00n-ger/uplink-releases/releases/download/v0.9.3/Uplink-0.9.3-arm64.dmg">
        <img src="https://img.shields.io/badge/Download_.dmg-arm64-a78bfa?style=for-the-badge&logo=apple&logoColor=white" alt="Download macOS Apple Silicon" />
      </a>
    </td>
    <td align="center" width="25%">
      <strong>macOS (Intel)</strong><br />
      <sub>x86_64 · Signed & Notarized</sub><br /><br />
      <a href="https://github.com/cyberm00n-ger/uplink-releases/releases/download/v0.9.3/Uplink-0.9.3.dmg">
        <img src="https://img.shields.io/badge/Download_.dmg-x64-6366f1?style=for-the-badge&logo=apple&logoColor=white" alt="Download macOS Intel" />
      </a>
    </td>
    <td align="center" width="25%">
      <strong>Linux (AppImage)</strong><br />
      <sub>Universal · Auto-Updates</sub><br /><br />
      <a href="https://github.com/cyberm00n-ger/uplink-releases/releases/download/v0.9.3/Uplink-0.9.3.AppImage">
        <img src="https://img.shields.io/badge/Download_.AppImage-x64-10b981?style=for-the-badge&logo=linux&logoColor=white" alt="Download Linux AppImage" />
      </a>
    </td>
    <td align="center" width="25%">
      <strong>Linux (.deb)</strong><br />
      <sub>Ubuntu / Debian / Mint / Pop!_OS</sub><br /><br />
      <a href="https://github.com/cyberm00n-ger/uplink-releases/releases/download/v0.9.3/uplink_0.9.3_amd64.deb">
        <img src="https://img.shields.io/badge/Download_.deb-amd64-3b82f6?style=for-the-badge&logo=debian&logoColor=white" alt="Download Linux deb" />
      </a>
    </td>
  </tr>
</table>

<sub>
  <a href="https://github.com/cyberm00n-ger/uplink-releases/releases">All Releases & Checksums</a> ·
  <a href="https://cyberm00n-ger.github.io/uplink-releases/">Download Website</a> ·
  <a href="https://github.com/cyberm00n-ger/uplink-releases/issues">Report an Issue</a>
</sub>

</div>

---

## Why Uplink?

Traditional FTP clients either look stuck in 2005 or lack modern security and AI-era workflows. **Uplink** combines a calm, Linear/Raycast-inspired interface with pro-grade transfer performance, hardware-backed security, and native AI agent integration.

### Highlights

| Feature | Description |
| :--- | :--- |
| **Multi-Protocol Engine** | Native support for **FTP**, **FTPS** (TLS + self-signed cert toggle), **SFTP** (Password, SSH Key, **SSH Agent**, **ProxyJump**), and **S3 / Cloudflare R2 / MinIO**. |
| **Built-in Local MCP Server** | Connect **Claude Code, Cursor, Antigravity & Codex** to your active server tabs over `127.0.0.1` — with **Read-Only** mode or **Human-in-the-Loop Write Approval**. Agents never see passwords or SSH keys. |
| **Touch ID & Lockdown Mode** | Lock your entire server vault with native **macOS Touch ID** + salted `scrypt` fallback passcode, auto-lock timer, and sleep lock. |
| **Git-Style Inline Diff & Sync** | Inspect line-by-line diffs between local and remote files before syncing, with customizable `.gitignore`-style exclude filters. |
| **Production-Guard & Tags** | Tag servers as `DEV`, `STAGING`, or `PROD` with color-coded badges, top-edge warning bars, and extra confirmation before deleting on live servers. |
| **1-Click Safe Rollbacks** | Automatically snapshots remote files before overwriting — roll back a bad deploy in a single click from the Rollbacks dock. |
| **Fast Parallel Transfers** | Up to **6× parallel streams** on SFTP & S3, configurable bandwidth throttling, transfer resume, and an overwrite conflict resolver (*Overwrite / Skip / If Newer / Resume / Apply to All*). |
| **External Editor & Quick Edit** | Built-in Quick Editor (`Space`, `⌘F` find, `⌘S` save) + **Open in External Editor** (VS Code, Cursor, Zed) with live auto-upload on save. |
| **Integrated SSH Shell & Search** | Run remote shell commands right from the dock (`SSH Shell`) and recursively search remote subdirectories (`⌘⇧F`). |
| **Effortless Migration** | 1-click import from **`~/.ssh/config`** (including `ProxyJump` & `IdentityFile`) and **FileZilla (`sitemanager.xml`)**. |
| **Modern Workspace** | Multi-tab sessions (double-click to rename), drag-and-drop server folders, `⌘K` Command Palette, 13 curated themes (*Rift Violet* + 6 *Atmospheres* + 6 *Minimal*), DE/EN localization, and native macOS Menu Bar Tray. |

---

## Built-in MCP Server (AI Gateway)

Enable **Settings → AI / MCP** and click **Copy MCP Config** to connect Claude Desktop, Cursor, Antigravity, or Codex in seconds:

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

- **Localhost only (`127.0.0.1`)** with a 256-bit Bearer token.
- **Read-Only** by default (`uplink_list_servers`, `uplink_list_files`, `uplink_read_file`).
- **Approve Writes** mode unlocks `uplink_write_file` and `uplink_delete_file` — every write/delete pops up an approval modal inside Uplink and captures a rollback snapshot automatically.
- **Lockdown-aware:** Automatically returns `423 Locked` whenever Uplink is locked.

---

## Security & Privacy

- **Zero plaintext secrets:** Server passwords, SSH passphrases, and S3 secret keys are encrypted via your OS Keychain (`macOS Keychain` / `GNOME Keyring` / `KWallet`) and never leave the Electron main process.
- **Hardened Electron runtime:** `sandbox: true`, `contextIsolation: true`, `nodeIntegration: false`, strict CSP, `0600` local file permissions, SSH Host-Key verification (`known_hosts.json`), and passcode brute-force cooldown.
- **Apple Signed & Notarized:** Official Developer ID signed & Apple notarized macOS builds with automatic in-app updates.
- **100% Opt-in Diagnostics:** Crash & error reporting is off by default and automatically scrubs usernames, emails, IPs, and tokens.

---

## Installation

### macOS
1. Download **`Uplink-0.9.3-arm64.dmg`** (Apple Silicon) or **`Uplink-0.9.3.dmg`** (Intel).
2. Open the `.dmg` and drag **Uplink** into **Applications**.
3. Future updates install automatically via **Settings → Updates**.

### Linux (AppImage — Recommended for Auto-Updates)
```bash
chmod +x Uplink-0.9.3.AppImage
./Uplink-0.9.3.AppImage
```

### Linux (Debian / Ubuntu / Mint / Pop!_OS)
```bash
sudo dpkg -i uplink_0.9.3_amd64.deb
```

---

<div align="center">
  <sub>Built with care by <a href="https://github.com/cyberm00n-ger">Sebastian Haas</a> · Feedback & Bug Reports welcome in <a href="https://github.com/cyberm00n-ger/uplink-releases/issues">Issues</a>.</sub>
</div>
