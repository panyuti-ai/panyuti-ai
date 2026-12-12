<!--
  How this page stays short as things pile up:
  - Now: what is moving this month. A lowercase category, then ﹂ lines, at most 3 facts per item, each one checkable from a link.
  - Tools I built: one card per repo, newest first: the question it answers, one line of what it is, one badge for its kind.
    Past 6 cards, move the oldest into a <details> block under the table.
  - How I work: one row per topic. Numbers come from a GitHub search on the day you edit, not from memory.
  - No star badges, streak stats or view counts unless they help a reader decide something.
  - Colors come from the cover: #f5f0e6 paper for badge labels (shields switches to dark text on it), #e8401f accent. The accent only marks a tool's kind.
  - One exception: #8250df, GitHub's merged purple, marks a merged pull request in Now and means nothing else. In-review items get no badge.
    The badge is assets/merged.svg; its logo is the Octicons git-merge icon (MIT License, (c) GitHub, Inc.), the same one panyuti-ai.github.io uses.
  - Pin the 4 to 6 repos you most want people to see. GitHub shows pins as cards right below this README.
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/cover-dark.svg">
  <img src="assets/cover-light.svg" width="100%" alt="Yu-Ting Pan, software engineer in Taiwan. I learn by building, with AI agents.">
</picture>

<p align="center"><sub><em>
I like walking into a field I don't know yet.<br />
When a question won't leave me alone, I build the answer with AI agents.<br />
When the lesson is worth keeping, I turn it into a skill so the agent knows it next time.
</em></sub></p>

