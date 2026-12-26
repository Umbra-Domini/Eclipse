<p align="center"><img src="assets/icon-mark.svg" alt="Eclipse logo" width="128" height="128"></p>

<h1 align="center">Eclipse</h1>

<p align="center">A minimal Claude Code style coding agent, built as a Chrome extension.</p>

<p align="center">
  <img src="assets/screenshot.png" alt="Eclipse dashboard with the task box, project sidebar and Files and Diff tabs" width="100%">
</p>

## What it does

Eclipse turns an AI chat tab into a coding agent for one local folder. You type a task, it relays the task to the chat, reads the reply, and proposes changes to your files. It needs no API keys, and nothing is written until you approve it.

It works with DeepSeek, ChatGPT, Gemini and Claude, through one shared chat bridge and a small adapter for each site.

## How a task runs

1. You pick a project folder and type a task.
2. Eclipse sends the task with a trimmed view of the project tree.
3. The model asks to list, read or edit files, and Eclipse returns the results.
4. Proposed changes are staged in the **Diff** tab.
5. You apply the files you want. The model is told which ones you skipped.

## Features

### Reviewing changes
- Per file approval with **Apply selected** and **Reject all**
- Undo for the last 10 applied turns
- A warning before undoing over a file that changed since

### Working with the model
- `@file` mentions to send up to 5 files with the first message
- Saved skills such as `/design`, `/review`, `/polish` and `/a11y`, plus your own
- Image and document attachments
- Session handoff to move work from one chat to another
- Transcript export as Markdown or JSON

### The dashboard
- Built-in file tree and editor
- Four themes, adjustable font size and layout
- Full keyboard control
- Voice input, with speech to text on your own computer
- An optional local runner for Python and JavaScript, and HTML preview

## Safety

Model output is treated as untrusted.

- It can only reach the folder you picked
- Files such as `.env`, `*.pem`, `*.key` and SSH keys are hidden and cannot be written
- Files containing a private key or token are hidden too
- A file must be read before it can be edited, and stale edits are refused
- Replies are shown as plain text, never as HTML
- Commands wait for your approval unless you turn on auto-run for safe ones
- No analytics. Text and attachments you send do go to the chat site

## Architecture

| Folder | Role |
| --- | --- |
| `core/` | Agent loop, parser, file tools, diff and undo, kept in pure modules |
| `dashboard/` | The main interface |
| `background/` | Service worker, message routing, tab and chat control |
| `content/chat/` | Chat bridge and per site adapters |
| `shared/` | Helpers used across the extension |
| `runner/` | Optional local runner |
| `tests/` | Automated tests |

## Built with

Plain JavaScript, HTML and CSS on Manifest V3, with no dependencies or build step. Keeping the core free of Chrome and page APIs means it can be tested in Node, with over 700 tests.

## Status

A personal research project, still being tested on the live chat sites. It is not released or open source, since automating chat sites conflicts with their terms.
