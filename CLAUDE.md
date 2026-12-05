# Standing instructions for this repo

## Activities (any interactive activity, quiz, practice page or lesson)
Always apply the **Guided Feedback System** in `ACTIVITY-FEEDBACK-PROMPT.txt`:
- two tries; the score counts the first try
- after a wrong try: a dotted "👀 Look here · انظر هنا" clue box, "why this option is wrong", and a hint
- animated correction: the wrong word is struck through, the correct word pops in, then the full corrected sentence appears
- separate English and Arabic (RTL) blocks, plus a short 📌 rule chip
- replay buttons and a two-click "↺ Try again" reset that keeps the student's name
The `interactive-lesson-generator` skill includes the same system as section N2. The updated copy is in `skills/interactive-lesson-generator/SKILL.md`.

## Zoom effects (every activity, practice page, lesson and presentation)
Always add the **Zoom Blur transition** between slides/steps and **Click-to-Zoom** on rule, example and explanation cards.
Exact CSS and rules: `skills/professional-single-presenter-presentation/SKILL.md` section 4Z, and `skills/interactive-lesson-generator/SKILL.md` section N3. Live sample: https://claude.ai/artifact/Emi5JN5Q6F3iQ8bkYQRRJw
