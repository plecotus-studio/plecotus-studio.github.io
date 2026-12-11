---
layout: single
permalink: /project/
title: false
---

## Project

**Note:** Work in progress...

This is not a real project, as we have no external client and no external funding.
However, it is useful to use the project format to describe why we are doing
this and what we plan to do.
(Some funding should be nice for direct expenses, such as subscriptions for
4G SIM cards as well as fuel for traveling to and from the locations.
We are looking into whether it is possible to make it happen...)

### Background

Jarmo and I met at Valsörarna in September 2026. We were both working as volunteers at
[Valsörarna Biological Station](https://www.oa.fi/valsorarna/) as part of the
[KvarkenBats project](https://www.oa.fi/projekt/kvarkenbats/).
Valsörarna is a small archipelago located between Umeå in Sweden and Vasa in Finland,
at 63.4 degrees north latitude.
Jarmo worked primarily with the bats, while I experimented with my own custom-built
monitoring systems for ultrasound and infrared video.

Jarmo invited me to visit his study sites in southern Finland during the summer season of 2027.
I couldn’t wait, so I visited him in early November 2026 instead.
My car was packed with test equipment, and together we put together
a small kit to begin testing the concept during the 2026/2027 winter season.

Since the test system has worked better than expected we have great plans for the next 2027 summer season.

We are also trying to invite other people to formulate questions than maybe can be answered
when collecting PAVM (passive acoustic and visual monitoring) data, as well as helping us to dig
deeper into the sound and video files that we are collecting.

### Main goal

The main goal is simple: **We want to learn more about bats.**

### Secondary goal

This is: **We want to develop and test tools that makes it possible for others to do the same.**

This goal includes not only the data capture part. It also includes post processing and tools
to be used when sharing multimodal data as [FAIR data](https://en.wikipedia.org/wiki/FAIR_data).

### Planning - hardware

During this first winter we are using one Raspberry Pi minicomputer with two infrared cameras
and one Pettersson u384 ultrasonic microphone connected.

In Mars 2027 the plan is to setup the system to monitor one summer colony.

We will also check if it is possible to set up a live stream that can be shared to a
public audience.

Then we need a mobile setup for single night monitoring events where power is not available.

### Planning - software

The system for audio is stable and only minor adjustments is needed.

The system for video works well at the moment, but it is still under development.

The post processing system works for this kind of video files, but it is also under development.

To share multimodal data the **Camtrap Data Package format version 2** is probably the best alternative.
Version 1 can be used for videos, but version 2, that also includes audio, is under development.
The good thing here is that we can provide them with test data during their development and ensure
that the final data package format suits our need when i comes to monitoring data for bats.

A systematic way to handle metadata as early as possible in the processing pipeline,
and make it compatible with the Camtrap DP format must be developed.

### Planning - results

The best way to share data is probably by storing the data at [Zenodo](https://zenodo.org), or something similar,
and then publish metadata to [GBIF](https://www.gbif.org) by using the Camtrap DP format.

Then we also need a way to share data when working with it before it can be published,
as described above.
Not all data will reach the quality level that makes it a candidate to be published and we
need a solution for collaboration on that kind of data too.
