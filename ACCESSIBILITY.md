# Accessibility notes: Video Feedback Studio

Target: WCAG 2.1 Level AA (with the WCAG 2.2 AA target size rule also checked).
Last reviewed: December 15, 2026.

## How it was checked

- **Automated:** axe-core 4 with the WCAG 2.0, 2.1, 2.2 A/AA and best-practice rule sets, run in Chromium at desktop (1280 px) and phone (390 px) widths. It was run in four states: main view with comments, rubric edit mode, category and paste panels open, and a shared-rubric link opened on a phone. Result: **0 violations** in every state.
- **Scripted keyboard and function tests:** quick markers by number key, filtering, previous and next moments, rubric scoring by cell, rubric library save, share link import, table paste, PDF and Word export.
- **Not yet done:** testing by a person with a screen reader (NVDA or JAWS on Windows, VoiceOver on Mac and iPhone). This should happen before a wide rollout.

## What the page does

| Area | What was done | WCAG |
|---|---|---|
| Structure | One `h1`, a heading for every section, `header`, `main` and `footer` landmarks, page language set to English. | 1.3.1, 2.4.6, 3.1.1 |
| Skip link | "Skip to video tools" is the first item on the page. | 2.4.1 |
| Keyboard | Every control is a native button, link, input or select. Nothing needs a mouse. The clickable timeline is a mouse shortcut only; the same moments are reachable from the comment list and the Previous and Next buttons. | 2.1.1 |
| Single-key shortcuts | Keys 1 to 9, K, J and L can be turned off with a checkbox, and they never fire while typing in a box. | 2.1.4 |
| Focus | A 3 px blue focus ring (6.3:1 against white) on every control. Focus moves to a sensible place after adding, deleting or opening panels. | 2.4.7, 1.4.11 |
| Labels | Every input, select and text box has a visible or programmatic label. Buttons whose meaning depends on context (Edit, Delete, rubric cells) carry extra hidden text, and the visible words always come first in the name. | 1.3.1, 2.5.3, 4.1.2 |
| State | Rubric cells, summary filters and toggles use `aria-pressed`; panels use `aria-expanded`; the current review uses `aria-current`. | 4.1.2 |
| Messages | Confirmation messages use `role="status"`, so screen readers announce them without moving focus. Totals update in a live region. | 4.1.3 |
| Color | Text meets 4.5:1. Category chips pick dark or white text by contrast. Color is never the only signal: categories always show their name, and the chosen rubric cell also shows a check mark and a thicker border. | 1.4.1, 1.4.3 |
| Target size | Buttons are at least 30 px tall, most are 36 to 44 px. | 2.5.8 (2.2) |
| Reflow | Works at 320 px wide. The rubric table scrolls sideways inside its own box on small screens, which the hint text explains. | 1.4.10 |
| Motion | No animation except a short fade, which is turned off when the system asks for reduced motion. | 2.3.3 |
| Images | Frog Baby pictures are decorative (`alt=""`), except the header picture, which has a short description. | 1.1.1 |

## Known limits and how to work around them

1. **YouTube player.** The player is YouTube's, so its controls follow YouTube's accessibility. Captions depend on the video owner. Instructors who require captions should ask students to check YouTube's automatic captions or upload their own. The page also offers its own Play, Back and Forward buttons and keys.
2. **PDF export is not a tagged PDF.** The PDF library used in the browser cannot add accessibility tags. **The Word export is the accessible option:** it uses real headings, table header rows, and document title metadata. Students who use a screen reader should be sent the Word file.
3. **Color picker.** The category color picker is the browser's own control, and its accessibility varies by browser. Colors are optional; every category also has a name.
4. **Data is stored in the browser.** This is not an accessibility issue, but it matters for support: reviews do not move between computers unless the user saves and opens a feedback file.

## Suggested next steps before rollout

- A 30-minute session with NVDA (Windows) and VoiceOver (Mac) covering: loading a video, adding markers, writing a comment, scoring the rubric, and exporting.
- Ask the university's accessibility office which checklist or VPAT format they want, and fill it in from this document.
