---
name: "professional-single-presenter-presentation"
description: "Create polished, cinematic, click-based interactive professional presentations for one presenter using user-provided content. Use for academic lectures, research talks, workshops, training, proposals, committee or leadership briefings, seminars, conferences, and other professional presentations. Never introduce student group roles or multi-member divisions unless the user explicitly asks for them."
---

# Professional Single-Presenter Presentation Skill

## Purpose

Use this skill whenever the user wants a professional presentation built from supplied notes, documents, research, data, images, or an outline.

The default assumption is **ONE professional presenter**.

Do not convert the presentation into a student group project. Do not invent members, roles, presenter labels, or equal speaking divisions. If the source material itself assigns the content to named members (for example a group presentation planner), keep that structure and say so.

Before generating the presentation, read and apply:

- `master-prompt.md` — complete presentation-generation rules.
- `single-presenter-rules.md` — rules that prevent accidental group/student formatting.
- `professional-structures.md` — recommended structures by presentation type.
- `visual-data-rules.md` — visual identity, charts, dashboards, and animation standards.

Where those files and this file disagree, this file wins. In particular, the Cinematic Interactive Standard below replaces any older guidance that prefers PowerPoint by default or that tells formal presentations to keep interaction minimal.

## Core operating rules

1. Treat uploaded source material as the primary factual source.
2. Preserve the intended meaning and do not invent important facts. If a figure is missing, show a clearly marked placeholder such as `[__%]` with `Source: [name, year]` and list the placeholders in the reply.
3. Build one coherent professional narrative for one presenter.
4. Organize by ideas, evidence, sections, stages, or arguments — never by members, unless the source assigns members.
5. Use concise professional language appropriate to the audience.
6. Do not default to B1/student language. Simplify only when requested or when the source sets a level.
7. Use large, readable text and strong visual hierarchy.
8. Use relevant visuals throughout; avoid long text-only sequences.
9. **Charts and graphs are mandatory.** Every statistic, number, percentage, trend, and comparison in the presentation must be shown as a chart or graph inside an animated, interactive dashboard panel (see the Statistics Dashboard Standard). Never leave a statistic as plain text, a simple list, or a number with no chart.
10. Use visible source captions for statistics and evidence when available.
11. Use one coherent visual theme and one coherent animation/transition language.
12. Give every slide at least one purposeful click interaction (see the Cinematic Interactive Standard and the Interactive Feature Library).
13. Determine slide count from duration, audience, purpose, and amount of content — not from a fixed member formula.
14. If the user specifies an output format, follow it exactly.
15. If the user explicitly requests an **HTML scrolling presentation website**, create a genuine scrolling web presentation instead of this slide format.

## Default output: cinematic click-based 3D deck

Unless the user names another format, build the presentation as a single-file HTML deck that behaves like PowerPoint but looks cinematic: one full-screen 16:9 slide at a time, changed by clicks and keys, never by scrolling.

If the user asks for PowerPoint, Google Slides, Canva, or another slide platform, keep the same structure and reproduce as much of this standard as that platform allows (Morph or zoom transitions, staged appear animations for reveals, triggers and action buttons for activities, native animated charts), and say in one line what could not be reproduced. When both a link and a PowerPoint are requested, drive both from one shared content source so the slide order and wording match exactly.

When upgrading an existing presentation, keep all existing slides, content, and activities and keep the structure; improve only the visual and interactive experience.

## Cinematic Interactive Standard

### 1. Slide navigation

- Click-based slide navigation only. No scrolling, no scroll-triggered animation, no automatic slide progression.
- One fixed 16:9 stage scaled to fit the screen.
- Provide Next, Previous, and Home buttons, plus keyboard arrows (Left/Right, PageUp/PageDown) and the Home key.
- Show a slide counter, a progress bar, and the current section name.
- Use smooth transitions in both directions.

### 2. Three independent click systems

These three systems must never conflict.

**A. Navigation clicks** change slides. Only the navigation buttons and navigation keys do this. Nothing else ever changes the slide.

**B. Content reveal clicks** show the next item on the current slide (text, explanation, example, diagram, statistic, chart), one step at a time, with a smooth entrance. Three triggers do the same thing:

- a clearly visible Reveal button showing the step count (for example `Reveal 2 / 3`),
- the Space key,
- a click anywhere on empty screen space.

When everything on the slide is revealed, further reveal clicks do nothing. A reveal never advances the slide. Revealed state is kept when the presenter leaves and returns.

**C. Interactive activity clicks** operate an activity (quiz, flip card, slider, hotspot, chart). A click inside an activity must never change the slide and must never trigger a reveal. Exclude activity areas and all controls from the click-anywhere reveal, and stop keyboard keys from reaching navigation while an activity control has focus. Attach chart click handlers to the whole activity area, not only to the 3D element, so clicks are never lost while the camera is moving.

### 3. Every slide is interactive

Every slide, including the title and closing slides, carries at least one click interaction that serves its content. Choose from the Interactive Feature Library below, vary the patterns across the deck, and adapt each to the topic.

Add a short on-slide cue for each activity (for example `Activity: drag the handle to compare`). Use an audience knowledge check where it fits the session; for a formal briefing, one check is enough.

### 3A. Interactive Feature Library

Pick the features that fit the content; do not force all of them into one deck. Match each feature to its best use, and never use a feature only for decoration.

**Core reveal and card patterns**

| Feature | What it does | Best use |
|---|---|---|
| Click-to-reveal / expandable cards | Cards open to show deeper detail | Objectives, definitions, key points |
| Flip cards | Front shows a term, option, or question; back shows the detail or answer | Concepts, influences, factors |
| Build-up diagram | Boxes and arrows appear one at a time | Processes, models, loops |
| Ladder / staged rows | Rows appear one step at a time | Sequences, escalation, meeting stages |
| Expandable panels | Tabs or panels open without crowding the slide | Supporting detail |
| Checklist tick-off | Presenter ticks points as the room agrees | Closing takeaways, summaries |

**Audience decision and practice patterns**

