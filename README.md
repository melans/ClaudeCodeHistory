# Claude Code History Explorer

A single-file HTML application for browsing and viewing Claude AI project sessions stored locally in `~/.claude/projects`.

## 🌟 Features

- **📁 Tree View Explorer**: Hierarchical folder structure with expandable/collapsible nodes
- **💬 Chat Display**: WhatsApp/iMessage-style interface for viewing conversations
- **⭐ Favorites System**: Star sessions for quick access with localStorage persistence
- **🎨 Multiple Dark Themes**: Choose from 7 dark themes (Dark, Black, Midnight, Cobalt, Dracula, Monokai, Nord)
- **📤 Export Options**: Export conversations to Markdown (.md) or PDF
- **🔍 Search Functionality**: Search through projects and sessions
- **📐 Resizable Sidebar**: Drag to resize the sidebar to your preference
- **⌨️ Keyboard Shortcuts**: 
  - `Ctrl/Cmd + F`: Focus search
  - `Ctrl/Cmd + E`: Export to Markdown
  - `Ctrl/Cmd + P`: Export to PDF
  - `Escape`: Clear search

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- Claude AI project files stored in `~/.claude/projects`

### Installation
1. Download `ClaudeCodeHistory.html`
2. Open it in your web browser
3. Click "Load ~/.claude/projects" and select your projects folder

### Usage
1. **Load Projects**: Click the "Load ~/.claude/projects" button and select your Claude projects directory
2. **Navigate**: Click on folders to expand them and view sessions
3. **View Sessions**: Click on any session to view the chat conversation
4. **Favorite Sessions**: Click the star (☆) next to any session to add it to favorites
5. **Change Theme**: Use the theme buttons in the header (D, B, M, C, Dr, Mk, N)
6. **Export**: Use the 📝 button for Markdown or 📑 for PDF export
7. **Search**: Use the search box to filter projects and sessions

## 🎨 Available Themes

| Theme | Description |
|-------|-------------|
| **Dark** | Default dark theme with blue accents |
| **Black** | Pure black background for OLED displays |
| **Midnight** | Deep blue/purple tones |
| **Cobalt** | Ocean-inspired blue theme |
| **Dracula** | Popular Dracula color scheme |
| **Monokai** | Classic Monokai colors |
| **Nord** | Arctic-inspired Nord palette |

## 📸 Screenshots

### Main Interface
- Tree view on the left showing projects and sessions
- Chat display on the right with message bubbles
- Favorites section above the tree for quick access

### Features in Action
- Resizable sidebar by dragging the divider
- Starred sessions appear in the Favorites section
- Selected sessions are highlighted in both tree and favorites
- Export buttons appear when a session is selected

## 🛠️ Technical Details

- **Single File**: No dependencies, everything contained in one HTML file
- **Local Storage**: Favorites and preferences saved locally
- **File API**: Uses browser's File API to read local directories
- **Responsive**: Adapts to different screen sizes
- **Performance**: Efficient handling of large session files

## 👥 Authors

- **Dr. Mohamed Elansary** - *Primary Author* - [anssary@gmail.com](mailto:anssary@gmail.com)
- **Claude Code (Opus 4.1)** - *Co-Author* - Linux Version (claude-opus-4-1-20250805)

## 📄 License

This project is licensed under the MIT License - see below for details:

```
MIT License

Copyright (c) 2025 Dr. Mohamed Elansary

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

## 📝 Version History

- **v1.0.0** (August 11, 2025) - Initial release
  - Full feature set with favorites, themes, export, and search
  - Support for Claude Code project structure
  - Seven dark theme options

## 🔗 Links

- **GitHub Repository**: [https://github.com/melans/ClaudeCodeHistory](https://github.com/melans/ClaudeCodeHistory)
- **Author's GitHub**: [https://github.com/melans](https://github.com/melans)

## 💡 Tips

- Use favorites to bookmark important sessions for quick access
- Click a favorite to automatically expand the tree and scroll to the session
- The sidebar width and theme preference are saved automatically
- Export to Markdown for easy sharing or further editing
- Export to PDF for archiving or printing conversations

---

Made with ❤️ for the Claude AI community