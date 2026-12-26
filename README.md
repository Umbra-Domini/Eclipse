<p align="center"><img src="assets/logo.svg" alt="Eclipse logo" width="128" height="128"></p>

<h1 align="center">Eclipse</h1>

<p align="center">A minimal Claude Code style coding agent, built as a Chrome extension.</p>

<p align="center">
  <img src="assets/screenshot.png" alt="Eclipse dashboard with the task box, project sidebar and Files and Diff tabs" width="100%">
</p>

## What it does

You type a task, Eclipse relays it to an AI chat open in another tab, and proposes edits to files in one folder you pick. Nothing is written until you approve the diff.

## Highlights

- Diff review with per file approval, and undo for the last 10 turns
- Access limited to the chosen folder
- Secret files and keys are hidden from the model
- Edits are refused if the file changed since it was read
- `@file` mentions, `/skill` commands, voice input and themes
- Session handoff between chats

## Built with

Plain JavaScript on Manifest V3, with no dependencies. Tests run on Node's standard tooling.

## Status

A personal research project. It is not released or open source, since automating chat sites conflicts with their terms.
