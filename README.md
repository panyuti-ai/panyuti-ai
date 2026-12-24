<!--
  You read the source. Then try the laptop on https://panyuti-ai.github.io and type: kubeadm init

  How this page stays short as things pile up:
  - Cover: the real view from the desk on that site, day in GitHub's light mode, night in its dark mode. Keep the order of the <source> lines:
    for people with a fixed dark theme GitHub takes the first dark one, whatever the width.
    Keep the <p> line above it too: without it GitHub cuts the cover apart at the first <source>, and everybody gets the day.
  - Open source: never more than nine cards, so this page keeps its length however many fixes get merged.
    One card per fix, the biggest project first, three in a row, linked to its write-up. The picture is the lamp of that fix.
    When a tenth fix is merged, one card leaves, first from the project that has the most. The sentence above still counts every fix,
    and gets a link to https://panyuti-ai.github.io/#fixes, which lists them all.
    The list below the cards has the same nine as the cards: at most 3 facts per item, each one checkable from a link.
  - Tools I built: one block per repo: the question it answers, one line of what it is, one badge for its kind.
    Past 6 tools, move the oldest into a <details> block.
  - How I work: one row per topic. Numbers come from a GitHub search on the day you edit, not from memory.
  - No star badges, streak stats or view counts unless they help a reader decide something.
  - Colors come from the cover: #1c2f4a night blue and #ffcf7a lamp light. The light only marks a tool's kind.
  - One exception: #8250df, GitHub's merged purple, marks a merged pull request and means nothing else. In-review items get no badge.
    The badge is assets/merged.svg. When one repo has more than one merged fix, assets/merged-count-N.svg, a tally counter, shows how many; its logo is the Octicons git-merge icon (MIT License, (c) GitHub, Inc.), the same one panyuti-ai.github.io uses.
  - Pin the 4 to 6 repos you most want people to see. GitHub shows pins as cards right below this README.
-->

<p>
<a href="https://panyuti-ai.github.io" title="Day in light mode, night in dark mode"><picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/cover-night.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/cover-night-phone.svg">
  <source media="(max-width: 600px)" srcset="assets/cover-day-phone.svg">
  <img src="assets/cover-day.svg" width="100%" alt="Yu-Ting Pan, software engineer in Taiwan. A desk at a round window on the Moon, with a laptop and a small robot. Outside: the Earth, the Milky Way and a path of lamps.">
</picture></a>
</p>

<p align="center">
<b>Go&nbsp;·&nbsp;JavaScript&nbsp;·&nbsp;Python · Kubernetes&nbsp;·&nbsp;networking</b><br>
This is my desk. On <a href="https://panyuti-ai.github.io"><b>panyuti-ai.github.io</b></a> the laptop works, and so does the door.
</p>

<p align="center"><em>
I like walking into a field I don't know yet.<br>
When a question won't leave me alone, I build the answer with AI agents.<br>
When the lesson is worth keeping, I turn it into a skill so the agent knows it next time.
</em></p>

## Open source

Nine fixes merged into seven projects: 120 lines of fixes, 705 lines of tests. One more in review.<br>
Each one is a lamp on the path outside the window. Click a lamp for the whole story.

<p align="center">
  <a href="https://panyuti-ai.github.io/kubernetes-145202.html" title="The setup kept asking at the wrong door, and gave up after four minutes."><picture><source media="(max-width: 600px)" srcset="assets/lamps/kubernetes-phone.svg"><img src="assets/lamps/kubernetes.svg" alt="Why kubeadm gave up on a healthy kubelet. kubernetes/kubernetes, pull request #145202, merged."></picture></a>
  <a href="https://panyuti-ai.github.io/kueue-20824.html" title="An old job could never be removed from the cluster."><picture><source media="(max-width: 600px)" srcset="assets/lamps/kueue-phone.svg"><img src="assets/lamps/kueue.svg" alt="Why an old Workload could never be evicted. kubernetes-sigs/kueue, pull request #20824, merged."></picture></a>
  <a href="https://panyuti-ai.github.io/gobgp-4010.html" title="A route went out without its address label, so nobody took it."><picture><source media="(max-width: 600px)" srcset="assets/lamps/gobgp-phone.svg"><img src="assets/lamps/gobgp.svg" alt="Why a VPN route left with no route targets. osrg/gobgp, commit 37d7682, merged."></picture></a>
  <a href="https://panyuti-ai.github.io/containerlab-3669.html" title="Cancel a deploy, and the cleanup could hang forever."><picture><source media="(max-width: 600px)" srcset="assets/lamps/containerlab-phone.svg"><img src="assets/lamps/containerlab.svg" alt="Why cancelling a deploy could hang forever. srl-labs/containerlab, pull request #3669, merged."></picture></a>
  <a href="https://panyuti-ai.github.io/jobset-1429.html" title="One failed restart rule made the controller panic."><picture><source media="(max-width: 600px)" srcset="assets/lamps/jobset-phone.svg"><img src="assets/lamps/jobset.svg" alt="Why one log line made a controller panic. kubernetes-sigs/jobset, pull request #1429, merged."></picture></a>
  <a href="https://panyuti-ai.github.io/orb-agent-919.html" title="A copy was made one step too early and lost its asset tag."><picture><source media="(max-width: 600px)" srcset="assets/lamps/orb-agent-phone.svg"><img src="assets/lamps/orb-agent.svg" alt="Why a copy of a device lost its asset tag. netboxlabs/orb-agent, pull request #919, merged."></picture></a>
  <a href="https://panyuti-ai.github.io/kne-829.html" title="A health check failed and blamed the wrong thing."><picture><source media="(max-width: 600px)" srcset="assets/lamps/kne-829-phone.svg"><img src="assets/lamps/kne-829.svg" alt="Why a health check blamed the wrong object. openconfig/kne, pull request #829, merged."></picture></a>
  <a href="https://panyuti-ai.github.io/kne-830.html" title="It said “does not exist” when it only had no connection."><picture><source media="(max-width: 600px)" srcset="assets/lamps/kne-830-phone.svg"><img src="assets/lamps/kne-830.svg" alt="Why “does not exist” meant no connection. openconfig/kne, pull request #830, merged."></picture></a>
  <a href="https://panyuti-ai.github.io/kne-837.html" title="Several node names stuck together into one wrong name."><picture><source media="(max-width: 600px)" srcset="assets/lamps/kne-837-phone.svg"><img src="assets/lamps/kne-837.svg" alt="Why three nodes became one wrong name. openconfig/kne, pull request #837, merged."></picture></a>
