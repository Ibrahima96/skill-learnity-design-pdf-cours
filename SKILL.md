---
name: learnity-pdf-course-design
description: Design and build modern educational course PDFs, practical workbooks, printable cheatsheets, and video filming guides in the official Learnity brand style with AI-era neuro-pedagogy. Use whenever the user mentions "Learnity", "style Learnity", "cours Learnity", or asks to create, redesign, or structure a Learnity course PDF, exercise workbook, cheatsheet, or training material with modern AI-era cognitive pedagogy and neural-vision diagrams.
---
# Learnity PDF Course Design

Create publication-grade, modern educational PDFs in the official Learnity visual identity and cognitive-science active-learning pedagogy, engineered for the AI-native generation across any subject.

## When to Use

- The user mentions "Learnity", "style Learnity", or "cours Learnity" for any document or PDF.
- The user asks to create or remodel a course, workbook, cheatsheet, or video script guide for their learning platform.
- The user wants a detailed, visually structured training PDF with AI-era neuro-pedagogy, cognitive learning frameworks, and neural-vision diagrams.

## Workflow

1. **Check for evolutions and latest innovations first**:
   Before drafting or structuring any new course, always ask the user (or run a quick web search if the subject is fast-moving) whether there are recent evolutions, updated standards, new tools, or pedagogical innovations to integrate so the course structure stays ahead of outdated practices. When remodeling an older source document, explicitly identify and fix legacy practices, typos, or incomplete answer keys.

2. **Load the PDF pipeline and bundled Learnity logo**:
   Use the workspace PDF generation workflow (`system:pdf-processing` with HTML-to-PDF compilation and visual inspection) and load the bundled logo from `assets/logo.png` inside this skill (embed it as a Base64 data URI in the HTML cover header).

3. **Apply the Learnity Brand & Layout System**:
   Follow the exact palette, proportions, and layout rules below on every page:

   - **Main colors**: Encre `#15130F` (text, headings, dark panels, primary CTA), Papier `#FAF8F3` (full-page background on all pages), Orange Declic `#FF5B1F` (accents, step badges, progress bars, primary borders), Surligneur `#FFE36E` (highlighting key concepts to remember).
   - **Functional colors**: Orange texte `#C2410C` (links, inline code, accent labels), Orange doux `#FFE8DC` (badges, intro/tip banners), Encre attenuee `#6B655B` (secondary text, footers), Filet `#E4DFD4` (subtle borders and dividers), Succes `#15803D` (correct answers, clean code/practices), Erreur `#B91C1C` (mistakes, bug hunts, fragile practices), Alerte `#B45309` (warnings, exam alerts, Feynman prompts).
   - **Visual proportions**: Papier 60 %, Encre 25 %, Orange 10 %, Surligneur 5 %.
   - **Structure**: Cover page with Learnity logo top-left and an Orange doux category pill top-right; clean `#FFFFFF` cards with `#E4DFD4` borders (`border-radius: 7px-8px`); readable modern sans-serif typography (body text `>= 10.5pt`); dark code blocks (`#1C1914` background, `#F4EFE6` text); module headers with Orange Declic step badge, visual progress bar, and Encre underline; subtle running footer (`Learnity · <Title>` and `Page X / Y`, hidden on cover).
   - **Zero emojis**: Never use Unicode emojis in HTML or SVG. Use crisp geometric badges, square checkboxes, and custom vector SVGs.

4. **Structure with Learnity AI-Era Neuro-Pedagogy**:
   Never produce thin summaries. For full Master Courses (25-35+ pages), give each core chapter a spacious 2-page cognitive spread built on these research-backed pillars:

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

5. **Suggest Companion Formats When Helpful**:
   When a full course PDF is created, proactively offer complementary Learnity formats if relevant: a companion workbook (Cahier d'Exercices & Audit IA), a printable 2-sided cheatsheet (Antiseche Recto-Verso), or a short-video filming script guide (Conducteur de Tournage).

6. **Verify Before Delivery**:
   Ensure table-of-contents page numbers match the compiled PDF exactly, verify that no module headers, cards, or quizzes split awkwardly across pages, and visually inspect rendered page previews before delivering the final PDF.

## Gotchas

- **Never shrink body text below 10pt** to squeeze content onto a single page. For cheatsheets, use a clean 2-page recto-verso layout instead of tiny unreadable text.
- **Keep module headers glued to their title and intro**: Wrap the module badge, progress bar, `<h2>`, and opening paragraph inside a `.mod-group` with `break-inside: avoid` so badges never strand at the bottom of a page.
- **Always escape HTML tags inside prose and script blocks** (such as `<h1>` or `<div>`) so they render as styled inline code rather than breaking page layout.
- **Avoid wrapping `<ol>` directly inside `<div>` for keep-together boxes** (such as quizzes); use `<aside>` with `<p>` items so automated pagination does not split quiz cards.
- **Always propose structural or topical evolutions** before locking in a course outline, so each new Learnity course reflects the latest best practices in its field.