**[panyuti-ai.github.io →](https://panyuti-ai.github.io)**

---

## Now

open source<br>
﹂**Fix merged into [kubernetes-sigs/kueue](https://github.com/kubernetes-sigs/kueue)** · [#20824](https://github.com/kubernetes-sigs/kueue/pull/20824) <a href="https://github.com/kubernetes-sigs/kueue/pull/20824"><img src="assets/merged.svg" alt="Merged: pull request #20824" /></a>, backported to release-0.20 ([#21033](https://github.com/kubernetes-sigs/kueue/pull/21033)) and release-0.21 ([#21036](https://github.com/kubernetes-sigs/kueue/pull/21036))<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂a Workload with old invalid PodSet labels or annotations could not be evicted or deactivated, and stayed in Terminating after deletion<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂cause: the webhook revalidated that metadata on every update, even when it had not changed<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂unit and integration tests fail without the fix and pass with it<br>
﹂**Fix merged into [kubernetes-sigs/jobset](https://github.com/kubernetes-sigs/jobset)** · [#1429](https://github.com/kubernetes-sigs/jobset/pull/1429) <a href="https://github.com/kubernetes-sigs/jobset/pull/1429"><img src="assets/merged.svg" alt="Merged: pull request #1429" /></a><br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂when a failure policy action failed, the controller panicked instead of returning the error<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂cause: a printf-style call to logr, which reads extra arguments as key/value pairs<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂a unit test with the development-mode logger fails without the fix and passes with it<br>
﹂**Fix in review on [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes)** · [#144732](https://github.com/kubernetes/kubernetes/pull/144732)<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂PodNodeSelector answered a missing namespace with a 500 instead of a 404<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂cause: every lookup error was replaced with "does not exist", so NotFound was never detected<br>
﹂**Fix merged into [srl-labs/containerlab](https://github.com/srl-labs/containerlab)** (★3k) · [#3669](https://github.com/srl-labs/containerlab/pull/3669) <a href="https://github.com/srl-labs/containerlab/pull/3669"><img src="assets/merged.svg" alt="Merged: pull request #3669" /></a><br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂cancelling a deploy could leave the cleanup hanging forever<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂cause: a send to delete workers that had already stopped<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂shipped with a regression test, merged the same day<br>
﹂**Fix merged into [openconfig/kne](https://github.com/openconfig/kne)** · [#829](https://github.com/openconfig/kne/pull/829) <a href="https://github.com/openconfig/kne/pull/829"><img src="assets/merged.svg" alt="Merged: pull request #829" /></a><br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂a failed health-check watch always blamed the wrong object type<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂now returns the real cause, still checkable with `errors.Is`, and stops its watches<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂6 new test cases, approved and merged the same day<br>
﹂**Fix merged into [openconfig/kne](https://github.com/openconfig/kne)** · [#830](https://github.com/openconfig/kne/pull/830) for [#828](https://github.com/openconfig/kne/issues/828) <a href="https://github.com/openconfig/kne/pull/830"><img src="assets/merged.svg" alt="Merged: pull request #830" /></a><br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂`kne delete` blamed a missing topology when the API server was down<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂now reports the real lookup error, with a regression test

building<br>
﹂**[course-search](https://github.com/panyuti-ai/course-search)**: course planner for Feng Chia University · [fcu-coursesearch.com](https://fcu-coursesearch.com)<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂3,570 sections, a syllabus crawler, AI summaries<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂85 merged pull requests since April 2026

---

## Tools I built

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/panyuti-ai/heist-crew"><b>heist-crew</b></a><br />
      <sub><em>Am I asking AI for too little?</em><br />Turns a request into a more ambitious one, asks before running it, then has an independent judge agent grade the result.</sub><br />
      <img src="https://img.shields.io/static/v1?style=flat-square&label=claude%20code&message=plugin&labelColor=f5f0e6&color=e8401f" alt="Claude Code plugin" />
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/panyuti-ai/eli3-until-i-understand"><b>eli3-until-i-understand</b></a><br />
      <sub><em>Why does an ELI5 explanation still not click?</em><br />Keeps explaining until the logic clicks, not just until the words get simpler.</sub><br />
      <img src="https://img.shields.io/static/v1?style=flat-square&label=claude&message=skill&labelColor=f5f0e6&color=e8401f" alt="Claude skill" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/panyuti-ai/anti-ai-slop-design"><b>anti-ai-slop-design</b></a><br />
      <sub><em>Why does Claude's design always look the same?</em><br />Workflow and prompting rules for non-generic UI, slide and motion design.</sub><br />
      <img src="https://img.shields.io/static/v1?style=flat-square&label=claude&message=skill&labelColor=f5f0e6&color=e8401f" alt="Claude skill" />
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/panyuti-ai/course-search"><b>course-search</b></a><br />
      <sub><em>Which course should I actually take?</em><br />逢甲選課助手. Search, planner and AI syllabus summaries, live at <a href="https://fcu-coursesearch.com">fcu-coursesearch.com</a>.</sub><br />
      <img src="https://img.shields.io/static/v1?style=flat-square&label=web&message=live%20app&labelColor=f5f0e6&color=e8401f" alt="Live web app" />
    </td>
  </tr>
</table>

---

## How I work

<table>
  <tr>
    <td valign="top"><b>Every day</b></td>
    <td>Claude Code, with Codex CLI next to it</td>
  </tr>
  <tr>
    <td valign="top"><b>I write</b></td>
    <td>my own skills, plugins and hooks, and work with MCP and LLM APIs (Anthropic, and OpenAI-compatible ones through OpenRouter)</td>
  </tr>
  <tr>
    <td valign="top"><b>Credit</b></td>
    <td>in course-search, Claude is credited as co-author on 56 commits and Codex on 12</td>
  </tr>
  <tr>
    <td valign="top"><b>Languages</b></td>
    <td>mostly JavaScript (Node.js, Express, PostgreSQL); Go, as in the Kueue, JobSet, Kubernetes, containerlab and KNE fixes; Python</td>
  </tr>
</table>

---

<p align="center">
  <a href="https://panyuti-ai.github.io">panyuti-ai.github.io</a> ·
  <a href="mailto:panyouting1124@gmail.com">panyouting1124@gmail.com</a>
</p>
