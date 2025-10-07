# Axolome - Futuristic Electronic Music Artist Website

![Axolome Website](https://placehold.co/1200x600/0a041a/ff00ff?text=Axolome+Project)

This repository contains the source code for the official website of **Axolome**, an electronic music project inspired by the fusion of Techno, Trance, Synthwave, and Nahuatl mythology. This template is designed to be a fully-featured, visually immersive, and easily customizable single-page website for musicians and creative projects.

The project is built with a "batteries-included" approach, providing all the necessary sections and features an artist needs to showcase their work, connect with fans, and manage their professional presence online.

## Core Philosophy

The design is rooted in a retro-futuristic, "cyber-Aztec" aesthetic, combining neon glows, scanline overlays, and modern typography to create a unique atmosphere that complements the musical project's identity.

## Features

-   **Futuristic UI/UX:** A unique, immersive design with a scanline overlay, neon glow effects, and animated transitions.
-   **Loading Animation:** A smooth, fade-in-place intro animation that sets the mood.
-   **Fully Responsive:** A mobile-first design that looks great on all devices, from phones to desktops.
-   **Music Player:** A persistent, site-wide audio player at the bottom with track artwork, playback controls, and a progress bar.
-   **Immersive Artwork Viewer:** An interactive feature where hovering over the music player for 5 seconds reveals a large, full-screen view of the track's artwork with its own playback controls.
-   **Multi-Carousel System:**
    -   Separate, dedicated carousels for photos and videos.
    -   Intelligent integration: The music player automatically pauses when a video is played.
-   **Dynamic Content Sections:** All content is organized into clear, scrollable sections managed by a single navigation bar.
    -   **Axolome:** A detailed "About" section explaining the project's lore.
    -   **Photos & Videos:** Showcases visual media.
    -   **News & Tour:** A styled list for upcoming shows and project news.
    -   **Booking:** A placeholder for contact and professional inquiries.
    -   **Team:** A multi-column layout to feature individual project members with their own bios, social links, and mini-carousels.
    -   **Store:** A responsive grid layout for merchandise with placeholder content.
-   **Easy to Customize:** Built with standard HTML, CSS, and JavaScript (with jQuery). All customizable content (tracklists, images, videos, tour dates) is clearly marked in the source files.

## Tech Stack

-   **HTML5**
-   **CSS3** (with CSS Variables for easy theme customization)
-   **JavaScript (ES6)**
-   **jQuery** (for simplified DOM manipulation and events)
-   **Bootstrap 5** (for the grid system and carousel components)
-   **Google Fonts** (Orbitron & Rajdhani)
-   **Font Awesome** (for icons)

## Getting Started

This project is static and has no backend dependencies. You can run it directly in your browser.

### Prerequisites

You will need a local web server to properly view the site and avoid browser security errors (`CORS`, `origin null` issues) related to the YouTube IFrame API. The easiest way is using the **Live Server** extension in Visual Studio Code.

### Installation & Setup

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/your-username/axolome-website.git
    ```
2.  **Navigate to the project directory:**
    ```sh
    cd axolome-website
    ```
3.  **Run with a local server:**
    -   If you have VS Code with the "Live Server" extension, simply right-click the `index.html` file and select "Open with Live Server".
    -   Alternatively, you can use Python's built-in server:
        ```sh
        # For Python 3
        python -m http.server
        ```
    -   Or with Node.js (install `serve` first with `npm i -g serve`):
        ```sh
        serve .
        ```
4.  Open your browser and navigate to the local address provided (e.g., `http://localhost:8000`).

## How to Customize

All user-configurable content is located in `index.html` and `js/script.js`.

1.  **Music, Images, & Videos (`js/script.js`):**
    -   Open `js/script.js` and modify the `imageFiles`, `videoData`, and `musicTracks` arrays at the top of the file.
    -   Place your corresponding media files in the `photos/`, `music/`, and `img/artwork/` folders.
2.  **Text Content (`index.html`):**
    -   Edit the text directly within the `<section>` elements (e.g., `#axolome-section`, `#news-tour-section`, etc.).
3.  **Styling (`css/style.css`):**
    -   To change the core colors, simply edit the CSS variables at the top of `css/style.css` (e.g., `--primary-glow`, `--secondary-glow`).

## How to Collaborate

Contributions are welcome! This project is open-source and intended to be a useful template for other artists.

If you'd like to contribute, please follow these steps:

1.  **Fork the repository** on GitHub.
2.  **Create a new branch** for your feature or bug fix:
    ```sh
    git checkout -b feature/my-awesome-feature
    ```
3.  **Make your changes** and commit them with a clear, descriptive message.
4.  **Push your branch** to your fork:
    ```sh
    git push origin feature/my-awesome-feature
    ```
5.  **Submit a pull request** from your fork to the main repository, detailing the changes you've made.

We are looking for improvements in:
-   Accessibility enhancements.
-   Performance optimizations.
-   Adding support for other video platforms (Rumble, Odysee) if they provide a JS API.
-   New creative sections or features that could benefit artists.

## License

This project is released under **The Unlicense**. This means it is dedicated to the public domain. You are free to copy, modify, publish, use, compile, sell, or distribute this software for any purpose, commercial or non-commercial, and by any means.

For more information, please see the `LICENSE` file.