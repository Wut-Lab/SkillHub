# Debug Pass lessons

Short, dated preferences learned from use. Read before every pass. Keep under 40 lines; promote lasting ones into SKILL.md. See SKILL.md section 6.

## Mapping

## Static checks

## Run-through
- When filling CFG into the harness by script, cut the template at the line `\n};`, not the first `};` (the example `${i};` matches first and corrupts the file). (2026-11-09)
- Before the run-through, set the save/unlock state that gates new features (unlocks, best scores, owned items) so they actually get exercised, then check their counters moved. (2026-11-07)
- Open lazy dev menus before counting their options; a fresh-save list can hold one entry and make a pass look clean. (2026-11-07)
- Harness that triggers a scene reload must re-acquire the new root (e.g. Godot `current_scene`) and give every step a timeout, or it silently loops forever. (2026-11-28)
- Run one headless engine at a time under xvfb; parallel runs hung or crashed and looked like game bugs. (2026-11-28)

## Fixing

## Reporting

## Other
