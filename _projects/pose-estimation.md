---
title: Pose Estimation
collection: projects
permalink: /projects/pose-estimation-project/
order: 2
excerpt: A project for teaching an intuition for ML. The case of body pose estimation.
tags: [OpenPose, mediapipe, YOLO, Deep learning, OpenCV, biomechanics]
teaser: /images/projects/PoseEstimation/example-results.png
---

I ran a course about interactive application to Polytech Montpellier. I tried to teach the basics of machine learning and suggest them to use it in one of their projects. I gave a little head up to students to use a webcam and track objects and skeletons using YOLO, mediapipe and OpenPose. It is really not 60FPS (on CPU), but I added a small tracker for hand, face, body and objets interpolation. And of course, there is an AruCo detection system (which was an important feature of [my M2 internship's project]({{'/projects/mesure_activite_humaine/' | relativeUrl }}) and thus also [my first academic paper]({{ '/publication/A-low-cost-machine-learning-process-for-gait-measurement-using-biomechanical-sensors' | relativeURL }})), but students really didn't even care, because they were clearly more hyped by the full-body detection.

Maybe it can be fun to have a look at it.


<figure>
  <img src="{{ '/images/projects/PoseEstimation/example-results.png' | relative_url }}" alt="Example of PoseEstimation." style="width: 50%;">
  <figcaption>Running the PoseEstimation with a webcam, which runs by default OpenPose and YOLO.</figcaption>
</figure>

[I'll leave the GitHub link here](https://github.com/marchartley/PoseEstimation).

<a href="https://github.com/marchartley/PoseEstimation/"><img src="https://img.shields.io/badge/Go_to_the-repo-blue?logo=github" alt="GitHub tag"></a>