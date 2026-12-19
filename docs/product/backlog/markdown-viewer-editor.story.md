---
type: story
title: Markdown Viewer/Editor
alias: Markdown Viewer/Editor
status: considering
summary: View and edit markdown files from a connected local folder within the app.
themes:
  - ui-features
  - connections
milestones:
  - "[[app-reads-and-writes-files.milestone]]"
depends_on:
  - "[[local-folder-connection-type.story.md]]"
---

[Docs](../../README.md) / [Product](../README.md) / [Backlog](./README.md) / Markdown Viewer/Editor

# Markdown Viewer/Editor

## Goal

Allow the user to view and edit markdown files from a connected local folder directly within the app. This is the first file-type-specific capability built on top of the local folder connection.

## Notes
**Suggested Library**

`codemirror 6` + the `@codemirror/merge` extension is probably your best bet here. It has a proper inline merge view built in — unified single-pane with accept/reject per chunk. More embeddable than Monaco, lighter weight, and the merge extension was specifically designed for this kind of workflow. This is what tools like Replit and Obsidian itself actually use under the hood.

## Prerequisites / Dependencies

- **[[local-folder-connection-type.story.md]]** — The app must be able to read and write files from a connected folder before it can render or edit them.

## Requirements and constraints

*Needs refinement.* Open design questions:

- Where does the markdown viewer live in the UI? A panel? A tab? A sidebar view?
- What level of editing? Basic text editing with preview, or a rich markdown editor?
- How does the user navigate to a file? File tree, search, or agent-suggested?
- Save behavior: auto-save, explicit save, or both?

## Success criteria

*To be defined during refinement.*

## References

- [[connections]] — Connection concept and Local Folder requirements.
- [[local-folder-connection-type.story.md]] — Prerequisite backlog item.
