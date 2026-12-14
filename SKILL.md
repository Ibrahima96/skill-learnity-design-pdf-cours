---
name: learnity-pdf-course-design
description: Design and build modern educational course PDFs, teacher live-coding manuals, practical workbooks, printable cheatsheets, video filming guides, and synchronized VS Code starter/solution kits in the official Learnity brand style with AI-era neuro-pedagogy (v3.0). Use whenever the user mentions "Learnity", "style Learnity", "cours Learnity", or asks to create, redesign, or structure a Learnity course PDF, teacher manual, exercise workbook, cheatsheet, VS Code kit, or training material with modern AI-era cognitive pedagogy and neural-vision diagrams.
---
# Learnity PDF Course Design (v3.0)

Create publication-grade, modern educational PDFs, teacher live-coding playbooks, and synchronized VS Code practice kits in the official Learnity visual identity and cognitive-science active-learning pedagogy, engineered for the AI-native generation across any subject.

## When to Use

- The user mentions "Learnity", "style Learnity", or "cours Learnity" for any document, PDF, or course kit.
- The user asks to create or remodel a course, teacher live-coding manual, workbook, cheatsheet, video script guide, or VS Code starter/solution kit for their learning platform.
- The user wants a detailed, visually structured training PDF with AI-era neuro-pedagogy, live-coding cues, and neural-vision diagrams.

## Workflow

1. **Check for evolutions and latest innovations first**:
   Before drafting or structuring any new course, always ask the user (or run a quick web search if the subject is fast-moving) whether there are recent evolutions, updated standards, new tools, or pedagogical innovations to integrate so the course structure stays ahead of outdated practices. When remodeling an older source document, explicitly identify and fix legacy practices, typos, or incomplete answer keys.

2. **Load the PDF pipeline and bundled Learnity logo**:
   Use the workspace PDF generation workflow (`system:pdf-processing` with HTML-to-PDF compilation and visual inspection) and load the bundled logo from `assets/logo.png` inside this skill (embed it as a Base64 data URI in the HTML cover header).

3. **Apply the Learnity Brand & Layout System**:
   Follow the exact palette, proportions, and layout rules below on every page:

   - **Main colors**: Encre `#15130F` (text, headings, dark panels, primary CTA), Papier `#FAF8F3` (full-page background on all pages), Orange Declic `#FF5B1F` (accents, step badges, progress bars, primary borders), Surligneur `#FFE36E` (highlighting key concepts to remember).
   - **Functional colors**: Orange texte `#C2410C` (links, inline code, accent labels), Orange doux `#FFE8DC` (badges, intro/tip banners), Encre attenuee `#6B655B` (secondary text, footers), Filet `#E4DFD4` (subtle borders and dividers), Succes `#15803D` / `#ECFDF3` (correct answers, student pause cues, clean practices), Erreur `#B91C1C` / `#FEF2F2` (mistakes, bug hunts, fragile practices), Alerte `#B45309` / `#FFFBEB` (warnings, project bricks, Feynman prompts).
   - **Visual proportions**: Papier 60 %, Encre 25 %, Orange 10 %, Surligneur 5 %.
   - **Structure**: Cover page with Learnity logo top-left and an Orange doux category pill top-right; clean `#FFFFFF` cards with `#E4DFD4` borders (`border-radius: 7px-10px`); readable modern sans-serif typography (body text `>= 10pt`); dark code blocks (`#1C1914` background, `#F4EFE6` text) and dark-surface inline code styling (`.hero-box code, th code, .callout.dark code` with `#2C2720` background and `#FFE36E` text); module headers with Orange Declic step badge, visual progress bar, and Encre underline; subtle running footer (`Learnity · <Title>` and `Page X / Y`, hidden on cover).
   - **Zero emojis**: Never use Unicode emojis in HTML or SVG. Use crisp geometric badges, square checkboxes, and custom vector SVGs.

4. **Structure with Learnity AI-Era Neuro-Pedagogy**:
   Never produce thin summaries. For full Master Courses (25-35+ pages or multi-tome trilogies), give each core chapter a spacious cognitive spread built on these research-backed pillars:

   - **Module 00 - Psychologie de l'apprentissage IA**: Open every full course by explaining the trap of *cognitive offloading* and the *illusion of competence* from AI copy-pasting (paired with a visual SVG comparing passive AI copy-pasting vs. the active Learnity loop).
   - **Ancrage Analogique (Modèle Mental)**: Open every chapter with a concrete real-world analogy before introducing syntax or technical rules.
   - **Vision Neuronale diagrams (Dual Coding)**: Include dark-theme (`#15130F`) custom SVG node-network diagrams connecting concepts visually with Orange Declic, Surligneur, and cream nodes.
   - **Protocole Prédiction-Surprise + Code-Along (Code en direct)**: For coding courses, include 2-column split-screen tables (`Ce que tu tapes` | `Ce que l'outil/la Console répond et pourquoi`) instructing learners to **predict** the output before pressing Enter to trigger prediction-error learning.
   - **E.T.S.V. Thinking Method**: Teach learners to reason before acting with the 4-step ritual - **Entrée** (starting data), **Transformation** (logic/operation), **Sortie** (expected output), and **Vérification** (*Prédire → Exécuter → Comparer*).
   - **The 3 AI Zones Protocol**: Explicitly tag activities to build healthy AI habits:
     - **Zone Sans IA (5-10 min)**: Autonomous muscle-memory drills (*desirable difficulty*) on core foundations.
     - **Zone IA Tuteur**: Ready-to-copy Socratic prompts asking AI for hints, mental traces, or debugging checklists rather than full solutions.
     - **Zone Audit IA**: One realistic "AI-generated" code snippet per chapter containing a subtle trap that learners must review, diagnose, and fix like a senior developer.
   - **Active Retrieval & Pro Reflexes**: Integrate **Duels Pratique Fragile vs Pratique Propre**, **Test Feynman** ("Explique avec tes mots"), **Réflexe Pro / Question d'entretien** cards, and **Rappel Actif** mini-quizzes.
   - **Capstone, Answer Keys & Spaced Repetition (J+1 · J+3 · J+7 · J+21)**: Tie all chapters together in a progressive mini-project with extension challenges, provide complete explained answer keys (Audits IA, Quizzes, Exercises), and close with a printable checkbox **Plan de Répétition Espacée (J+1, J+3, J+7, J+21)** to beat the forgetting curve.

