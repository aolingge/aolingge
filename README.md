<p align="center">
  <img src="https://raw.githubusercontent.com/aolingge/aolingge/main/assets/profile-cover.png" alt="Language learning meets developer tools: an original illustration in midnight blue, teal and warm gold" width="100%" />
</p>

<h1 align="center">Aolinge</h1>

<p align="center">
  <strong>Learn through everyday media. Build tools that make everyday work clearer.</strong><br />
  Language-learning apps · AI-agent developer tools · Local-first workflows
</p>

<p align="center">
  English · <a href="README.zh-CN.md">简体中文</a> ·
  <a href="#start-here">Start here</a> · <a href="#featured-work">Featured work</a> ·
  <a href="#project-map">All projects</a> · <a href="mailto:1930668092@qq.com">Contact</a>
</p>

I build tools around two things I use often: **learning languages** and **working with code**. My projects turn videos and desktop audio into study material, organize German learning resources, and help developers inspect configurations, repositories and coding-agent runs.

## Start here

| What brings you here? | A good first stop |
| --- | --- |
| Learn from YouTube or Bilibili | [YT Dual Subs](https://github.com/aolingge/yt-dual-subs#install) — install the extension and practice with captions. |
| Read German captions over Windows audio | [DeutschOverlay](https://github.com/aolingge/DeutschOverlay#下载与安装) — download the app and choose a playback device. |
| Find a German study route | [deutsch-lernen](https://github.com/aolingge/deutsch-lernen) — A1–C1 paths, exams and resources for Chinese speakers. |
| Inspect an AI-agent repository | [Agent Secret Guard](https://github.com/aolingge/agent-secret-guard#quick-start) for focused safety checks; [Agent Reliability Kit](https://github.com/aolingge/agent-reliability-kit#quick-start) for a broader report. |
| Troubleshoot an MCP configuration | [MCP Config Doctor](https://github.com/aolingge/mcp-config-doctor#quick-start) — check syntax, commands and environment locally. |

## Featured work

### Language learning

#### [YT Dual Subs](https://github.com/aolingge/yt-dual-subs)

**Learn from videos you already watch.** Original captions and translations stay together on YouTube and Bilibili. Hover to look up words, follow the current word, replay difficult sentences, save expressions and export subtitles. For desktop Chrome and Edge; the README explains caption availability and translation providers.

[Install](https://github.com/aolingge/yt-dual-subs#install) · [中文说明](https://github.com/aolingge/yt-dual-subs/blob/main/README.zh-CN.md)

#### [DeutschOverlay](https://github.com/aolingge/DeutschOverlay)

**German captions for the audio playing on Windows 11.** Shows German speech as German and translates English or Chinese into German. Adjustable single-line or bilingual overlays, playback-device selection and local offline processing; optional Azure processing is documented separately.

[Download & setup](https://github.com/aolingge/DeutschOverlay#下载与安装) · [Releases](https://github.com/aolingge/DeutschOverlay/releases)

#### [deutsch-lernen](https://github.com/aolingge/deutsch-lernen)

**A German learning map for Chinese speakers.** A1–C1 routes connect listening, speaking, reading and writing with exam choices and preparation for Germany. The resource hub supports filtering, bookmarks and a study plan stored in the browser.

[Study routes](https://github.com/aolingge/deutsch-lernen/blob/main/docs/README.md) · [Resource hub](https://deutsch-lernen-resource-hub.pirostonelsonrx688.workers.dev/) · [English guide](https://github.com/aolingge/deutsch-lernen/blob/main/README.en.md)

### Developer tools

#### [Agent Secret Guard](https://github.com/aolingge/agent-secret-guard)

**Focused safety checks for AI-agent repositories and MCP configurations.** Finds secret-like values, risky command arguments, exposed browser or credential-store references and overly broad GitHub Actions permissions. Text, JSON and SARIF output make findings easier to review locally or in CI.

[Quick start](https://github.com/aolingge/agent-secret-guard#quick-start) · [GitHub Action](https://github.com/aolingge/agent-secret-guard-action) · [Fix guide](https://github.com/aolingge/agent-secret-guard/blob/main/docs/remediation.md)

#### [Agent Reliability Kit](https://github.com/aolingge/agent-reliability-kit)

**A broader health report for repositories used with coding agents.** Reviews agent instructions, verification commands, README quality, CI permissions, tooling risks and release readiness. Produces Markdown, JSON and HTML reports; dedicated commands cover team audits, MCP registries and n8n workflows.

[Quick start](https://github.com/aolingge/agent-reliability-kit#quick-start) · [Documentation](https://aolingge.github.io/agent-reliability-kit/)

#### [MCP Config Doctor](https://github.com/aolingge/mcp-config-doctor)

**Find setup mistakes before an MCP client fails to connect.** Checks configuration structure, startup commands, environment settings and common secret leaks, with terminal, JSON and Markdown reports. Runs locally; diagnostics help with configuration but do not certify a server's safety.

[Quick start](https://github.com/aolingge/mcp-config-doctor#quick-start) · [Checks](https://github.com/aolingge/mcp-config-doctor#checks)

## Project map

The projects above are the main entry points. These repositories complete the public collection:

| Project | Purpose | Start here |
| --- | --- | --- |
| [qingjian-german](https://github.com/aolingge/qingjian-german) | German glossary and vocabulary-level support in a fork of the upstream Qingjian input method; generation tools and verification notes. | [German contribution](https://github.com/aolingge/qingjian-german/blob/german/german/README.md) |
| [agent-run-trace-pack](https://github.com/aolingge/agent-run-trace-pack) | Wrap a local command and collect redacted output, exit status, Git state and reviewable reports. | [Quick start](https://github.com/aolingge/agent-run-trace-pack#quick-start) |
| [agent-secret-guard-action](https://github.com/aolingge/agent-secret-guard-action) | Add the scanner to GitHub Actions through a small, versioned wrapper. | [Workflow example](https://github.com/aolingge/agent-secret-guard-action#quick-start) |
| [deutschcode](https://github.com/aolingge/deutschcode) | An introduction to AI in Chinese: 29 interactive lessons, a 224-page PDF textbook and 59 annotated lab notebooks. | [Course guide](https://github.com/aolingge/deutschcode#readme) |
| [feiyu-assistant](https://github.com/aolingge/feiyu-assistant) | A Bilibili assistant plugin for DSH: organizes video material, keeps personal notes and previews account actions before confirmation. | [README](https://github.com/aolingge/feiyu-assistant#readme) |
| [open-source-portfolio](https://github.com/aolingge/open-source-portfolio) | English/Chinese React + Vite portfolio with project context and GitHub Pages deployment. | [Live portfolio](https://aolingge.github.io/open-source-portfolio/) |
| [.github](https://github.com/aolingge/.github) | Shared community templates and contribution defaults for repositories that use them. | [Defaults](https://github.com/aolingge/.github#what-belongs-here) |
| [aolingge](https://github.com/aolingge/aolingge) | This bilingual profile, project directory and original visual assets. | [简体中文](README.zh-CN.md) |

## How I work

Small, useful tools. Clear setup instructions. Real screenshots and checks that show what works. Public examples stay free of credentials and private data; each project's README describes its own requirements and limits.

**Languages & tools:** JavaScript / TypeScript · Python · Rust · Node.js · Java / Spring Boot · PowerShell

## Contact

[Email](mailto:1930668092@qq.com) · [Public repositories](https://github.com/aolingge?tab=repositories&type=public) · [Issues and ideas](https://github.com/aolingge/aolingge/issues)

<sub>Original decorative artwork created for this profile. Product screenshots and technical details live in the individual repositories.</sub>
