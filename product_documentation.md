# WinShelf: Comprehensive Product Requirements & Architecture Document

## 1. Executive Summary & Product Vision
**WinShelf** is a next-generation local Bookmark Saver, Personal Knowledge Agent, and Productivity Workspace built exclusively for Windows using React Native. 

The traditional bookmarking model is broken—users hoard links that they never revisit, resulting in cluttered "link graveyards." WinShelf disrupts this by transforming static links into an active, intelligent workspace. By operating entirely on the user's local machine, WinShelf guarantees absolute privacy while delivering unprecedented speed through local AI models and high-performance databases. 

WinShelf is designed for power users, developers, researchers, and students who need to organize complex information, maintain deep focus, and never miss critical, time-sensitive tasks.

---

## 2. Core Feature Specifications

### 2.1 The Local AI Knowledge Agent
WinShelf integrates local Large Language Models (LLMs) to actively manage and organize your knowledge base.
*   **Semantic Memory & Vector Search:** Traditional search relies on exact keyword matching. WinShelf converts your bookmarks and their content into vector embeddings. If you search for "fix network issues," it will surface an article titled "Resolving DNS configuration" because the AI understands the *meaning* of your query.
*   **Intelligent Auto-Tagging:** When a link is saved, the background AI engine temporarily scrapes the page content and assigns highly accurate, context-aware tags (e.g., `#Frontend`, `#MachineLearning`, `#Taxes2026`).
*   **Zero-Click Summary Tooltips:** Hovering over a saved bookmark reveals a concise, AI-generated 2-to-3 sentence summary of the page content. This saves the user from opening a browser tab just to remember what the link was about.

### 2.2 Deep Native Windows Integration
WinShelf behaves like a core OS component rather than a 3rd-party app.
*   **System Tray "Quick-Drop":** A persistent icon resides in the Windows System Tray. Users can drag text, URLs, or files directly onto this icon to save them instantly without opening the main application window.
*   **Global Hotkey Activation (Alt + B):** Pressing a customizable global shortcut summons a "Mini-Saver" overlay—similar to Windows PowerToys Run or Spotlight—allowing instantaneous saving and searching from any screen.
*   **Windows Desktop Widgets & Live Tiles:** Integrates with Windows 11 Widgets to display a daily digest, "Top 3 Unread Articles," or pending "Urgent Tasks" directly on the desktop.

### 2.3 Dynamic Workspaces & Smart Collections
*   **Project Mode (Saved Workspaces):** Users can group links logically by project (e.g., "Final Year Thesis"). Clicking "Start Session" triggers native APIs to open all associated links in a dedicated browser profile, isolating the user from distracting personal tabs.
*   **Session Suspension & Restore:** When a work session ends, the user clicks "Suspend." WinShelf captures the exact state of the open tabs and safely closes them. The next time the session is launched, all tabs are restored instantly.
*   **Auto-Expiring Folders:** For temporary research (e.g., "Buying a new laptop"), users can set an auto-expiry rule. Links in this folder are automatically archived or deleted after 7, 14, or 30 days to prevent permanent clutter.

### 2.4 Reliability & Archiving Engines
*   **Offline Snapshots:** The moment a link is saved, a headless background process captures a high-resolution screenshot and a PDF version of the page. Even if the website goes offline, the knowledge is preserved locally.
*   **The "Dead Link" Doctor:** A scheduled background agent runs weekly to ping all saved URLs. If it detects a `404 Not Found` error, it automatically queries the Internet Archive (Wayback Machine) and proposes replacing the dead link with the archived version.
*   **Visual Timeline View:** A chronological UI, visually similar to Windows Task View, allowing users to scroll back in time to visually locate links based on *when* they were saved.

---

## 3. Urgent Task & Critical Bookmark Management (New Modules)

To prevent users from losing track of high-priority reading or tasks, WinShelf introduces a comprehensive Urgent Task tracking system.

### 3.1 Categorization & UI Representation
*   **The "Critical" Flag:** Every bookmark, folder, or project session can be toggled as `Urgent` or `Critical` via a quick-action button in the UI.
*   **Dedicated "Urgent" Dashboard:** The left-hand navigation sidebar features a high-visibility "Urgent" tab. Clicking this aggregates all flagged items across all folders into a single, unified action list.
*   **Visual Indicators:** Urgent items are highlighted with distinct UI elements (e.g., a glowing red/orange border, a high-priority icon) to visually separate them from standard reading materials.

