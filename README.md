<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/cover-dark.svg">
  <img src="assets/cover-light.svg" width="100%" alt="Yu-Ting Pan, software engineer in Taiwan. I learn by building, with AI agents.">
</picture>

I'm Yu-Ting Pan, a software engineer in Taiwan. I like walking into a field I don't know yet. When a question won't leave me alone, I build the answer with AI agents, and when the lesson is worth keeping, I turn it into a skill so the agent knows it next time.

### Questions I turned into tools

#### Why does an ELI5 explanation still not click?

[`eli3-until-i-understand`](https://github.com/panyuti-ai/eli3-until-i-understand) · Claude Code skill · `/eli3 <topic>`

Every new field makes me a beginner again: WebGPU, Docker, vector databases, CRDTs. ELI5 made them readable, not understandable. `/eli3` starts with the problem and where the old way got stuck, explains prerequisites first, keeps one analogy all the way through, and re-explains only the step that didn't click.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/session-dark.svg">
  <img src="assets/session-light.svg" width="680" alt="Example Claude Code session. Me: /eli3 CRDTs. Claude: Problem first. Two people edit one doc offline. Who wins when they reconnect? Later, Claude: Which step didn't click? Me: step 2. Claude: Re-explaining step 2 only.">
</picture>

#### Why does Claude's design always look the same?

[`anti-ai-slop-design`](https://github.com/panyuti-ai/anti-ai-slop-design) · Claude skill and plugin · MIT

Ask Claude for a page or a deck and you often get serif text, a light gray background and an orange accent. I took a public interview with a designer who builds Claude's design tools and turned it into workflow and prompt rules: give context, ask for breadth, then converge.

#### Which course should I actually take?

[`course-search`](https://github.com/panyuti-ai/course-search) · 逢甲選課助手 · live at [fcu-coursesearch.com](https://fcu-coursesearch.com)

Search and planning for 3,570 course sections at Feng Chia University (semester 115-1): an official-syllabus crawler, AI syllabus summaries, an AI read on whether a course fits you, a planner that reads timetable PDFs, student reviews and campus NID login. Node.js, Express and PostgreSQL on Railway. Since April 2026: 83 merged pull requests, with Claude credited as co-author on 54 commits and Codex on 12.

### How I work

Claude Code every day, with Codex CLI next to it. I write my own skills, plugins and hooks for Claude Code, and work with MCP and LLM APIs (Anthropic, and OpenAI-compatible ones through OpenRouter). Most of my public code is JavaScript: Node.js, Express, PostgreSQL. I've written Go and Python too.

[panyuti-ai.github.io](https://panyuti-ai.github.io) · [panyouting1124@gmail.com](mailto:panyouting1124@gmail.com)
