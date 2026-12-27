---
title: "Skin lesion image synthesis"
permalink: /research/medical-image-generation/
order: 4
period: "Feb – May 2025"
context: "DTU Compute"
excerpt: "I fine-tuned Stable Diffusion on 6,000 images and used a classifier to measure how synthetic lesions changed as I varied the text embeddings."
---

How much of a source image can a generative model preserve while changing the visual features associated with a skin lesion? In this group project we used 3,000 images of melanoma and 3,000 images of nevi from ISIC 2019.

## Generating intermediate images

I fine-tuned Stable Diffusion 2.1 using low-rank adaptation (LoRA). I then interpolated between the text embeddings for the two classes, generating a series of images from the same starting point.

## Evaluating the changes

I used a ResNet-18 classifier to track how its predicted class probabilities shifted across each series. We also tested how much fine-tuning on an individual source image helped preserve its details. The best number of fine-tuning steps varied across images.

The series illustrates how the model represents visual differences between classes. It cannot establish how an individual lesion would develop over time.
