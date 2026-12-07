# Building the page

The mechanics behind step 4 of [SKILL.md](../SKILL.md). Write one Python build script in the scratchpad. It reads the source files and a hand-written HTML template, and writes the finished page.

## Build script

- **Source panel.** For each file, emit `<pre class="src" data-file="key">`, with one `<span class="ln" data-l="N"><i>N</i>…</span>` per line. Add syntax colors with one tokenizer regex (comments, strings, API calls such as `gl*` or `glm::*`, keywords, constants, numbers), and escape the text before wrapping tokens. Tabs above the panel switch files.
- **Steps as data.** Keep the walkthrough as a list of chapters, each a list of `(file key, "a-b", heading, body html)`. The script numbers the steps and writes `data-s="key:a-b"`, so the line ranges live in one place. Check every range against the file after any source edit.
- **Diagrams.** Generate SVGs in Python from the same numbers the code uses: vertex lists with labelled `v0 v1 v2` and winding arrows, layouts on a grid with each pivot dotted, before and after poses. Use a viewBox, a `figcaption` stating what to look at, and text with a background-colored stroke so it stays readable over shapes.
- **Numeric traces.** Recompute the project's math in the script (matrices, interpolation, projection) and print the real intermediate vectors. Never type a derived number by hand.
- **Template edits.** When the script modifies a template, assert that every `old` string exists before replacing it. When cutting a region between two markers, search for the end marker starting from the start marker (`t.index(end, start)`). Searching from the beginning of the file duplicates content.

## Scroll driver

One scroll listener, throttled with `requestAnimationFrame`. A step becomes active once its heading crosses a **trigger line**:

```js
const line = innerWidth <= 820
  ? vis.getBoundingClientRect().bottom + innerHeight * 0.14 // below the sticky panel on phones
  : innerHeight * 0.65;
let act = steps[0];
for (const s of steps) if (s.firstElementChild.getBoundingClientRect().top < line) act = s;
```

The owner found a lower trigger annoying: steps activated too late. When a code step activates, dim every other line, highlight the range and scroll the `pre` so the range is centered. Inactive steps fade to about 25% opacity.

## Layout

- Desktop: a two-column grid, with the sticky visual (`top: 12vh; height: 76vh`) and the steps beside it. The code walkthrough gives the panel the wider column.
- Phone (820px and below): one column. The sticky visual sits at the top with a background and a soft shadow so steps scroll underneath it. The code panel is about 52vh tall, with an 11.5px font.
- Reveal-on-scroll for sections and cards, a thin progress bar at the top, and reduced-motion support that disables the animations.
- The likely-questions list reveals answers on demand for active recall. Use a plus that rotates to a cross, never a down chevron, and animate the height.

## Screenshot harness

Use a Python script that takes a name plus `old new` replacement pairs. It copies the pristine source, injects the frame-dump hook, applies the pairs, builds with the project's own toolchain (for example MSBuild on the `.sln`), runs the exe from its output directory and converts `shot.ppm` with `ffmpeg -vf scale=640:-1`. Store the PNGs in `img/` next to the page. For browser checks of the page itself, a short Playwright script driving the installed Edge or Chrome works.

## Publish

Before writing the page, load `artifact-design`. Publish the HTML with `files: {"img/x.png": "<path>"}` for every image. Use the same file path on later publishes so the URL stays the same. A "Page not found" for the owner usually means the session published under a different claude.ai account than their browser is signed into. Check before rebuilding anything.
