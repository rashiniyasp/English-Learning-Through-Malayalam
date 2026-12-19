# SpeakNatural — English Learning Through Malayalam

Hi reader! 👋

I built this project for myself to improve my English vocabulary and practice **natural, everyday spoken English**.

Since this repository is public, any mallu wants to speak more confident, natural English is welcome to use it!

---

## 📱 How to Use This Platform / Website

You can use it **online on GitHub Pages** or **offline by opening `index.html`** directly on your phone or computer.

### 1. Open & Install on Your Smartphone ("Add to Home Screen")
- **Live Site (GitHub Pages):** `https://rashiniyasp.github.io/English-Learning-Through-Malayalam/` 
- **Android (Chrome):** Open the site → tap **`⋮` → Install app** (or **Add to Home screen**), or open **⚙️ Settings** inside the app and tap **Install App to Home Screen**.
- **iPhone (Safari):** Open the site → tap **Share (`□↑`) → Add to Home Screen → Add**.
- After loading once over HTTPS, the Service Worker caches the app so it works **offline** like a native app.

### 2. Daily Workflow Inside the App
1. **☀️ Today Tab (10 New Words + Spaced Revision):**
   - Gives you up to **10 new words a day** (adjustable in Settings) plus older words that are due for spaced revision.
   - Tap any word to open its card:
     - First view shows **Meaning (English + spoken Malayalam)**, **2 everyday examples**, and **Normal (`🔊`) / Slow (`🐢`)** audio.
     - Tap **▼ Show more** for **IPA & pronunciation guide**, **3rd example**, **Textbook vs Natural** (how movies/native speakers actually say it), **common phrases/phrasal verbs**, a **mini movie-style dialogue**, a **light joke** (where natural), **classic public-domain quotes** (when applicable), and your **personal memory note**.
   - Rate how well you remembered it (**Again / Hard / Good / Easy**) to schedule the next review and grow your **🔥 daily streak**.
2. **📚 Words Tab (Browse, Search & Filter):**
   - Search in **English or Malayalam**.
   - Filter by CEFR level (`A1`–`B2`), learning status (`New`, `Due`, `Mastered`), **⭐ Favourites**, or **`? ML Check`** (words flagged for spoken Malayalam nuance review where you can also save your own edit).
3. **🎙️ Speak Mode Tab:**
   - Shows the **Malayalam** meaning or example sentence first → you say the English aloud (with optional browser **🎤 Mic Check** where supported) → tap **Reveal Answer** → listen at normal/slow speed → rate or tap **🧩 I got stuck**.
4. **💼 Situations Tab:**
   - Ready-to-use natural vs textbook phrases for **Office Meetings**, **Phone Calls**, **Asking for Leave**, **Reporting a Problem**, **Office Small Talk**, **College & Campus**, **Sports Field & Turf**, and **Friends, Family & Travel**.
5. **🧩 My Stuck List Tab:**
   - Whenever you couldn't say something in real life, jot down the Malayalam/situation right away, add the natural English later, and drill your personal list inside Speak Mode.
6. **📖 Direct Word Meaning Dictionary (`dictionary.html`):**
   - A clean, distraction-free sub-page listing **all Oxford 3000 words** with their **Malayalam meaning directly beside each word** — nothing more.
   - Mark any word as **Easy (`E`)**, **Medium (`M`)**, or **Hard (`H`)** (saved in `localStorage` and included in your JSON backups), then filter by class or CEFR level (`A1`–`B2`) to revise later.
   - Includes a **Revise toggle (`👁️`)** to blur Malayalam meanings until tapped.
7. **🎬 Series & Movie Captions (`series.html`):**
   - Full **FRIENDS Season 5** (all 23 episodes) with English captions and natural spoken Malayalam side by side.
   - Tap any English word inside a caption for instant Oxford 3000 Malayalam lookup & `E/M/H` tagging.
   - Save single sentences (`⭐`) or select multi-line conversations (`💬 Save Convo`) into **Saved** so you can re-read, listen (`🔊` / `🐢`), and practice them anytime.
8. **🧠 Quick Quiz, Dark Mode & Backup:**
   - Tap **🧠** in the top bar for a quick multiple-choice quiz (English → Malayalam, Malayalam → English, and Natural vs Textbook).
   - Tap **`അ+`** to cycle Malayalam text size (`Normal / Large / XL`) and **`🌙 / ☀️`** for Dark/Light mode.
   - Open **⚙️ Settings** to **Export / Import JSON** backups (or copy/paste JSON) to move your `localStorage` progress between your phone and PC.

