---
title: Photo-to-Drawing
collection: projects
permalink: /projects/photo-to-drawing/
order: 4
excerpt: Side project for a visual editor of Machine Learning training pipelines
tags: [Python, Superpixels, Image Processing, SVG]
teaser: /images/projects/photo-to-drawing/Output_examples/profile/numbered.png
---

I have a tendency to develop some small scripts with image processing for Christmas or birthday presents. This year, I wanted to propose a book with cells to paint in a given color to get a final image. The cells have a number in them, so you know what color to use. In France, it is often called "Coloriage magique".

So I went on that way, tried reducing an image to a more structured graph with Superpixels, also used K-Means to reduce the number of colors in the palette. 

I had to work a bit on the refining of the final cells, as they can be extremely elongated, or cover a too complex, or just cover a too large part of the canvas. So a little bit of geometry processing on the cells, with merging and subdivision resulted in what I find pretty neat way of converting a picture to a drawing book.


| Input image|  12-colors result|  Numberd example|  
| ----- | --- | --- | 
|  ![](/images/projects/photo-to-drawing/Input_examples/Cat01.jpg) | ![](/images/projects/photo-to-drawing/Output_examples/Cat01/simplified.png) |  ![](/images/projects/photo-to-drawing/Output_examples/Cat01/numbered.png) |  
|  ![](/images/projects/photo-to-drawing/Input_examples/Cat02.jpg)| ![](/images/projects/photo-to-drawing/Output_examples/Cat02/simplified.png) |  ![](/images/projects/photo-to-drawing/Output_examples/Cat02/numbered.png) |  
|  ![](/images/projects/photo-to-drawing/Input_examples/profile.jpg)| ![](/images/projects/photo-to-drawing/Output_examples/profile/simplified.png) |  ![](/images/projects/photo-to-drawing/Output_examples/profile/numbered.png) |  


[I'll leave the GitHub link here](https://github.com/marchartley/photo-to-drawing).

<a href="https://github.com/marchartley/photo-to-drawing/"><img src="https://img.shields.io/badge/Go_to_the-repo-blue?logo=github" alt="GitHub tag"></a>
