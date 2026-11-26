# Sports Relation Map

An interactive graph that shows which sports are physically closest to each other, based on 8 scored dimensions.

The map shows how sports relate to each other physically, so you might discover a new sport that suits your background perfectly. You may simply not have known it demands the same physical qualities as the one you already do.

## Why this project

I'm passionate about sport and want to understand how different sports relate to each other through their physical demands. With this project I want to find out:

- which dimensions work best for building this kind of map
- how sports differ across physical qualities
- whether the map reveals something genuinely new, or whether a result, surprising or neat-looking, comes from how the sports were classified, and why

## What it does

- Scores each sport 1–5 on 8 physical dimensions: endurance, max strength, explosive power, agility, body control, precision, flexibility and effort pattern
- Computes similarity between sports from their full score profiles
- Links each sport to its most similar sports and draws the result as an interactive force graph

**First version must-have:** a discipline filter, so you can show or hide sports by type (e.g. swimming, track and field, team sports).

## Data and method

- **Sport list:** 160 sports and events, based on the international federation lists (ASOIF, WOF, ARISF, AIMS). Mind sports, esports and motorised sports are excluded.
- **Scoring:** a research-based rubric with a scoring question and 1–5 anchors for each dimension (see `docs/`)
- **Similarity:** Euclidean distance on scaled scores, with k-nearest-neighbour links

**Limitation:** The scores are expert judgement based on a rubric, not measurements.

**Who scored the sports:** An AI assistant drafts the first scores using the rubric, and I check every score by hand and change it where needed. This is a practical start rather than the most rigorous method, and the next step is to test how far the AI scores and human judgement agree.

## Project structure

```
data/        raw scores (CSV)
src/         Python pipeline: scores → similarity → graph JSON
web/         D3 front end
```

## Getting started

_To be written when the pipeline exists (install, run the pipeline, open the map)._

## Roadmap

- [ ] Score all 160 sports
- [ ] Python pipeline
- [ ] First version of the map
- [ ] Validation against the Compendium of Physical Activities (MET values) and the Mitchell classification
- [ ] "Score it yourself" feature: users score a few main sports and compare their scores with the AI scores, to show where they agree and where more quality checks are needed
- [ ] More sports
- [ ] More interactive features for users (e.g. hover highlight, k slider, dimension toggles; see the project notes)
- [ ] A legendary athlete example for each sport

## Author and licence

Created and maintained by the owner of this GitHub repository.
