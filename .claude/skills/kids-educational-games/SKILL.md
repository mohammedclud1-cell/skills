---
name: kids-educational-games
description: Build educational browser games for children (ages 4-12) that a teacher can open on a classroom screen, tablet, or phone with no install - quizzes, matching, drag-and-drop, memory cards, spelling, counting, letters, maps, sorting, word puzzles, "who wants to be a millionaire"-style reviews. Use whenever a teacher asks for a game, interactive activity, لعبة تعليمية, نشاط تفاعلي, مسابقة, or wants to turn a lesson into something children play. Defaults to Arabic, right-to-left, one self-contained HTML file.
license: MIT
---

# Educational games for children

Make a game a teacher can use in class tomorrow. It is a learning activity first and a game second: every interaction should practise the lesson's objective.

## Defaults (apply unless the teacher says otherwise)

| Topic | Default |
|---|---|
| Format | **One self-contained `index.html`** (inline CSS + JS). No build step, no framework, no CDN, no external fonts, works offline from a USB stick |
| Language | Arabic (`<html lang="ar" dir="rtl">`), simple Modern Standard Arabic suited to the age. Use the `arabic-writing` skill for the text. Add English only if asked |
| Numbers | Ask the teacher if they prefer Arabic-Indic (١٢٣) or Western (123) digits; keep them consistent |
| Fonts | System font stack that renders Arabic well: `font-family: "Segoe UI", Tahoma, "Noto Naskh Arabic", "Geeza Pro", sans-serif;` Large: body >= 22px, buttons >= 28px |
| Touch | Buttons >= 64px, generous gaps, works from 360px wide up to a projector at 1920px. Use pointer events so mouse and touch both work (drag-and-drop included) |
| Kindness | Nobody fails. A wrong answer gently shakes/dims that option, shows encouragement ("حاول مرة أخرى!"), and lets the child retry. Count stars only for first-try answers |
| Rewards | Stars, a progress bar, a short confetti/celebration animation (CSS/canvas, no library), a final "أحسنت!" screen with a "العب مرة أخرى" button |
| Sound | Optional and OFF by default for classroom use; a visible mute toggle. Generate simple beeps with the Web Audio API instead of audio files. Optional read-aloud with `speechSynthesis` (`lang = "ar-SA"`), guarded if no Arabic voice exists |
| Visuals | Emoji or inline SVG drawn in the file; bright, high-contrast palette; no tiny text; respect `prefers-reduced-motion` |
| Privacy | No accounts, no analytics, no network calls, no collecting children's names beyond an optional nickname kept in memory/localStorage |
| Content | Put all questions in one clearly marked `const QUESTIONS = [...]` array at the top of the script, with comments in Arabic, so the teacher can edit questions without touching the code |

## Workflow

1. **Ask only what is missing** (one short message): subject and lesson, grade/age, number of questions, game type, and whether it is for the whole class on a projector or for individual devices. If the teacher already gave these, skip asking.
2. **Pick a mechanic that fits the objective**:
   - Recall facts / vocabulary → multiple choice, memory cards, matching pairs
   - Classify → drag items into baskets/categories
   - Order / sequence → drag to reorder (steps of a process, story events, numbers)
   - Spelling / letters → tap letters to build the word, missing letter
   - Maths → counting objects, quick-sum race with a gentle timer (timer optional, never punishing)
   - Whole-class review → team scoreboard (فريق ١ / فريق ٢), big question card, teacher reveals the answer
3. **Write the content first**: correct, age-appropriate, unambiguous questions with exactly one right answer (unless marked "اختر كل ما ينطبق"). Double-check facts and spelling.
4. **Build the single HTML file.** Structure: start screen (title, instructions in one or two sentences, big "ابدأ" button) → game → results screen.
5. **Test it** if a browser is available (Playwright is often preinstalled): load the file, click through a full round, check RTL layout, check there are no console errors, and check it at phone and projector sizes. Fix anything broken before handing it over.
6. **Hand over**: the file, one line on how to open it (double-click, or open in Chrome/Edge), and one line on how to edit the `QUESTIONS` array. Offer two follow-ups: a harder level, or a printable worksheet version of the same questions.

## RTL pitfalls to avoid

- Set `dir="rtl"` on `<html>`; use logical CSS (`margin-inline-start`, `inset-inline-end`) rather than left/right.
- Progress bars and "next" arrows point right-to-left (next = ←).
- Mixed Arabic + numbers/Latin: wrap the Latin part in `<bdi>` or `<span dir="ltr">`.
- Never letter-space or kashida-stretch Arabic text; never split Arabic words across elements (it breaks letter joining). For "build the word" games, show separate letter tiles but display the finished word as one joined string.

## Quality checklist before delivering

- [ ] Every question practises the stated objective; facts verified
- [ ] Works fully offline; no external URLs in the file
- [ ] Buttons big enough for small fingers; readable from the back of the class
- [ ] Wrong answers are gentle; the game can always be finished
- [ ] Restart works without reloading; no console errors
- [ ] Questions are easy to edit at the top of the file
