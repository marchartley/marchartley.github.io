---
title: Human activity recorder
collection: projects
permalink: /projects/mesure_activite_humaine/
order: 4
excerpt: M2 internship project
teaser: /images/projects/mesure-activite/mesure-activite-humaine-setup.png
tags: [Biomechanics, Video processing, Point clouds, Machine learning, Deep learning, IoT, RGB-D, RealSense, Wavelet Transform]
---

My Master 2 internship at LISTIC was pretty fun! Here I proposed a software for mesuring quite a lot of features about people walking in front of a RGB-D camera. 


<figure>
  <img src="{{ '/images/projects/mesure-activite/mesure-activite-humaine-setup.png' | relative_url }}" alt="Setup of this project for mesuring human gait through passive infrared sensor." style="width: 50%;">
  <figcaption>Setup of this project for mesuring human gait through Passive InfraRed (PIR) sensor, with a training on a RGB-D camera.</figcaption>
</figure>
This is the code that directly resulted in the publication [*A low-cost machine learning process for gait measurement using biomechanical sensors*]({{ '/publication/A-low-cost-machine-learning-process-for-gait-measurement-using-biomechanical-sensors' | relative_url }}), and some unpublished works. 


<figure>
  <img src="{{ '/images/projects/mesure-activite/mesure-activite-humaine-best_results_cnn.png' | relative_url }}" alt="Results of experiments on predicting human gait through PIR sensors using CNN models">
  <figcaption>Example of results of experiments on predicting human gait through PIR sensors using CNN models. These results have never been published yet. </figcaption>
</figure>

The repository is huge and I did not take the time to sort it after the internship. If you want, there aremanuals for installing things on a Jetson, different body pose estimators, pre and post treatment for data collection through Raspberry Pi, a human face identification model, an action classifier, a full ELAN-inspired interface for training models, with integrted 2D and 3D recording of cameras and skeletons. 

There is so much stuff, I hope there is no private file accessible (heh just joking, this work was all about finding how intrusive we can get under cover of science)

[I'll leave the GitHub link here](https://github.com/marchartley/mesure_activite_humaine).

<a href="https://github.com/marchartley/mesure_activite_humaine/"><img src="https://img.shields.io/badge/Go_to_the-repo-blue?logo=github" alt="GitHub tag"></a>


If you want to read the work report, have fun!

<object data="/files/Other/Rapport_fin_de_stage_Nantes_LISTIC.pdf" type="application/pdf" width="750px" height="750px">
    <embed src="/files/Other/Rapport_fin_de_stage_Nantes_LISTIC.pdf" type="application/pdf">
        <p>This browser does not support PDFs. Please download the PDF to view it: <a href="/files/Other/Rapport_fin_de_stage_Nantes_LISTIC.pdf">Download PDF</a>.</p>
    </embed>
</object>