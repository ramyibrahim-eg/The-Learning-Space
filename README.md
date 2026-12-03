# The Learning Space — Interactive English & Coding Platform

**A modular, client-side learning ecosystem engineered for practicing English sentences and mastering programming concepts.**

It is a **dual-track interactive study and assessment platform** combining structured flashcards, Web Speech audio playback, bilingual explanations (`EN` / `AR`), live in-category search, AI-assisted deep dives, and adaptive quizzes—persisted locally in the browser with zero backend dependencies.

---

[![Visit Live Site](https://img.shields.io/badge/Visit%20Live%20Site-The%20Learning%20Space-blue?style=for-the-badge&logo=google-chrome)](https://le.xcodes.website/)

## 🏛 System Architecture & Core Modules

### 1. Unified Landing Experience (`index.html`)

- **Dual Learning Paths**: Direct entry into **English, in practice (`/wep/le/`)** and **Programming, explained (`/wep/coding/`)**.
- **Motion & Accessibility**: Uses `IntersectionObserver` (`js/landing.js`) for scroll reveals and word-by-word tagline animation, respecting `prefers-reduced-motion`.

### 2. English Learning Space (`wep/le`)

- **Level-Based Practice**: Loads `data/*.json` on demand with caching and sorts uncompleted sentences first (`sortPendingFirst`).
- **Audio & Translations**: Built-in **Web Speech API (`en-US`)** pronunciation with live button feedback alongside Arabic translations.
- **Progress & Bidirectional Quizzes**: Persists progress in `localStorage` (`englishProgress`) with Undo/Clear controls, and generates randomized English ↔ Arabic quizzes after completing 10+ sentences.

### 3. Coding Concepts Space (`wep/coding`)

- **Structured Curriculum**: Supports single and multi-file category datasets (`wep/coding/data/`), official docs links, and scrollable `<pre class="code-example">` blocks.
- **Bilingual Toggle & Interview Prep**: Per-card `EN` / `AR` switch for descriptions, interview questions, and model answers.
- **Live In-Category Search (`search.js`)**: Header search icon opens a full-width search bar below the header with auto-focus, real-time filtering within the active technology, and smart closing on `Escape` or outside click when empty.
- **Ask AI (`aiLinks.js`)**: Modal with pre-filled prompts for **ChatGPT**, **Claude**, **Perplexity**, and **Grok** in the active card language.
- **Adaptive Quizzes & Mistake Review**: Difficulty selection (`Low`, `Medium`, `Hard`), `70%` pass threshold, and mistake review with isolated horizontal scrolling inside code blocks.

---

## 🛠 Technical Specifications & Services

- **Frontend Stack**: Semantic HTML5, CSS3, Bootstrap 5.3, Bootstrap Icons, and jQuery 3.6.
- **Modular ES Architecture**: Shared services (`js/services/`) and app-specific services (`wep/*/js/services/`) written with `import` / `export` and arrow functions.
- **Unified Design Tokens (`css/tokens.css`)**: Centralized `:root` dark-theme palette (`--bg`, `--surface`, `--lime`, `--lilac`, `--text`, `--line`) used across all stylesheets.
- **Responsive & Mobile UX**: Scaled mobile typography (+10%), viewport-safe `Clear` dropdown alignment, incremental pagination (`PAGE_SIZE = 20`) with infinite scroll, and strict width containment (`min-width: 0`) so only `<pre>` blocks scroll horizontally.

| Service                             | Scope  | Key Responsibilities                                                                           |
| :---------------------------------- | :----- | :--------------------------------------------------------------------------------------------- |
| `js/services/storage.js`            | Shared | `createProgressStore` for `localStorage` persistence, undo, and reset.                         |
| `js/services/speech.js`             | Shared | Web Speech synthesis (`en-US`) and speaking-state UI.                                          |
| `js/services/testView.js`           | Shared | Difficulty picker, quiz runner, scoring, and mistake review.                                   |
| `js/services/utils.js`              | Shared | `shuffle`, `renderProgress`, `sortPendingFirst`, `createSpeakButton`, `setupClearMenuOutside`. |
| `wep/coding/js/services/search.js`  | Coding | Header search bar, auto-focus, live filtering, and smart close behavior.                       |
| `wep/coding/js/services/aiLinks.js` | Coding | Deep-link prompt builders for ChatGPT, Claude, Perplexity, and Grok.                           |

---

## 📸 System Gallery

<img src="./screen/home.png" width="100%" alt="The Learning Space Home" />

---

<img src="./screen/en.png" width="100%" alt="English Learning Space" />

---

<img src="./screen/coding.png" width="100%" alt="Coding Concepts Space" />
