# Pink Cloak Effect (OpenCV)

Displays a live webcam feed with a color-based "cloak" effect and shows the author name below the video.

## Overview
This project creates an "invisibility cloak" visual effect using your webcam. It captures a reference background frame and then continuously replaces pixels that match a target color range with the background, making that color appear transparent. The output window also displays the author name at the bottom in blue: "MEJRI NEDER".

## How it works
1. The webcam initializes and a short delay allows the scene to stabilize.
2. A single background frame is captured (the reference).
3. Each new frame is converted to HSV color space.
4. A mask is created for pixels within a chosen HSV color range (the cloak color).
5. Pixels that match the mask are taken from the background frame; all others come from the live frame.
6. The two parts are blended and displayed in real time, with your name drawn at the bottom.

## Features
- Real-time color-based background compositing ("cloak" effect)
- Adjustable HSV color range for different cloak colors
- Simple smoothing and dilation to reduce noise and improve mask quality
- Footer text overlay with the author's name

## Requirements
- Python 3.8+
- opencv-python
- numpy

## Setup
```bash
pip install opencv-python numpy
```

## Run
```bash
python clock.py
```
- Window title: "Pink Cloak Effect"
- Quit: press `q`

## Customize
- Change cloak color: update `lower_hsv` and `upper_hsv` in `clock.py` to match your target color in HSV space.
- Tweak mask quality: adjust blur size, dilation kernel, or iterations for cleaner edges.
- Footer text: change the `text`, `color`, `scale`, or `thickness` used in `cv2.putText`.
- Camera index: change `cv2.VideoCapture(0)` to another index if you have multiple cameras.

## Notes
- Color range for the cloak is defined in HSV in `clock.py`.
- The blue footer text shows: "MEJRI NEDER".
