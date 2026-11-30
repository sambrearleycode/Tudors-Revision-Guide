# AQA A-Level History 1C: The Tudors — England, 1485–1603

Interactive, accessibility-first revision web app companion for **Fine Arts College** A-Level History students studying **AQA 7042/1C (The Tudors: England, 1485–1603)**.

---

## Features
- **Complete 2026–27 Specification Coverage:** 24 subtopics spanning Year 12 (Consolidation of the Tudor Dynasty: Henry VII & Henry VIII, 1485–1547) and Year 13 (Turmoil & Triumph: Mid-Tudor Crisis & Elizabeth I, 1547–1603).
- **Active Recall & Exam Practice:** 481 comprehension recall checks, 384 multiple-choice questions, and 385 interactive flashcards.
- **Visual & Archive Support:** 9 verified contemporary Tudor portraits and historical artworks (with tap-to-zoom lightbox), 5 custom visual diagrams/timelines, an **Interactive 5-Monarch Europe Foreign Policy Map (1485–1603)** tracking England's changing relations with 9 European powers (including Brittany's absorption, Burgundy → Charles V's HRE → Philip II's Spain → Dutch Revolt split, and a 5-reign comparison view), and an **Interactive Foreign Relations Line Graph** plotting warmth/hostility (`+4` Formal Alliance to `-4` Outright War) with multi-country overlays and 161 clickable hinge-event nodes.
- **Built-in Accessibility & Dyslexia-Friendly Toolkit:**
  - Switchable fonts (**OpenDyslexic**, **Lexend**, **Atkinson Hyperlegible**, and standard sans-serif)
  - 5 tinted colour overlays (Cream, Blue, Mint, Rose, Dark Mode)
  - Adjustable font size and line spacing
  - Interactive **Reading Ruler** and **Read Aloud** (text-to-speech)
- **Progress Tracking:** RAG (Red / Amber / Green) confidence ratings and completion rings saved locally in the student's browser (no login or personal data collected).

---

## Repository Structure
```text
├── index.html          # Main interactive web app interface
├── tudors_data.js      # Full revision notes, quizzes, flashcards & metadata
├── images/             # Public Domain historical Tudor portraits & artworks
└── README.md
```

---

## Hosting on GitHub Pages
1. Go to **Settings → Pages** in this repository.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Select the `main` branch and `/ (root)` folder, then click **Save**.
4. Share the generated `https://<username>.github.io/<repo-name>/` link with students.

---

## Credits & Copyright
- **Revision Content & Web App:** © Fine Arts College History Department. All rights reserved. Provided free for educational use by students; please do not redistribute or republish commercially without permission.
- **Historical Artworks:** Public Domain portraits and engravings via Wikimedia Commons; individual attributions appear beneath each image in the app.
