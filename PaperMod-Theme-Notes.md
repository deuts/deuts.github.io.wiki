## Disable `edit post` per page
Since [Release v8.0](https://github.com/adityatelange/hugo-PaperMod/releases/tag/v8.0), there's an [option](https://github.com/adityatelange/hugo-PaperMod/pull/1143) to disable `edit post` for each page, with:
```yml
---
title: "About Me"
date: 2023-01-23T17:57:02-03:00
draft: false
comments: false

editPost:
  disable: true
---
```