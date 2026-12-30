<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 650px)" srcset="assets/arcade/island-mobile-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/arcade/island-still.svg">
  <source media="(max-width: 650px)" srcset="assets/arcade/island-mobile.svg">
  <img width="100%" src="assets/arcade/island.svg" alt="Alind Sharma · Merge conflicts fear me. A pixel snake in sunglasses guards my floating island.">
</picture>

<p align="center">
  I’m <b>Alind</b>. I make equations speak, build worlds you can walk through and fix bugs in open source.
</p>

<p align="center">
  <a href="https://github.com/Alind1007?tab=repositories"><b>Repositories</b></a> &nbsp; · &nbsp;
  <a href="https://github.com/search?q=author%3AAlind1007+is%3Apr+is%3Amerged+is%3Apublic+-user%3AAlind1007&amp;type=pullrequests"><b>Merged PRs</b></a>
</p>

## <img src="assets/arcade/gamepad.svg" width="30" alt=""> Choose a world

<p align="center">
  <picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/arcade/mathphrase-still.svg"><img src="assets/arcade/mathphrase.svg" width="348" alt="Mathphrase · Hear an equation"></picture>
  <picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/arcade/meridian-still.svg"><img src="assets/arcade/meridian.svg" width="348" alt="Meridian · Play the 3D adventure"></picture>
</p>

<details>
<summary><b>Sound check</b> · Can you hear where the square root ends?</summary>

Compare equation A (`\sqrt{x}+y`) and equation B (`\sqrt{x+y}`). Try to tell which equation keeps the y inside the root.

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

## <img src="assets/contributions/merge.svg" width="30" align="absmiddle" alt=""> Open source *fixes*

<details>
<summary><a href="https://github.com/encode/django-rest-framework"><img src="assets/contributions/django.svg" width="22" height="22" align="absmiddle" alt="Django REST framework repository"></a> &nbsp;<b>Django REST framework</b> · Fixed a contact form example that Python couldn’t run. &nbsp;<a href="https://github.com/encode/django-rest-framework/pull/10140">#10140</a></summary>

The serializer passed an email address as `from=email`. Python reserves `from`, so the example failed before it could validate a single field. I changed the argument to `from_email` and checked the example in Python 3.12.