| Feature | What it does | Best use |
|---|---|---|
| Audience knowledge check | 2–4 options, instant feedback, one short explanation, retry allowed | Applying a concept |
| Decision countdown | A 10–15 second ring timer; when it ends, the answer reveals | "What would you do?" questions |
| Quick sort | Place each item into one of two or three groups, with feedback | Fact vs. guess, polite vs. too strong, clarify vs. confirm |
| Drag-to-connect matching | Connect items to their correct pair with animated lines | Styles to examples, terms to definitions |
| Branching scenario | Participants choose an action; the story and outcome change; a correct choice unlocks the next stage | Misunderstandings, decisions with consequences |
| Interactive dialogue simulation | Choose what to say next in a workplace conversation | Meetings, negotiation, feedback |
| Conversation replay | Replay the same conversation with a different interpretation or response | Misunderstandings |
| Spot the mistake | Click the problem words or actions in a scene, email, or image; each click explains why; a corrected version appears | Email etiquette, workplace communication |
| Before-and-after transformation | A slider or click turns a weak message into an effective one in stages | Polite professional language |
| Split-screen comparison | Two approaches in animated panels with a draggable divider | Direct vs. indirect, old vs. new |
| Sliders / self-check scales | Drag along a scale with live feedback text | Self-assessment, preferences |
| Sentence / action builder | Choose parts to build a sentence or plan | Action plans, phrase practice |
| Pair timer | Visible countdown for pair or group talk | Discussions |
| Unlockable content | A new example, clue, or challenge appears after a task is completed | Activity sequences |
| Cinematic final challenge | Solve a realistic case using all skills from the session | Closing activity |

**Investigation and perspective patterns**

| Feature | What it does | Best use |
|---|---|---|
| Mystery reveal | Information starts blurred or hidden and is uncovered gradually | Stereotypes, assumptions |
| Hidden evidence cards | First judgment shown; locked evidence cards unlock; the audience revises the judgment | Fact vs. assumption |
| Flip-the-perspective | Click a person to see the same event from their viewpoint | Perception, empathy |
| Interactive case file | Open messages, photos, and clues to investigate a problem | Team or workplace case studies |
| Animated storytelling | A situation is revealed scene by scene | Case openings, hooks |
| Interactive hotspots | Click hidden points on an image or diagram to reveal explanations | Body language, diagrams, processes |

**Exploration and navigation patterns**

| Feature | What it does | Best use |
|---|---|---|
| Clickable concept map | Click a topic to enlarge and highlight it with its main idea; click again to return | Workshop or lecture overview |
| Interactive world map | Select countries or regions to open scenarios or facts | Global or regional content |
| 3D rotating objects | Drag or click to rotate a globe, card, or object and explore its faces | Global communication, product views |
| Animated flowchart | Choose an answer to move along a different visual path | Strategies, decision processes |
| Animated progress journey | A visual path of stations advances as sections are completed | Entire session |
| Clickable activity launcher | An activity list where each item opens the activity for the presenter | Workshops with separate activity pages |
| Zoomable QR code | Click a QR code to enlarge it full screen | Any slide participants scan |

**Live-audience patterns**

| Feature | What it does | Best use |
|---|---|---|
| Live poll | Audience votes; results chart on the slide | Opening questions, opinion checks |
| Reaction voting | Audience picks an emoji to react to a situation | Workplace situations |
| Confidence meter | Audience rates confidence before and after | Opening and closing |
| Interactive word cloud | Audience submits words that appear together | "What does X mean to you?" |
| Dynamic leaderboard | Individual or team scores update as challenges are completed | Knowledge checks, games |

Live-audience patterns need audience answers to reach the presenter's screen. A self-contained deck cannot collect anonymous answers by itself, so connect these to an external tool the audience can use without signing in (for example StrawPoll, Mentimeter, or Microsoft Forms): show its QR code and a results button on the slide, and add a presenter hand-count tally as a backup. Say this limitation to the user instead of shipping a feature that only appears to work.

On a slide that presents a number, the interaction must be a chart or graph, not a flip card (see the Statistics Dashboard Standard).

### 4. Cinematic visual effects

Use these effects to make the deck feel polished. Choose those that serve the content and keep them consistent across the deck.

| Effect | Visual experience |
|---|---|
| 3D camera zoom | The next slide arrives from depth and the current one passes the camera |
| Cinematic camera zoom on detail | Smoothly zoom into a specific object, word, or person |
| Camera fly-through / cinematic scene transitions | A longer camera pan, fade, or zoom between major sections, so each section feels like a new environment |
| Parallax depth | Background, midground, and foreground move at different rates with the pointer, never with scrolling |
| Morph transitions | A recurring motif object moves, grows, rotates, or changes between slides |
| 3D rotation and camera pan | Subtle perspective movement of the stage |
| Living, topic-themed backgrounds | Slow animated backgrounds that match each section's topic (for example waves for communication, a rotating globe for global teams, rising speech bubbles for meetings), cross-fading between sections, plus glows, lighting, and vignette |
| Glassmorphism panels | Translucent blurred panels over the cinematic background |
| Spotlight reveal | Darken the screen and illuminate one detail; also offer a presenter spotlight that follows the pointer (toggle with a button and the S key) |
| Depth-of-field focus | Blur surrounding content while the main concept stays sharp |
| Typewriter animation | Text appears as though typed live |
| Kinetic typography | Key words move, enlarge, and settle into place for emphasis (for example a takeaway quote flying in word by word) |
| Animated connection lines | Lines draw between people, ideas, or locations to show relationships |
| Animated timeline | A timeline progresses as each stage is explained |

Keep motion professional and relevant. Avoid bouncing, spinning, and flashing (except where a playful style from the Animation Style Library in 4B is chosen for a classroom or informal deck). Keep background motifs subtle enough that slide text stays easy to read.

### 4Z. Zoom effects (always on by default)

Every deck includes both zoom effects below unless the user asks to leave them out.

**1. Zoom-out slide transition**
- The incoming slide starts slightly zoomed in (scale 1.25, blur 6px) and zooms out to normal (scale 1, no blur) over about 1 s with `cubic-bezier(.16,1,.3,1)`.
- The outgoing slide shrinks to scale 0.8, blurs slightly and fades out.
- Only the active slide receives clicks (`pointer-events:none` on hidden slides).
- With Motion off or `prefers-reduced-motion`: no scale or blur, a plain fade.

