---
Title: Blog Upgrade - Embedding Markdown Fragments
Category: Building
Tags: Writing, Yak Shaving
Date: 2026-11-28
Updated: 2026-11-28
Summary: Add embedding tools so that I can include fragments of files by reference (potentially across multiple referencing posts).
---

Add embedding tools so that I can include fragments of files by reference
(potentially across multiple referencing posts) via 
the [Markdown Include plugin](https://github.com/pelican-plugins/markdown-include) 
which brings in
[Chris MacMackin's Markdown Include](https://github.com/cmacmackin/markdown-include).

For example, taking a slice of the recent post
[Research Areas for 2027]({filename}/research-areas-for-2027.md):

## Research Areas for 2027

{!content/research-areas-for-2027.md!lines=10-29 40-47}
