# 📚 BookShelf

> Reading Tracker — AI-generated full-stack web application

Personal library manager with reading progress, book reviews, genre stats, and reading goal challenges.

**Built by [MiMo](https://100t.xiaomimimo.com/)** 🤖

---

## 📸 Screenshots

### Dashboard View
![BookShelf Dashboard](screenshots/project_BookShelf_dashboard.png)

### Full Page
![BookShelf Full Page](screenshots/project_BookShelf_full.png)

---

## ✨ Features

- Book card library
- Reading progress bars
- Genre statistics chart
- Reading goal tracker
- Review & rating system
- Currently reading shelf

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────┐
│                  BookShelf Frontend                  │
├─────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│  │ index.html│  │ style.css │  │  script.js   │  │
│  │  (Layout) │  │ (Styling) │  │ (Logic+Data) │  │
│  └──────────┘  └──────────┘  └──────────────┘  │
│        │              │              │           │
│        └──────────────┼──────────────┘           │
│                       │                          │
│              ┌────────▼────────┐                 │
│              │   DOM Rendering  │                 │
│              │   Event Handlers │                 │
│              │   Chart Canvas   │                 │
│              └─────────────────┘                 │
└─────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

```bash
# Clone
git clone https://github.com/Kania-agent/BookShelf.git
cd BookShelf

# Install & Run
npm install
npm start
```

---

## 🛠️ Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — Flexbox + Grid layout, responsive design
- **JavaScript** (ES6+) — DOM manipulation, Canvas API
- **Canvas API** — Data visualization charts

---

## 📄 License

MIT © Kania-agent

---

*This project was built as part of the [MiMo](https://100t.xiaomimimo.com/) developer grant program.*
