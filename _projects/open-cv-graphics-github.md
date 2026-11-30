---
title: OpenCVGraphics
collection: projects
permalink: /projects/open-cv-graphics/
order: 1
excerpt: A project for teaching image and video processing, and programming interactive applications
tags: [Graphics engine, CPU Rasterizer, OpenCV, Python module]
teaser: /images/projects/OpenCVGraphics/preview-3D.png
---

I ran a course about image processing, video processing and interactive applications to Polytech Montpellier. I saw that they all went for pygame (which is not a bad choice) just because their chat with ChatGPT forced it (which is a bad choice). So I decided to force the use of this samll application that does the basic processes of composing, taking inputs from mouse, keyboard and webcam, applying filters to frames, etc. 

Well that worked in 2024 to teach students the basics, as coding agents was not yet able to ingest the code. Now... well it would be useless I guess.

Maybe it can be fun to have a look at it. I had quite a lot of fun on it, adding some filters on images, over-commenting source code, using the python's vectorized methods to optimise as much as possible this unoptimised program, ...! Anyway, with a bit of math, 3D rasterizing is clearly feasable.

<figure>
  <img src="{{ '/images/projects/OpenCVGraphics/preview-3D.png' | relative_url }}" alt="3D cube rotating on screen with the live preview of the camera textured on it." style="width: 50%;">
  <figcaption>Running the test3d.py script from this repository shows a small example of 3D result with a cartoon filter on the webcam feed.</figcaption>
</figure>

[I'll leave the GitHub link here](https://github.com/marchartley/OpenCVGraphics).

<a href="https://github.com/marchartley/OpenCVGraphics/"><img src="https://img.shields.io/badge/Go_to_the-repo-blue?logo=github" alt="GitHub tag"></a>