# Cadence-study-planner
A lightweight, zero-dependency adaptive study planner and exam prep dashboard built with vanilla HTML, CSS, and JavaScript.

# Cadence — Adaptive Study & Exam Planner

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Zero Dependencies](https://img.shields.io/badge/Dependencies-0-success?style=for-the-badge)

**Cadence** is an intelligent, lightweight study planner and exam preparation workspace built specifically around how engineering students actually study—especially during high-pressure semester exams across MAKAUT and Kolkata universities. Instead of rigid calendars that break the moment you fall behind, Cadence adapts to your pace, prioritizes high-weightage topics when deadlines close in, and turns daily revision into a focused, rewarding routine.

Engineered inside a single, zero-dependency `index.html` file, Cadence runs offline in any browser, loads instantaneously on any static hosting platform, and keeps your entire study progress saved locally on your device.

### Live App
> **Try Cadence Live:** ### Live App
> **Try Cadence Live:** [https://cadencestudyplanner.vercel.app](https://cadencestudyplanner.vercel.app)

---

## Why Cadence?

Traditional to-do apps treat every task the same and leave you staring at a wall of overdue items when you miss a day. Cadence solves that by combining smart task redistribution, exam-day triage, and curated university study resources into one distraction-free dashboard:

- **Adaptive Daily Study Queue:** Organize your day into focused study blocks complete with subject tags, time estimates, topic weightage scores, and inline key formulas for quick recall.
- **Guilt-Free "Missed a Day" Rescheduling:** Fell behind today? One click automatically shifts all unfinished tasks from today into tomorrow's queue—complete with an instant **Undo** option if you change your mind.
- **Exam Panic Mode (48-Hour Triage):** When an exam is right around the corner, toggle **Exam Panic Mode** to strip away low-priority trivia and filter your queue down strictly to high-yield, exam-critical topics.
- **Syllabus-to-Schedule Parser:** Paste raw syllabus module lines from any subject, enter a course code, and let Cadence automatically convert them into prioritized, weighted study tasks on your timeline.
- **Integrated Study Hub (Videos, Notes & Assignments):** Access curated YouTube lecture shortcuts, read structured revision summaries, download offline `.txt` cheat sheets, and test your understanding with short-answer assignments that auto-check key concepts.
- **MAKAUT & Kolkata University PYQ Bank:** Practice real Previous Year Questions filterable by institution (**MAKAUT, IEM, UEM, Adamas, Techno, Heritage**) with instant answer verification and step-by-step explanations.
- **Gamified XP & Leveling System:** Stay motivated with real-time progress tracking—earn XP for completing study blocks, solving PYQs, downloading notes, and submitting assignments as you level up from *Scholar* onward.
- **Floating AI Study Assistant:** Open the built-in study chat anytime for quick algorithm comparisons, formula refreshers, and 5M/15M exam strategy tips without leaving your workspace.
- **Three Studio Backdrops:** Switch effortlessly between **Aura** (crisp daylight indigo), **Matcha** (calm sage and warm cream), and **Night** (deep dark mode for late-night revision).

---

## How It Works Under the Hood

Cadence is crafted as a self-contained Single-Page Application (SPA) with zero external libraries, frameworks, or build pipelines:

- **Frontend Architecture:** Semantic HTML5 paired with modern CSS3 custom properties (`--bg`, `--surface`, `--accent`) for instant theme switching, responsive CSS Grid/Flexbox layouts, and subtle glassmorphism styling.
- **State & Persistence:** Vanilla JavaScript (`ES6+`) manages dynamic view rendering, XP calculations, syllabus parsing, and filtering, automatically syncing state to the browser's `localStorage` (`cadence_singlefile_v1`).
- **Privacy by Design:** Everything—from your custom syllabus tasks to your solved PYQs and XP—stays 100% private in your local browser storage. No accounts, logins, or external databases required.

---

## Getting Started & Hosting

### Run Locally
1. Clone or download this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/cadence-study-planner.git
