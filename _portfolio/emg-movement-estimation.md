---
title: "Hand movement estimation from EMG"
permalink: /research/emg-movement-estimation/
order: 5
period: "Nov – Dec 2024"
context: "EPFL · Microengineering exchange"
excerpt: "I tested how well a gesture classifier trained on muscle activity worked for a new person and estimated five joint angles from a separate set of recordings."
---

A gesture classifier can learn patterns specific to the person wearing the sensors. During my exchange at EPFL, I worked on two ways to infer hand movement from surface electromyography (EMG).

## Recognizing gestures across people

I extracted seven types of features from NinaPro Database 1, including signal power, waveform length and changes in slope. Our gradient boosting classifier reached 83.33% test accuracy in a single-participant experiment.

We then trained on 26 participants and tested on the remaining person, repeating this for all 27 participants. Mean accuracy was **32.65%** on unseen participants. This gap showed how much the evaluation depended on who wore the sensors. Differences in electrode placement and individual movement patterns could both contribute.

## Estimating joint angles

For a separate task, I used three recordings from one participant in NinaPro Database 8. I extracted features from sliding windows and trained a regression model for each of five hand joint angles. This let us examine how the predicted movements tracked the recorded angles over time.

[Explore the project notebooks on GitHub](https://github.com/YuanshengZhou309/NSSP_Project2)
