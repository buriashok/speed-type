# 🚀 Speed Type Test

A console-based typing speed test built with Python, featuring real-time WPM/CPM tracking and color-coded feedback.

![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

![Typing Test Demo](https://github.com/OpenGenus/typing-speed-python/blob/main/demo/typingtestgif.gif)

---

## ✨ Features

- ⚡ Real-time **WPM** and **CPM** calculation
- 🎨 Color-coded feedback — correct (Magenta) / incorrect (Cyan)
- ⏱️ Live elapsed timer
- 🔊 Audio feedback (enhanced version)
- 🎭 Celebration animation on completion
- ⌨️ Backspace support for corrections

---

## 📦 Installation

```bash
git clone https://github.com/buriashok/speed-type.git
cd speed-type
```

**Install dependencies:**

```bash
# Windows
pip install windows-curses pygame

# macOS / Linux (curses is pre-installed)
pip install pygame
```

---

## 🚀 Usage

| Version | Command | Description |
|---------|---------|-------------|
| Simple  | `python simpleTypingTest.py` | No audio, lightweight |
| Enhanced | `python typingTest.py` | Includes sound effects |

### Controls

| Key | Action |
|-----|--------|
| **Any character** | Type the test text |
| **Backspace** | Delete last character |
| **ESC** | Exit |
| **Any key** (after completion) | Restart |

---

## 📁 Project Structure

```
speed-type/
├── demo/                      # Demo assets
├── sounds/                    # Audio files
├── simpleTypingTest.py        # Basic version
├── typingTest.py              # Enhanced version (with audio)
├── README.md
└── LICENSE
```

---

## 🔬 How Speed Is Calculated

```python
cpm = int(len(typed_text) / (seconds_passed / 60))
wpm = round(cpm / 5, 2)  # 1 word = 5 characters
```

---

## 🤝 Contributing

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/YourFeature`)
3. Commit and push your changes
4. Open a Pull Request

---

## 📄 License

[MIT License](LICENSE)

---

Made with ❤️ by [buriashok](https://github.com/buriashok)
