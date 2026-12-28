# Deep Cut

A rare-answer trivia dive. Name one thing that fits each prompt: the rarer your answer, the deeper your submarine goes. Seven prompts, 25 seconds of air each, and pearls to catch on the way down for extra air.

## Play

Open `index.html` in a browser. There is nothing to install or build.

To host it on GitHub Pages: Settings → Pages → Deploy from a branch → `main`, `/ (root)`.

## Files

- `index.html`: the game (styles, logic, canvas art, sound)
- `prompts.js`: the prompts and accepted answers

## Adding prompts and answers

Each prompt is `[question, "surface|shallows|twilight|midnight|abyss"]`. Answers are separated by commas, from most to least common, and `=` adds accepted spellings, as in `Netherlands=Holland`. Keep at least 50 prompts, because the daily dive relies on it.

Depths are an estimate of how rare each answer is, not data from real players.
