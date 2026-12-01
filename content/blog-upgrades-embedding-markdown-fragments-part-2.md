---
Title: Blog Upgrade - Embedding Markdown Fragments - Part 2
Category: Building
Tags: Yak Shaving
Date: 2026-11-30
Updated: 2026-11-30
Summary: Add embedding tools so that I can include fragments of files by reference (potentially across multiple referencing posts).
---

Add embedding tools so that I can include fragments of files by reference
(potentially across multiple referencing posts) via the [Pelican Content
Embeds](github.com/tedsteinmann/pelican-article-embed) .

For example, embedding a reference of the recent post

[Research Areas for 2027](/blog/research-areas-for-2027.html){: .card }

Extra steps that weren't clearly covered:
- I did have to make a small adjustment to simplify the code and make sure it'd match posts that use a non-standard base in the URL (`/blog/`).
- I added an extra sub-folder to the theme for partials
- I added CSS styling so the asides stand out visually by offsetting horizontally and adding a border

Overall it seems a bit complicated and I am under-using the plugin, so I'm
considering stripping it down to be more simple.