</p>

One lamp is still dim: <a href="https://github.com/kubernetes/kubernetes/pull/144732">#144732</a> in kubernetes/kubernetes is in review.

<details>
<summary><b>The same fixes in plain text: what was wrong, and why</b></summary>
<br>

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

</details>

## Tools I built

<a href="https://github.com/panyuti-ai/heist-crew"><img align="left" width="108" src="assets/tools/heist-crew.webp" alt="A glass dome with many different plants growing together"></a>
<a href="https://github.com/panyuti-ai/heist-crew"><b>heist-crew</b></a><br>
<em>Am I asking AI for too little?</em><br>
Turns a request into a more ambitious one, asks before running it, then has an independent judge agent grade the result.<br>
<img src="https://img.shields.io/static/v1?style=flat-square&label=claude%20code&message=plugin&labelColor=1c2f4a&color=ffcf7a" vspace="5" alt="Claude Code plugin">
<br clear="left">

<a href="https://github.com/panyuti-ai/eli3-until-i-understand"><img align="left" width="108" src="assets/tools/eli3.webp" alt="A glass dome with a seedling whose first flower lights up"></a>
<br>
<a href="https://github.com/panyuti-ai/eli3-until-i-understand"><b>eli3-until-i-understand</b></a><br>
<em>Why does an ELI5 explanation still not click?</em><br>
Keeps explaining until the logic clicks, not just until the words get simpler.<br>
<img src="https://img.shields.io/static/v1?style=flat-square&label=claude&message=skill&labelColor=1c2f4a&color=ffcf7a" vspace="5" alt="Claude skill">
<br clear="left">

<a href="https://github.com/panyuti-ai/anti-ai-slop-design"><img align="left" width="108" src="assets/tools/anti-ai-slop.webp" alt="A glass dome with a bonsai, cut into its own shape"></a>
<br>
<a href="https://github.com/panyuti-ai/anti-ai-slop-design"><b>anti-ai-slop-design</b></a><br>
<em>Why does Claude's design always look the same?</em><br>
Workflow and prompting rules for non-generic UI, slide and motion design.<br>
<img src="https://img.shields.io/static/v1?style=flat-square&label=claude&message=skill&labelColor=1c2f4a&color=ffcf7a" vspace="5" alt="Claude skill">
<br clear="left">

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

<p align="center">
<a href="https://coursera.org/verify/specialization/YJT2PAKYDBRK"><img width="88" src="assets/badges/ai-infrastructure.webp" alt="Badge: AI Infrastructure, certified by Google Cloud on Coursera"></a>
<a href="https://coursera.org/verify/specialization/XLO0JYTLBAC4"><img width="88" src="assets/badges/networking-storage.webp" alt="Badge: AI Infrastructure: Deployment, Networking, and Storage, certified by Google Cloud on Coursera"></a>
<a href="https://coursera.org/verify/specialization/3L1XK2Q4ICVG"><img width="88" src="assets/badges/kubernetes-engine.webp" alt="Badge: Architecting with Google Kubernetes Engine, certified by Google Cloud on Coursera"></a>
</p>

<p align="center">
<a href="https://panyuti-ai.github.io" title="Come in"><picture><source media="(max-width: 600px)" srcset="assets/door-phone.webp"><img src="assets/door.webp" alt="An open door on the Moon with a sign that says “home”. It leads to panyuti-ai.github.io."></picture></a>
</p>

<p align="center">
  <a href="https://panyuti-ai.github.io">panyuti-ai.github.io</a> ·
  <a href="mailto:panyouting1124@gmail.com">panyouting1124@gmail.com</a>
</p>
