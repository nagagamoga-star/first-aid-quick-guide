# Notes for the next change

Written 2026-12-05, before clinical review. Findings F01, F02, F07 and F44 stay **open**. The review register (`data/topic-reviews.json`) was not changed, and the owner override was not renewed. The release gate is expected to fail until a reviewer approves the new wording and pictures.

## What was decided

- **Anaphylaxis devices (issue #22).** The step and the question-flow result use the issue's sentence: EpiPen®, Anapen®, Jext® (injectors) and neffy® (nasal spray); use the prescribed device, otherwise any available adrenaline device. The old "EpiPen or Anapen into the outer thigh" line is gone, because it is wrong for a nasal spray.
- **If in doubt (issue #23).** The exact line "IF IN DOUBT, GIVE ADRENALINE DEVICE. Then call 000." is the first thing under the Anaphylaxis title, in a red banner (`.doubt`). It is not inside a step.
- **Button batteries (issue #24).** The poison topic and the question-flow result that mentions a button battery use the issue's rule: call 000 if difficulty breathing or bleeding, otherwise Poisons 13 11 26; nothing by mouth in those cases; otherwise 10 mL (2 teaspoons) of honey every 10 minutes; jam if under 12 months (**never honey** under 12 months) or if there is no honey; nothing else by mouth; do not delay care. The topic source line already cites ANZCOR Guideline 9.5.1 (approved June 2025, amended July 2026).
- **Five wrong pictures (issue #25).** The AI file stays in the repo. `decision` is `withdrawn` in `data/media.json`, so the build stops shipping it and the step shows the line drawing from `src/art.js`. Home flip cards that are the wrong picture, or that cannot be split away from it, have `"shown": false` and the home screen uses the topic's line-drawing icon instead.

## Which pictures came off, and which stayed

| Known-wrong technique | Taken off the screen | Left on the screen, and why |
| --- | --- | --- |
| Infant back blows | Step picture `gen-infant-back-blows`. Choking flip card (the infant panel is on the same card as the adult panel). | The line drawing, which shows the head lower than the body. |
| Injector held flat | Step picture `gen-adrenaline-thigh` (the 5-minute repeat). | `gen-anaphylaxis-device` and the anaphylaxis flip card: the injector is pressed straight into the thigh. |
| Nosebleed, bony bridge | Step picture `gen-nosebleed`. | The bleeding flip card: direct pressure and a bandage, no nosebleed. The nose step uses the line drawing. |
| Airway, no head tilt | Step picture `gen-open-airway` (hand on the nose, no chin lift). | The collapsed-person flip card: panel 4 has a hand on the forehead and a hand under the chin. The airway step uses the line drawing. The older Commons airway diagram stays retired. |
| Recovery position, knee not bent | Unconscious flip card (the whole card). Seizure flip card (panel 3 is the same pose, and the card cannot be split). | `gen-recovery`, the step photo: the top knee is bent forward. Hiding that one would remove a picture that does not have the fault. |

`extra-medical.webp` is not on the home flip-through. Its topic id is the category `medical`, not a topic. Its injector is pressed straight in.

## Pitfalls

- Anapen® availability is not settled. One source says Anapen® 500 is unavailable and Anapen® 150 and 300 have been discontinued. The reviewer must confirm which devices are actually available before this list is treated as current. See `docs/clinical-review/PRE_REVIEW_FIXES.md`.
- The 5-minute repeat step still says "second autoinjector". A second neffy dose is not described. Do not invent that sentence; ask the reviewer.
- The 3D thigh panel still says "adrenaline autoinjector". It does not show a nasal spray.
- "Under 12 months" replaced "under 1 year". They are the same age. The issue's words are the ones in the app. Do not split honey and jam into two steps again or the bleeding exception gets buried.
- Withdrawing a picture is `decision: "withdrawn"`, not `hidden`. `hidden` removes the drawing as well and leaves a text-only step. These four steps have a line drawing, so they should show it.
- A flip card with `"shown": false` is still hashed and still in `data/topic-cards.json`. It is not put in the service-worker card list and not drawn on the home screen. Deleting the WebP would break the hash check.
- The home line "Pictures not yet clinically reviewed. Follow the written steps." is in `src/shell.html`. Do not remove it when a picture is withdrawn.
- The release gate compares content hashes with `data/topic-reviews.json`. Updating the override to make the check pass would publish this wording without a reviewer. Don't.