[encode/django-rest-framework](https://github.com/encode/django-rest-framework) · [View the diff](https://github.com/encode/django-rest-framework/pull/10140/files)

</details>

<details>
<summary><a href="https://github.com/redis/node-redis"><img src="assets/contributions/redis.svg" width="22" height="22" align="absmiddle" alt="Redis · Node.js repository"></a> &nbsp;<b>Redis · Node.js</b> · Kept empty strings in Redis SORT commands. &nbsp;<a href="https://github.com/redis/node-redis/pull/3753">#3753</a></summary>

The client silently dropped empty `BY` and `GET` patterns. I changed the parser to check for `undefined` and added a regression test for both options.

[redis/node-redis](https://github.com/redis/node-redis) · [View the diff](https://github.com/redis/node-redis/pull/3753/files)

</details>

<details>
<summary><a href="https://github.com/sveltejs/svelte"><img src="assets/contributions/svelte.svg" width="22" height="22" align="absmiddle" alt="Svelte repository"></a> &nbsp;<b>Svelte</b> · Caught invalid class and style shorthand at compile time. &nbsp;<a href="https://github.com/sveltejs/svelte/pull/20027">#20027</a></summary>

Svelte could turn `class:dark-mode` into a subtraction. I added a compiler check that points to an explicit value such as `class:dark-mode={enabled}`.

[sveltejs/svelte](https://github.com/sveltejs/svelte) · [View the diff](https://github.com/sveltejs/svelte/pull/20027/files)

</details>

<details>
<summary><a href="https://github.com/rollup/rollup"><img src="assets/contributions/rollupdotjs.svg" width="22" height="22" align="absmiddle" alt="Rollup repository"></a> &nbsp;<b>Rollup</b> · Restored the order of entry files in build output. &nbsp;<a href="https://github.com/rollup/rollup/pull/6799">#6799</a></summary>

A plugin could push its own entry ahead of the first file in the build configuration. I saved each entry’s original position and used it when returning the output, leaving the order that plugins see unchanged.

[rollup/rollup](https://github.com/rollup/rollup) · [View the diff](https://github.com/rollup/rollup/pull/6799/files)

</details>

<details>
<summary><a href="https://github.com/pingdotgg/t3code"><img src="assets/contributions/t3.svg" width="22" height="22" align="absmiddle" alt="T3 Code repository"></a> &nbsp;<b>T3 Code</b> · Proposed keeping delegated tasks alive after an interrupt. &nbsp;<a href="https://github.com/pingdotgg/t3code/pull/64737">#64737</a></summary>

Interrupting one turn could mark a task from an earlier turn as stopped while it was still running. I separated a turn interrupt from a full stop. A maintainer took over the PR and finished the fix.

[pingdotgg/t3code](https://github.com/pingdotgg/t3code) · [View the diff](https://github.com/pingdotgg/t3code/pull/64737/files)

</details>

<details>
<summary><a href="https://github.com/SVG-Edit/svgedit"><img src="assets/contributions/svg-edit.svg" width="22" height="22" align="absmiddle" alt="SVG-Edit repository"></a> &nbsp;<b>SVG-Edit</b> · Preserved blend modes when reopening drawings. &nbsp;<a href="https://github.com/SVG-Edit/svgedit/pull/1298">#1298</a></summary>

Overlapping shapes changed color after a save and reload. I limited cleanup to styles the editor adds so the drawing keeps its blend and isolation settings.

[SVG-Edit/svgedit](https://github.com/SVG-Edit/svgedit) · [View the diff](https://github.com/SVG-Edit/svgedit/pull/1298/files)

</details>

<details>
<summary><a href="https://github.com/Leaflet/Leaflet"><img src="assets/contributions/leaflet.svg" width="22" height="22" align="absmiddle" alt="Leaflet repository"></a> &nbsp;<b>Leaflet</b> · Kept SVG paths valid when a polygon was cleared. &nbsp;<a href="https://github.com/Leaflet/Leaflet/pull/10723">#10723</a></summary>

An empty polygon could produce a closing `z` with no points before it. I made the renderer close only rings with points and added a test that clears a triangle.

[Leaflet/Leaflet](https://github.com/Leaflet/Leaflet) · [View the diff](https://github.com/Leaflet/Leaflet/pull/10723/files)

</details>

<details>
<summary><a href="https://github.com/chartjs/Chart.js"><img src="assets/contributions/chartdotjs.svg" width="22" height="22" align="absmiddle" alt="Chart.js repository"></a> &nbsp;<b>Chart.js</b> · Synchronized animation start times across datasets. &nbsp;<a href="https://github.com/chartjs/Chart.js/pull/12689">#12689</a></summary>

Each dataset read the clock separately, so a slow plugin could make bars start moving at different times. I gave the animations a shared timestamp and kept intentional delays intact.

[chartjs/Chart.js](https://github.com/chartjs/Chart.js) · [View the diff](https://github.com/chartjs/Chart.js/pull/12689/files)

</details>

<details>
<summary><b>55 more repositories</b> · One merged pull request from each</summary>

| Project | What I contributed |
| :--- | :--- |
| [<img src="https://avatars.githubusercontent.com/u/47359?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Apache APISIX](https://github.com/apache/apisix) | Corrected the upstream health check examples [#14389](https://github.com/apache/apisix/pull/14389) |
| [<img src="https://avatars.githubusercontent.com/u/47359?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Apache Druid](https://github.com/apache/druid) | Documented Kafka ingestion with SASL/SCRAM [#21253](https://github.com/apache/druid/pull/21253) |
| [<img src="https://avatars.githubusercontent.com/u/9637642?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Babel](https://github.com/babel/website) | Explained how static import order works [#3287](https://github.com/babel/website/pull/3287) |
| [<img src="https://avatars.githubusercontent.com/u/362443243?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Bookport](https://github.com/crisptech/bookport) | Preserved right-to-left paragraphs in ODT files [#32](https://github.com/crisptech/bookport/pull/32) |
| [<img src="assets/contributions/merge.svg" width="20" height="20" align="absmiddle" alt=""> Break Time](https://github.com/cdepillabout/break-time) | Showed how to ignore a calendar event from the CLI [#33](https://github.com/cdepillabout/break-time/pull/33) |
| [<img src="https://avatars.githubusercontent.com/u/324515?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Buildbot](https://github.com/buildbot/buildbot) | Clarified how scheduled builds pick revisions [#9426](https://github.com/buildbot/buildbot/pull/9426) |
| [<img src="assets/contributions/merge.svg" width="20" height="20" align="absmiddle" alt=""> Chafa](https://github.com/hpjansson/chafa) | Explained how to target an API version [#369](https://github.com/hpjansson/chafa/pull/369) |
| [<img src="https://avatars.githubusercontent.com/u/1515293?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Chai](https://github.com/chaijs/chai) | Matched each deep key exactly once in assertions [#1920](https://github.com/chaijs/chai/pull/1920) |
| [<img src="https://avatars.githubusercontent.com/u/1515293?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Chai HTTP](https://github.com/chaijs/chai-http) | Fixed an example that keeps a test server running [#472](https://github.com/chaijs/chai-http/pull/472) |
| [<img src="https://avatars.githubusercontent.com/u/54212428?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Chakra UI](https://github.com/chakra-ui/chakra-ui) | Fixed the controlled number input example [#11139](https://github.com/chakra-ui/chakra-ui/pull/11139) |
| [<img src="https://avatars.githubusercontent.com/u/54801242?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> ClickHouse](https://github.com/ClickHouse/ClickHouse) | Used operating systems as chart series in the docs [#142902](https://github.com/ClickHouse/ClickHouse/pull/142902) |
| [<img src="https://avatars.githubusercontent.com/u/6539796?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Crystal](https://github.com/crystal-lang/crystal-book) | Clarified how relative paths resolve in require [#1010](https://github.com/crystal-lang/crystal-book/pull/1010) |
| [<img src="https://avatars.githubusercontent.com/u/46735142?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> deck.gl](https://github.com/visgl/deck.gl) | Fixed click coordinates in the React picking example [#11910](https://github.com/visgl/deck.gl/pull/11910) |
| [<img src="https://avatars.githubusercontent.com/u/3637556?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) | Allowed null for renamed headers in Papa Parse [#76290](https://github.com/DefinitelyTyped/DefinitelyTyped/pull/76290) |
| [<img src="assets/contributions/merge.svg" width="20" height="20" align="absmiddle" alt=""> GoAccess](https://github.com/allinurl/goaccess) | Distinguished Firefox and Opera from Safari on iOS [#3032](https://github.com/allinurl/goaccess/pull/3032) |
| [<img src="https://avatars.githubusercontent.com/u/13624553?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Grape Entity](https://github.com/ruby-grape/grape-entity) | Documented string and symbol keys in Ruby output [#415](https://github.com/ruby-grape/grape-entity/pull/415) |
| [<img src="https://avatars.githubusercontent.com/u/19378685?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Handlebars](https://github.com/handlebars-lang/docs) | Clarified deprecated property paths [#200](https://github.com/handlebars-lang/docs/pull/200) |
| [<img src="https://avatars.githubusercontent.com/u/5713248?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> InfluxDB](https://github.com/influxdata/docs-v2) | Linked query instructions to Flux resources [#8167](https://github.com/influxdata/docs-v2/pull/8167) |
| [<img src="https://avatars.githubusercontent.com/u/98918160?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> k3d](https://github.com/k3d-io/k3d) | Explained ingress and application ports [#1753](https://github.com/k3d-io/k3d/pull/1753) |
| [<img src="https://avatars.githubusercontent.com/u/15876349?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Lektor](https://github.com/lektor/lektor-website) | Documented how to change the development port [#452](https://github.com/lektor/lektor-website/pull/452) |
| [<img src="https://avatars.githubusercontent.com/u/394745?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> libgit2](https://github.com/libgit2/libgit2) | Explained how push refspecs map branches [#7606](https://github.com/libgit2/libgit2/pull/7606) |
| [<img src="https://avatars.githubusercontent.com/u/19886934?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Marked](https://github.com/markedjs/marked) | Kept parse options when visiting child tokens [#4399](https://github.com/markedjs/marked/pull/4399) |
| [<img src="https://avatars.githubusercontent.com/u/33663932?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Material UI](https://github.com/mui/material-ui) | Fixed JSX in the style engine examples [#50257](https://github.com/mui/material-ui/pull/50257) |
| [<img src="https://avatars.githubusercontent.com/u/19475707?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Mithril.js](https://github.com/MithrilJS/docs) | Repaired broken links between docs [#48](https://github.com/MithrilJS/docs/pull/48) |
| [<img src="https://avatars.githubusercontent.com/u/66059342?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Modern Web](https://github.com/modernweb-dev/web) | Fixed imports in the Rollup polyfills guide [#3286](https://github.com/modernweb-dev/web/pull/3286) |
| [<img src="https://avatars.githubusercontent.com/u/887802?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Mongoose](https://github.com/Automattic/mongoose) | Corrected the strict mode example [#16845](https://github.com/Automattic/mongoose/pull/16845) |
| [<img src="https://avatars.githubusercontent.com/u/77690634?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Neon](https://github.com/neondatabase/website) | Clarified the default heading for a SQL column [#7575](https://github.com/neondatabase/website/pull/7575) |
| [<img src="https://avatars.githubusercontent.com/u/35349060?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> oclif](https://github.com/oclif/oclif.github.io) | Replaced a deprecated packaging recommendation [#334](https://github.com/oclif/oclif.github.io/pull/334) |
| [<img src="assets/contributions/merge.svg" width="20" height="20" align="absmiddle" alt=""> Paper Cuts](https://github.com/himanshu5trpth/paper-cuts) | Added an optional compile check for trusted papers [#8](https://github.com/himanshu5trpth/paper-cuts/pull/8) |
| [<img src="https://avatars.githubusercontent.com/u/2036701?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Pillow](https://github.com/python-pillow/Pillow) | Fixed the gray cross in the RGB drawing example [#10913](https://github.com/python-pillow/Pillow/pull/10913) |
| [<img src="https://avatars.githubusercontent.com/u/6128107?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Pinia](https://github.com/vuejs/pinia) | Fixed Vuex getter access in the migration guide [#3260](https://github.com/vuejs/pinia/pull/3260) |
| [<img src="https://avatars.githubusercontent.com/u/6154722?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Playwright](https://github.com/microsoft/playwright) | Clarified what the clear-cache command removes [#45000](https://github.com/microsoft/playwright/pull/45000) |
| [<img src="https://avatars.githubusercontent.com/u/11135954?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Premake](https://github.com/premake/premake-core) | Ran build events for GNU Make utility projects [#2849](https://github.com/premake/premake-core/pull/2849) |
| [<img src="https://avatars.githubusercontent.com/u/7388387?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Prmd](https://github.com/interagent/prmd) | Kept false query parameters in curl examples [#380](https://github.com/interagent/prmd/pull/380) |
| [<img src="https://avatars.githubusercontent.com/u/110818415?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Pydantic](https://github.com/pydantic/pydantic) | Corrected the mypy plugin test example [#14543](https://github.com/pydantic/pydantic/pull/14543) |
| [<img src="https://avatars.githubusercontent.com/u/4223?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Rails Propshaft](https://github.com/rails/propshaft) | Documented how Rails engines serve assets [#295](https://github.com/rails/propshaft/pull/295) |
| [<img src="https://avatars.githubusercontent.com/u/5298359?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Ramda](https://github.com/ramda/ramda) | Explained how R.filter handles arrays [#3608](https://github.com/ramda/ramda/pull/3608) |
| [<img src="assets/contributions/merge.svg" width="20" height="20" align="absmiddle" alt=""> range-v3](https://github.com/ericniebler/range-v3) | Clarified removal and sampling in the view reference [#1876](https://github.com/ericniebler/range-v3/pull/1876) |
| [<img src="https://avatars.githubusercontent.com/u/53986236?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> React Hook Form](https://github.com/react-hook-form/documentation) | Made three validation examples runnable [#1282](https://github.com/react-hook-form/documentation/pull/1282) |
| [<img src="https://avatars.githubusercontent.com/u/13142323?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> React Redux](https://github.com/reduxjs/react-redux) | Repaired JSX examples for multiple stores [#2422](https://github.com/reduxjs/react-redux/pull/2422) |
| [<img src="https://avatars.githubusercontent.com/u/46735142?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> react-map-gl](https://github.com/visgl/react-map-gl) | Passed source IDs through React fragments [#2645](https://github.com/visgl/react-map-gl/pull/2645) |
| [<img src="https://avatars.githubusercontent.com/u/1529926?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> redis-py](https://github.com/redis/redis-py) | Made the failover example runnable [#4778](https://github.com/redis/redis-py/pull/4778) |
| [<img src="https://avatars.githubusercontent.com/u/13142323?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Redux](https://github.com/reduxjs/redux) | Fixed login and logout snippets in the tutorial [#4978](https://github.com/reduxjs/redux/pull/4978) |
| [<img src="https://avatars.githubusercontent.com/u/210414?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Ruby Fiddle](https://github.com/ruby/fiddle) | Showed how to call a variadic C function [#226](https://github.com/ruby/fiddle/pull/226) |
| [<img src="https://avatars.githubusercontent.com/u/210414?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Ruby Psych](https://github.com/ruby/psych) | Documented custom YAML mappings [#859](https://github.com/ruby/psych/pull/859) |
| [<img src="https://avatars.githubusercontent.com/u/150179484?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Ruby UI](https://github.com/ruby-ui/ruby_ui) | Restored multiline text in registry docs [#721](https://github.com/ruby-ui/ruby_ui/pull/721) |
| [<img src="https://avatars.githubusercontent.com/u/11195762?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Slim](https://github.com/slimphp/Slim-Website) | Explained when Slim resolves the response factory [#799](https://github.com/slimphp/Slim-Website/pull/799) |
| [<img src="https://avatars.githubusercontent.com/u/72518640?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> TanStack DB](https://github.com/TanStack/db) | Fixed a boolean conversion in the PowerSync example [#2581](https://github.com/TanStack/db/pull/2581) |
| [<img src="https://avatars.githubusercontent.com/u/72518640?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> TanStack Router](https://github.com/TanStack/router) | Updated the migration example for React 19 [#9287](https://github.com/TanStack/router/pull/9287) |
| [<img src="https://avatars.githubusercontent.com/u/4223?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Thor](https://github.com/rails/thor) | Explained how command prefixes match [#958](https://github.com/rails/thor/pull/958) |
| [<img src="https://avatars.githubusercontent.com/u/20248544?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Tokio tracing](https://github.com/tokio-rs/tracing) | Documented blocking writes to standard output [#3723](https://github.com/tokio-rs/tracing/pull/3723) |
| [<img src="https://avatars.githubusercontent.com/u/9616766?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Universal Ctags](https://github.com/universal-ctags/ctags) | Fixed the scope of Protobuf extension fields [#4612](https://github.com/universal-ctags/ctags/pull/4612) |
| [<img src="https://avatars.githubusercontent.com/u/11796929?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Vega](https://github.com/vega/vega) | Showed how a formula can replace a field [#4493](https://github.com/vega/vega/pull/4493) |
| [<img src="https://avatars.githubusercontent.com/u/11796929?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> Vega-Altair](https://github.com/vega/altair) | Showed how to group map shapes by region [#4303](https://github.com/vega/altair/pull/4303) |
| [<img src="https://avatars.githubusercontent.com/u/220058222?s=48&amp;v=4" width="20" height="20" align="absmiddle" alt=""> wasm-bindgen](https://github.com/wasm-bindgen/wasm-bindgen) | Added a diagnostic for missing impl annotations [#5558](https://github.com/wasm-bindgen/wasm-bindgen/pull/5558) |

</details>

[Browse all merged PRs](https://github.com/search?q=author%3AAlind1007+is%3Apr+is%3Amerged+is%3Apublic+-user%3AAlind1007&type=pullrequests) · [Check a project’s AI policy](https://github.com/Alind1007/agents-welcome)

## <img src="assets/arcade/blocks.svg" width="30" alt=""> Contribution skyline

<a href="https://github.com/search?q=author%3AAlind1007+is%3Apr+is%3Amerged+is%3Apublic+-user%3AAlind1007&amp;type=pullrequests">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (max-width: 650px)" srcset="assets/arcade/skyline-mobile-still.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/arcade/skyline-still.svg">
    <source media="(max-width: 650px)" srcset="assets/arcade/skyline-mobile.svg">
    <img src="assets/arcade/skyline.svg" width="100%" alt="GitHub snapshot on 30 December 2026. 1,519 contributions, 254 public PRs merged across 63 repositories outside my account. Open the list of merged PRs.">
  </picture>
</a>

<details>
<summary>How to read the skyline</summary>

Each block represents a day on my public GitHub calendar. This snapshot shows 1,519 contributions, 254 merged PRs and 63 upstream repositories. Time runs from left to right, one week per column. Height uses a logarithmic scale so a day with one contribution is still visible. The PR and repository counts cover public merges outside my account as of 30 December 2026.

[Browse all public merges](https://github.com/search?q=author%3AAlind1007+is%3Apr+is%3Amerged+is%3Apublic+-user%3AAlind1007&type=pullrequests)

</details>

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,js,react,django,git,github" width="284" alt="Python, TypeScript, JavaScript, React, Django, Git and GitHub"><br><br>
  <i>Read the issue twice, write the fix once.</i>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Alind1007&amp;style=for-the-badge&amp;color=6546b5&amp;label=Profile+views" alt="Approximate profile views, including repeat visits">
</p>
