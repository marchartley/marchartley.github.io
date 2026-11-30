---
title: Mosaique generator
collection: projects
permalink: /projects/mosaique/
order: 0
excerpt: Tiling a photo with lots of photos.
tags: [Python, Fast Fourier Transform, Orthogonal Matching Pursuit, Image Processing, Color-space distances]
teaser: /images/projects/mosaique/profile-lowres-omp.png
---

Years ago, I made this little script that, given a large dataset of image, creates a palette. Then, given a single image, it tiles it with the larger dataset, creating these funny "look at the old picture of you but if you get closer it's many souvenirs"-ish picture. 

~~Mind you, I was just at the begining of my studies there, so I'm not even sure that the code works. (At least it was Python 3, so it's not that old!)~~

EDIT: Ok so I went back to this project. With current technology, current knowledge, etc. So let's get over this. 

First, what is this project? In a sense, this is a kind of sparse representation / compression algorithm (lossful) for multi-dimensional images. Why is that? We have an image with \\(N \times M \times C\\) pixels. We downsample it to be \\(n \times m\\) pixels with an label.

It was initially using the mean RGB color of a block of pixel to be replaced with the tile (an image of a dataset) which have the closest mean RGB color. Then I upgraded it a bit to have new cost functions like avoiding to have identical tiles next to each other, or overusing a tile.

Then I thought about the fact that tiles can have a "shape" like we can use for ASCII art (I can't find examples of these online, so you can find an example below). SO for this, I added cost functions about Fourier Transforms of the tiles, as well as the Orthogonal Matching Pursuit like I used during my thesis.


Below are some examples of results we can get with these algorithms when tiling a nice little cat with many Obamas.

<figure>
  <img src="{{ '/images/projects/mosaique/Cat03.jpg' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/obama-on-cat-rgb.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/obama-on-cat-fft.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/obama-on-cat-omp.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <figcaption>From left to right: the original cat image, an RGB tiling, a FFT tiling, and an OMP tiling, all at 20x35 tiles resolution.</figcaption>
</figure>
<figure>
  <img src="{{ '/images/projects/mosaique/obama-on-cat-omp-blended.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/obama-on-cat-omp-8-atoms.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <figcaption>OMP is usually applied to blend more than one atom per block to match as closely as possible the target image. Here, using 2 or 8 atoms (tiles) per block, we get almost the original image.</figcaption>
</figure>


<figure>
  <img src="{{ '/images/projects/mosaique/profile.jpg' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-lowres-rgb.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-lowres-fft.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-lowres-omp.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  
  <img src="{{ '/images/projects/mosaique/profile-lowres-omp-2atoms.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-lowres-omp-8atoms.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <figcaption>Same process as before, but with a face instead of a random cat found on the internet.</figcaption>
</figure>

<figure>
  <img src="{{ '/images/projects/mosaique/profile.jpg' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-high-rgb.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-high-fft.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-high-omp.png' | relative_url }}" alt="Initial image" style="width: 25%;">

  <img src="{{ '/images/projects/mosaique/profile-high-omp-2atoms.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-high-omp-8atoms.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <figcaption>Now using 40x55 tiles.</figcaption>
</figure>

<figure>
  <img src="{{ '/images/projects/mosaique/profile.jpg' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-super-rgb.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-super-fft.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-super-omp.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <figcaption>Now using 100x200 tiles.</figcaption>
</figure>

The thing that initially made me halt this project was the fact that without usage costs or adjacency costs, the results were very boring and we needed to add noise just to have a little bit of variety.
<figure>
  <img src="{{ '/images/projects/mosaique/profile.jpg' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-lowres-repeats-rgb.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-high-repeats-rgb.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-super-repeats-rgb.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <br/>
  <img src="{{ '/images/projects/mosaique/profile.jpg' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-lowres-repeats-fft.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-high-repeats-fft.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-super-repeats-fft.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <br/>
  <img src="{{ '/images/projects/mosaique/profile.jpg' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-lowres-repeats-omp.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-high-repeats-omp.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <img src="{{ '/images/projects/mosaique/profile-super-repeats-omp.png' | relative_url }}" alt="Initial image" style="width: 25%;">
  <figcaption>No repetition loss is just meh...</figcaption>
</figure>


[I'll leave the GitHub link here](https://github.com/marchartley/mosaique).

<a href="https://github.com/marchartley/mosaique/"><img src="https://img.shields.io/badge/Go_to_the-repo-blue?logo=github" alt="GitHub tag"></a>




```
                                          __----_-------     /// \\                                 
                                     __---___---          / //    \\                              __
                                __--- _----              ///       |                        ___---__
                           __---__----                 ////        |                    __---___--- 
                      __---__----                    -////         |               __--- __---      
              --------__----                     //-- ///_-_   --_-\\         __----___---          
             __+_-----___                     -_-/_-_/\_/--------__\|     __---__---                
       __----_-+/       ---__-____      -------__ /___-        -_-/-\_-----__--                     
   _----_----   \            ---_--------_/-- -  ___ _\         \----\\----                         
---_----        \\       __ _-------/__//\-/__\__\ /++-\   / _        \\_                           
_--              \\  _---         -\_    /- \\\\\\ /++-\/-///-  /----/-  -\\                        
                   \-                \-_ -\-\\\/_+\ |\\ \_ \     /-- ____  -\                       
                    \\\\   __--        -_-\\\\\\\+-\/\\\_\\\| __----__-__\--\\                      
                     \\\\           -_-__\\\_\\\\-\\\\ ---_//-\\--\\  //--\-\\\                     
                      \\\___       _--_-\\\\\--\-\  \    / /\-\- /// //   /  /|                     
                       +-              ______--__        \\\_--__-/-/-  /-/ / |                     
                      /|          __----_-+----\\\       _\\---_--    __-_--__+                     
        --__/_-              //_-__--\\\-\| // \\\/       -+           --  __/|                     
          ///          \       // ---__-__+__----\\-_     \\\ ----____---_-_ /                      
         -/           \\     __/      ---------      -\  - ___/ ---_---/___-//                      
                  / /-\\|        -_____             \ _-_--+///-__-----/----/                       
                ___---__\\--      _-_-_  _____  -_  ------///_/---------_-/                         
         /    -/_-__-- /__\        ------ --\___-_-_____  -\_____-- ---_\\\                         
     ---/    --- \--  ----\\-         --__--------_---/-_--/_----/    --_\\                         
                  //----   __      __---_-  ------+---_--/---            \|                         
     ---/-              ---- /     -  _-__--/--///|  _________--         ||                         
 -----_/                   __----__ /--////// ////|       --             /                          
__-_-/                 _---- __-- //-///-//  /--+|+-                     |                          
                     //     --  ///    ///      ||\                     //                          
                     __--      //     ///       \|\                    //                           
          //-      //-       ///     |//        \\\                   //                            
      //-  -/-              ///      //          \\                  //                             
     //                    //       |/            \_                 |                              
                           /        /              \                 |                              
                          |        /|                               ||                              
 //\        ---                    /|                               /                               
\/                                                                 /|                               
                                                                                                    
                                                                                                    
                                                                                                    
```