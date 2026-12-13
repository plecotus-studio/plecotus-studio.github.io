---
layout: single
permalink: /hardware/
title: false
---

## Hardware

**Note:** Work in progress...

### The 2026/2027 winter season

During this first winter we are using one Raspberry Pi minicomputer with two infrared cameras.

One camera is a small USB camera that automatically switch between daylight color mode and
infrared monochrome mode. That one is running all the time and we use it to check where there are
something that is moving, even without producing sound.
Useful also for monitoring insects.

Then there is a second monochrome global shutter camera that is specially designed to work
with the Raspberry Pi computer.
That camera is set to 1/500 seconds of exposure time for each image in the video stream.
That makes it possible to freeze the movements of a flying bat.

And then we also have the ultrasonic system that detects and records sound.
In this case the sensitivity is set to trigger on low-intensity calls.
The second camera is triggered from this system when sound is detected.
Both the sound system and the second camera have pre-capture buffers that means that
they capture whats happening before the triggering event occurs.

### The 2027 summer season

[TODO: Add more...]