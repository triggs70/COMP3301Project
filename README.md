<h1 align="center">
   COMP3301 Project - Human Pose Pixel Art Generation
</h1>
<h3 align="center">
  Group Project for Tyler Riggs and Aiden Maher
</h3>
<br> 
<img width="1327" height="802" alt="image" src="https://github.com/user-attachments/assets/6a8a67c3-0526-4131-8948-982f8a70d024" />


## Overview
This is a browser based app that converts human body landmarks/movements into a real time pixel art character using MediaPipe pose landmarkers and a webcam input.

## Requirements
- VSCode, with live server extension
- Webcam
- Internet connection (MediaPipe)/ browser to run app

## Running The App
- Download this repo
- Open project folder in VSCode
- Install live server extension
- Find `index.html` -> right click -> "Open with live server"
- Allow webcam on browser when prompted
- Position yourself in front of webcam, move around to see pixel art character mimic you
- If webcam is unavailable, you will automatically enter demo mode, where a mock pixel art character will be simulated

## App Controls
- Pause Button: Pauses Pixel character
- Resume Button: Resumes Pixel character
- Start FPS Test Button: Runs a 30 second test and displays average rendering fps over that span

## Structure
| File | Description |
| --- | --- |
| `index.html` | Main webpage structure/interface |
| `css/style.css` | Styling and layout for html elements |
| `javascript/main.js` | App initialization, rendering loop, testing, controls and demo mode |
| `javascript/pose-detection.js` | Webcam initialization and MediaPipe landmark detection |
| `javascript/coord-map.js` | Coordinate mapping to 32x32 pixel canvas |
| `javascript/pixel-render.js` | Pixel Character construction/Line Drawing Algorithm |
