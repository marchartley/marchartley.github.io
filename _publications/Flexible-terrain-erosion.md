---
title: "Flexible terrain erosion"
collection: publications
permalink: /publication/Flexible-terrain-erosion
excerpt: "A particle-based method for simulating erosion across terrain representations. Best Student Paper Award at CGI 2024."
date: 2024-06-05
venue: "The Visual Computer"
paperurl: "/files/Papers/Flexible Terrain Erosion.pdf"
slidesurl: "/files/Papers/Presentation_ Flexible Terrain Erosion Compatible with Multiple Representations_2024-06-28.pdf"
citation: "Hartley, Marc, Nicolas Mellado, Christophe Fiorio, and Noura Faraj. Flexible terrain erosion. The Visual Computer 40(7), 4593–4607 (2024)."
doi: "10.1007/s00371-024-03444-w"
halurl: "https://hal.science/hal-04603075"
---
<figure>
  <img src="{{ '/files/Presentations/best-student-award-cgi-2024.jpg' | relative_url }}" alt="Award record">
  <figcaption>Having fun at Geneva.</figcaption>
</figure>

We developed a particle-based erosion method that works with height fields, voxel grids, material layers, and implicit surfaces. The method models material removal, transport, and deposition separately from the fluid simulation. A fluid simulation can be given as an external velocity field guiding individual particles, which lets users control how erosion develops across the terrain.

**CGI 2024 Best Student Paper Award.** [Conference presentation]({{ '/talks/flexible-terrain-erosion' | relative_url }})


[I'll leave a GitHub here](https://github.com/marchartley/generation-terrain-procedural-public) if you  want to access the source code of the prototype software I developed during this thesis. Inside we can find the flexible erosion part, but it is mixed with possibly hundreds of other prototypes we tried, or unpublished works.

<a href="https://github.com/marchartley/generation-terrain-procedural-public/"><img src="https://img.shields.io/badge/Go_to_the-repo-blue?logo=github" alt="GitHub tag"></a>