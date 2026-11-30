---
title: File sorter and duplicates remover
collection: projects
permalink: /projects/file-sorter-and-duplicates/
order: 3.5
excerpt: Small python that may be useful
tags: [GUI, Filesystem, User interaction, Hashing]
---

So... long story short: I wrote a `rm -rf /*` command instead of `rm -rf ./*`. Ahah funny, right? That's like 4 pixels different and yet... 

Well I used Photorec to find some files in my drive, but these files are stored without name or structure. So it was a pain to find what files were useful and which ones were actual garbage (e.g. cached web image, files I deleted months ago, etc). So I wrote a python program to sort my files with a quick preview for images, 3D models, documents, pdfs. Not pretty, but quite useful!

[I'll leave the GitHub link here](https://github.com/marchartley/file-sorter) for anybody having the same issue.

<a href="https://github.com/marchartley/file-sorter/"><img src="https://img.shields.io/badge/Go_to_the-repo-blue?logo=github" alt="GitHub tag"></a>

<figure>
  <img src="{{ '/images/projects/file-sort/file-sort-1.png' | relative_url }}" alt="Sorting files" style="width: 50%">
  <img src="{{ '/images/projects/file-sort/file-sort-2.png' | relative_url }}" alt="Finding duplicates" style="width: 50%">
  <figcaption>Sorting files, and finding and deleting duplicates.</figcaption>
</figure>