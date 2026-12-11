# YAPG-Desktop-Phoenix
<div align="center">

# 🦅 YAPG-Desktop-Phoenix

**The next generation of Yet Another Password Generator. Reborn in Rust.**

[![Rust](https://img.shields.io/badge/rust-%23000000.svg?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Tauri](https://img.shields.io/badge/tauri-%2324C8DB.svg?style=for-the-badge&logo=tauri&logoColor=white)](https://tauri.app/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Hackin.Dev](https://img.shields.io/badge/Made%20by-Hackin.Dev-red?style=for-the-badge)](#)

*Simple. Blazingly fast. Absolutely secure.*

</div>

---

## 📖 About the Project

**YAPG-Desktop-Phoenix** is a complete rewrite of the classic YAPG (Yet Another Password Generator) for desktop platforms. Moving away from older tech, we chose **Rust** to ensure maximum performance, memory safety, and bulletproof security for your passwords.

The "Phoenix" symbolizes the rebirth of the project — bringing the beloved features of our Android app to Windows, macOS, and Linux, but faster and safer than ever before.

> ⚠️ **Note about the legacy version:** The original HTML-based **YAPG-Desktop** is not abandoned! It will continue to be supported and updated alongside the new Rust/Phoenix version. We love both our children. ❤️

## 🔥 Key Features

* 🦀 **Built with Rust:** Blazing fast execution and memory safety.
* 🚀 **Powered by Tauri:** Super lightweight desktop apps with a modern web-based UI.
* 🔐 **Cool Security:** Our security is just straight-up cool. We don't mess around when it comes to keeping your passwords safe.
* 🛡️ **100% Offline:** No internet connection required, no telemetry, no data leaks. Your passwords stay on your machine.
* 💻 **Cross-Platform:** Compiles natively for Windows, macOS, and Linux.
* 🎨 **Modern UI:** Minimalist and distraction-free interface.
* 🔗 **Open Source:** Fully transparent code, open for audits and contributions.

## 🚀 Tech Stack

* **Language:** [Rust](https://www.rust-lang.org/) 🦀
* **Framework:** [Tauri](https://tauri.app/) (Rust Backend + HTML/CSS/JS Frontend)

## 🛠️ Build from Source

Make sure you have [Rust](https://rustup.rs/) and [Node.js](https://nodejs.org/) installed on your system.

```bash
# Clone the repository
git clone https://github.com/YAPGst/YAPG-Desktop-Phoenix.git

# Go to the project directory
cd YAPG-Desktop-Phoenix

# Install frontend dependencies (if any)
npm install

# Build and run in development mode
npm run tauri dev

# Build the final executable for production
npm run tauri build
