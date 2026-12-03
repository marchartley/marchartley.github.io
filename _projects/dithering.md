---
title: Dithering
collection: projects
permalink: /projects/dithering/
order: 0
excerpt: Display grayscale images with only black dots
tags: [Python, Dithering, Image Processing, Error propagation, Numba]
teaser: /images/projects/dithering/output-marc/error_diffusion__floyd_steinberg__serpentine-False.png
---


Testing some algorithms for dithering

From Wikipedia:
> Dither or dithering is an intentionally applied form of noise used to randomize quantization error, preventing large-scale patterns such as color banding in images. Dither is routinely used in processing of both digital audio and video data, and is often one of the last stages of mastering audio to a CD.  
> A common use of dither is converting a grayscale image to black and white, so that the density of black dots in the new image approximates the average gray level in the original.

I implemented the "classic" error-diffusion algorithms (i.e. Floyd-Steinberg, Atkinson, Sierra, etc.), Bayer-matrices and noise-dithering algorithms.

All of them are parallelized with numba, making the first function call quite long, but then we process images of dimensions 1000x1000px in less than 50ms. This is not real time, but pretty close.


## Results

We output the input image in B&W (Of course, we can run it in RGB or grayscale, but it is way less interesting to look at). Have a big zoom on one of the below image to understand that here, "black and white" means *really* black and white.
<figure><img src="/images/Photo_Marc_Hartley.jpg" style="width:50%"/></figure>

### Error-Diffusion


| Algorithm | Output | Algorithm | Output |
| --- | --- | --- | --- |
| Floyd-Steinberg | <img src="/images/projects/dithering/output-marc/error_diffusion__floyd_steinberg__serpentine-False.png"/> | Atkinson | <img src="/images/projects/dithering/output-marc/error_diffusion__atkinson__serpentine-False.png"/> |
| Sierra | <img src="/images/projects/dithering/output-marc/error_diffusion__sierra__serpentine-False.png"/> | Jarvis-Judice-Ninke | <img src="/images/projects/dithering/output-marc/error_diffusion__jarvis_judice_ninke__serpentine-True.png"> |

### Bayer

| Algorithm | Output | Algorithm | Output
| --- | --- | --- | --- |
| Bayer 2x2 | <img src="/images/projects/dithering/output-marc/ordering__bayer_2__strength-0.4.png"/> | Bayer 4x4 | <img src="/images/projects/dithering/output-marc/ordering__bayer_4__strength-0.4.png"/> |
| Bayer 8x8 | <img src="/images/projects/dithering/output-marc/ordering__bayer_8__strength-0.4.png"/> | Bayer 16x16 | <img src="/images/projects/dithering/output-marc/ordering__bayer_16__strength-0.4.png"/> |
| Dots | <img src="/images/projects/dithering/output-marc/ordering__clustered_dot_4__strength-0.4.png"/> | Void and clusters | <img src="/images/projects/dithering/output-marc/ordering__void_and_cluster__strength-0.4.png"/> |


### Noise

| Noise distribution | Output | Noise distribution | Output |
| --- | --- | --- | --- |
| Blue | <img src="/images/projects/dithering/output-marc/noise__blue__strength-0.5.png"/> | Pink | <img src="/images/projects/dithering/output-marc/noise__pink_noise__strength-0.5.png"/> |
| Red | <img src="/images/projects/dithering/output-marc/noise__red_noise__strength-0.5.png"/>  | Violet | <img src="/images/projects/dithering/output-marc/noise__violet_noise__strength-0.5.png"/> |
| White | <img src="/images/projects/dithering/output-marc/noise__white__strength-0.5.png"/> | Custom | <img src="/images/projects/dithering/output-marc/noise__interleaved-gradients__.png"/> |


At one point I'll explain a bit what you see here...

[I'll leave the GitHub link here](https://github.com/marchartley/dithering-algorithms).

<a href="https://github.com/marchartley/dithering-algorithms/"><img src="https://img.shields.io/badge/Go_to_the-repo-blue?logo=github" alt="GitHub tag"></a>