5. **Teacher Live-Coding Playbook & VS Code Starter/Solution Workflow (v3.0)**:
   Bridge the gap between theory and hands-on teaching so both the instructor and students always know **when** to switch to VS Code, **why** they are typing each line, and **how** each lesson grows the capstone project:

   - **La Boucle de Live-Coding en 4 Signaux Visuels**: Structure every hands-on workshop (and teacher manual atelier card) around 4 color-coded action cues:
     1. **1 · EXPLIQUER À L'ORAL** (Encre `#15130F`, 2 min before touching the keyboard): Real-world analogy, the exact problem/bug to solve, and an oral prediction prompt before running any code.
     2. **2 · DIRECTION VS CODE** (Orange Déclic `#FF5B1F`, 4 min): Exact `starter/` file path to open, concrete lines to type live, and immediate visual/console effect to show in Live Server, Node, or Chrome DevTools (`Ctrl+S` / `F12`).
     3. **3 · PAUSE ÉTUDIANT** (Succès `#15803D`, 3-5 min): Ready-to-read autonomous micro-exercise ("Mettez sur pause 3 min..." / "À vous pour 4 min...") targeting `<!-- ÉTAPE 2 -->` or `// ÉTAPE 2`, followed by a concise 1-2 line rapid answer key.
     4. **4 · BRIQUE PROJET FIL ROUGE** (Alerte `#B45309`, 2 min): Explicit link showing how the lesson's concept is immediately grafted onto the progressive capstone (`v1 → v2 → v3`) chapter by chapter instead of waiting until the final chapter.
   - **Double Rythme Classe/Visio vs Vidéo & Réflexes DevTools**: Include instructor pacing tips for both live classrooms ("Je fais / On fait / Vous faites", reading error line numbers before opening `solution/`) and recorded video (announcing the `starter/` path on screen, 3-second silent pause), plus dark **Réflexes Chrome DevTools** callouts (Elements, Grid/Flex overlays, Application/LocalStorage, Network Slow 3G/Offline, Lighthouse).
   - **Kit VS Code Synchronisé (`starter/` + `solution/` + Capstones `v1/v2/v3` en `.zip`)**: Package a ready-to-open `.zip` archive synchronized with the exact file paths referenced in the Teacher Manual. Every atelier folder contains a guided `starter/` (with `<!-- ÉTAPE 1 (Démo Prof) -->` and `<!-- ÉTAPE 2 (Pause Étudiant) -->` comments so nobody starts from a blank file) and a working `solution/`, alongside standalone progressive capstone folders (`v1/`, `v2/`, `v3/`) with bundled local assets.

6. **Suggest the Complete Learnity Companion Suite**:
   When a full course PDF is created, proactively offer complementary Learnity formats when relevant:
   - **Manuel de l'Enseignant & Cahier de Live-Coding (PDF)** + **Kit VS Code `starter/` & `solution/` (`.zip`)**
   - **Pack Fiches Mémos A4 Recto-Verso (PDF)** (printable cheatsheets)
   - **Guide de Tournage Vidéo / Conducteur de Production (PDF)**
   - **Aperçu interactif du projet final** (live Canvas preview of the completed capstone when web-based)

7. **Verify Before Delivery**:
   Ensure table-of-contents page numbers match the compiled PDF exactly (extract actual section page numbers via `pypdf` and re-sync), verify that no module headers, atelier cards, or quizzes split awkwardly across pages, and visually inspect rendered page previews via `view_file` before delivering the final PDF.

## Gotchas

- **Never shrink body text below 10pt** to squeeze content onto a single page. For cheatsheets, use a clean 2-page recto-verso layout instead of tiny unreadable text.
- **Fit 2 Atelier Cards cleanly per A4 page (Zero Splits)**: In Teacher Live-Coding Manuals, use a weighted `.atelier-grid` (`grid-template-columns: 0.85fr 1.15fr; gap: 6px;`), compact `8px 10px` card padding, and 2 crisp bullets per `DIRECTION VS CODE` box with `break-inside: avoid` so 2 complete 4-signal atelier cards fit comfortably on a single A4 page without spilling 2-3 lines onto an empty stub page.
- **Keep module headers glued to their title and intro**: Wrap the module badge, progress bar, `<h2>`, and opening paragraph inside a `.mod-group` with `break-inside: avoid` so badges never strand at the bottom of a page.
- **Always escape HTML tags inside prose and script blocks** (such as `<h1>` or `<div>`) and double `{` / `}` inside Python f-strings so they render as styled inline code rather than breaking layout or Python formatting.
- **Avoid wrapping `<ol>` directly inside `<div>` for keep-together boxes** (such as quizzes); use `<aside>` with `<p>` items so automated pagination does not split quiz cards.
- **Always propose structural or topical evolutions** before locking in a course outline, so each new Learnity course reflects the latest best practices in its field.
