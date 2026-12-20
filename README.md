# ai-armory/paper-explainers

Weekly research papers in **AI/ML**, **Applied AI** and **AI Security**, each explained at three levels:

1. **Plain language**: the problem and the core idea, using an analogy, with no jargon.
2. **Engineer**: how it works step by step, a diagram, results that matter, and how to use the ideas today.
3. **Expert**: the method and maths, assumptions, comparison with prior work, limitations and open questions.

Every page also has a glossary and a link to the original paper.

**Site:** https://ai-armory.github.io/paper-explainers/ (GitHub Pages, served from `main`)

## Layout

```
index.html                       list of all explainers, newest first, filterable by area
papers/YYYY-MM-<short-name>.html one self-contained page per paper (no external scripts, fonts or CSS)
```

## How pages get here

The weekly **AI Radar** run (see [ai-armory/radar](https://github.com/ai-armory/radar)) picks the top 3 papers of the
week. For each one it:

1. reads the full paper;
2. writes `papers/YYYY-MM-<short-name>.html` from the structure of the existing pages: same tabs, sections,
   glossary and footer;
3. adds a card at the top of the list in `index.html`;
4. commits and pushes. GitHub Pages publishes within a minute or two;
5. puts the page URL in the **Explainer** column of the Notion Papers database.

To make one by hand, copy an existing page in `papers/`, replace the content, and add a card to `index.html`.

## Page rules

**Visual first, little prose.** Each page should take ~2 / 4 / 6 minutes to read at the three levels.
- Level 1: an animated before/after story, finding/fix cards, 3 stat tiles, one takeaway.
- Level 2: an animated step-by-step flowchart (Play / step / Show all), one visual per key idea,
  animated result bars, 3 stat tiles, a "use it today" checklist.
- Level 3: setup cards, evidence charts, one-line equations, a comparison table, limitations and
  open questions as chips.
- No paragraph over ~40 words; prefer bullets, cards and charts. Label anything illustrative as "Illustration".
- Copy `papers/2026-11-pipette.html` as the template (CSS, step-player and bar scripts included).

- Self-contained HTML. It must work offline and print cleanly (all levels show when printed).
- Every number and claim comes from the paper. Anything that's our own opinion goes under "Open questions"
  or "Using these ideas today".
- Don't paste long passages from the paper. Explain it in our own words.
- Light and dark mode, keyboard-accessible tabs (← → to switch), deep links (`#plain`, `#eng`, `#exp`).
