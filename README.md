# GG Training

A minimalist, modern web-based trainer designed to help GeoGuessr players memorize country flags, country-code top-level domains (ccTLDs), and essential Street View identification metas.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## Live Demo

Play directly in your browser via GitHub Pages:  
👉 **[https://akbot0530.github.io/geoguessr-training/](https://akbot0530.github.io/geoguessr-training/)**

## Overview

**GG Training** focuses exclusively on countries and territories with official Google Street View coverage (~116 regions). Instead of purely random multiple-choice options, it pairs visually similar flags and confusing domain extensions together so you can build fast, reliable pattern recognition under time pressure.

## Features

- **Two Dedicated Training Courses**
  - **Flag Course (国旗コース):** High-resolution SVG flags paired with smart lookalike distractors (e.g., Indonesia vs. Monaco, Romania vs. Chad, Latvia vs. Austria).
  - **Domain Course (ドメインコース):** Clean ccTLD recognition drills (e.g., `.ee`, `.za`, `.si` vs. `.sk`, `.ch` vs. `.cl`) styled in monospace typography.
- **GeoGuessr Field Intel:** Every answer reveals tactical Street View tips—including region, ccTLD, driving side (Left/Right), bollards, license plates, and Google car meta.
- **Flexible Study Modes**
  - **10-Sprint:** Quick 10-question scored sessions.
  - **Endless:** Continuous practice with streak tracking.
  - **Review Missed:** Automatically saves incorrect answers to `localStorage` per course so you can drill weak spots.
- **Region Filtering:** Focus on specific continents/sectors or train across the entire world.
- **Bilingual & Theme Support:** Instant switching between **English / 日本語** labels and **Light / Dark** frosted-glass themes.
- **Keyboard-First Controls:**
  - `1` – `4`: Select answer choice
  - `Space` / `Enter`: Advance to the next question
  - `R`: Restart current session
  - `Esc`: Return to the main course menu

## Getting Started

Because **GG Training** is built with zero external build dependencies, you can run it locally or host it on any static web server.

### Run Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/akbot0530/geoguessr-training.git](https://github.com/akbot0530/geoguessr-training.git)
   cd geoguessr-training