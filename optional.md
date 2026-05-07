# Optional & Advanced Features (V2 Ideas)

Here are a few high-impact, unique feature suggestions that lean into the "power user" and "native Windows" experience. These could make WinShelf truly stand out:

### 1. Smart Clipboard Monitor (Zero-Click Saving)
Instead of forcing the user to manually drag and drop or press a hotkey, add a toggle for **"Smart Listen"**. When enabled, the app watches the Windows clipboard. If you copy a URL, the local AI quickly evaluates it in the background. If it recognizes the link as an article, tutorial, or GitHub repo (and not just a random Google Search link), it automatically saves it to an "Inbox" folder and sends a tiny silent toast notification: *"Saved to Inbox."*

### 2. Actionable Deep Links (Beyond just Browsers)
A true workspace isn't just websites. Allow users to bookmark **local files, folders, and applications**. 
*   **Example:** A "B.Tech Final Year" project session could simultaneously open 3 browser tabs, launch Visual Studio Code (`vscode://` deep link), and open a specific local PDF textbook. This turns WinShelf into a true Windows workspace launcher.

### 3. OCR Image & Screenshot Saving
Sometimes you don't want to save a link, you just want to save a snippet of code or an infographic. Allow users to press `Win + Shift + S` to copy a screenshot, then paste it directly into WinShelf. WinShelf can use **Windows Native OCR** to extract all the text from the image, making the screenshot completely searchable in your database.

### 4. "Read It To Me" (Local Text-to-Speech)
If a user marks an article as "Urgent" but they are busy (e.g., cooking or coding), they can click a **"Listen"** button. The app strips the text from the article and uses Windows' built-in TTS (Text-to-Speech) to read the article out loud like a podcast.

### 5. Peer-to-Peer (P2P) Local Syncing
Since privacy is a huge selling point (no cloud), how do users sync between their desktop and laptop? You could implement **Local Wi-Fi Sync**. If both devices are on the same Wi-Fi network, they automatically detect each other and sync the WatermelonDB data securely over a local TCP socket—zero cloud servers required.

### 6. Focus Mode Audio & System Management
When a user clicks "Start Project Session", WinShelf doesn't just open tabs. It interfaces with Windows to:
*   Automatically set Windows to **"Do Not Disturb"** (Focus Assist).
*   Mute distracting apps like Discord or WhatsApp.
*   Optionally play a built-in lo-fi or white noise audio track to get them instantly into the zone.
