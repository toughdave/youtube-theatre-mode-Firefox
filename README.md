# YouTube Auto-Theatre Mode Extension (Firefox)

A lightweight Firefox extension that automatically opens all YouTube videos in **Theatre Mode**.  
Works on Windows, macOS, and Linux.

---

## 📦 Installation

### 1. Download / Clone

Save these two files in a new folder called `youtube-theatre-mode-Firefox`:

- `manifest.json`
- `theatre.js`

---

### 2. Enable Extension Debugging

1. Open Firefox.
2. In the address bar, go to:  
   `about:debugging#/runtime/this-firefox`
3. Click **Load Temporary Add-on**.

---

### 3. Load the Extension

1. Select the `manifest.json` file inside your `youtube-theatre-mode-Firefox` folder.
2. The extension will now appear in your extensions list.

---

### 4. Test It

1. Open a new tab and go to any YouTube video.
2. The player should automatically switch to **Theatre Mode**.
3. Works for:
    - Videos opened directly
    - Videos opened in new tabs
    - Navigating within YouTube

---

## 🖥️ Platforms

- ✅ Windows
- ✅ macOS
- ✅ Linux

(Any system that supports Firefox.)

---

## 🔧 Troubleshooting

- If it doesn’t work, go to **about:addons** and make sure the extension is enabled.
- If you see flickering or glitches, reload the extension via **about:debugging**.
- Clearing cookies will not affect this extension — it always forces Theatre Mode.

---

## 🚀 Optional Tweaks

- Want **Fullscreen** instead of Theatre?  
Replace the logic in `theatre.js` with a call to the fullscreen button.  
- Tested on [Firefox](https://www.mozilla.org/firefox/).

---

## 📝 License

Free to use and modify for personal use.
