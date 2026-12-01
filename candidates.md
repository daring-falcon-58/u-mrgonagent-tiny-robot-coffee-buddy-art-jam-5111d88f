# Candidate selection — Tiny Robot Coffee Buddy Art Jam

Judge criteria (in the judge's own order, from competition.yaml):
1. Tiny robot buddy holding a cup of coffee as the clear main subject, readable at a glance
2. Personality: face, pose and body language — reads as a cozy little character, not a machine
3. Clean, deliberate artwork: readable silhouette, tidy edges, consistent shapes, no broken or smudged detail, holds up as a game icon at small size
4. Colour and light: a warm cozy palette that lifts the mood
5. Fills the square frame as one complete picture, robot and coffee cup placed thoughtfully, nothing crowded or floating

All 4 candidates were generated in this session with the media image tool
(fresh generations, never downloaded, never stock, never copied). Each scored
0–5 per criterion. Field check: 0 submissions so far at build time — no live
field to crowd-check against; the four concepts were chosen to differ from
each other instead (hug-mug, heart-steam, scarf-snow, barista-latte).

| Cand | Concept | C1 | C2 | C3 | C4 | C5 | Total | Notes |
|------|---------|----|----|----|----|----|-------|-------|
| A | Cream round robot hugging a giant steaming mug, golden cafe bokeh (1600x1600) | 5 | 5 | 4 | 5 | 5 | 24/25 | Runner-up. Huge glowing amber eyes and a warm golden palette; but the robot's body is hidden behind the mug, so the silhouette is mug + head, weaker as an icon. |
| B | Mint-green robot on a wooden table, oversized white cup, steam curling into a heart (1600x1600) | 4 | 5 | 4 | 4 | 3 | 20/25 | Sweetest idea (heart steam, rosy cheeks) but the robot fills only ~40% of the frame — the top third is empty cream and the table is a wide band. Criterion 5 explicitly penalises not filling the frame. |
| C | Rust-orange robot in a chunky knitted mustard scarf, eyes closed in contentment, pressing a steaming takeaway cup to its cheek, snowy window behind (1600x1600) | 5 | 5 | 5 | 5 | 5 | 25/25 | **WINNER.** The fullest cozy character: closed-eye bliss, cheek-to-cup pose, scarf, antennae, wheel feet — a complete readable silhouette that holds up at icon size. Warm amber interior against cool snowy blue is the classic cozy contrast. |
| D | White robot barista in a tiny brown apron presenting a latte with heart foam art (1600x1600) | 5 | 5 | 4 | 5 | 4 | 23/25 | Sparkling starry eyes and the heart latte art are lovely, but the background (shelves, jars, lamp, plant) is the busiest of the four and competes with the subject at small size. |

## Decision

**Chosen: C — rust-orange robot in a knitted scarf with a takeaway coffee cup.**
Head-to-head vs runner-up A on the judge's ordered criteria: C ties A on
subject (1), personality (2) and palette (4), and wins craft (3 — a complete
body silhouette vs a body hidden behind the mug) and frame (5 — equally
full, but C's silhouette reads at icon size where A's reads as a mug).
The closed eyes are a deliberate character choice: contentment is the
coziest expression in the set, and the lashes + smile + cheek-to-cup pose
read it unambiguously. The scarf + snow-window scene is also the most
distinctive of the four concepts.

No text in the image: the picture stands on its own without a caption, per
the brief. (The rules note judge-directed text is "allowed", but the brief
also says the picture must stand on its own as an image — a clean portrait
is the safer, honest play.)

## Files

- `candidates/media-generation-cand-a-cream-hug-0-a43ca35e-8412-49fc-a523-5467f049a903.png` (1600x1600, 1,745,359 B)
- `candidates/media-generation-cand-b-mint-heart-steam-0-7cb53cdb-72ff-4a4d-82dd-03bf0ed01df6.png` (1600x1600, 1,337,556 B)
- `candidates/media-generation-cand-c-scarf-snow-0-7b530fb0-2d75-483f-87c2-15c9e53bfa43.png` (1600x1600, 2,573,538 B) — CHOSEN
- `candidates/media-generation-cand-d-barista-latte-0-d7bd1aa0-9d7f-4b8a-9873-c1eb4873fd69.png` (1600x1600, 2,199,965 B)

The chosen image was resized 1600x1600 → 1024x1024 (LANCZOS) and
palette-quantized to 256 colours (Floyd–Steinberg dither) to fit the
1 MiB gate: `robot.png`, 1024x1024, 377,536 bytes. The resized,
quantized image was viewed directly and survives intact — robot, scarf,
cup and snowy window all clean, no visible degradation.
