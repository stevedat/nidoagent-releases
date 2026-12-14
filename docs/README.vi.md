<p align="center">
  <img src="../assets/OG-Banner-1200x630.png" alt="NidoAgent — Môi trường lập trình AI tự trị, Native APM & Điều khiển từ xa" width="100%" />
</p>

<p align="center">
  <a href="../README.md">English</a> · <strong>Tiếng Việt</strong>
</p>

<p align="center">
  <a href="https://github.com/stevedat/nidoagent-releases/releases/latest"><img src="https://img.shields.io/github/v/release/stevedat/nidoagent-releases?style=flat-square&label=Release&color=10b981" alt="Bản phát hành mới nhất" /></a>
  <img src="https://img.shields.io/badge/macOS-13.4%2B%20Apple%20Silicon-0f172a?style=flat-square&logo=apple&logoColor=white" alt="macOS Apple Silicon" />
  <img src="https://img.shields.io/badge/Windows%20%7C%20Linux-x64-334155?style=flat-square" alt="Windows và Linux x64" />
  <a href="https://github.com/stevedat/homebrew-tap"><img src="https://img.shields.io/badge/Homebrew-stevedat%2Ftap%2Fnidoagent-FBB040?style=flat-square&logo=homebrew&logoColor=black" alt="Homebrew Cask" /></a>
  <a href="https://agent.nido-holdings.com"><img src="https://img.shields.io/badge/Website-agent.nido--holdings.com-0284c7?style=flat-square" alt="Trang chủ" /></a>
</p>

# NidoAgent

Môi trường điều phối đa tác nhân lập trình AI tự trị trên Git Worktrees — tích hợp giao diện **Compact Cockpit** 4 chặng, tự động nhận diện tài khoản CLI nội bộ, hệ thống giám sát lỗi **NidoPulse** Native APM (`:18080`), CLI điều khiển trình duyệt/giả lập di động và cầu nối từ xa **NidoBridge**.

---

## Tải Nhanh Bộ Cài Trực Tiếp

| Hệ điều hành | Gói cài đặt | Ghi chú |
| :--- | :--- | :--- |
| **macOS · Apple Silicon (`arm64`)** | [**NidoAgent-mac-arm64.dmg**](https://github.com/stevedat/nidoagent-releases/releases/latest/download/NidoAgent-mac-arm64.dmg) | `v1.5.0` · `271.4 MB` · macOS 13.4+ (M1–M4) · Ký số Developer ID + Hardened Runtime · V8 Bytecode |
| **Windows 10 / 11 (`x64`)** | [**NidoAgent-win-x64.exe**](https://github.com/stevedat/nidoagent-releases/releases/download/v1.0.0/NidoAgent-win-x64.exe) | `v1.0.0` · `153.8 MB` · Bộ cài NSIS (`v1.5.0` đang chờ CI) |
| **Linux (`x86_64`)** | [**NidoAgent-linux-x64.AppImage**](https://github.com/stevedat/nidoagent-releases/releases/download/v1.0.0/NidoAgent-linux-x64.AppImage) | `v1.0.0` · `178.1 MB` · AppImage độc lập (`v1.5.0` đang chờ CI) |

### Cài đặt qua Homebrew (macOS Apple Silicon)

```bash
brew install --cask stevedat/tap/nidoagent
```

---

## Điểm Mới Nổi Bật (`v1.5.0`)

- **Compact Cockpit (4 chặng + chuyển đổi Compact ⇄ Pro):** Luồng `Build → Cross-Check → Preview/Emulator → Ship` tinh gọn với đối chiếu đa Agent, ngăn Pulse Auto-Fix trực tiếp và cổng rà soát bảo mật trước khi phát hành.
- **Tự nhận diện CLI Auth nội bộ:** Tự động đọc phiên đăng nhập sẵn có của Claude Code, Codex, Gemini CLI, OpenCode, Cursor Agent, Pi, Aider và mở luồng đăng nhập trình duyệt 1 chạm khi chưa xác thực.
- **NidoPulse Native APM (`localhost:18080`) & Auto-Healer:** Đóng gói sẵn Rustrak APM + 79 công cụ MCP, huy hiệu lỗi theo từng repo trên Sidebar, bắt crash giả lập Android/iOS và tự sửa lỗi không cần Docker.
- **Nâng cấp Bảo mật & Hiệu năng:** Electron `43.8.10` (vá CISA KEV Chromium), Node `24.22.3` (19 bản vá CVE), bảo vệ socket theo peer-UID trên macOS (`orca-socket-owner`), cắt giảm ~100 MB thư viện dư thừa và tối ưu tốc độ render terminal/diff.

---

## Hình Ảnh Sản Phẩm

<table>
  <tr>
    <td width="50%"><img src="../assets/screenshots/01_parallel_multi_agent_worktrees.png" alt="Điều phối đa tác nhân song song trên Git Worktrees" width="100%" /></td>
    <td width="50%"><img src="../assets/screenshots/02_ai_diff_review_and_pr_lifecycle.png" alt="So sánh Diff AI và quản lý vòng đời PR" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Điều Phối Đa Tác Nhân Song Song Trên Git Worktrees</b></sub></td>
    <td align="center"><sub><b>So Sánh Diff AI & Vòng Đời Pull Request</b></sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="../assets/screenshots/03_unified_cli_browser_and_emulators.png" alt="CLI hợp nhất, trình duyệt nhúng và giả lập di động" width="100%" /></td>
    <td width="50%"><img src="../assets/screenshots/04_nidopulse_apm_and_auto_healer.png" alt="NidoPulse Native APM và Auto-Healer" width="100%" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>CLI Hợp Nhất, Trình Duyệt Nhúng & Giả Lập Di Động</b></sub></td>
    <td align="center"><sub><b>NidoPulse Native APM (:18080) & Auto-Healer</b></sub></td>
  </tr>
</table>

### Kiến Trúc Hệ Sinh Thái

<p align="center">
  <img src="../assets/screenshots/architecture_ecosystem_overview.png" alt="Kiến trúc tổng thể NidoAgent" width="100%" />
</p>

---

## Kiểm Chứng Toàn Vẹn SHA-256

Tải tệp [`SHA256SUMS.txt`](https://github.com/stevedat/nidoagent-releases/releases/latest/download/SHA256SUMS.txt) cùng bộ cài và kiểm tra:

```bash
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

- **Toàn bộ bản phát hành:** [GitHub Releases](https://github.com/stevedat/nidoagent-releases/releases)
- **Trang chủ:** [agent.nido-holdings.com](https://agent.nido-holdings.com)
- **Báo lỗi & Góp ý tính năng:** [GitHub Issues](https://github.com/stevedat/nidoagent-releases/issues)
