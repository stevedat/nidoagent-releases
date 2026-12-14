<p align="center">
  <img src="assets/OG-Banner-1200x630.png" alt="NidoAgent — Autonomous AI Coding IDE, Native APM & Apple Remote Control" width="100%" />
</p>

<p align="center">
  <strong>English</strong> · <a href="docs/README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="https://github.com/stevedat/nidoagent-releases/releases/latest"><img src="https://img.shields.io/github/v/release/stevedat/nidoagent-releases?style=flat-square&label=Release&color=10b981" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/macOS-13.4%2B%20Apple%20Silicon-0f172a?style=flat-square&logo=apple&logoColor=white" alt="macOS Apple Silicon" />
  <img src="https://img.shields.io/badge/Windows%20%7C%20Linux-x64-334155?style=flat-square" alt="Windows and Linux x64" />
  <a href="https://github.com/stevedat/homebrew-tap"><img src="https://img.shields.io/badge/Homebrew-stevedat%2Ftap%2Fnidoagent-FBB040?style=flat-square&logo=homebrew&logoColor=black" alt="Homebrew Cask" /></a>
  <a href="https://agent.nido-holdings.com"><img src="https://img.shields.io/badge/Website-agent.nido--holdings.com-0284c7?style=flat-square" alt="Website" /></a>
</p>

# NidoAgent

Autonomous AI Coding IDE for orchestrating parallel CLI agents on Git worktrees — with a 4-stage Compact Cockpit, local CLI auth auto-detection, built-in **NidoPulse** native APM (`:18080`), embedded browser/emulator CLI, and **NidoBridge** remote control.

---

## Direct Downloads

| Platform | Package | Notes |
| :--- | :--- | :--- |
| **macOS · Apple Silicon (`arm64`)** | [**NidoAgent-mac-arm64.dmg**](https://github.com/stevedat/nidoagent-releases/releases/latest/download/NidoAgent-mac-arm64.dmg) | `v1.5.0` · `271.4 MB` · macOS 13.4+ (M1–M4) · Developer ID signed + Hardened Runtime · V8 Bytecode |
| **Windows 10 / 11 (`x64`)** | [**NidoAgent-win-x64.exe**](https://github.com/stevedat/nidoagent-releases/releases/download/v1.0.0/NidoAgent-win-x64.exe) | `v1.0.0` · `153.8 MB` · NSIS installer (`v1.5.0` CI build pending) |
| **Linux (`x86_64`)** | [**NidoAgent-linux-x64.AppImage**](https://github.com/stevedat/nidoagent-releases/releases/download/v1.0.0/NidoAgent-linux-x64.AppImage) | `v1.0.0` · `178.1 MB` · Portable AppImage (`v1.5.0` CI build pending) |

### Homebrew (macOS Apple Silicon)

```bash
brew install --cask stevedat/tap/nidoagent
```

---

## Highlights (`v1.5.0`)

- **Compact Cockpit (4-Stage Flow + Compact ⇄ Pro):** Streamlined `Build → Cross-Check → Preview/Emulator → Ship` workspace with multi-agent cross-check arena, live Pulse auto-fix drawer, and pre-ship security readiness gate.
- **Zero-Friction Local CLI Auth:** Automatically detects active local credentials for Claude Code, Codex, Gemini CLI, OpenCode, Cursor Agent, Pi, and Aider — with 1-click browser sign-in when unauthenticated.
- **NidoPulse Native APM (`localhost:18080`) & Auto-Healer:** Embedded Rustrak APM + 79 MCP tools, sidebar error badges, mobile crash catcher (`adb logcat` / `xcrun simctl`), and zero-prompt self-healing without Docker.
- **Hardened Runtime & Performance Upgrade:** Electron `43.8.10` (CISA KEV Chromium fixes), Node `24.22.3` (19 CVE patches), macOS socket peer-UID hardening (`orca-socket-owner`), ~100 MB dependency reduction, and virtualized terminal/diff rendering.

---

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/01_parallel_multi_agent_worktrees.png" alt="Parallel multi-agent Git worktrees" width="100%" /></td>
    <td width="50%"><img src="assets/screenshots/02_ai_diff_review_and_pr_lifecycle.png" alt="AI diff review and PR lifecycle" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Parallel Multi-Agent Git Worktrees</b></sub></td>
    <td align="center"><sub><b>AI Diff Review & PR Lifecycle</b></sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshots/03_unified_cli_browser_and_emulators.png" alt="Unified CLI browser and mobile emulators" width="100%" /></td>
    <td width="50%"><img src="assets/screenshots/04_nidopulse_apm_and_auto_healer.png" alt="NidoPulse native APM and Auto-Healer" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Unified CLI, Embedded Browser & Mobile Emulators</b></sub></td>
    <td align="center"><sub><b>NidoPulse Native APM (:18080) & Auto-Healer</b></sub></td>
  </tr>
</table>

### Ecosystem Architecture

<p align="center">
  <img src="assets/screenshots/architecture_ecosystem_overview.png" alt="NidoAgent architecture overview" width="100%" />
</p>

---

## Verify SHA-256 Checksums

Download [`SHA256SUMS.txt`](https://github.com/stevedat/nidoagent-releases/releases/latest/download/SHA256SUMS.txt) alongside your installer and verify:

```bash
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

- **All Releases:** [GitHub Releases](https://github.com/stevedat/nidoagent-releases/releases)
- **Website:** [agent.nido-holdings.com](https://agent.nido-holdings.com)
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/stevedat/nidoagent-releases/issues)
