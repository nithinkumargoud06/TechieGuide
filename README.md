# TechieGuide - Your Engineering Roadmap

![TechieGuide Banner](https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=1200&q=80)

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Storage-localStorage-4A90E2?style=for-the-badge" alt="localStorage" />
  <img src="https://img.shields.io/badge/Zero_Setup-Single_File-50E3C2?style=for-the-badge" alt="Single File" />
</p>

**TechieGuide** is an interactive, single-file web application designed to guide engineering students through curated, year-by-year learning roadmaps. Students can choose their engineering branch, track their progress along a visual roadmap, study curated resources, and test their knowledge with built-in quizzes.

---

## Engineering Branches Covered

TechieGuide provides tailored 4-year roadmaps across four major engineering disciplines:

| 💻 Computer Science (CSE) | ⚙️ Mechanical (ME) |
| :---: | :---: |
| ![Computer Science Engineering](https://images.unsplash.com/photo-1517694712202-14dd9538aa97?auto=format&fit=crop&w=500&q=80) | ![Mechanical Engineering](https://images.unsplash.com/photo-1581091226825-a6a2a5aee158?auto=format&fit=crop&w=500&q=80) |
| Programming, Web Dev, DSA, OS, DBMS, AI/ML, Cloud & Cybersecurity | Engineering Drawing, Thermodynamics, Fluid Mechanics, CAD/CAM & Robotics |

| 📡 Electronics & Communication (ECE) | 🏗️ Civil Engineering (CE) |
| :---: | :---: |
| ![Electronics and Communication](https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=500&q=80) | ![Civil Engineering](https://images.unsplash.com/photo-1503387762-592deb58ef4e?auto=format&fit=crop&w=500&q=80) |
| Analog & Digital Circuits, Microprocessors, VLSI, Embedded Systems & IoT | Surveying, Structural Analysis, Geotechnical Engg., RCC Design & STAAD Pro |

---

## Features

* **Interactive SVG Roadmap**: A visual, winding road featuring 5 progressive milestones per year. Milestones dynamically update their status (`Locked`, `Unlocked`, `Completed`) and feature an animated progress marker that moves along the path as you complete tasks.
* **Curated Learning Resources**: Clicking an unlocked milestone opens a checklist of curated external links (e.g., CS50, The Odin Project, GeeksforGeeks, NPTEL, MIT OCW).
* **Interactive Skill Tests**: Every milestone includes a multiple-choice quiz with instant scoring, tailored feedback messages, and confetti celebrations for perfect scores and capstone completions.
* **Local Progress Tracking**: A lightweight login/sign-up modal saves user sessions and individual checklist/milestone progress directly in the browser using `localStorage`.
* **Zero-Setup Architecture**: Built entirely within a single HTML file (`techieGuide.html`) with no build steps or backend server required.

---

## Tech Stack

* **Frontend**: HTML5, CSS3 (Custom Properties, Flexbox, Keyframe Animations), Vanilla JavaScript (ES6+)
* **Graphics**: Inline SVG for the interactive roadmap path and progress indicator
* **Persistence**: Web Storage API (`localStorage`)
* **External Libraries & Assets**:
  * [canvas-confetti](https://github.com/catdad/canvas-confetti) (`v1.9.2` via jsDelivr CDN) for celebration effects
  * [Google Fonts](https://fonts.google.com/specimen/Poppins) (`Poppins`)

---

## Getting Started

Because TechieGuide is a self-contained single-file application, running it locally takes just a few seconds:

1. **Download or Clone** the repository containing `techieGuide.html`.
2. **Open the File**: Double-click `techieGuide.html` or open it directly in any modern web browser (Chrome, Firefox, Edge, Safari).
3. **Start Learning**:
   * Click **Login / Sign Up** in the top-right corner and enter a username and password to enable progress tracking.
   * Select your **Engineering Branch** and **Academic Year**.
   * Click the first unlocked milestone on the roadmap, check off resources as you complete them, take the skill test, and click **Mark Skill as Complete** to unlock the next phase.

---

## Project Structure

```
.
├── techieGuide.html   # Complete application (HTML, CSS, JS, and roadmap/quiz data)
└── README.md          # Project documentation
```

### Data Architecture

All branch definitions, learning phases, resource links, and quiz questions are stored inside the `roadmapData` JavaScript object within `techieGuide.html`. Adding new branches, resources, or quiz questions only requires updating this object.

---

## Notes & Future Enhancements

* **Client-Side Auth**: The current login system uses `localStorage` for local progress persistence and is not intended for production security.
* **Resource Expansion**: While CSE and ME roadmaps include curated external links, ECE and CE phases currently have empty resource arrays ready to be populated.
* **Potential Upgrades**:
  * Backend integration (e.g., Firebase or Node.js/MongoDB) for cross-device progress syncing.
  * Passing score requirements on quizzes before unlocking the next milestone.
  * Dark/Light mode toggle.

## License

Copyright © 2025 TechieGuide. All rights reserved.
