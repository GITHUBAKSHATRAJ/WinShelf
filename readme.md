<div align="center">
  <!-- You can replace this placeholder with your actual app logo later -->
  <img src="https://via.placeholder.com/150" alt="WinShelf Logo" width="120" height="120" />
  
  <h1>📚 WinShelf</h1>
  <p><strong>Your Intelligent, Local-First Knowledge Workspace for Windows</strong></p>
  
  <p>
    <a href="#features"><img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-blue?style=flat-square&logo=windows" alt="Platform"></a>
    <a href="#tech-stack"><img src="https://img.shields.io/badge/Framework-React%20Native-61DAFB?style=flat-square&logo=react" alt="React Native"></a>
    <a href="#tech-stack"><img src="https://img.shields.io/badge/Database-WatermelonDB-red?style=flat-square" alt="WatermelonDB"></a>
    <a href="#license"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License"></a>
  </p>
</div>

---

> **Note:** This project is currently in active development.

## 🎯 What is WinShelf?

The traditional bookmarking model is broken—resulting in cluttered, forgotten "link graveyards." **WinShelf** disrupts this by transforming static links into an active, intelligent workspace. 

Operating entirely on your local machine, WinShelf guarantees absolute privacy while delivering unprecedented speed through local AI models (Ollama) and high-performance databases (WatermelonDB). It is designed for power users, developers, and students who need to organize complex information, manage urgent priorities, and maintain deep focus.

<!-- You can replace this placeholder with a real screenshot of your app later -->
![WinShelf UI Mockup Placeholder](https://via.placeholder.com/800x400.png?text=WinShelf+Dashboard+UI+Screenshot)

---

## ✨ Key Features

### 🧠 Local AI Knowledge Agent
*   **Semantic Vector Search:** Search by *meaning* instead of exact keywords using local embeddings.
*   **Auto-Tagging:** Pages are scraped locally and tagged automatically (e.g., `#React`, `#MachineLearning`).
*   **Zero-Click Summaries:** Hover over any link for a 2-sentence AI-generated summary.

### 🪟 Deep Native Windows Integration
*   **System Tray Quick-Drop:** Drag and drop links directly to your taskbar to save them instantly.
*   **Global Hotkey (`Alt + B`):** Summon a minimal "Mini-Saver" overlay from anywhere in Windows.
*   **Windows 11 Widgets:** See your "Urgent Tasks" and reading list right on your desktop.

### 🚨 Urgent Task & Reminder Management
*   **Critical Item Dashboard:** A dedicated UI tab for high-priority reading and time-sensitive tasks.
*   **Native & Mobile Reminders:** Set due dates and receive Windows Toast Notifications or **WhatsApp messages** when it's time to act.

### 📂 Dynamic Workspaces & Archiving
*   **Project Mode:** Launch a group of links in an isolated browser profile for a focused session, and "Restore" them exactly where you left off.
*   **Dead Link Doctor & Offline Archiving:** Automatically captures screenshots/PDFs of saved pages and uses the Wayback Machine to replace broken URLs.

---

## 🛠️ Technical Architecture

WinShelf is built with a modern, local-first stack designed specifically for Windows performance:

*   **Frontend UI:** React Native for Windows (WinUI 3 / XAML)
*   **Local Database:** WatermelonDB (built on SQLite)
*   **AI Engine:** Ollama (Llama 3 / Mistral) + ChromaDB (Vector Search)
*   **Background Services:** Custom C# Native Modules (for Hotkeys/Tray) & Node.js (for Scraping/WhatsApp APIs)

---

## 📂 Project Structure

```text
WinShelf/
├── src/
│   ├── components/       # Reusable React Native UI components
│   ├── screens/          # Main application screens (Dashboard, Urgent, Settings)
│   ├── database/         # WatermelonDB schemas and models
│   ├── services/         # AI integration, Scraping, and API services
│   └── native/           # C# Native Modules (Hotkeys, Tray, Notifications)
├── product_documentation.md  # Detailed Product Requirements (PRD)
├── optional.md               # V2 Advanced feature ideas
└── windows/                  # Generated React Native Windows C++ / C# solution
```

---

## 🚀 Getting Started

### Prerequisites
1. Windows 10 (Build 10.0.19041.0 or higher) or Windows 11.
2. [Node.js](https://nodejs.org/) (LTS recommended).
3. [Visual Studio 2022](https://visualstudio.microsoft.com/) with "Desktop development with C++" and "Universal Windows Platform development" workloads.
4. [Ollama](https://ollama.com/) installed and running locally.

### Quick Start
```bash
# 1. Clone the repository
git clone https://github.com/yourusername/WinShelf.git
cd WinShelf

# 2. Install dependencies
npm install

# 3. Run the Windows application
npx react-native run-windows
```

---

## 📖 Extended Documentation

For a deep dive into the application's UI flow, sorting algorithms, and architecture, please review our internal documents:
- 📄 [**Product Requirements Document (PRD)**](product_documentation.md)
- 💡 [**Advanced Features (V2 Ideas)**](optional.md)

---

## 🤝 Contributing
Contributions are always welcome! Whether it's a new native Windows feature or an AI enhancement, please feel free to submit a Pull Request or open an Issue.

## 📝 License
This project is licensed under the MIT License.