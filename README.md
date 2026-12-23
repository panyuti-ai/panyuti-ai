<!--
  How this page stays short as things pile up:
  - Now: what is moving this month. A lowercase category, then ﹂ lines, at most 3 facts per item, each one checkable from a link.
  - Tools I built: one card per repo, newest first: the question it answers, one line of what it is, one badge for its kind.
    Past 6 cards, move the oldest into a <details> block under the table.
  - How I work: one row per topic. Numbers come from a GitHub search on the day you edit, not from memory.
  - No star badges, streak stats or view counts unless they help a reader decide something.
  - Colors come from the cover: #f5f0e6 paper for badge labels (shields switches to dark text on it), #e8401f accent. The accent only marks a tool's kind.
  - One exception: #8250df, GitHub's merged purple, marks a merged pull request in Now and means nothing else. In-review items get no badge.
    The badge is assets/merged.svg. When one repo has more than one merged fix, assets/merged-count-N.svg, a tally counter, shows how many; its logo is the Octicons git-merge icon (MIT License, (c) GitHub, Inc.), the same one panyuti-ai.github.io uses.
  - Pin the 4 to 6 repos you most want people to see. GitHub shows pins as cards right below this README.
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/cover-dark.svg">
  <img src="assets/cover-light.svg" width="100%" alt="Yu-Ting Pan, software engineer in Taiwan. Languages: Go, JavaScript, Python. Stack: Kubernetes, networking.">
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
﹂**Fix merged into [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes)** (★128k) · [#145202](https://github.com/kubernetes/kubernetes/pull/145202) <a href="https://github.com/kubernetes/kubernetes/pull/145202"><img align="absmiddle" src="assets/merged.svg" alt="Merged: pull request #145202" /></a>, planned for v1.39<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂`kubeadm init` gave up on a healthy kubelet after 4 minutes when `--patches` had moved its health check<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂cause: the patch reached the kubelet's config file, but kubeadm kept checking the old address and port<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂a new unit test covers the patched address and port; merged within three days<br>
﹂**Fix merged into [netboxlabs/orb-agent](https://github.com/netboxlabs/orb-agent)** (★113) · [#919](https://github.com/netboxlabs/orb-agent/pull/919) <a href="https://github.com/netboxlabs/orb-agent/pull/919"><img align="absmiddle" src="assets/merged.svg" alt="Merged: pull request #919" /></a><br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂gNMI discovery sent a device's asset tag, the first field NetBox's Diode matches devices on, but left it off the copy of the device inside its primary IP<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂cause: the asset tag was set only after that copy was made<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂a test fails without the fix and passes with it; merged within a day<br>
﹂**Fix merged into [osrg/gobgp](https://github.com/osrg/gobgp)** (★4k) · [37d7682](https://github.com/osrg/gobgp/commit/37d7682afa50ad4636d5002f88f9bb8205d7194b) <a href="https://github.com/osrg/gobgp/commit/37d7682afa50ad4636d5002f88f9bb8205d7194b"><img align="absmiddle" src="assets/merged.svg" alt="Merged: commit 37d7682" /></a>, applied to master by the maintainer from [#4010](https://github.com/osrg/gobgp/pull/4010)<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂a VPN route from a VRF peer that sent only route targets went out with none, so no other PE imported it<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂cause: an attribute set again after being deleted on the same path stayed marked as deleted<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂two tests fail without the fix and pass with it<br>
﹂**Fix merged into [kubernetes-sigs/kueue](https://github.com/kubernetes-sigs/kueue)** (★3k) · [#20824](https://github.com/kubernetes-sigs/kueue/pull/20824) <a href="https://github.com/kubernetes-sigs/kueue/pull/20824"><img align="absmiddle" src="assets/merged.svg" alt="Merged: pull request #20824" /></a>, backported to release-0.20 ([#21033](https://github.com/kubernetes-sigs/kueue/pull/21033)) and release-0.21 ([#21036](https://github.com/kubernetes-sigs/kueue/pull/21036))<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂a Workload with old invalid PodSet labels or annotations could not be evicted or deactivated, and stayed in Terminating after deletion<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂cause: the webhook revalidated that metadata on every update, even when it had not changed<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂unit and integration tests fail without the fix and pass with it<br>
﹂**Fix merged into [kubernetes-sigs/jobset](https://github.com/kubernetes-sigs/jobset)** (★353) · [#1429](https://github.com/kubernetes-sigs/jobset/pull/1429) <a href="https://github.com/kubernetes-sigs/jobset/pull/1429"><img align="absmiddle" src="assets/merged.svg" alt="Merged: pull request #1429" /></a><br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂when a failure policy action failed, the controller panicked instead of returning the error<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂cause: a printf-style call to logr, which reads extra arguments as key/value pairs<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂a unit test with the development-mode logger fails without the fix and passes with it<br>
﹂**Fix in review on [kubernetes/kubernetes](https://github.com/kubernetes/kubernetes)** (★128k) · [#144732](https://github.com/kubernetes/kubernetes/pull/144732)<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂PodNodeSelector answered a missing namespace with a 500 instead of a 404<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂cause: every lookup error was replaced with "does not exist", so NotFound was never detected<br>
﹂**Fix merged into [srl-labs/containerlab](https://github.com/srl-labs/containerlab)** (★3k) · [#3669](https://github.com/srl-labs/containerlab/pull/3669) <a href="https://github.com/srl-labs/containerlab/pull/3669"><img align="absmiddle" src="assets/merged.svg" alt="Merged: pull request #3669" /></a><br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂cancelling a deploy could leave the cleanup hanging forever<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂cause: a send to delete workers that had already stopped<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂shipped with a regression test, merged the same day<br>
﹂**Fixes merged into [openconfig/kne](https://github.com/openconfig/kne)** (★261) <a href="https://github.com/openconfig/kne/pulls?q=is%3Apr+author%3Apanyuti-ai+is%3Amerged"><img align="absmiddle" src="assets/merged-count-3.svg" alt="Merged pull requests: 3" /></a> · [#829](https://github.com/openconfig/kne/pull/829) <a href="https://github.com/openconfig/kne/pull/829"><img align="absmiddle" src="assets/merged.svg" alt="Merged: pull request #829" /></a> · [#830](https://github.com/openconfig/kne/pull/830) <a href="https://github.com/openconfig/kne/pull/830"><img align="absmiddle" src="assets/merged.svg" alt="Merged: pull request #830" /></a> · [#837](https://github.com/openconfig/kne/pull/837) <a href="https://github.com/openconfig/kne/pull/837"><img align="absmiddle" src="assets/merged.svg" alt="Merged: pull request #837" /></a><br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂#829: a failed health-check watch blamed the wrong object type; it now returns the real cause<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂#830: `kne delete` blamed a missing topology when the API server was down; it now reports the real error<br>
&nbsp;&nbsp;&nbsp;&nbsp;﹂#837: `kne deploy` with Google Artifact Registry failed on multi-node kind clusters; it now reads the node list line by line, not split on spaces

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
    <td valign="top"><b>Languages</b></td>
    <td>Go, as in the Kueue, JobSet, Kubernetes, containerlab, KNE, GoBGP and orb-agent fixes; JavaScript (Node.js, Express, PostgreSQL); Python</td>
  </tr>
  <tr>
    <td valign="top"><b>Certified</b></td>
    <td>Google Cloud on Coursera, December 2026: <a href="https://coursera.org/verify/specialization/YJT2PAKYDBRK">AI Infrastructure</a> · <a href="https://coursera.org/verify/specialization/XLO0JYTLBAC4">AI Infrastructure: Deployment, Networking, and Storage</a> · <a href="https://coursera.org/verify/specialization/3L1XK2Q4ICVG">Architecting with Google Kubernetes Engine</a></td>
  </tr>
</table>

---

<p align="center">
  <a href="https://panyuti-ai.github.io">panyuti-ai.github.io</a> ·
  <a href="mailto:panyouting1124@gmail.com">panyouting1124@gmail.com</a>
</p>