---

## 🛠️ Technical Information (How It's Made)

This app is intentionally built with **zero frameworks, zero build steps, and zero backend servers** so it stays fast, portable, and works both over HTTPS and locally via `file://`.

- **Frontend:** Single [index.html](index.html) containing inline CSS (mobile-first layout, CSS custom properties for Light/Dark themes, Malayalam typography scaling, `env(safe-area-inset-bottom)` support) and vanilla ES6+ JavaScript.
- **Modular Word Data (`data/words-XXX.js`):**
  - Words are organized in separate JavaScript batch files (e.g., `data/words-001.js`, `data/words-002.js`) loaded via `<script>` tags and registered onto `window.OXFORD_BATCHES`.
  - Using `.js` script tags instead of `fetch()` JSON ensures the app works cleanly even when opened directly from local storage (`file://`) without CORS issues.
  - **Current dataset:** **70 A1 words** (`words-001.js`: 1–20, `words-002.js`: 21–70), expanding batch by batch (50 words at a time).
- **Spaced Repetition & State (`localStorage`):**
  - All user state (SM-2-style review intervals, daily 10-word quota, streak history, favourites, custom Malayalam overrides, personal notes, and Stuck List) is persisted locally in `localStorage` under `speaknatural_ml_state_v1`, with JSON export/import backup.
- **Speech & Audio:**
  - Uses the browser's built-in **Web Speech API (`window.speechSynthesis`)** for Normal (`0.95x`) and Slow (`0.62x`) pronunciation, with voice selection in Settings.
  - Uses **`SpeechRecognition` / `webkitSpeechRecognition`** optionally in Speak Mode where supported by the browser.
- **Progressive Web App (PWA):**
  - [manifest.webmanifest](manifest.webmanifest), PNG app icons ([icons/icon-192.png](icons/icon-192.png), [icons/icon-512.png](icons/icon-512.png)), and [sw.js](sw.js) (cache-first Service Worker) allow installation to mobile home screens and offline usage over HTTPS.
- **Built-in Integrity Audit:**
  - Inside **⚙️ Settings**, a live batch audit checks loaded batches for duplicate IDs/words, missing fields, and flagged Malayalam nuances.

### Project Structure
```text
├── index.html             # Complete mobile-first app (HTML + inline CSS + JS)
├── dictionary.html        # Direct Word Meaning Dictionary sub-page (Oxford 3000)
├── series.html            # Series & Movie Captions sub-page (FRIENDS S05 + Saved Convos)
├── manifest.webmanifest   # PWA metadata for Add to Home Screen
├── sw.js                  # Offline Service Worker cache
├── icons/                 # App icons (192x192, 512x512, SVG)
└── data/
    ├── words-001.js       # A1 Batch 1 (Words 1–20: "a, an" – "air")
    ├── words-002.js       # A1 Batch 2 (Words 21–70: "airport" – "beer")
    ├── oxford-3000-dict.js # Full Oxford 3000 word → Malayalam direct dictionary
    └── friends-s05.js     # FRIENDS Season 5 (23 episodes, English + Malayalam)
```

---

## 🐛 Found a Problem, Bug, or Better Malayalam Translation?

If you spot any **bug, layout issue on your phone, audio glitch, typo, or a more natural spoken Malayalam phrasing**, please let me know!
- Open an issue here: [GitHub Issues](https://github.com/rashiniyasp/English-Learning-Through-Malayalam/issues)
- Or submit a Pull Request with your fix or suggestion.

---

## 📚 References & Attribution

- **Vocabulary Word List:** Word order, parts of speech, and CEFR levels (`A1`–`B2`) follow **The Oxford 3000™ by CEFR level** (and planned expansion from **The Oxford 5000™**), published by **Oxford University Press**.
  - Official Oxford Learner's Dictionaries Word Lists: https://www.oxfordlearnersdictionaries.com/wordlists/
  - *Note on copyright:* The original Oxford PDFs (`© Oxford University Press`) are **not** included in this public repository; please download them directly from Oxford's official website above. All example sentences, spoken Malayalam explanations, dialogues, and jokes in this app are original learning content created around that word list.
- **Quotes:** Classic literary quotes included on select cards are from public-domain works with author and work cited on each card.
