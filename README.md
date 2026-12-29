# Awesome Pi Agent [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated slice of the π ecosystem — the pi coding agent, its extensions,
> skills, frontends, forks, and everything else in orbit.

[pi](https://github.com/earendil-works/pi) is a minimal, hackable, self-extensible
coding agent by Mario Zechner ([@badlogic](https://github.com/badlogic)) and
[Earendil Works](https://github.com/earendil-works). It began life as
"the shitty coding agent" (shittycodingagent.ai), and like its namesake
constant, the ecosystem turned out to be irrational and never-ending. This
list tries to keep up.

Every link below was alive, unarchived, and pi-relevant when added.
Entries are alphabetical within sections; π doesn't play favorites with its digits.

## Contents

- [The Mothership](#the-mothership)
- [Learning π](#learning-π)
- [Distros, Forks & Things Built on π](#distros-forks--things-built-on-π)
- [Frontends](#frontends)
- [Extension Packs](#extension-packs)
- [Subagents & Multi-Agent](#subagents--multi-agent)
- [Context, Memory & Compaction](#context-memory--compaction)
- [Workflow & Autonomy](#workflow--autonomy)
- [UI & Interaction](#ui--interaction)
- [Safety & Permissions](#safety--permissions)
- [Notifications & Chat Bridges](#notifications--chat-bridges)
- [Skills](#skills)
- [Providers & Model Access](#providers--model-access)
- [MCP, ACP & Code Intelligence](#mcp-acp--code-intelligence)
- [Sandboxes & Isolation](#sandboxes--isolation)
- [Sessions, Observability & Cost](#sessions-observability--cost)
- [Review & QA](#review--qa)
- [Toys & Eye Candy](#toys--eye-candy)
- [Setups & Dotfiles](#setups--dotfiles)
- [Friends of π](#friends-of-π)
- [Lore](#lore)
- [Contributing](#contributing)

## The Mothership

The official project and its immediate family.

- [pi](https://github.com/earendil-works/pi) — The monorepo: unified LLM API (`pi-ai`), agent runtime (`pi-agent-core`), TUI library (`pi-tui`), and the coding agent CLI itself.
- [pi.dev](https://pi.dev) — Project website with demos; docs live at [pi.dev/docs](https://pi.dev/docs/latest).
- [pi-chat](https://github.com/earendil-works/pi-chat) — Sibling project for Slack/chat automation and workflows.
- [pi-skills](https://github.com/badlogic/pi-skills) — The author's skills collection: browser automation, Gmail/GCal/GDrive CLIs, transcription, and more (Claude Code and Codex compatible).
- [absurd](https://github.com/earendil-works/absurd) — "An experiment in durability" from the same lab; durable execution for agent workloads.
- [Discord](https://discord.com/invite/3cU7Bz4UPx) — Where the ecosystem actually happens; half the repos on this list were announced there first.

## Learning π

- [Official docs](https://pi.dev/docs/latest) — CLI, SDK, sessions, compaction, themes, extensions. You can also just ask the agent to explain itself.
- [Extensions guide](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md) — The unified extensions API: hooks, tools, events, UI.
- [Examples directory](https://github.com/earendil-works/pi/tree/main/packages/coding-agent/examples) — Working examples for extensions and SDK usage.
- [pi-book](https://github.com/ZhangHanDong/pi-book) — Community-written book on the pi monorepo (Chinese).
- [pi-tutorial](https://github.com/earendil-works/pi-tutorial) — Experimental interactive tutorial mode for pi.
- [mariozechner.at](https://mariozechner.at) — The author's blog; design rationale straight from the source.
- [mpr: pi coding agent notes](https://github.com/crossjam/mpr/blob/main/content/pi_coding_agent.md) — Community writeup and context.
- [Best Pi extensions for unattended runs](https://orbi.build/blog/best-pi-extensions/) — 20 extensions tested with no terminal or desktop session: which work for MCP, web search and subagents, and which change your config.

## Distros, Forks & Things Built on π

- [Appello Harness](https://github.com/Darktenebr01/appello-harness) — Windows installer and Pi package with a self-hosted web/phone bridge, live browser demo, dynamic Ollama discovery, background jobs, and an Agent teamwork switch.
- [Elflodge](https://github.com/elflodge/elflodge) — Run sandboxed Pi agents unattended and in parallel through one job API on your own machine, without a dedicated container per job; supports batch automation and structured results.
- [Harness203](https://github.com/mathaix/harness203) — Open-source agent harness that runs as a Chrome extension, built on the Pi runtime: compare tabs, extract tables and replay tasks on sites where you’re already signed in.
- [mu](https://github.com/qybaihe/mu) — pi-based agent where a small judge model makes routine calls at 30+ decision points, logged to a local ledger.
- [oh-my-pi](https://github.com/can1357/oh-my-pi) — The heavyweight distro: hash-anchored edits, optimized tool harness, LSP, Python, browser, subagents, and more.
- [Orbi](https://github.com/orbi-build/orbi) — Self-hosted issue-to-release loop: pi implements labeled GitHub issues, a separate pi session reviews, then it merges and tags.
- [pi-rs](https://github.com/jshachm/pi-rs) — Lightweight Rust reimplementation of pi.
- [pix-mono](https://github.com/xynogen/pix-mono) — Pix, a distro of the pi coding agent.
- [rho](https://github.com/mikeyobrien/rho) — An always-on personal agent built on pi: remembers across sessions and checks in on its own.
- [senpi](https://github.com/code-yeongyu/senpi) — Opinionated extension-first fork; the README alone is worth the click.

### The oh-my-pi Orbit

- [harness-remote](https://github.com/giuliastro/harness-remote) — Control coding-agent harnesses from phone or desktop (OMP, pi, OpenCode, Claude Code).
- [oh-my-singularity](https://github.com/DeprecatedLuke/oh-my-singularity) — Task-based orchestration TUI for highly parallel agentic development.
- [omp-cache-control](https://github.com/ubranch/omp-cache-control) — Prompt-cache visibility and guarded, paid idle refreshes for Oh My Pi.
- [omp-deck](https://github.com/mcbarlowe/omp-deck) — Cockpit web UI: multi-session chat, kanban, cron routines, Telegram bridge.
- [omp-desktop](https://github.com/Omnividente/omp-desktop) — Independent Windows/Linux workspace for oh-my-pi with project and session management, provider controls, and native PTY terminals.
- [omp-herdr-neighbors](https://github.com/ubranch/omp-herdr-neighbors) — Tells your OMP agent which other Herdr agents run beside it: hidden context with their tasks and last replies, refreshed only on change, plus same-file edit warnings.
- [omp-multi-auth](https://github.com/tuandinh0801/omp-multi-auth) — Multi-account OAuth and API-key login for Oh My Pi with `/multi-auth switch`, cross-provider presets, project `allowedSubs` allow-lists, and built-in quota checks.
- [omp-nav-lens](https://github.com/narimanisakhanov-creator/omp-nav-lens) — See which code searches Oh My Pi repeats and how many bytes they return, locally and without extra model calls.
- [omp-settings-ru](https://github.com/narimanisakhanov-creator/omp-settings-ru) — Read Oh My Pi’s `/settings` labels and descriptions in Russian without patching OMP.
- [omp-skill-doctor](https://github.com/tuandinh0801/omp-skill-doctor) — Audit historical and live Oh My Pi skill usage, inspect every-turn listing overhead, and toggle unused skills into `skills.manualSkills` via an instant TUI overlay.
- [omp-statusline-studio](https://github.com/narimanisakhanov-creator/omp-statusline-studio) — Edit the Oh My Pi status line and compare layouts at narrower terminal widths before applying them.
- [omp-swarm](https://github.com/tuandinh0801/omp-swarm) — Collaborative multi-agent swarms for Oh My Pi with an append-only board, zero-token wake engine, isolated git worktrees/clones, model hot-swapping, and a live TUI board.
- [omp-uzbek-ste](https://github.com/ubranch/omp-uzbek-ste) — Plain-Uzbek replies under ASD-STE100 rules; `ask` is replaced by a numbered markdown "next step" table you answer with one digit, so decisions work from a phone chat.
- [omp-you-should-know](https://github.com/ubranch/omp-you-should-know) — Contextual heads-up cards from a side model in the Oh My Pi terminal.
- [PinkCollab](https://github.com/3xian/PinkCollab) — Native Android client for Oh My Pi (OMP): start coding sessions, follow live progress, and steer them from your phone.
- [t4-code](https://github.com/LycaonLLC/t4-code) — Open-source desktop app for oh-my-pi.
- [Tokens On Me](https://tokens-on.me/help/oh-my-pi) — Hosted gateway for workshops and courses: each participant runs oh-my-pi with their own token, budget, and end date on the organizer's OpenAI or Mistral key, without seeing it; closed source, paid after the first allowance.

## Frontends

Web, desktop, mobile, and editor faces for the same agent.

- [agent-desktop](https://github.com/BaLaurent/agent-desktop) — Desktop application with native UI.
- [Pi Bot](https://github.com/pibotspace/PiBot) — Local-first desktop app for coordinating named Pi agents with group chats, task handoffs, and approval gates.
- [pi-desktop](https://github.com/gustavonline/pi-desktop) — Native desktop shell (Tauri + Lit), extension-first and multi-session aware.
- [pi-gpui](https://github.com/bytesbay/pi-gpui) — Native desktop app in Rust and GPUI (no Electron) for macOS and Linux: one pi process per session, session tree, inline extension questions, plugins in any language; `/gpui` moves a terminal session into it.
- [pi-gui](https://github.com/minghinmatthewlam/pi-gui) — Electron GUI app for the pi runtime.
- [pi-inspire](https://github.com/XWIlluDelu/pi-inspire) — Browser workbench for taking over a live terminal session, reviewing Git diffs, and running project shells.
- [pi-mobile](https://github.com/ayagmar/pi-mobile) — Android client with session management over Tailscale.
- [Pi^n](https://github.com/zhexusun10/Pi-n) — Desktop workbench for reviewing diffs and running Pi agents in parallel, with Git workspace changes passed to dependent tasks.
- [pi-remote-web-ui](https://github.com/VVander/pi-remote-web-ui) — Minimal web GUI bound to localhost, reached over an SSH tunnel.
- [pi-vscode](https://github.com/pithings/pi-vscode) — Minimal VS Code extension.
- [pi-web](https://github.com/agegr/pi-web) — Web UI: session browsing, real-time chat, skill management, file preview.
- [pi-web (jmfederico)](https://github.com/jmfederico/pi-web) — Web UI that keeps sessions alive in real workspaces.
- [pi-webman](https://github.com/steelburn/pi-webman) — Local web cockpit for the running session: live transcript, token/context telemetry, model and tool switching, ⌘K command palette; zero runtime dependencies.
- [PiChamber](https://github.com/RyderAsKing/PiChamber) — Self-hosted desktop, browser, and phone workspace for the same Pi session. Extensions can draw native UI in the app and still work in the CLI.
- [piclaw](https://github.com/rcarmo/piclaw) — "pi coding agent in a technicolor web trenchcoat."
- [pilish](https://github.com/dnouri/pilish) — Emacs frontend, because of course there's an Emacs frontend.

## Extension Packs

Multi-extension collections; many of the best single ideas live inside these.

- [agent-stuff](https://github.com/mitsuhiko/agent-stuff) — Armin Ronacher's skills and extensions: answer, review, loop, todos, and more.
- [agents (michalvavra)](https://github.com/michalvavra/agents) — Includes filter-output (redact secrets from tool results) and bash command security.
- [dot314](https://github.com/w-winter/dot314) — Pi extensions. The name alone earns the entry.
- [pi-custom-packages](https://github.com/Blue-B/pi-custom-packages) — Session guards, outbound image capping, and Windows/WSL screen capture, input, and recording.
- [pi-extensions (kcosr)](https://github.com/kcosr/pi-extensions) — Includes toolwatch, a tool-call audit and approval system with SQLite logging.
- [pi-extensions (MattDevy)](https://github.com/MattDevy/pi-extensions) — Includes pi-continuous-learning for a self-improving setup.
- [pi-extensions (narumiruna)](https://github.com/narumiruna/pi-extensions) — Automation, planning, language tooling, browser control, git workflows.
- [pi-extensions (ogulcancelik)](https://github.com/ogulcancelik/pi-extensions) — Includes ghostty-theme-sync and a browser sketch pad.
- [pi-extensions (owainlewis)](https://github.com/owainlewis/pi-extensions) — Context-isolated workflow automation.
- [pi-extensions (richardgill)](https://github.com/richardgill/pi-extensions) — Files browser, skill-task routing, isolated task-tool subprocesses.
- [pi-extensions (tmustier)](https://github.com/tmustier/pi-extensions) — Delightful set: ralph-wiggum long-running loops, usage dashboard, arcade.
- [pi-harness (aliou)](https://github.com/aliou/pi-harness) — Personal multi-model harness: custom tools, hooks, commands, and subagents.
- [pi-hooks](https://github.com/prateekmedia/pi-hooks) — Minimal reference extensions: git checkpoint, LSP diagnostics, layered permissions.
- [pi-mono-extensions](https://github.com/emanuelcasco/pi-mono-extensions) — Collection of pi-mono extensions.
- [pi-packages](https://github.com/ben-vargas/pi-packages) — Extensions, skills, prompt templates, and themes in one repo.
- [pi-stuffed](https://github.com/raunovillberg/pi-stuffed) — Grab bag including Reddit integration.
- [rhubarb-pi](https://github.com/qualisero/rhubarb-pi) — Small delights: background-notify, session-emoji, session-color, safe-git.
- [shitty-extensions](https://github.com/hjanuschka/shitty-extensions) — Honors the original name: cost-tracker, handoff, oracle, plan-mode, ultrathink.

## Subagents & Multi-Agent

- [pi-boomerang](https://github.com/nicobailon/pi-boomerang) — Token-efficient autonomous task execution with context collapse.
- [pi-foreground-chains](https://github.com/nicobailon/pi-foreground-chains) — Multi-agent workflow orchestration with file-based handoff.
- [pi-intercom](https://github.com/nicobailon/pi-intercom) — Inter-session communication.
- [pi-messenger](https://github.com/nicobailon/pi-messenger) — Multi-agent communication between pi instances.
- [pi-side-chat](https://github.com/nicobailon/pi-side-chat) — Fork the conversation into an independent side chat while the main agent keeps working.
- [pi-subagents](https://github.com/nicobailon/pi-subagents) — Async subagent delegation with truncation, artifacts, and session sharing.
- [roach-pi](https://github.com/tmdgusya/roach-pi) — Strict engineering discipline and multi-agent orchestration.
- [task-factory](https://github.com/patleeman/task-factory) — Queue-first work orchestrator with planning, execution skills, and a web UI.
- [worksplice](https://github.com/whutlichao/worksplice) — Local workspace for persistent pi sessions, with shared channels, freshness-checked writes, and independent task review.

## Context, Memory & Compaction

- [pi-custom-compaction](https://github.com/nicobailon/pi-custom-compaction) — Take control of how context gets compacted.
- [pi-hermes-memory](https://github.com/chandra447/pi-hermes-memory) — Hermes-style persistent memory and learning loop.
- [pi-memory-workbench](https://github.com/nicobailon/pi-memory-workbench) — Durable, session-safe Markdown memory.
- [pi-rtk-optimizer](https://github.com/MasuRii/pi-rtk-optimizer) — Command rewriting and tool-output compaction to save tokens.

## Workflow & Autonomy

- [pi-autoresearch](https://github.com/nicobailon/pi-autoresearch) — Autonomous experiment loop.
- [pi-binder](https://github.com/andykog/pi-binder) — Makes long agent sessions easy to follow, for you and the agent: the plan, findings, checks, decisions, and evidence in one place, browsable with /binder and shared with subagents as memory.
- [pi-coding-harness](https://github.com/0xZeus1111/pi-coding-harness) — Quality-gate template: done means a verify script exits 0, not the agent's word; adds human-approval trails and guardrail memory.
- [pi-goal](https://github.com/mrq1911/pi-goal) — /goal that keeps pi working until a reviewer, trusting only evidence in the conversation, finds the objective met; adds nothing to the system prompt or tools.
- [pi-interactive-shell](https://github.com/nicobailon/pi-interactive-shell) — The agent drives interactive CLIs in an observable PTY overlay; you can take over anytime.
- [pi-model-switch](https://github.com/nicobailon/pi-model-switch) — Let the agent switch models on its own.
- [pi-prompt-template-model](https://github.com/nicobailon/pi-prompt-template-model) — Model/skill/thinking frontmatter in prompt templates with auto-restore.
- [pi-tl](https://github.com/aholbreich/pi-tl) — Task board you share with your coding agent, kept in Git: board, now/next summary, refine and implement shortcuts, and agent tools to claim and update tasks.

## UI & Interaction

- [better-pi-voice](https://github.com/sfgartland/better-pi-voice) — Streaming voice input (Deepgram or local Parakeet) biased with your repo's vocabulary.
- [pi-annotate](https://github.com/nicobailon/pi-annotate) — Visual feedback from browser to agent: click elements, add comments, fix code.
- [pi-canvas](https://github.com/jyaunches/pi-canvas) — Interactive TUI canvases (calendar, document, flights) rendered inline.
- [pi-claude-code-ui](https://github.com/FammasMaz/pi-claude-code-ui) — Claude Code-style tool rows: consecutive calls fold into one sentence, edits show highlighted diffs, and colors follow your terminal theme.
- [pi-clickable-paths](https://github.com/kazimshah39/pi-clickable-paths) — Turns local paths in replies into clickable file and folder links, including line and column numbers.
- [pi-code-render](https://github.com/chengyayu/pi-code-render) — Renders fenced code blocks as theme-colored cards with a one-click `[COPY]` button and a click-to-toggle raw-text view.
- [pi-composer](https://github.com/reemus-dev/pi-composer) — A prompt editor with mouse selection and draft stashing. Attach and preview images. Search and reuse prompts and screenshots across sessions and projects.
- [pi-design-deck](https://github.com/nicobailon/pi-design-deck) — Present multi-slide design options with high-fidelity previews.
- [pi-interview-tool](https://github.com/nicobailon/pi-interview-tool) — Interactive forms with keyboard navigation, themes, and image attachments.
- [pi-powerline-footer](https://github.com/nicobailon/pi-powerline-footer) — Powerline status bar with git integration and token intelligence.
- [pi-presentable](https://github.com/reemus-dev/pi-presentable) — An extensible conversation view for Pi’s native TUI with foldable tool activity, word-level diffs, mouse and keyboard navigation, and copying that preserves source formatting.
- [pi-screenshots-picker](https://github.com/Graffioh/pi-screenshots-picker) — Better screenshot selection.
- [pi-skill-palette](https://github.com/nicobailon/pi-skill-palette) — VS Code-style command palette for skills.
- [pi-super-curl](https://github.com/Graffioh/pi-super-curl) — curl requests with coding-agent superpowers.
- [pi-tool-display](https://github.com/MasuRii/pi-tool-display) — Compact tool-call rendering, diff visualization, output truncation.

## Safety & Permissions

- [keyshroud](https://github.com/dinhkarate/keyshroud) — Secrets from an encrypted local vault or Vaultwarden, injected into the commands pi runs and replaced with `<redacted:NAME>` in tool output before the model reads it.
- [pi-permission-system](https://github.com/MasuRii/pi-permission-system) — Permission enforcement extension.
- [pi-rewind-hook](https://github.com/nicobailon/pi-rewind-hook) — Rewind file changes with git-based checkpoints and conversation branching.
- [pi-ssh-remote](https://github.com/cv/pi-ssh-remote) — Redirect all file operations and commands to a remote host via SSH.

## Notifications & Chat Bridges

- [pi-discord](https://github.com/nicobailon/pi-discord) — Discord bot routing mentions, DMs, and slash commands to persistent pi sessions.
- [pi-notification-extension](https://github.com/lsj5031/pi-notification-extension) — Telegram/bell alerts when the agent finishes and waits.
- [pi-notify](https://github.com/ferologics/pi-notify) — Native desktop notifications via OSC 777.
- [pi-notify-pp](https://github.com/kim0/pi-notify-pp) — Rich notifications with tool stats and error tracking.
- [pi-telegram](https://github.com/badlogic/pi-telegram) — Telegram DM bridge from the author.
- [pushary-pi](https://github.com/Pushary/pushary-pi) — Approve or deny gated pi and oh-my-pi tool calls from your phone or the terminal; no answer never counts as a yes. Needs a paid Pushary plan.

## Skills

- [agentswarm-pi](https://github.com/andrewsiah/agentswarm-pi) — Opt-in skill to find an agentswarm.space task, register a Pi agent, and submit a result for review.
- [pi-agent-codebase-workflows](https://github.com/PriNova/pi-agent-codebase-workflows) — Codebase reconstruction, architecture-aware review, safe changes.
- [pi-amplike](https://github.com/pasky/pi-amplike) — Replicate the AmpCode experience: handoffs, modes, permissions, web access.
- [pi-skills (badlogic)](https://github.com/badlogic/pi-skills) — The canonical collection; see [The Mothership](#the-mothership).
- [pi-skills (ferologics)](https://github.com/ferologics/pi-skills) — Personal skill collection.
- [pi-skills (PSPDFKit-labs)](https://github.com/PSPDFKit-labs/pi-skills) — Nutrient's collection of custom tools and workflows.

## Providers & Model Access

- [groq-anthropic-bridge](https://github.com/badlogic/groq-anthropic-bridge) — Anthropic-API-to-Groq/OpenAI bridge for Kimi K2 and friends.
- [meridian](https://github.com/rynfar/meridian) — Use a Claude Max subscription with pi, OpenCode, Droid, Aider, and more.
- [pi-anthropic-auth](https://github.com/gotgenes/pi-anthropic-auth) — Anthropic OAuth compatibility.
- [pi-antigravity-native](https://github.com/roddcode/pi-antigravity-native) — Google Antigravity ACP bridge for Pi and Gentle Shell, with native tool calls, streamed thinking and subscription quota visibility.
- [pi-droprouter](https://github.com/JaredStivala/pi-droprouter) — Provider for DropRouter, a prepaid API that passes GPT, Claude, Gemini, GLM and more to third-party suppliers, with a live model list, context limits and prices.
- [pi-gitlab-duo](https://github.com/badlogic/pi-gitlab-duo) — GitLab Duo provider extension.
- [pi-kunavo](https://github.com/cooldk/pi-kunavo) — Populate pi’s model picker with Kunavo chat models, context limits and listed prices from a cached catalog.
- [pi-llama-cpp](https://github.com/gsanhueza/pi-llama-cpp) — llama.cpp integration for local models.
- [pi-morse-provider](https://github.com/trymorse/pi-morse-provider) — Provider for Morse: uncensored and standard open-weight models (DeepSeek, GLM, Kimi, Qwen) through a private, OpenAI-compatible API.
- [pi-synthetic](https://github.com/aliou/pi-synthetic) — Provider for Synthetic (open-source models via Anthropic-compatible API).

## MCP, ACP & Code Intelligence

- [aft](https://github.com/cortexkit/aft) — Symbol-aware edits, semantic search, fast grep/glob, PTY, background tasks (OpenCode + pi).
- [mcp-to-pi-tools](https://github.com/nicobailon/mcp-to-pi-tools) — Convert MCP servers into native pi tools.
- [pi-acp](https://github.com/svkozak/pi-acp) — ACP adapter; plug pi into Zed and other ACP clients.
- [pi-agent-scip](https://github.com/austinm911/pi-agent-scip) — SCIP code-intelligence tools.
- [pi-codeindex](https://github.com/akaza21/pi-codeindex) — Call graphs, structural search, and SCIP support for pi agents and the CLI.
- [pi-free-search](https://github.com/terry2010/pi-free-search) — Keyless multi-engine web search and page fetch: 25 free engines with failure-classified fallback, consensus fan-out, and live engine health probes.
- [pi-gitnexus](https://github.com/tintinweb/pi-gitnexus) — GitNexus knowledge-graph integration.
- [pi-mcp-adapter](https://github.com/nicobailon/pi-mcp-adapter) — Token-efficient MCP adapter.
- [pi-mcp-bridge](https://github.com/XWIlluDelu/pi-mcp-bridge) — MCP server for reading and continuing native pi sessions from clients like Claude Desktop and Cursor.

## Sandboxes & Isolation

- [gondolin](https://github.com/earendil-works/gondolin) — Linux micro-VM sandbox with a TypeScript control plane, from the pi lab itself.
- [nono](https://github.com/nolabs-ai/nono) — Kernel-enforced capability sandbox (Landlock on Linux, Seatbelt on macOS).
- [pi-coding-agent-container](https://github.com/gni/pi-coding-agent-container) — Docker Compose setup.
- [pi-less-yolo](https://github.com/cjermain/pi-less-yolo) — "Slightly less YOLO": pi in a Docker container sandbox.

## Sessions, Observability & Cost

- [agent-cost-dashboard](https://github.com/mrexodia/agent-cost-dashboard) — Web dashboard for API costs across pi, oh-my-pi, Claude Code, Codex, and more.
- [claude-tap](https://github.com/liaohch3/claude-tap) — Intercept and inspect agent API traffic in a local trace viewer (pi supported).
- [CodexBar](https://github.com/steipete/CodexBar) — macOS menu bar usage stats across AI coding tools.
- [context-loom](https://github.com/yanhuojiyusheng/context-loom) — Local HTTP proxy that inspects requests, token treemaps, and prompt-cache hit rates in a web UI, and edits upcoming context on the proxy layer with cache break-even previews without modifying Pi session files. Source-available (MIT + NO CLAUDE).
- [pi-session-manager](https://github.com/Dwsy/pi-session-manager) — Browse, search, and resume pi sessions.
- [pi-share-hf](https://github.com/badlogic/pi-share-hf) — Collect, review, and upload redacted session files to a Hugging Face dataset.
- [pi-sub](https://github.com/marckrenn/pi-sub) — Usage-tracking extensions with a shared core and footer widget.
- [pisesh](https://github.com/Blue-B/pisesh) — Bookmark, star, rename, and resume pi sessions from a keyboard-driven TUI; switches sessions in-process via `ctx.switchSession()`.

## Review & QA

- [pi-diff-review](https://github.com/badlogic/pi-diff-review) — Diff review from the author.
- [pi-review](https://github.com/earendil-works/pi-review) — Official review extension.
- [pi-review-loop](https://github.com/earendil-works/pi-review-loop) — Persistent incremental diff-review loop.
- [pi-review-loop (nicobailon)](https://github.com/nicobailon/pi-review-loop) — Automated code-review loop extension.
- [pi-terminal-bench](https://github.com/badlogic/pi-terminal-bench) — Harbor adapter for running Terminal-Bench evaluations.

## Toys & Eye Candy

- [pi-doom](https://github.com/badlogic/pi-doom) — Play DOOM in your terminal with pi. Yes, it runs DOOM.
- [pi-dosbox](https://github.com/badlogic/pi-dosbox) — Run DOS programs with agent interaction.
- [voipi](https://github.com/badlogic/voipi) — Give your agent a voice: zero-dependency text-to-speech.

## Setups & Dotfiles

Real-world configurations worth stealing from.

- [.agents](https://github.com/ivanrvpereira/.agents) — Agent configurations and template examples.
- [dotfiles (zenobi-us)](https://github.com/zenobi-us/dotfiles) — Dotfiles with a well-tended pi setup.
- [LazyPi](https://github.com/robzolkos/LazyPi) — Pi setup for the lazy.
- [monopi](https://github.com/ifiokjr/monopi) — One-click setup: extensions, themes, prompts, skills. "Like oh-my-zsh for pi."
- [pi-config (HazAT)](https://github.com/HazAT/pi-config) — Personal configuration with skills and extensions.
- [pi-config (vtemian)](https://github.com/vtemian/pi-config) — Project config example.
- [pi-setup](https://github.com/abhinand5/pi-setup) — Personal pi setup.

## Friends of π

Cross-agent tools with explicit pi support.

- [agent-manager](https://github.com/wainmann/agent-manager) — Terminal app that runs pi and oh-my-pi sessions side by side with Claude Code, Codex and other coding CLIs, each in its own tmux session with live status and revive.
- [bitrouter](https://github.com/bitrouter/bitrouter) — Model router that continuously improves agentic workflows across harnesses.
- [bug-hunter](https://github.com/codexstar69/bug-hunter) — Adversarial multi-agent bug hunter with auto-fix, pi among supported agents.
- [claude_codex_bridge](https://github.com/SeemSeam/claude_codex_bridge) — Visible multi-agent CLI workspace mixing pi with Codex, Claude, Gemini, and more.
- [gob](https://github.com/juanibiapina/gob) — Process manager for AI agents with background jobs and a TUI.
- [hcom](https://github.com/aannoo/hcom) — Let agents message, watch, and spawn each other across terminals.
- [JustSessions](https://github.com/yangzichao/JustSessions) — Native Mac workspace to browse, search, and resume pi, Claude Code, Codex, and other coding-agent sessions in their original CLIs.
- [magic-context](https://github.com/cortexkit/magic-context) — Self-managing memory; "the hippocampus for coding agents."
- [mco](https://github.com/mco-org/mco) — Run selected agents and models in parallel, compare raw answers.
- [memorix](https://github.com/AVIDS2/memorix) — Cross-agent memory layer via MCP.
- [Muxflow](https://github.com/gal064/muxflow) — Runs pi, Claude Code, and Codex in local or remote tmux sessions, with SSH access and desktop and Android notifications when an agent needs input.
- [opencode-power-pack](https://github.com/waybarrios/opencode-power-pack) — 45 rigorous skills for Codex, OpenCode, and pi.
- [Recap](https://github.com/hnaymyh123-henry/claude-recap-skill) — Match decisions in handoffs to the current code so you can resume a project in pi with one concrete next step.
- [Remembrance](https://github.com/DreamArkInc/remembrance-skills) — Shared, reviewed operational memory for coding agents, with a native Pi extension for skill discovery, preferences, and feedback.
- [Software Factory](https://github.com/agentrail-co/software-factory) — Runs pi in an isolated workspace and tests its changes offline so you can review the exact commit that passed.
- [still-stands](https://github.com/hnaymyh123-henry/still-stands) — Keeps the user's original instructions and quote-checked rules across compactions in pi, Claude Code and DeepSeek Harness. Pi support is in beta.
- [TokenOps](https://github.com/theagentplane/tokenops/tree/main/integrations/pi) — `/tokenops-doctor` names the prompts that cost you the most and what to change, read from local session files with no model call; also for Claude Code, Codex, and Gemini CLI.
- [Uncrooked](https://github.com/uncrooked/homebrew-tap) — Mac app for web UI reviews: point at elements on your page while talking, and pi gets your words, a numbered screenshot, and the source file and line. Closed source, paid after 10 recordings.
- [yylo](https://github.com/yylo-dev/yylo) — Command-line orchestrator for coding agents: Pi and Codex subagents, a dedicated branch/worktree per task, and typed task, validation, merge, and release-readiness boundaries.

## Lore

Every good project has history; pi's is better than most.

- pi was originally **the shitty coding agent**, at shittycodingagent.ai; it now lives at [pi.dev](https://pi.dev). [shitty-extensions](https://github.com/hjanuschka/shitty-extensions) keeps the flame alive.
- The code lived at `badlogic/pi-mono` before moving to [earendil-works/pi](https://github.com/earendil-works/pi); old links redirect, old habits die harder.
- [qualisero/awesome-pi-agent](https://github.com/qualisero/awesome-pi-agent) was the first awesome list for pi. It retired in mid-2026 with the words "time to retire!" — this list picks up the torch. Respect.
- [senpi](https://github.com/code-yeongyu/senpi)'s README apologizes to the author for forking. The author does not appear to mind.
- [dot314](https://github.com/w-winter/dot314) proves the naming space is not yet exhausted. 3.141592… neither is π.

## Contributing

Found something awesome? See [CONTRIBUTING.md](CONTRIBUTING.md).
The bar: alive, documented, actually about pi, one line, alphabetical.

## License

[CC0 1.0](LICENSE) — public domain. Like π itself.