**2. Click-to-zoom cards**
- Clickable items: title tiles, lesson/topic cards, rule or step rows, table cells, colour-key labels, example sentences, animated pictures, key images and chart callouts. They show a zoom-in cursor and a coloured outline on hover.
- A click opens a full-screen overlay: dark blurred background, with a large white card that grows from scale 0.35 to 1 with `cubic-bezier(.2,1.3,.4,1)` (about 0.55 s).
- The card shows: a coloured label naming what the item is; the item in very large text with its colour-coding kept; a short explanation; an example when one exists; and the hint "Click anywhere to zoom back". In bilingual (English/Arabic) decks, the label, explanation and hint also appear in Arabic, right-to-left.
- A click anywhere or Esc closes it: the card shrinks back and the overlay fades.
- Items still hidden behind a Reveal step do not open.
- Card text sizes use `clamp()` so the card reads well on a projector, a laptop and a phone.

**Name and reference code (Naif's default, "Zoom Blur transition")**
Call it the *Zoom Blur transition* (also zoom-through / depth zoom). Live sample: https://claude.ai/artifact/Emi5JN5Q6F3iQ8bkYQRRJw. Use this exact CSS as the base:
```css
.slide{opacity:0;pointer-events:none;transform:scale(1.25);filter:blur(6px);
  transition:transform 1.05s cubic-bezier(.16,1,.3,1),opacity .6s ease,filter .7s ease}
.slide.active{opacity:1;pointer-events:auto;transform:none;filter:none}
.slide.gone{transform:scale(.8);filter:blur(5px);opacity:0}   /* outgoing slide */
#zoom{position:fixed;inset:0;display:grid;place-items:center;visibility:hidden;background:rgba(28,43,58,0);
  transition:background .4s,visibility 0s .45s}
#zoom.on{visibility:visible;background:rgba(28,43,58,.62);transition:background .4s}
#zoom:not(.on) *{pointer-events:none!important}
#zoom .zb{transform:scale(.35);opacity:0;transition:transform .55s cubic-bezier(.2,1.3,.4,1),opacity .3s}
#zoom.on .zb{transform:none;opacity:1}
@media (prefers-reduced-motion:reduce){.slide,#zoom .zb{transform:none!important;filter:none!important}}
```
JS: on Next/Prev remove `active` from the old slide, add `gone` for ~1.1 s, add `active` to the new one; a click on a zoomable item fills the card and adds `#zoom.on`; any click on `#zoom` or Esc removes it. Apply the same two effects to practice pages, quizzes, lesson pages and any other work page with steps or cards (step change = Zoom Blur; tapping a rule, example or answer card = Click-to-Zoom).

**Click-reliability rules (required)**
- When closed, the overlay is fully hidden: `visibility:hidden`, plus `pointer-events:none` on it and every child. An invisible overlay must never block clicks on the slide.
- No mouse-driven 3D tilt on clickable cards. If a card moves between press and release, the browser drops the click.
- Clicks inside the zoom card never trigger Reveal or slide navigation.
- Before delivering, test by clicking every zoomable item type on several slides. Confirm buttons, quiz options and word tokens still respond after the zoom has been opened and closed.

### 4A. Video-background and hero slide patterns

Four approved video patterns. Use them for title, section-divider, topic-background, key-finding, and closing slides, at most one pattern per slide, and give each topic its own pattern when used as section backgrounds.

| Pattern | What it does | Best slot |
|---|---|---|
| **Cinematic hero** | Full-bleed looping muted video; large serif display headline (Instrument Serif) with muted-colour emphasis words; Inter body; liquid-glass nav pill and buttons (blur 4px, inset highlight, gradient-masked edge); staggered fade-rise entrance (0 / 0.2 / 0.4 s) | Title slide, section dividers |
| **Glass evidence hero** | Full-bleed video; bottom-anchored headline on the left; two glass cards on the right (a pixel-font stat card and a quote card with avatar/initials); dark-gradient pill buttons; a ☰ button opens a slide-in agenda drawer with staggered links | Case or key-finding slides: one claim, one number, one quote |
| **Gaze-follow** | A character video is never played; the cursor angle around the character's eyes selects the frame where the pupils look at the cursor (calibrated angle→time lookup, nearest-angle match, rAF-coalesced seeks); optional custom dot-and-ring cursor | Closing / questions slide |
| **Mouse-scrub** | Horizontal mouse movement scrubs the video forward/back (delta ÷ width × 0.8 × duration, clamped, seek queued on `seeked`); optional blurred intro label, typewriter line (38 ms/char) and pill buttons that reveal model sentences | Reflection / "rewind the meeting" slides, topic backgrounds |

Rules for every video pattern:

- **Match the deck colours.** Convert the video to greyscale and tint it with the topic's accent colour (`mix-blend-mode: color`), add a dark top/bottom shade so white text stays readable, and fade it in with the topic's entrance. Never show a raw clip whose colours clash with the palette.
- **Embed the video files.** Published artifact pages block media from other websites, so a remote video URL renders blank. Get the actual `.mp4` (from the user, or saved into a connected folder), compress looping clips (about 1280 px wide, CRF ≈ 28–30, no audio), and publish them as files beside the deck. Re-encode scrub and gaze clips all-intra (`-g 1`) so seeking is instant.
- **Always provide a fallback** (the topic's animated background or a drawn stand-in) when the video has not loaded within about 4 s.
- Looping videos pause when Motion is off; scrub and gaze videos only move on pointer input. On touch screens with no cursor, they hold a still frame.
- Replace sample copy, brand names, and logos with the presenter's content (the presenter's name as the user specifies it) and the institution's logo.

### 4B. Animation Style Library

Twenty-one named visual animation styles. When the user names one (or asks for a "style"), build the deck's backgrounds, hero slides, motifs, and transitions in that style. Otherwise pick at most one primary style per deck, or one per major section when sections need distinct environments, and keep its motion language consistent. All examples, names, characters, and text must be original — never reproduce a known character, logo, or brand.

| # | Style | Look and technique | Best use |
|---|---|---|---|
| 1 | Cloud particles | Clusters of soft radial-gradient puffs that drift slowly and gently pulse in size, on a blue-to-peach sky (canvas) | Openings, reflection, calm transitions |
| 2 | Liquid morph | Orbiting circles fused by an SVG gooey filter (blur + high-contrast alpha matrix), gradient fill | Section changes, before→after, title reveals |
| 3 | Neon glow | White text with stacked coloured text-shadows, glowing tube border, irregular flicker keyframes, dark wall | Vocabulary spotlights, game shows, night themes |
| 4 | Y2K chrome | Heavy italic type filled with a moving silver gradient (background-clip text), offset shadow, twinkling four-point stars, shifting pastel background | Youth and technology topics, announcements |
| 5 | Kinetic type | Words rise in with skew, pulse larger, then wipe out with blur and stretch, timed to a progress bar | Key messages, slogans, three-word goals |
| 6 | Paper cutout | Overlapping paper layers with drop shadows swaying in opposite directions, bobbing paper sun, drifting clouds, paper-grain texture | Stories, travel and nature, storytelling |
| 7 | Holographic | 3D-tilting card with pastel conic gradient, spinning rainbow layer in color-dodge blend, diagonal light sweep | Badges, rewards, certificates, premium reveals |
| 8 | Isometric | Grid of three-face shaded blocks drawn back-to-front, heights driven by a ripple, hue by distance (canvas) | Systems, processes, data, cities/buildings |
| 9 | ASCII art | Monospace block redrawn each frame from a sine plasma mapped to " .:-=+*#%@", green terminal glow, fixed message line | Coding/tech themes, retro quizzes |
| 10 | Clay 3D | Matte blobs with inset light/dark shadows, squash-and-stretch bounces out of phase, shrinking ground shadows | Young-learner energy, warm-ups, feedback |
| 11 | Retro VHS | Red/cyan split text-shadow, scanlines, noise canvas in screen blend, rolling tracking band, blinking REC, live timecode | Flashbacks, past tense, "rewind" reviews |
| 12 | Comic book | Halftone-dot background, rotating speed rays, outlined starburst popping in with overshoot then shaking, stroked display text | Onomatopoeia, dialogues, quiz results |
| 13 | Split flap | Board of dark tiles with hinge line; each tile flips (scaleY pulse) through random characters, staggered, before settling | Spelling reveals, countdowns, travel units |
| 14 | Hand-drawn | SVG strokes revealed by dash offset, staggered, through a turbulence displacement filter whose seed changes ~10×/s (line boil), notebook paper | Brainstorming, ideas, step-by-step processes |
| 15 | Blueprint | Blue drafting grid, white outline strokes drawn by dash offset, meshing gears turning in opposite directions, dashed centre lines, dimension arrows, title block | Planning, essay structure, how things work |
| 16 | Physics | Canvas loop with gravity, wall/floor bounce, peg rows, ball-to-ball collisions, glossy balls spawning continuously | Science, chance and probability, breaks |
| 17 | Pixel art | Low-res canvas scaled with pixelated rendering: banded sky, twinkling stars, parallax hills, two-frame walking sprite, floating coins | Game-based review, levels and points |
| 18 | Bauhaus | Grid of flat primary-colour tiles, each with one primitive (circle, semicircle, square, triangle, quarter-circle, bars) in crisp eased motion | Shapes and colours, design talk, clean titles |
| 19 | Art deco | Slowly rotating gold sunburst behind a half sun, concentric arches and horizon lines drawing in, double gold frame, pulsing diamond, deep green | Formal events, history, elegant welcomes |
| 20 | Neo-brutalism | Flat cards with thick black borders and hard offset shadows snapping into a pressed state on stepped timing, stepped-rotating sticker, marquee strip | Bold instructions, class rules, attention tasks |
| 21 | Particles | Sample a word's pixels from an offscreen canvas, ease ~1,600 glowing particles onto them, hold, burst outward with friction, form the next word | Big reveals, keyword introductions, endings |

Rules for every style:

- **Fit the register.** For formal academic, committee, or leadership decks prefer the calmer styles (cloud particles, liquid morph, paper cutout, isometric, blueprint, Bauhaus, art deco, particles, kinetic type). Playful styles with bounce, flicker, shake, or snap (neon glow, Y2K chrome, clay 3D, retro VHS, comic book, neo-brutalism, pixel art, physics) are for classroom, workshop, or informal decks, or when the user asks for them; they are the one exception to the "avoid bouncing, spinning, and flashing" rule.
- **Use the style as atmosphere, not clutter.** Animate backgrounds, title/section/closing hero slides, and motif objects; keep content slides readable with a calmer version of the same style behind glass panels.
- **Adapt to the deck palette** unless the style's palette is its identity (blueprint blue, art deco gold on green, Bauhaus primaries) — then derive the deck palette from the style.
- **Data slides keep the dashboard system** (Section 5), with panels styled to match the chosen look (for example chrome bevels for Y2K, thick borders and hard shadows for neo-brutalism, gold rules for art deco).
- **Performance and motion:** canvas or CSS transforms only, modest particle counts, pause all style animation when Motion is off or reduced motion is set, and keep neon/VHS flicker gentle (no rapid full-screen flashing above 3 per second).
- In a Slides-type artifact, run each style inside a pinned `<x-embed>` (≤16 KB, system fonts, text ≥24px); in PowerPoint, use a still frame or short looping video of the style and say which motion is link-only.

### 4C. Moving-picture slides (animated illustrations)

Drawn pictures that move and act out the content, built in SVG and CSS inside the deck (no video files needed). Use them where motion explains better than text, at most one per slide.

| Type | What moves | Best use |
|---|---|---|
| **Acted scene** | Simple original characters (flat shapes: head, body, legs) in a setting. Idle life: breathing and blinking. Steps: a character walks in (legs swing), speech bubbles pop in one by one, a result sign appears (tick, cross), then the language rule fades in under the scene | Functional language, workplace situations, dialogues, misunderstandings |
| **Sentence deconstruction** | A full sentence on one line. Step 1: it splits into colour-coded chunks that move apart. Step 2: a grammar label drops under each chunk, staggered. Step 3: the chunks become a formula (Subject + has/have been + V-ing + since/for) that builds one box at a time. Optional Arabic gloss line (RTL) fades in last | Grammar, sentence structure, word order, collocations |
| **Process in motion** | Stations on a line; an object (a document, a message, a learner) travels from station to station. The connecting line fills as it moves, the active station glows and scales up, and the object changes on the way (an error mark appears at Feedback and is fixed at Revise; a seal appears at Final) | Writing process, research method, procedures, workflows |
| **Data story** | The chart is told in steps: the baseline series draws first, then the main series draws while a dot runs along it, then the gap or change is marked with a callout. Labels appear only when their line has arrived | Trends, before/after, group comparisons, findings |

**Play / Pause control (required on every moving-picture slide):**
- A large **▶ Play** button on the slide (top corner, never over the picture). One click plays all steps automatically, about 2.5–3 s apart, so the presenter can talk while it runs.
- While playing, the button becomes **❚❚ Pause**. Pause stops the next step and freezes running animations (`animation-play-state: paused`); the button then reads **▶ Resume** and continues from the same step.
- At the end the button reads **↺ Replay**, which resets to step 0 and plays again.
- The **P** key toggles Play/Pause. Space, the Reveal button and empty-space clicks still advance one step manually, so the presenter can mix both.
- The Play button is an activity control: it never changes the slide or triggers navigation. Leaving the slide stops playback; returning keeps the step reached.

Rules:
- **Original drawings only.** Simple flat characters and objects of your own; never a known character, mascot or brand. No emoji as icons.
- **One step = one idea.** Each step changes one thing; 3–4 steps per picture, each with a visible result.
- **Motion that explains.** Movement shows a cause, a sequence or a change. Idle motion (breathing, blinking, gentle bobbing) stays subtle and stops when Motion is off or reduced motion is set; with Motion off, each step jumps to its final state.
- **Data rules still apply.** A data story uses only real numbers or clearly marked placeholders with a source caption, and says "Illustrative shape" if the line shapes are not real data.
- **Build technique.** Drive every step from slide classes (`r1`, `r2`, `r3`… set by the engine for each step reached) and CSS transitions; draw lines with `stroke-dashoffset`, move objects along lines with `offset-path`, pop items with `cubic-bezier(.2,1.3,.4,1)`, and walk or travel with sine easing. Keep everything inside the 1920×1080 stage.
- **Share mode** keeps the moving pictures but removes any blur.

### 4D. 3D moving-picture slides and in-scene Click-to-Improve

The 3D level of Section 4C: spatial, interactive 3D illustrations where depth, a state change, or cause-and-effect motion explains better than a flat picture. At most one primary 3D moving picture per slide. Works for any topic: research, strategy, engineering, policy, science or language. Use 4C (flat SVG) when depth adds nothing; use 4D when the structure or the flow is the point.

**1. Rendering (offline first)**
- Default: CSS 3D (`transform-style: preserve-3d`, `perspective`, extruded blocks built from top, front and side faces, soft shadows), or Canvas with simple 3D projection. The deck still opens offline from `file://` and text stays crisp.
- Inline Three.js only when real meshes, joints or physics are needed, and say so in the reply.

**2. Three visual grammars (pick by topic)**

| Grammar | Look | Best for |
|---|---|---|
| Tactile models | Extruded blocks, matte slate, frosted glass, brass, paper or wood, simple linkages | Architectures, systems, mechanisms |
| Spatial typography | Floating planes split along the Z-axis, drawn connection paths, gentle highlights | Arguments, formulas, sentences, policy text |
| Stylized dioramas | Compact isometric or low-poly stage sets (lab, classroom, hub, workflow) | Cases, scenarios, stakeholder dynamics |

**3. Four archetypes**

| Archetype | What moves in 3D | Best use |
|---|---|---|
| **Spatial mechanism / pipeline** | Extruded stations on a conduit. A packet travels station to station; the active station rises on the Z-axis; a bottleneck station pulses amber; upgrading it raises it, turns it green and clears the flow | Workflows, research methods, operations, strategy |
| **Layered deconstruction** | An argument, formula, clause, system stack or sentence splits along Z into colour-coded planes (step 1), labels drop under each plane (step 2), the planes lock into one formula or blueprint (step 3). Sentence subtype: optional Arabic gloss line (RTL) on the last step | Arguments, system stacks, policy analysis, grammar, word order |
| **Scene / diorama** | A small 3D set where original geometric actors or parts interact across steps: handoffs, positions, misunderstandings. No flat stick figures | Case studies, workplace or clinical scenarios, physical setups |
| **Volumetric data story** | Baseline geometry extrudes first, the comparison series sweeps in while a marker tracks turning points, then the peak or gap is highlighted | Trends, before/after, group comparisons, findings |

**4. Camera: automatic presets plus manual orbit**
- Each step (`r1`, `r2`, `r3`…) moves the camera to a preset that frames that step's focus (rotate, tilt, scale, pan; about 1.4 s, sine easing), so the presenter's hands stay free.
- Dragging inside the 3D viewport orbits the model (horizontal = turn, vertical = tilt, clamped so the floor never flips). A **↺ Reset view** button snaps back to the current step's preset.
- **Drag-threshold lock:** movement over 4 px during a press counts as a drag and sets a suppress flag, so the release never opens a callout, reveals a step or changes the slide. The whole viewport is `data-noclick` and `user-select: none`.
- Moving decorations (packets, glows) use `pointer-events: none` so they never block clicks on the model.

**5. In-scene Click-to-Improve**
- A weak, vague or bottlenecked element in the picture has an amber (or red) diagnostic state and matches a line of draft text on the slide (for example `Draft claim: …`).
- Clicking it opens a small callout pinned to that object: its position is recalculated every frame from the object's screen box (`getBoundingClientRect`, divided by the stage scale) so it stays attached while the camera orbits.
- The callout shows a short diagnosis (for example *Sequential bottleneck*, *Vague causal claim*, *Unverified assumption*) and 1–2 upgrade buttons.
- Choosing an upgrade rewrites the draft text on the slide (shown in green) and changes the object in 3D: it rises, turns green, its label updates, and the flow continues. Clicking empty viewport space closes the callout.

**6. Play / Pause and Share mode**
- Same Play / Pause / Resume / Replay control and **P** key as 4C, placed in the top corner of the slide, never over the model or the title.
- Share mode (**Z**): idle motion and blur off, camera moves slower and simpler, the callout gets a solid high-contrast border. Steps, camera presets and upgrades all still work.

**7. No AI clichés**
Never use glowing brains, circuit-board heads, robot handshakes, magic sparkles or spinning shapes that mean nothing. Every 3D object shows the real mechanism, structure or relationship in the presenter's content, and every movement explains a cause, a sequence or a change.

### 5. Statistics Dashboard Standard (strict)

**Charts and graphs are required.** Any slide that contains a statistic, number, percentage, trend, ranking, or comparison must contain at least one chart or graph of that data. A big number alone is not enough: pair every counter with a chart. A deck that contains statistics but no charts or graphs fails the quality gate.

**Data visualization toolkit.** Show data visually wherever possible, using:

- bar charts and column charts (including grouped and slanted bars),
- line graphs and area graphs for trends over time,
- pie charts and donut / ring charts for parts of a whole,
- gauges and progress arcs for a single percentage,
- horizontal ranked progress bars for ordered categories,
- concentric ring comparisons for 2–3 categories,
- percentage highlights and big numbers,
- number cards or stat counters that animate when revealed,
- comparison visuals (side by side or slider based),
- timelines and milestone graphs for chronological data,
- infographics, pictograms, and unit-block charts for counts.

**Dashboard panels.** Every statistic is displayed inside an animated data-dashboard panel that matches the slide's theme, never as plain text or a simple list.

- Build every panel from the deck's palette and atmosphere (for example glowing glass panels with soft outlines on dark or futuristic themes, parchment-textured cards with brass accents on warm or historical themes).
- Use 2–3 panels per data slide in a clean grid with consistent spacing and rounded corners.
- Each panel has a bold short title, the chart or counter, and a source caption.
- Numbers and chart fills animate into place on reveal: counters count up, rings and bars fill from zero to their value, lines draw themselves.

**Required chart types (use this visual language).**

- **Donut / ring chart:** a large bold number in the center (the headline statistic), surrounded by color-coded percentage segments, each labeled; the ring fills into place on reveal.
- **Semi-circle gauge / progress arc:** one key percentage as a half-circle fill that animates from 0 to its value, with the number and label placed underneath.
- **Slanted bar chart:** diagonal bars in the theme's accent color that grow into place, with a value label above or below each bar.
- **Horizontal ranked progress bars:** a label on the left, a rounded bar that fills on reveal, and the value at the end, sorted smallest to largest.
- **Concentric ring comparison:** 2–3 nested rings, each representing a category or level, each filling independently on reveal, with a small color-coded legend (dot + label) beside the chart.
- **Line or area graph:** for any value given at two or more points in time, with labeled points and a line that draws on reveal.

Use several different chart types across a deck so the data slides do not all look the same.

**Every chart is interactive and 3D.**

- Each chart responds to clicks: click a bar, segment, ring, point, or legend chip to select it, dim the others, and show its exact value and a one-sentence reading in a read-out line.
- Give charts depth: perspective tilt, extruded numbers, drop shadows, or true 3D scenes that can be dragged to rotate.
- Never signal meaning by color alone; every segment has a text label.

**Choose the chart the data supports.**

- Use only real numbers from the source. Do not invent comparison values or percentages to fill a chart type.
- A percentage may be derived from two real numbers in the same unit and from the same source (for example one year's value as a share of a forecast, or growth between two years). Show the arithmetic in the read-out and tell the user which figures were derived.
- When a source gives only a range such as "over half", draw the stated boundary and label it as such (for example `50%+`).
- For a single value with nothing to compare it to, use an animated counter panel paired with an interactive 3D unit-block chart (one block equals a stated unit; click to count up; drag to rotate) in the same panel style.
- Do not put values with different units or from different sources on one shared scale.

**Consistency rule (critical).**

- Every data slide across the whole presentation uses this same dashboard system.
- Panels always take their colors from the deck's palette; never introduce new colors for data slides.
- Each chart includes a short source caption in the body font (for example `Source: Data Saudi, 2024`).

### 5A. Animated chart library and presenter data tools

Build data slides from this library; each chart animates on reveal, gives hover values, responds to clicks with an insight panel, and has a Data table view and Replay. Validate the categorical palette for colour-blind safety on the deck's background before use.

| Chart | Entrance animation | Click interaction | Best use |
|---|---|---|---|
| Hero numbers | Count up from zero; share bar fills; 3D tilt card | Explains the figure | Results at a glance |
| 3D column chart | Extruded columns grow one by one; top value highlighted | Focus a bar, dim others | Comparing categories |
| Self-drawing line | Lines draw left→right; annotation marks the change point | Pin a week; legend hides a line | Change over time |
| Diverging Likert bars | Spread from a neutral centre | Unpack one statement | Questionnaires |
| Waffle (100 dots) | Dots fill one by one | Before/After toggle | Making a % human |
| Slope chart | Pre→post lines draw; largest gain in accent colour | Focus one item | Pre/post designs |
| Bar chart race | Bars re-rank period by period (Play) | Outline and follow one bar | Changing rankings |
| 3D pie | Thick tilted disc; slices sweep in | Slice pulls out | Parts of a whole (2–5) |
| 3D donut + centre total | Ring fills; centre counts up | Centre shows the clicked segment | Shares of time/effort |
| Progress rings | Rings fill to value | Compare with the target | Objectives achieved |
| Radar | "After" shape grows over "before" | Skill gain; legend toggles | Rubric profiles |
| Scatter + trend | Points drop in; trend line + confidence band draw | Student vs. predicted value | Correlations |
| Heatmap | Cells light up in sequence | Highlight row + column | Two-dimensional patterns |
| Gauge | Needle swings to value over coloured zones | Audience guesses, then Reveal | One score on a scale |

Every chart's insight panel gives the exact value, a one-sentence reading, and an **"Ask the class"** discussion question. A gold tap cue under each title says what to click.

**Dynamic / 3D layer (on by default, with a 3D toggle):** chart panels sit on glass plates that tilt toward the pointer with a moving light glare; titles parallax against the pointer; 3D slide transitions (rotate in/out); a drifting particle field with depth; drop shadows on rings, gauges, bars and points. Turning 3D off removes tilt and rotation; reduced-motion removes animation.

**Story mode (default on) — three clicks per data slide, clicker-friendly (→, PageDown, Space, Enter):**
1. Empty stage with a pulsing "Reveal the data" button (or the prediction question);
2. The chart animates in;
3. The **key takeaway** banner and the **statistics line** appear. The next click moves to the next slide.

**Predict mode (toggle):** before the reveal the audience answers a question generated from the data (choose an option, or a slider for a number); after the reveal the panel shows ✅/❌ with the real answer and a discussion question.

**Statistics line (APA style, computed from the entered data):** 95% CI error bars (bars), 95% CI bands (lines), two-proportion *z*-tests, Cohen's *d* with whiskers (slope; pooled SD), *r* with 95% CI and *p* plus a confidence band (scatter), χ² goodness-of-fit (pie), *M*, *SD*, 95% CI (Likert, gauge, radar). Italicise statistical symbols; drop leading zeros for *p* and *r*. Tell the user that these are computed from summary figures for display and that their statistics software output remains the official result.

**Data editor (✎ Edit data):** for each chart, edit the title, takeaway, sample size and SD, and paste or upload data (CSV, tab-separated text from Excel/SPSS, or .xlsx through SheetJS from cdnjs). Axes rescale automatically. Edits persist in the viewer's browser only; a CSV download uses the `downloads` capability. The takeaway does not rewrite itself, so remind the user to update it after changing data.

**Data honesty:** sample data must be labelled "Sample data for demonstration only"; in a real deck use only the user's real figures and placeholders.

### 6. Performance and accessibility

- Target smooth 60 FPS: animate transforms and opacity, keep particle counts modest, preload essential assets.
- Use CSS 3D and canvas, or GSAP, Three.js, or Motion where they are needed and available.
- Keep rotating 3D objects in their own flattened layer so they do not cut through slide content.
- Provide a Motion on/off control and respect the system reduced-motion setting; with motion off, slides cross-fade and all content, charts, and activities still work.
- All controls are keyboard reachable with a visible focus state.
- Keep text large and slides uncrowded.

### 7. PowerPoint equivalents

When a PowerPoint version is produced, convert each interactive feature to its closest native form and tell the user in one line what only works in the link:

- Reveals, evidence cards, viewpoints, branch outcomes, mistakes and fixes, and transformation stages become click-triggered fade-in animations in the same order.
- Quiz answers become a highlighted correct option and explanation that appear on click.
- QR codes, activity launchers, and live-results buttons become clickable hyperlinks.
- Topic-themed backgrounds become still images per section; transitions become fades.
- Dragging, sliders, timers, spotlight, and live audience features remain link-only.
- Video backgrounds become an embedded looping video (scrub and gaze patterns become a still frame); charts become native animated charts or images; Predict, Story steps, and the data editor remain link-only.
- Animation Style Library styles become a still frame (or a short embedded looping video) of the style per slide; live canvas and SVG motion remain link-only.

### 8. Build workflow: prototype first, one shared engine

- **Approve 3 slides first.** For a new deck, build the title slide, one content slide and one data or activity slide. Show them and get approval on the look and motion, then build the rest. Skip this only when the user asks for the full deck at once or is not available to answer.
- **One reusable engine.** Keep navigation, the reveal system (B), activity isolation (C), zoom cards, the progress bar, the Motion toggle and the presenter controls in one engine block with a stable contract: `window.__deck = {go(i, instant), cur, N}`, plus a per-slide reveal count. Reuse that engine block unchanged across decks and write only the slides and their content. Do not rewrite navigation from scratch for each deck.
- **Content separate from layout.** Where practical, keep slide text in one data object at the top of the script, so wording can be edited without touching layout.

### 9. Fixed stage and hard size rules

- Build on a fixed **1920×1080 stage** scaled uniformly to the window: `s = min(innerWidth/1920, innerHeight/1080)`, with `transform-origin: 0 0` and letterbox bars in the darkest background colour. No reflow between screen sizes.
- Minimum text size on that stage is **36px** for any text the audience must read (captions and source lines included). Slide titles 80–96px, body 40–50px. Side margins at least 120px; nothing sits below y ≈ 1005.
- Zoom cards and overlays may keep `clamp()`, but slide content uses stage pixels.

### 10. Arabic and RTL rules (bilingual and Arabic decks)

1. Arabic slides and panels use `dir="rtl"`; titles sit top-right; text aligns to the start (right). Grid and flex in an RTL container already run right→left: never reverse them by hand.
2. Wrap every Latin run inside Arabic text (product names, acronyms, numbers with units, dates) in `<span class="en">` with `direction: ltr; unicode-bidi: isolate`.
3. Never put mixed Arabic and English text directly inside a flex container; wrap the mixed text in one inline element first.
4. Never split Arabic into letters for animation (it breaks joining). Animate whole words or lines; title wipes run right→left with `clip-path: inset(-25% 0 -25% 100%) → inset(-25% 0 -25% 0)`.
5. Never add `letter-spacing` to Arabic text.
6. On Arabic slides, accent edges go on the right side of panels, and arrows, chains and timelines run right→left.
7. Navigation keys follow the clicker convention and are not mirrored: Right/Down/PageDown = next, Left/Up/PageUp = back.
8. Use an Arabic display font paired with the Latin font (for example IBM Plex Sans Arabic for titles, Tajawal for body) and set `font-family` so Arabic glyphs never fall back to a system font.

### 11. Offline delivery

- The deck must open by double-click from `file://` and work with no internet. Embed fonts as base64 `@font-face` (woff2, `font-display: block`, split by `unicode-range` into Arabic and Latin) and inline all scripts, icons and small images. No Google Fonts links or CDN scripts.
- The only exceptions are video files (Section 4A) and live-audience tools (Section 3A). When these are used, say in one line which parts need files beside the deck or an internet connection, and keep the fallback working offline.

### 12. Live-presenting controls

Add these to every deck engine:

- **B** or `.` = black screen; **W** or `,` = white screen; any key returns.
- **L** = progress bar on/off; **F** = full screen.
- URL hash `#n` opens at slide n; `?lite` in the URL turns ambient motion off (same as Motion off).
- **Input lock:** after a slide change, ignore next/back for the length of the transition (at least 250 ms), so a fast clicker cannot stack animations. Jumps (Home/End/hash) are never blocked and are instant.
- Back navigation plays a short (about 0.5 s) fade, not the full forward transition.
- The pointer hides after 2 s idle and returns on movement.
- Right-click = previous slide (suppress the context menu on the stage); on touch, swipe = next/back. Buttons, links, activities and `[data-noclick]` areas never navigate.
- **Holding slide:** the title slide carries soft, continuous ambient motion (slow drifting glows or a breathing logo) so it can stay on screen while the audience arrives.

### 13. Screen-share mode

Provide a **Share** toggle (button plus the **Z** key, also `?share` in the URL) for presenting over Zoom or Teams. When on:

- remove `backdrop-filter` and blur everywhere (glass panels become solid translucent fills with a 2px border);
- turn off pointer tilt, 3D rotation and parallax;
- slow slide transitions to 2–3 s with sine easing (`cubic-bezier(.37,0,.63,1)`), because fast motion drops frames on screen share;
- never use a white full-slide background.
All content, reveals, charts and activities must still work in Share mode.

### 14. Logo and links

- Use the institution's **official** logo file (SVG or PNG) exactly as given; never redraw, trace or approximate it. If none is supplied, leave the logo out rather than inventing a mark. The logo may act as a shared motif that moves between the title, presenter and closing slides.
- Never invent a link or QR code. When a link is unknown, show a dashed placeholder box (`border: 3px dashed rgba(255,255,255,.25)`) reading "Coming soon" / «قريبًا» and list it in the reply.

## Single-presenter default

The finished presentation should sound as if one knowledgeable professional is guiding the audience from beginning to end.

Speaker notes may be included when helpful. Transition cues may also be included, but they should be written for one presenter only.

## Hard prohibitions

Never create generic AI clichés in moving pictures (glowing neon brains, floating robots, circuit-board heads, magic sparkles, meaningless spinning shapes).

Unless explicitly requested by the user or assigned in the source material, do not create:

- Team structure slides
- Member 1 / Member 2 / Member 3 / Member 4 labels
- Presenter-name labels on sections
- Balanced speaking allocations
- 4–6 slides per member rules
- Student presentation roles
- Group presentation planners
- Classroom speaking scripts for multiple students
- Per-member knowledge checks or per-member dashboards
- Automatic B1 simplification

Never create, in any case:

- A scrolling webpage in place of click-based slides
- Slides that advance automatically
- Invented statistics or invented comparison data
- A statistic shown without a chart or graph and a source caption
- A deck with statistics but no charts or graphs
- A live-audience feature that only appears to collect answers

## Quality gate

Before finalizing, verify:

- Is the deck clearly for one presenter (or does it follow the member structure the source assigns)?
- Is there any accidental team/member language? If yes, remove it.
- Does the deck have a clear professional narrative?
- Is the wording appropriate for the target audience?
- Does navigation work by buttons and arrow keys only, with no scrolling and no auto-advance?
- Does reveal work three ways: the Reveal button, the Space key, and a click on empty screen space?
- Does every slide have at least one click interaction?
- Do activity clicks stay inside the activity, with no slide change and no reveal?
- Does the deck use a varied mix of features from the Interactive Feature Library, each matched to its content?
- Do live-audience features use a real external tool with a backup, and is the limitation reported?
- Does every statistic have a chart or graph, inside an animated dashboard panel, with a source caption?
- Does the deck use several chart and graph types, including the required types wherever the data supports them, in one consistent panel style and palette?
- Is every chart interactive, with a read-out of the exact value?
- Is every charted value real or honestly derived, with derived figures and placeholders reported to the user?
- Is the visual identity consistent, with a distinct, topic-themed environment per major section?
- Are the cinematic effects consistent, purposeful, and subtle enough to keep text readable?
- If an Animation Style Library style is used, does it fit the deck's register, stay consistent, keep text readable, and pause with the Motion toggle?
- Is there a motion toggle and reduced-motion support?
- Do 3D moving pictures follow Section 4D: offline-first CSS/Canvas 3D, one of the four archetypes, no AI clichés, camera presets per step, drag-to-orbit with the 4 px drag lock, a Reset view button, Click-to-Improve with a callout pinned to the object that rewrites the draft text, Play/Pause/Replay (P key), and a working Share mode?
- Was a 3-slide prototype approved first (unless the user waived it), and does the deck use the shared engine contract?
- Does the deck open offline from `file://` with embedded fonts and no console errors, with any network-dependent parts reported?
- On Arabic or bilingual slides, are the RTL rules met: Latin runs isolated, no mixed text directly in flex, no split Arabic letters, right→left wipes and arrows?
- Do B/W screens, L, `#n`, `?lite`, the input lock, right-click back and pointer hiding all work?
- Does Share mode remove blur and tilt and slow the transitions, with everything still working?
- Is the logo the official file, and is every unknown link a "Coming soon" placeholder?
- **Screenshot check:** if a headless browser is available, screenshot every slide (all reveal steps shown) at 1920×1080 and 1280×720 and look at each one. Fail any slide with text outside the stage, clipped or overlapping text, or readable text under 36px. Also capture 2–3 frames in the middle of transitions to catch ghosting. If no browser is available, say so and review the code instead.
- Do slides zoom out into place, and does clicking a tile, card, row, table cell or picture open the zoom card (bilingual where the deck is) and close it again on click or Esc?
- With the zoom card closed, does every button, quiz option and word on the slide still respond, with no invisible overlay and no tilting cards?
- Do video backgrounds use the approved patterns, tinted to the topic palette, with embedded video files and a fallback?
- Do data slides use the chart library with click insight panels, Story mode, the takeaway + statistics line, and an optional Predict mode?
- Are computed statistics labelled correctly and reported to the user as display summaries?
- Is the slide count appropriate for the duration and purpose?
- Is the final result ready for live professional delivery?

If any answer is no, revise before delivering.