### 3.2 Advanced Sorting Algorithms
*   **Sort by Priority (Urgent First):** In any standard folder view, users can enable "Sticky Urgent Sorting," which permanently pins critical items to the very top of the list, regardless of when they were added.
*   **Multi-Dimensional Date Sorting:** 
    *   *Sort by Date Saved* (Newest/Oldest).
    *   *Sort by Due Date* (Chronological order of impending deadlines for urgent tasks).
    *   *Sort by Last Accessed* (To find frequently used urgent tools).

### 3.3 Multi-Channel Reminder System
Users can assign a specific date and time for an item to be completed or read.
*   **Windows Native Toast Notifications:** At the scheduled time, WinShelf triggers a rich Windows Toast Notification. The notification includes action buttons directly inside the toast (e.g., "Open Link," "Snooze for 1 Hour," "Mark Completed").
*   **WhatsApp Direct Messaging Integration:** 
    *   *The Problem:* Users step away from their Windows PCs but still need to be reminded of critical tasks.
    *   *The Solution:* Users can link their phone number via a secure settings panel. WinShelf integrates with the Twilio API or WhatsApp Cloud API.
    *   *The Execution:* At the designated reminder time, an automated WhatsApp message is dispatched to the user's phone: *"🔔 WinShelf Reminder: You have an urgent task pending: [Bookmark Title] - [URL]."*

---

## 4. Comprehensive Technical Stack

### 4.1 Frontend Architecture (UI/UX)
*   **Framework:** React Native for Windows (allows building a native UWP/WinUI 3 application using React paradigms).
*   **Styling:** Native WinUI 3 design language (Acrylic blur effects, Mica materials, smooth animations) to ensure the app feels like a first-party Microsoft application.
*   **State Management:** Zustand or Redux Toolkit for complex state (handling workspaces, urgent flags, and AI processing queues).

### 4.2 Local Database & Storage
*   **Primary Database:** WatermelonDB (Built on top of SQLite).
    *   *Why WatermelonDB?* It handles complex relational data (Folders -> Bookmarks -> Tags) efficiently. It is built for React, meaning the UI is fully reactive; if a background process flags a link as "Dead," the UI updates instantly without a refresh.
*   **File Storage:** Windows LocalAppData folder for storing Offline Snapshots (PDFs/Images) to avoid bloating the SQLite database.

### 4.3 Local AI & Search Engine
*   **LLM Runtime:** Ollama. Runs locally on the user's machine, allowing the use of models like Llama 3 (8B) or Mistral without sending private bookmark data to the cloud.
*   **Vector Database:** ChromaDB (Local instance) or raw FAISS embeddings. This stores the vector representations of page content for semantic searching.
*   **Embedding Model:** `all-MiniLM-L6-v2` (fast, lightweight embedding model perfectly suited for running in the background on typical Windows hardware).

### 4.4 Background Services & External APIs
*   **Native Modules (C#/C++):** Custom React Native modules written in C# to interface with low-level Windows APIs (Global Hotkeys, System Tray, Window Management for Project Sessions, Toast Notifications).
*   **Web Scraping & Snapshots:** Puppeteer-core or Playwright running in a hidden background Node.js thread to silently capture page content and screenshots.
*   **Messaging API:** Twilio Programmable Messaging API or Meta WhatsApp Business API for dispatching mobile reminders.

---

## 5. Development Roadmap & Phases

### Phase 1: Core Foundation (MVP)
*   Setup React Native Windows environment.
*   Implement WatermelonDB schema (Tables: Folders, Bookmarks, Tags).
*   Build the basic UI (Sidebar, List View, Add Bookmark flow).
*   Implement standard sorting (Date Saved) and basic native features (System tray icon).

### Phase 2: The Urgent Task Engine
*   Update database schema to support `isUrgent` and `dueDate` fields.
*   Build the dedicated "Urgent" Dashboard tab.
*   Implement advanced sorting (Urgent First, Due Date).
*   Integrate Windows Native Toast Notifications.
*   Integrate WhatsApp API for mobile dispatching.

### Phase 3: The AI Integration
*   Bridge WinShelf to a local Ollama instance.
*   Implement background scraping for Auto-Tagging and Summary generation.
*   Deploy the local Vector DB for Semantic Search capabilities.

### Phase 4: Pro Workspaces & Archiving
*   Build the Project Mode / Session Restore logic using browser CLI commands.
*   Implement the Offline PDF/Screenshot capture system.
*   Deploy the "Dead Link Doctor" background worker.
