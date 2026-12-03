# Window Switcher for macOS

<p align="center">
  <img src="Resources/AppIcon-CobaltAzure.png" width="128" height="128" alt="Window Switcher Icon" style="border-radius: 28px;" />
</p>

<p align="center">
  <strong>The fast, elegant window switcher designed for macOS.</strong><br>
  Cycle through individual windows with live previews, fluid keyboard navigation, and an authentic Apple Liquid Glass interface.
</p>

<p align="center">
  <a href="https://github.com/TheLegend96/WindowSwitcher/releases/latest">
    <img src="https://img.shields.io/github/v/release/TheLegend96/WindowSwitcher?color=007AFF&label=Download%20Latest%20DMG" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Platform-macOS%2014%2B-000000?logo=apple" alt="macOS 14+" />
  <img src="https://img.shields.io/badge/Architecture-Apple%20Silicon-blue" alt="Apple Silicon Native" />
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License" />
</p>

---

<p align="center">
  <img src="docs/images/switcher-hero.png" width="850" alt="Window Switcher HUD" />
</p>

## Why Window Switcher?

macOS Command-Tab switches between *entire applications*, not individual windows. If you have five browser windows or multiple code editor projects open, macOS bunches them all together.

**Window Switcher solves this.** It brings true window-by-window switching to your Mac with:
- **Individual Window Targeting**: Jump directly to any open document, tab, or editor instantly.
- **Shottr-Style Screen Text Recognition (OCR)**: Press `⌥ Option + W` (or customizable trigger) to drag a selection box on your active screen and copy text from any application, image, or video directly to your clipboard.
- **Authentic Apple Liquid Glass HUD**: Built with native macOS system materials, subtle specular light-catch borders, and smooth continuous squircle curvature.
- **Hardware-Accelerated 60 FPS Previews**: Powered by Apple’s ScreenCaptureKit engine directly on the GPU for zero-lag, instant visual updates.
- **Search While Switching**: Simply start typing any word to immediately filter your open windows in real-time.
- **100% Free & Open**: No subscriptions, no ads, no "Pro" paywalls.

---

## Download & Installation

<p align="center">
  <img src="docs/images/install-guide.png" width="900" alt="How to Install Window Switcher on macOS (4-Step Gatekeeper & Permissions Guide)" />
</p>

### Option 1: Direct Download (Recommended)
1. **[Download WindowSwitcher.dmg](https://github.com/TheLegend96/WindowSwitcher/releases/latest)** from the latest release.
2. Open `WindowSwitcher.dmg` and drag **WindowSwitcher.app** into your **Applications** folder, then double-click it to launch.
3. If macOS displays **"WindowSwitcher" Not Opened** (malware / unverified developer check because this open-source app isn't Apple-notarized):
   - Click **`Done`** (do **not** click *Move to Trash*).
   - Open **System Settings → Privacy & Security**, scroll down to the **Security** section, click **`Open Anyway`** next to *WindowSwitcher*, and authenticate with Touch ID or your Mac password.
4. When the onboarding window appears, click **`Grant Access`** for two on-device permissions:
   - **Accessibility**: Needed to detect global shortcut triggers and switch active windows.
   - **Screen Recording**: Needed by Apple ScreenCaptureKit to stream live 60 FPS previews and capture screenshots (100% private and on-device).

<details>
<summary>Alternative for advanced users: authorize via Terminal</summary>

```bash
xattr -cr /Applications/WindowSwitcher.app
```

</details>

---

### Option 2: 1-Line Terminal Quick Install
Automatically downloads the latest release, installs it to `/Applications`, configures Gatekeeper permissions, and launches the app:
```bash
curl -fsSL https://raw.githubusercontent.com/TheLegend96/WindowSwitcher/main/install-app.sh | bash
```

---

### 🔒 100% Private, Local & Open Source
- **Zero Network Tracking**: Window Switcher does not make any telemetry calls or track analytics.
- **On-Device GPU Mirroring**: Previews are rendered directly via Apple's local ScreenCaptureKit GPU pipeline and never leave your Mac.
- **Inspect the Code**: Every line of code is open-source and auditable right here on GitHub.

---

## ⌨️ How to Use

| Action | Shortcut |
| :--- | :--- |
| **Cycle forward** through open windows | Hold `⌥ Option` and tap `Tab` (or `⌘ Command + Tab`) |
| **Cycle backward** | Hold `⌥ Option + ⇧ Shift` and tap `Tab` |
| **Switch & focus window** | Release the modifier key (`⌥ Option` or `⌘ Command`) |
| **Close a window directly** | Press `W` while highlighting any window card |
| **Instant filter / search** | Type letters while the switcher is open (e.g. `Figma`, `Code`, `Safari`) |
| **Navigate with arrows or mouse** | Use `←` / `→` arrow keys or hover and click with your trackpad |
| **Capture & copy screen text (OCR)** | Press `⌥ Option + W` (customizable) and drag a box |
| **Cancel switcher / selection** | Press `Esc` |

---

## Screenshot & Backdrop Studio + Designed for macOS

Capture any window or screen region and open it straight in the infinite-canvas Studio (`Space`/two-finger pan, pinch/two-finger zoom, Hand tool `H`):
- **Backdrops & Mac Wallpapers**: Wrap captures with curated macOS Sequoia/Sonoma/Ventura wallpapers, custom PNG/JPEG/animated GIF backdrops, gradients, or inline color picker — without jagged shadow halos.
- **Area-Selectable Grab Text (`G`)**: Drag to select any exact region and copy crisp on-device Vision OCR text.
- **Annotate, Spotlight & Export**: Crop (`K`), Redact/Blur (`B`), Marker Highlight (`P`), Spotlight (`S`), Step Counters (`N`), Arrow Callouts (`A`), Text (`T`), Boxes (`R`), Spacing Ruler (`D`), and Copy/Save/Pin.

<p align="center">
  <img src="docs/images/designer-studio.png" width="850" alt="Screenshot & Backdrop Studio" />
</p>

<p align="center">
  <img src="docs/images/settings-appearance.png" width="850" alt="Appearance Settings" />
</p>

- **Customizable Appearance**: Choose between live window thumbnails, clean app icons, or compact text titles.
- **Optics & Glass Craft**: Fine-tune background opacity, specular hairline highlights, corner curvature, and drop shadow depth.
- **Screen OCR & Controls**: Customize your activation shortcut and text recognition hotkey with complete freedom.

<p align="center">
  <img src="docs/images/settings-controls.png" width="850" alt="Controls & Screen OCR Settings" />
</p>

- **Automatic In-App Updates**: Check for the latest releases directly from Settings with one click.

<p align="center">
  <img src="docs/images/settings-general.png" width="850" alt="General Settings & In-App Updates" />
</p>

---

## 🛠️ For Developers: Building from Source

If you want to modify the source code or build the project yourself:

### Prerequisites
- macOS 14.0 (Sonoma) or newer
- Apple Silicon Mac (M1/M2/M3/M4)
- Xcode Command Line Tools (`xcode-select --install`)

### Compile & Run
```bash
# Clone the repository
git clone https://github.com/TheLegend96/WindowSwitcher.git
cd WindowSwitcher

# Build the signed application bundle
./build.sh

# Install into /Applications and launch
./install.sh
```

To create a clean, shareable `.dmg` installer:
```bash
./create_dmg.sh
```

---

## 📄 License

This project is licensed under the MIT License.
