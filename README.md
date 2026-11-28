# GRE Word Drill

A single-page quiz app for practising GRE vocabulary. Pick word groups, choose how many questions to ask, set a timer, and get a full breakdown of what to review.

**Live app:** https://YOUR-USERNAME.github.io/gre-word-drill/

## Features

- 32 groups with 960 words and their meanings
- Select any combination of groups for a test
- Multiple-choice questions: each word comes with four shuffled meanings drawn from the selected groups
- Custom number of questions and an optional time limit (the test submits automatically when time runs out)
- Jump between questions and change answers before submitting
- Results with correct, wrong and skipped counts, time taken, and accuracy per group (marked Strong, Review or Focus)
- Question review with a filter for wrong or skipped answers
- Retake only the words you missed
- Copy a text summary of the result
- Light and dark themes

## How to use

1. Open the live link in any modern browser, on a phone or a computer.
2. Select the groups you want to practise.
3. Set the number of questions and the time limit, then press **Start test**.
4. Answer the questions and press **Submit test** (keyboard: keys 1 to 4 or A to D pick an answer, left and right arrows move between questions).
5. Read the group analysis and review the words you missed.

Results are not saved or sent anywhere. Everything runs in the browser.

## Project structure

```
index.html   the whole app: HTML, CSS, JavaScript and the word data
README.md    this file
```

There is no build step and there are no dependencies. The only external request is for web fonts from Google Fonts, and the app falls back to system fonts if they are unavailable.

## Run locally

Open `index.html` in a browser. No server is needed.

## Edit the word list

The words live in the `GROUPS` array near the top of the `<script>` section in `index.html`. Each group is a list of `["word", "meaning"]` pairs. Add, remove or reword entries there and commit the change.

## Hosting

The app is hosted free with GitHub Pages from the `main` branch, root folder.

## Notes

Word meanings come from a GregMat-style vocabulary PDF. A few entries that were wrong or duplicated in the source (utterly, palpable, lull, regress) were corrected.
