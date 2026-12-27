---
title: "In-ear acoustic identification"
permalink: /research/acoustic-authentication/
order: 1
period: "Oct 2025 – Mar 2026"
context: "MSc thesis · DTU"
featured: true
diagram: "/assets/identification.svg"
diagram_alt: "Closed-set identification accuracy at 1, 3, 5 and 7 seconds. Using both ears outperformed using one at every duration."
summary: "On five-second clips from 50 listeners, combining both ears raised closed-set identification accuracy from 98.22% to 99.80%."
excerpt: "I compared single-ear and two-ear recordings from 50 listeners, then tested how the system responded to replayed audio."
---

When you listen to music through earbuds, the shape of your ear canal affects the sound that reaches the microphone inside each earbud. My thesis investigated how much a second ear adds when identifying a listener from that sound.

## Comparing one ear with two

I collected 48 kHz recordings from 50 participants using OpenEarable 2.0. I extracted mel-frequency cepstral coefficients (MFCCs) from each ear and trained a support vector machine (SVM) on one-second clips. For the two-ear model, I combined the left and right feature vectors.

I kept entire recording trials together when splitting the data. This prevented overlapping clips from the same trial from appearing in both training and testing.

## Identification results

The classifier chose among the 50 enrolled listeners. With five seconds of audio, combining both ears improved accuracy by **1.58 percentage points**. The largest gain came on the shortest clips.

<table>
  <caption>Closed-set SVM accuracy by test clip length</caption>
  <thead><tr><th scope="col">Clip length</th><th scope="col">One ear</th><th scope="col">Both ears</th></tr></thead>
  <tbody>
    <tr><th scope="row">1 second</th><td>94.58%</td><td>99.15%</td></tr>
    <tr><th scope="row">3 seconds</th><td>98.42%</td><td>99.64%</td></tr>
    <tr><th scope="row">5 seconds</th><td>98.22%</td><td>99.80%</td></tr>
    <tr><th scope="row">7 seconds</th><td>98.10%</td><td>99.69%</td></tr>
  </tbody>
</table>

## What happens during replay?

I ran a separate experiment to see whether playing back an earlier recording could fool the system. The outcome depended on how closely the playback reproduced the acoustic conditions of the original recording. Identification accuracy alone could not tell me how well the system would resist replay.
