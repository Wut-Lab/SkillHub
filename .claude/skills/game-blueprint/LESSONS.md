# Game Blueprint lessons

Short, dated preferences learned from use. Read before every blueprint. Keep under 40 lines; promote lasting ones into SKILL.md. See SKILL.md section 5.

## Interview
- Add a setup question: which platforms and controls? Include mobile, and if so which orientation (portrait, landscape or either). Put the answer in First Playable controls. (2026-12-14)

## Cards
- First Playable controls always include touch-screen input (tap/drag) alongside keyboard/mouse. (2026-11-04)

## Tabs
- Three placeholder tabs (not two), each pre-built with search, group headers, filters, sort and counts; still generic placeholders, not filled in. Applied in template.html. (2026-11-05)
- Never pre-fill tab entries until something is built. When the user decides what a tab tracks, offer one example entry for it in chat only, never in the artifact. (2026-11-05)
- Sounds/Music tab (once the game has audio): publish the game's audio files with the page (`files` → `audio/<name>`) and give each entry a big round ▶ (tap again to stop) plus a ■ Stop that greys out when idle; one shared player, so only one clip plays at a time; a pinned "Now playing" strip with Stop; a progress bar and timer on the playing card. Group entries by where you hear them (Background, Gathering, Building, Combat, Creatures, Drone, Interface). Plain-words meta ("♪ Music track · 3:00 · loops", "Sound effect · 0.35 s"), a bold "Plays when:" line, filters for Music/Sound and place. Hide "Built" tags; keep the file name, Edit and Delete small. Swap the placeholder hint for a one-line how-to. (2026-11-28)

## Theme

## Wording

## Other
- Anything that can be a closed dropdown is built that way (`<details>` without `open`): lists, info-heavy objects, tab entries, long specs. Show a one-line summary; details open on tap. (2026-12-14)
