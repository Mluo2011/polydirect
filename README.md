# PolyDirect — Native Low-Latency Polymarket CLOB V2 Terminal

**Zero browser. Zero Electron. Zero WebView. Zero localhost web server.**
Pure native local apps sharing one ultra-low-latency Rust CLOB V2 engine across **Windows 10/11**, **macOS**, **Linux**, and **iOS / iPadOS** — built for traders who don't want browser tabs freezing during live events.

[![Release](https://github.com/Mluo2011/polydirect/actions/workflows/release.yml/badge.svg)](https://github.com/Mluo2011/polydirect/actions/workflows/release.yml)
[![Website](https://img.shields.io/badge/Website-polydirect.appdeck.org-1d4ed8)](https://polydirect.appdeck.org)
[![Latest Release](https://img.shields.io/github/v/release/Mluo2011/polydirect)](https://github.com/Mluo2011/polydirect/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> **Try without downloading:** Open the live 500-market Polymarket spread & L2 orderbook scanner directly in your browser at **[polydirect.appdeck.org](https://polydirect.appdeck.org)**.

![PolyDirect v0.3.2 Native Terminal](assets/polydirect-preview.png)

---

## Key Features (`v0.3.2`)

- **5m / 15m Chainlink & BTC Futures Overlay:** Track live Chainlink spot vs **Price to Beat**, 60s TWAP, Binance USD-M Futures reference, and countdown bar with 1-click **Next → / Auto** rollover and **5m 4-Up** (BTC/ETH/SOL/XRP) split grid.
- **1-Click L2 Price Ladder (DOM) & Quick Ticket:** Click bid/ask depth directly to trade, view live bid/ask imbalance, and use Market, Limit (GTC), Post-Only, FAK, FOK, Timed-FOK, Sweep, Scale-Entry, Green-Up (Cash Out / Free-Roll), and Auto Rules (Stop-Loss, Take-Profit, Trailing Stop, DripFeed).
- **Per-Market Live News:** Integrated zero-API-key news feed (`24h / 7d / All`, `EN / 中文`) isolated from the CLOB execution pool and automatically scoped to the active market.
- **Instant `$1,000` Paper Mode:** Opens directly into Paper Mode with live Polymarket CLOB V2 orderbooks and real-time feeds — **no wallet, private key, or sign-up required**.
- **Local-Only Vault & Official Bridge:** Optional live mode keeps keys strictly on your device encrypted with **Argon2id + AES-256-GCM**, signs orders locally with **EIP-712**, supports **CTF Split / Merge / Redeem**, and generates personal EVM, Solana, and BTC deposit addresses via Polymarket's official Bridge API.
- **Bilingual & Theme-Ready:** Instant **English / 简体中文** switcher and **Dark (Carbon Obsidian)** / **Light (Editorial Swiss)** themes.

---

## Verify Before Running (安全验证)

1. **100% open source (MIT):** Every release binary is compiled directly by GitHub Actions ([`release.yml`](.github/workflows/release.yml)) from this public repository.
2. **Signed checksums:** Verify both [`SHA256SUMS.txt`](https://github.com/Mluo2011/polydirect/releases/latest/download/SHA256SUMS.txt) and its secp256k1 signature [`SHA256SUMS.txt.sig`](https://github.com/Mluo2011/polydirect/releases/latest/download/SHA256SUMS.txt.sig) (signing public key: `02777e8a97560f25507fcb6ae6e5c7581ace90bf63f7115ef42e520c8134785e35`), or build from source yourself:
   - Linux / macOS: `sha256sum -c SHA256SUMS.txt` (macOS: `shasum -a 256 -c SHA256SUMS.txt`)
   - Windows PowerShell: `Get-FileHash .\PolyDirect-Setup.exe -Algorithm SHA256`
   - Build locally: `cargo build --release`
3. **Start in Paper Mode:** Practice with `$1,000` simulated balance before ever touching real funds.
4. **Local-only key custody:** Never import a cold hardware-wallet seed phrase into any hot trading app; always use a dedicated hot trading wallet.

---

## Downloads & Native Platforms

Grab pre-built binaries from **[polydirect.appdeck.org](https://polydirect.appdeck.org/#downloads)** or **[GitHub Releases](https://github.com/Mluo2011/polydirect/releases/latest)**:

| Platform | Tech Stack | Release Artifact |
| :--- | :--- | :--- |
| **Windows 10 / 11** | Pure Rust + `eframe`/`egui` GPU (`windows_subsystem = "windows"`, no WebView2) | `PolyDirect-Setup.exe` / `polydirect-windows-x86_64.exe` |
| **macOS (Apple Silicon)** | Pure Rust + `eframe`/`egui` GPU | `polydirect-macos-arm64` |
| **Linux** | Pure Rust + `eframe`/`egui` GPU (`glow` Wayland/X11) | `polydirect-linux-x86_64` |
| **iOS / iPadOS** | Native **SwiftUI + Apple Metal** statically linking Rust `libpolydesk_ffi.a` | `PolyDirect-iOS.ipa` (install via SideStore, AltStore, or Sideloadly) |

---

## Quick Start (Paper Mode → Optional Live Mode)

1. Download your platform's binary above and verify its SHA-256 digest against `SHA256SUMS.txt` (or build from source).
2. Launch PolyDirect — you start straight in **PAPER** mode with a simulated `$1,000` balance and live CLOB orderbooks.
3. *(Optional for live trading)* Open **+ Deposit / Wallet (钱包 / 充值)** to create or import a dedicated hot trading wallet into your local Argon2id + AES-256-GCM vault.
4. Fund `1:1` into Polygon `pUSD` collateral (`0xC011a7E12a19f7B1f670d46F03B03f3342E82DFB`) via the built-in **Official Bridge** (personal EVM, Solana, or BTC deposit address), keep a small amount of `POL` for on-chain CTF actions, and switch from **PAPER** to **LIVE**.

> **Safety & Eligibility:** Polymarket live trading requires age 18+ and an eligible jurisdiction. PolyDirect is independent open-source software and is not affiliated with Polymarket.

---

## Transparent Fees

- **Free & open source:** Downloading and using PolyDirect (including full Paper Mode) costs nothing.
- **Polymarket CLOB V2 Builder Fees:** Live matched orders include Polymarket's native on-chain Builder Fee routing (zero custody, zero extra gas, and zero latency impact). Applicable maker/taker rates are fetched read-only from Polymarket (`clob.polymarket.com`) and shown live above the order ticket before every fill.

---

## Build from Source

```bash
git clone https://github.com/Mluo2011/polydirect.git
cd polydirect
cargo test --offline
cargo build --release
```
