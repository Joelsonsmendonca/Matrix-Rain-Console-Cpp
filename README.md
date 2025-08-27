# Matrix Rain in C++ Console

A classic "Matrix Digital Rain" effect recreated from scratch in C++ for the Windows Console. This project was developed as a personal exercise to practice C++ fundamentals and explore direct console manipulation using the Windows API. 

![Animation](https://github.com/user-attachments/assets/db350127-d96c-48e4-b1e0-ae53a9adb4fb)

## About The Project

The goal of this project was to replicate the iconic digital rain effect from *The Matrix* films. Instead of using a high-level graphics library like SFML or OpenGL, the challenge was to create a smooth, flicker-free animation directly within the standard Windows command prompt.

This involved managing the state of multiple independent "rain streams" and using low-level functions to control the cursor position and text attributes for each character drawn on the screen.

## Features

* **Multiple Independent Streams:** Manages 80+ rain streams simultaneously, each with its own randomized position, length, and falling speed.
* **Dynamic Character Glitching:** The characters within each stream's tail are updated every frame to create the signature "glitching" visual.
* **Color Gradient Effect:** The tail of each stream has a color gradient, with a bright white leading character, followed by a light green trail that fades to dark green, mimicking the original effect.
* **Direct Console API Manipulation:** Uses the Windows API (`windows.h`) for precise, low-level control over the console buffer. Key functions used include `SetConsoleCursorPosition` and `SetConsoleTextAttribute`.
* **Flicker-Free Animation:** Achieves a smooth animation by only redrawing the necessary characters each frame and erasing the tail's end, rather than clearing the entire screen with `system("cls")`.
* **Modern C++ Practices:** Utilizes C++11's `<random>` library for high-quality pseudo-random number generation and `std::vector` for dynamic state management.

## Getting Started

This project was built on Windows and relies on the Windows API for console control.

### Prerequisites

* A C++ compiler (e.g., MSVC included with Visual Studio).
* Windows Operating System.

### Building

1.  Clone this repository to your local machine.
2.  Open the source files in a C++ IDE like Visual Studio.
3.  Compile and run `main.cpp`.

## Acknowledgments
* Inspired by the iconic digital rain effect from *The Matrix* films.
