---
name: study-page
description: Build a scroll-driven study page that walks through a codebase or assignment the way its data flows, line by line, with real screenshots and exam drills. Use when the owner wants to understand or study their code, prepare for an oral exam or project defense, or asks for an explainer page about a project.
---

# Study page

Teach a codebase through one continuous **trace**: follow the data from where it is written in the code, through how it is represented and where it is passed, to what the API and the hardware do with it. Every concept is introduced at the point the data reaches it. The page is a single HTML Artifact with a sticky code panel and scroll-driven steps.

Use [personal-ui](../personal-ui/SKILL.md) for the visual design when it is installed. This skill owns the teaching method, the page structure and the build. Without personal-ui, use a restrained dark theme: color tokens on `:root`, one accent color, Inter for text and JetBrains Mono for code, generous spacing, and motion only where it explains something (step highlights, diagrams that animate between states).

## Voice

Stay technical. Use the real terms (VBO, clip space, slerp, uniform block) and define each one in one precise sentence where the trace first reaches it. Clarity comes from the order of explanation and from concrete values, never from simpler words. The owner rejects analogies and everyday-language substitutes, so explain the mechanism itself.

Explain every **magic number**. For each literal in the code (a vertex list, a constant like `0.316`, a function argument, a pose), say where it comes from, what unit it is in and why it has that value. If a value was tuned by eye, say so plainly. Explain the reasoning behind layout and data values too, not just the syntax.

Prefer a **numeric trace** to prose: take one concrete value (a vertex, a matrix, a pixel) and show its actual numbers at every stage. Compute them in the build script, never by hand.

## Steps

1. **Read the whole project.** That means the entry point, the framework or engine code it calls (state it sets, callbacks it forwards), shaders, assets and any generator scripts. Done when you can name every literal in the main source file and where it comes from.
2. **Plan the trace.** Group the steps into chapters that follow the data, not the file order. A graphics project, for example, runs program structure, geometry, upload to the GPU, shaders, camera, scene and every frame. Each step covers one line range in one real file and answers: what is this, how is it represented, where does it go next.
3. **Capture evidence.** Copy the project to the scratchpad, never the owner's checkout. Patch the copy to dump a frame (for example `glReadPixels` to a PPM on frame 30, then close the window), build it, run it and convert the frame to PNG. Use the same harness for each **live change** drill: apply the change, rebuild, capture. Every drill on the page must have been built and run this way. Done when each drill has a screenshot or a recorded result.
4. **Build the page** with a script that reads the real source files, so line numbers and code are never typed by hand. See [build.md](references/build.md) for the page structure, the scroll driver and the pitfalls.
5. **Verify in a browser.** Take headless screenshots at desktop and phone widths, scroll through the walkthrough and check that each step highlights the lines it describes. Done when every step's line range matches its text and nothing overflows at 390px.
6. **Publish** as an Artifact, with images under `img/` as supporting files, and give the owner the link. Also keep the HTML and images next to the project (for example `Oral prep/`).

## Page sections

In order:

- **Hero**: the result assembling itself as you scroll (pieces flying into place, a morph between states).
- **Walkthrough**: the sticky code panel with file tabs, plus steps grouped in chapters. Each step shows `file, lines a to b`, a heading, the explanation, generated SVG diagrams where geometry or layout matters, and optionally a `Say:` line with a one-sentence exam answer.
- **Focused demos** for the two or three hardest ideas: a scroll-animated transform order, an interactive toggle (culling, projection), a numeric trace.
- **Likely questions**: the questions an examiner would ask, each with a precise answer. Phrase the summary as the question itself.
- **Live changes**: tested drills, each with the exact edit, what happens and the screenshot.
- **Self test**: flip cards, question on the front and the short answer on the back.

When the owner asks follow-up questions after reading, answer in the same voice: the real term, the concrete numbers from their code, the exam one-liner. When an answer lands, fold it back into the page.
