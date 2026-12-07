[Uploading readme_md.md…]()
# 🎨 Skribbl.io Clone — Draw & Guess Web Game

A complete, single-file browser clone of **Skribbl.io** built with **HTML5**, **CSS3 (Tailwind CSS)**, and **Vanilla JavaScript**—featuring customizable avatars, an interactive drawing canvas with flood fill and undo, smart AI bots with step-by-step vector sketches, close-guess detection, sound effects, and a final podium celebration.

## ✨ Features

- **Avatar Customizer & Room Setup**: Customize player color, eyes, mouth, and hat accessories with live SVG previews, choose round counts (`2–5`), draw timers (`30s–90s`), AI bot count (`2–5`), game mode (`Solo vs Smart Bots` or `Local Pass & Play`), and custom word lists.
- **Full Drawing Toolkit**:
  - Smooth mouse and touch drawing on HTML5 `<canvas>`
  - 22-color palette and 4 brush sizes
  - **Brush (`B`)**, **Flood Fill Bucket (`F`)**, **Eraser (`E`)**, **Undo (`Ctrl+Z` / `Cmd+Z`)**, and **Clear Canvas**
- **Smart AI Bots & Procedural Drawings**:
  - AI opponents (`DoodleKing`, `SketchyCat`, `PixelArt`, `InkMaster`, `CrayonKid`) draw multi-color vector illustrations stroke-by-stroke and submit realistic guesses and typos.
- **Guessing & Hint System**:
  - Real-time chat and guess evaluation with **Levenshtein distance** close-guess alerts (`"'word' is close!"`)
  - Gradual letter hints revealed as the timer counts down
  - Web Audio API sound effects (with mute toggle) and a 3-place podium with confetti at game over

## 🚀 Play & Host on GitHub Pages

1. Save the game code as `index.html` and place `README.md` in your repository root.
2. Push both files to a **Public** GitHub repository.
3. Go to **Settings > Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, and save.
4. Open your live GitHub Pages URL once deployment completes.

## ⌨️ Keyboard Shortcuts (While Drawing)

| Key | Action |
| :--- | :--- |
| `B` | Switch to Brush |
| `F` | Switch to Flood Fill Bucket |
| `E` | Switch to Eraser |
| `Ctrl + Z` / `Cmd + Z` | Undo Last Stroke |

## 👩‍💻 Creator

Created by **Preeti Bharti**

## 📄 License

This project is open-source and free to use for learning, personal portfolios, and fun!
