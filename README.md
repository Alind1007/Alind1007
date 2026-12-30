<a href="https://alind1007.github.io/">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (max-width: 650px)" srcset="assets/arcade/island-mobile-still.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/arcade/island-still.svg">
    <source media="(max-width: 650px)" srcset="assets/arcade/island-mobile.svg">
    <img width="100%" src="assets/arcade/island.svg" alt="Alind Sharma · Merge conflicts fear me. A pixel snake in sunglasses guards my floating island. Open my portfolio.">
  </picture>
</a>

<p align="center">
  I’m <b>Alind</b>. I make equations speak, build worlds you can walk through and fix bugs in open source.
</p>

<p align="center">
  <a href="https://alind1007.github.io/"><b>Portfolio</b></a> &nbsp; · &nbsp;
  <a href="https://github.com/search?q=author%3AAlind1007+is%3Apr+is%3Amerged+is%3Apublic+-user%3AAlind1007&amp;type=pullrequests"><b>Merged PRs</b></a>
</p>

## <img src="assets/arcade/gamepad.svg" width="30" alt=""> Choose a world

<p align="center">
  <a href="https://alind1007.github.io/mathphrase/#q=%5Csqrt%7Bx%7D%2By&amp;lang=en"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/arcade/mathphrase-still.svg"><img src="assets/arcade/mathphrase.svg" width="260" alt="Mathphrase · Hear an equation"></picture></a>
  <a href="https://alind1007.github.io/3D-World/"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/arcade/meridian-still.svg"><img src="assets/arcade/meridian.svg" width="260" alt="Meridian · Play the 3D adventure"></picture></a>
  <a href="https://alind1007.github.io/village.html"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/arcade/studio-still.svg"><img src="assets/arcade/studio.svg" width="260" alt="My studio · Visit my 3D village"></picture></a>
</p>

<details>
<summary><b>Sound check</b> · Can you hear where the square root ends?</summary>

