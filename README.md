# Grid Word Planner

Write words into a yearly activity grid — the kind of seven-row heatmap that GitHub, Claude and other apps use to show how much you've used them each day.

![HELLO drawn into an activity grid](assets/preview.png)

The grid has one column per week and one row per day, so it's really just a 7-pixel-tall canvas that scrolls sideways at one pixel per week. If you're active on the right days and stay off on the rest, the squares spell something.

This tool does the tedious part: it turns a word into the exact calendar dates.

![SHIP IT drawn into an activity grid](assets/example.png)

## What it does

- Draws your word into a seven-row grid using a built-in pixel font (A–Z, 0–9, and a few symbols)
- Works in two fill styles:
  - **Background filled, letters cut out** (default) — you're active almost every day, and the letters are the days you skip. Much easier to read on a short grid.
  - **Letters filled** — the classic version, where only the letters light up.
- Prints a week-by-week schedule of which days to be active and which days to stay off
- Handles the Sunday-first / Monday-first difference between apps
- Tells you how many weeks the whole thing will take before you commit to it

## How to use

1. Open `index.html` in any browser. No install, no build step, no dependencies — it's one file.
2. Type your word. Keep it short: each letter is 3–5 columns wide plus a gap, so a letter costs roughly a month.
3. Pick a start date. You can only draw forward — days already in the past are locked.
4. Set **Top row of your grid** to match the app you're targeting. Find today's square in your own grid, count which row it sits in, and choose Monday or Sunday accordingly. Get this wrong and the word comes out sheared.
5. Choose a fill style.
6. Copy the schedule and put it somewhere you'll actually see it — a calendar, a reminder, a sticky note.

Then follow it. That's the hard part.

## Notes

- **Consistency matters.** Most grids shade squares by volume, not just presence. If some days are much lighter than others the letters come out patchy, so aim for a similar amount of activity on each active day.
- **In cut-out mode, the off days are the precise ones.** One stray day inside a letter closes the gap and the word stops being readable.
- The word is padded with one solid week at each end so the first and last letters have an edge to sit against.
- Nothing is stored or sent anywhere. It's static HTML that runs entirely in your browser.

## Running it on GitHub Pages

Settings → Pages → Deploy from branch → `main` / root. The planner will be live at `https://<your-username>.github.io/grid_word_planner-/`.

## License

MIT
