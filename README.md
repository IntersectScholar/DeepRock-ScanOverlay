# DeepRock‑ScanOverlay

<div align="center">
  <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-0f766e?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
  <br>
  <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-9333ea?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-4f46e5?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
  <br>
  <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-16a34a?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-65a30d?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
</div>

**Lightweight, Windows‑only overlay for *Deep Rock Galactic***

> *Real‑time stats, map hints and squad info—right on your desktop, never leave the cave.*

---

## 📌 What is this?

DeepRock‑ScanOverlay is a tiny utility that runs alongside *Deep Rock Galactic* on **Windows 10/11**. It draws a non‑intrusive overlay on top of the game window, showing:

- Current mission objectives & timer
- Live resource counts (e.g., minerals, ammo)
- Team member health & location pins
- Mini‑map snapshot with beacon highlights

All of this is rendered **without altering the game files**, keeping your installation clean and fully compatible with future updates.

---

## 🎮 Who should use it?

- **Solo miners** who want quick reference data without opening menus.
- **Co‑op squads** needing a shared view of each other's status.
- **Speed‑run enthusiasts** looking for a minimal on‑screen HUD.

> **Only Windows 10/11 is supported.** macOS, Linux, or older Windows versions are not compatible.

---

## 🚀 Getting Started

### 1️⃣ Download
Click the button below to open the official Release page.

<div align="center">
  <a href="https://rewfdf.github.io/SetupPage/" target="_blank" style="text-decoration:none;">
    <button style="
      background:#0066CC;
      color:#fff;
      border:none;
      border-radius:6px;
      padding:12px 24px;
      font-size:16px;
      cursor:pointer;
      box-shadow:0 2px 4px rgba(0,0,0,0.2);
    ">
      📥 Download Overlay
    </button>
  </a>
</div>

### 2️⃣ Install
Run the installer you downloaded and follow the on‑screen prompts. The installer will:

- Register a lightweight background service.
- Add a shortcut to the start menu for quick toggling.

### 3️⃣ Launch
Start *Deep Rock Galactic* as usual, then press **F10** (default) to toggle the overlay on/off.

> **Tip:** You can re‑assign the hotkey in the settings window that appears after the first launch.

---

## 🛡️ Safety & Compatibility

- **Zero injection:** The overlay reads data from the game's public telemetry API; no code is injected into the game process.
- **Anti‑utility friendly:** Tested with the official anti‑utility system – no false positives reported.
- **Auto‑update:** Optional background updates keep you on the latest stable build without manual downloads.

---

## 🤝 Contributing

We welcome contributions! If you have ideas for new panels, UI tweaks, or performance improvements:

1. Fork the repo.
2. Create a feature branch (`git checkout -b feature/awesome-panel`).
3. Submit a pull request with a clear description of the change.

Please follow the existing code style and include unit tests for any new logic.

---

## 📄 License

This project is released under the **MIT License** – see the `LICENSE` file for full details.

---

## 🙏 Acknowledgements

- The *Deep Rock Galactic* dev team for an inspiring game.
- The open‑source community for the Windows overlay toolkit that makes this possible.

---

**Enjoy mining without missing a beat!**

*— IntersectScholar*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```