Open [equation A](https://alind1007.github.io/mathphrase/#q=%5Csqrt%7Bx%7D%2By&lang=en) and [equation B](https://alind1007.github.io/mathphrase/#q=%5Csqrt%7Bx%2By%7D&lang=en). Press **Listen** on each page. Try to tell which equation keeps the y inside the root.

<details>
<summary>Reveal the answer and both transcripts</summary>

**B** keeps the y inside. Moving one brace changes where you hear “end root.”

- A · `\sqrt{x}+y` → the square root of x, **end root** plus y
- B · `\sqrt{x+y}` → the square root of x plus y, **end root**

</details>

This problem came up while Atrishi Jha and I were building [AudioEase](https://github.com/Alind1007/Image_captioning), a reader for scientific papers. I built [Mathphrase](https://github.com/Alind1007/mathphrase) to make the grouping audible. If an equation sounds wrong, [send me a reading](https://github.com/Alind1007/mathphrase/issues/new?template=reading.yml).

</details>

## <img src="assets/arcade/bug.svg" width="30" alt=""> Debug arcade

Three bugs I fixed in open source. Open a level and pick an answer. Can you get all three coins?

<details>
<summary><b>01 &nbsp; Svelte</b> · The disappearing hyphen</summary>

Given `<div class:dark-mode></div>`, what could the compiler turn `dark-mode` into before the fix?

<details>
<summary>A &nbsp; A subtraction</summary>

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/arcade/win-still.svg"><img src="assets/arcade/win.svg" width="176" alt="Correct! One coin."></picture>

JavaScript could read it as `dark - mode`. I made the compiler reject invalid shorthand names. An explicit value like `class:dark-mode={enabled}` still works.

[See the compiler change and regression tests · Svelte #20027](https://github.com/sveltejs/svelte/pull/20027)

</details>

<details>
<summary>B &nbsp; A variable named darkMode</summary>

<img src="assets/arcade/hint.svg" width="176" alt="Try again.">

The compiler didn’t change the capitalization. What does a hyphen do between two names in JavaScript?

</details>
</details>

<details>
<summary><b>02 &nbsp; T3 Code</b> · The suspiciously slow search</summary>

Searching a plain 2,400-line log got much slower when each line ended in `| finished | OK`. Where was the time going?

<details>
<summary>A &nbsp; Drawing extra columns on screen</summary>

<img src="assets/arcade/hint.svg" width="176" alt="Try again.">

The slowdown happened while preparing searchable text, before anything needed to appear on screen.

</details>

<details>
<summary>B &nbsp; Parsing the whole message as Markdown</summary>

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/arcade/win-still.svg"><img src="assets/arcade/win.svg" width="176" alt="Correct! One coin."></picture>

A pipe can appear in a table or a plain log. I kept ordinary punctuation on the plain-text path and preserved parsing for possible table delimiters.

On that pipe-separated input, the project’s Windows benchmark measured median thread search time falling from **142.32 ms to 3.65 ms**.

[Read the fix · T3 Code #62056](https://github.com/pingdotgg/t3code/pull/62056) · [Inspect the benchmark](https://github.com/pingdotgg/t3code/pull/62056#issuecomment-7915704001)

</details>
</details>

<details>
<summary><b>03 &nbsp; SVG-Edit</b> · The artwork that escaped its mask</summary>

A drawing reuses the same masked symbol several times. Every copy shows parts that should be hidden after the file opens. Where would you look first?

<details>
<summary>A &nbsp; The shared symbol definition</summary>

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/arcade/win-still.svg"><img src="assets/arcade/win.svg" width="176" alt="Correct! One coin."></picture>

The importer stripped clipping and masking attributes from the symbol. I preserved them with the existing local reference checks, then compared the original drawing with two successive saves in Chromium and Firefox.

[See the browser tests · SVG-Edit #1550](https://github.com/SVG-Edit/svgedit/pull/1550)

</details>

<details>
<summary>B &nbsp; The zoom setting on the canvas</summary>

<img src="assets/arcade/hint.svg" width="176" alt="Try again.">

Zoom changes the scale. Every copy lost exactly the same mask, so check what the copies share.

</details>
</details>

[Open source case studies](https://alind1007.github.io/#contributions) · [How I fixed Rollup’s output order](https://github.com/rollup/rollup/pull/6799) · [Check a project’s AI policy](https://github.com/Alind1007/agents-welcome)

## <img src="assets/arcade/blocks.svg" width="30" alt=""> Contribution skyline

<a href="https://github.com/search?q=author%3AAlind1007+is%3Apr+is%3Amerged+is%3Apublic+-user%3AAlind1007&amp;type=pullrequests">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (max-width: 650px)" srcset="assets/arcade/skyline-mobile-still.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/arcade/skyline-still.svg">
    <source media="(max-width: 650px)" srcset="assets/arcade/skyline-mobile.svg">
    <img src="assets/arcade/skyline.svg" width="100%" alt="GitHub snapshot on 30 December 2026. 1,490 contributions, 244 public PRs merged across 63 repositories outside my account. Open the list of merged PRs.">
  </picture>
</a>

<details>
<summary>How to read the skyline</summary>

Each block represents a day on my public GitHub calendar. This snapshot shows 1,490 contributions, 244 merged PRs and 63 upstream repositories. Time runs from left to right, one week per column. Height uses a logarithmic scale so a day with one contribution is still visible. The PR and repository counts cover public merges outside my account as of 30 December 2026.

[See the project breakdown](https://alind1007.github.io/#contributions) · [Explore my repositories](https://github.com/Alind1007?tab=repositories)

</details>

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,js,react,django,git,github" width="284" alt="Python, TypeScript, JavaScript, React, Django, Git and GitHub"><br><br>
  <i>Read the issue twice, write the fix once.</i>
</p>
