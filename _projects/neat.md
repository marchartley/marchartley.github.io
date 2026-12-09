---
title: NEAT networks
collection: projects
permalink: /projects/neat/
order: 10
excerpt: Implementation of the Genetic Algorithm NEAT (NeuroEvolution of Augmented Topologies) with PyTorch layer on top for model optimisation
teaser: /images/projects/neat/neat-2 (small).png
tags: [Python, PyTorch, Neural Networks, NEAT]
---

There is this algorithm I discovered many years ago, in my first years as an IT student, that was my first steps in the field of deep learning. 

I don't really love the "automatic" part of deep learning: try an architecture, train the model on a dataset, look at the metrics, modify the number of hidden layers, try again multiple times until you improve your metrics.

What's worse, is that we use a "loss" to train models, just punishing models that make mistakes, keeping only the top 1 model at the end, etc. I like teaching, and this feels so wrong at so many levels... 

Just to have an intuition on the NEAT algorithm, I'll make a comparison with the classic deep learning methods:
- Classic deep learning: you build an adult with a huge brain full of dumbness. You bring this person to school and he learns all the subjects at once (supposing no _curriculum learning_). This brain is so big, he needs so much time to understand anything. The stimuli of a red pixel captured by an eye has to travel hundreds or thousands of layers that deform, disturb, blur that stimuli before reaching the final decision layer at the far-end of the brain. Consider also that an input must have a right answer (considering _supervised learning_), and if you give a wrong answer, the teacher must be able to say that the right answer is "a bit lower" or "much higher". When seeing the negative score (because it is always negative, it's loss), the person's brain must be able to gradually strengthen or lighten the neural links depending on how bad he answered. When he has seen all subjects, we bring back the person to school and start all over again, until he's smart enough. And that creates a huge smart brain.
- NEAT: You have about a hundred of guys with an extremely simple brain. You bring them to the playground. They play a bit, they have fun, the educators tell them "Well done buddy, that was a good run, time to go home!". Everybody goes home and... well... reproduce. Except, we secretly only allow for the buddies that did the best impression to the educators (they judge how _fit_ they are). And now we have buddies that have the "fittest" brains, and on which biology apply some mutations (grow the brain, shrink it, change a bit the strength of the neural links, etc). And we start again: the newest generation go to the playground, have fun, go back home, reproduce, repeat.

We usually use wordings like "survival of the fittest", "filtering individuals", "the elite", etc. SO yeah, depending on the wording, it's not better than classic deep learning... But I think it can be seem as much more positively when done right!

Anyway, long story short, I like this algorithm that starts from the smallest brain possible and gradually grow it. This means that theoretically, we should obtain the "optimal brain": just large enough to do the job, not smaller, not bigger.

For this, we apply reproduction, mutation and selection on successive generations of brains that are simply acyclic graphs whose nodes are activation functions and edges are connections. In my work, I was intrigued that building the largest Multi-Layer Perceptron network taking "\\(x\\)" as input is not able to learn the operation "\\(x^2\\)" because we usually represent the output of neurons as \\(\sum_{i \in inputs}{w_i * y_i}\\). It will approximate it, but not find the exact operation. So when I built my NEAT method (that does not require backpropagation, does not have any gradient-vanishing problem, etc), I simply added the possibility for a neuron to be defined as \\( y = f(\sum_{i \in inputs}{w_i y_i}) \\) or \\( y= f(\prod_{i \in inputs}{w_i y_i}) \\) with \\(f\\) being any activation function: linear, cos, ReLU, Heaviside step function, square-root, etc... We don't need the activation function to be continuous!

Now the best fitting process should tend to find an optimal brain structure, and slowly improve the weights. Instead, I extended this process by building a PyTorch adapter that will optimise the weights (on GPU if possible) using any optimser proposed by the deep learning library. Well, of course that is possible in the case where we _do_ have a supervised dataset (the teacher knows the right answer and can tell "how wrong" we got).


<figure>
<img src="/images/projects/neat/neat-1.png" />
<img src="/images/projects/neat/neat-2.png" />
<!-- <img src="/images/projects/neat/neat-3.png" /> -->
</figure>

In the first figure we have a pretty simple function to approximate. It is important to know that the size of the network reduces the score of the model, so they try to stay as simple as possible. Thus, the result can probably be the exact formula, or at least the exact sequence of operations with some small errors on the scalar values.

The second figure shows that a dataset that would (probably?) be overfitted by MLP is here simplified to its initial formulation. 
<!-- Please note that \\( -0.9996 cos(x^2 + 0.04) + 0.25 x - 0.08 \sqrt{(0.5 x + 0.35) x + 0.0095} + 0.032064 \approx -cos(x^2 + \varepsilon_1) + 0.25x + \varepsilon_2 \\) with \\(\varepsilon_1 \\) and \\(\varepsilon_2 \\) the error, so it's not that far! -->


<figure>
<img src="/images/projects/neat/neat-4.png" />
<caption>Generation 10</caption>
<img src="/images/projects/neat/neat-5.png" />
<caption>Generation 30</caption>
<img src="/images/projects/neat/neat-6.png" />
<caption>Generation 110</caption>
<img src="/images/projects/neat/neat-7.png" />
<caption>Generation 200</caption>
</figure>

Here ~~we play~~ a NEAT flock plays a boat that has to through all the targets in the map, in a given order. This was largely inpired by a TER (Travaux Encadrés de Recherche) that I assigned to a group of 5 students at Université de Montpellier. They did a really great job, porting it to Unity to make it interactive, replayable, and with a very nice UI all around. Well I didn't take the time for all the nice parts and just reimplemented the main idea. 

The inputs are: position and velocity of the boat, and position of current and future target (for all, x and y components). The output is an acceleration in x and y direction.

In the middle we have the path taken by each of the individuals (best is in bright red, and the target reached are displayed in green). We can see the "spread" of networks by their grey footprints.

On the right, we have the score being simply: score = #targets + remaining time (if finished).

So at generation 10 and 30, we see that the position has a lots of importance on the output. It might have found out that turning in circle works well with a given path. But the dataset changes during training. So I think this is why we see this "linear" function appearing around generation 100, which might compute p.x - target.x and p.y - target.y. 

But why around generation 200 we have a product with sqrt activation function, I do not know. Maybe it was trying to figure out a Pythagorean theorem of some sort (\\(\sqrt{(p.x - t.x)^2 + (p.y - t.y)^2} \\) )? I'll have to take more time on this, at one point. 


[I'll leave the GitHub link here](https://github.com/marchartley/NEAT).

<a href="https://github.com/marchartley/NEAT/"><img src="https://img.shields.io/badge/Go_to_the-repo-blue?logo=github" alt="GitHub tag"></a>