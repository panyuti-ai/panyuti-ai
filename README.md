<!--
  How this page stays short as repos pile up:
  - Each repo gets one line in its group, newest first: `repo` — the question it answers.
  - The full story belongs in that repo's own README, not here.
  - When a group passes 6 lines, move its oldest lines into a <details> block at the end of that group.
  - Pin the 4 to 6 repos you most want people to see. GitHub shows pins as cards right below this README.
-->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/cover-dark.svg">
  <img src="assets/cover-light.svg" width="100%" alt="Yu-Ting Pan, software engineer in Taiwan. I learn by building, with AI agents.">
</picture>

I like walking into a field I don't know yet. When a question won't leave me alone, I build the answer with AI agents, and when the lesson is worth keeping, I turn it into a skill so the agent knows it next time.

### Fixes merged upstream

- [`srl-labs/containerlab`](https://github.com/srl-labs/containerlab) (★3k) — Why does cancelling a deploy sometimes leave the cleanup hanging forever? A send to delete workers that had already stopped. [#3669, merged](https://github.com/srl-labs/containerlab/pull/3669)

### Questions I turned into tools

**For Claude Code**

- [`heist-crew`](https://github.com/panyuti-ai/heist-crew) — Am I asking AI for too little?
- [`eli3-until-i-understand`](https://github.com/panyuti-ai/eli3-until-i-understand) — Why does an ELI5 explanation still not click?
- [`anti-ai-slop-design`](https://github.com/panyuti-ai/anti-ai-slop-design) — Why does Claude's design always look the same?

**On the web**

- [`course-search`](https://github.com/panyuti-ai/course-search) — Which course should I actually take? 逢甲選課助手, live at [fcu-coursesearch.com](https://fcu-coursesearch.com)

### How I work

Claude Code every day, with Codex CLI next to it. I write my own skills, plugins and hooks, and work with MCP and LLM APIs (Anthropic, and OpenAI-compatible ones through OpenRouter). My biggest build, the course planner above, has 83 merged pull requests since April 2026, with Claude credited as co-author on 54 commits and Codex on 12. Most of my public code is JavaScript (Node.js, Express, PostgreSQL); I've written Go and Python too.

[panyuti-ai.github.io](https://panyuti-ai.github.io) · [panyouting1124@gmail.com](mailto:panyouting1124@gmail.com)
