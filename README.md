# 📡 Foundation Lab V4

### UK Amateur Radio — Adaptive Learning & Exam Simulator

![Version](https://img.shields.io/badge/version-4.0-14b8a6)
![HTML5](https://img.shields.io/badge/HTML5-CSS3%20%26%20JavaScript-orange)
![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![Platform](https://img.shields.io/badge/platform-cross--platform-blue)

## Overview

Foundation Lab is a free, lightweight, browser-based learning application designed to help aspiring radio amateurs prepare for the UK Foundation Licence examination.

Unlike traditional study methods, Foundation Lab focuses on active learning, practical questions, immediate feedback and learning from mistakes.

The application runs entirely within a single HTML file of approximately 96 KB, without external dependencies, installation or a backend server.

## Features

- 300 practice questions and exercise variations.
- Eight amateur radio knowledge categories.
- Adaptive learning based on individual performance.
- Detailed explanations for correct and incorrect answers.
- Timed examination simulations.
- Dedicated mistake review.
- Topic-specific practice sessions.
- Performance statistics and progress tracking.
- Automatic local progress saving.
- JSON progress export and import.
- Dark and light themes.
- Responsive, cross-platform interface.
- Full offline functionality.

## Training Modes

### 🧠 Adaptive Learning

Focuses on weaker subjects, previously incorrect answers and new questions. Immediate feedback helps users understand the principles behind each answer.

### ⏱️ Exam Simulation

Simulates the Foundation examination format:

- 26 multiple-choice questions.
- 60-minute time limit.
- Passing score of 19 out of 26.
- Results and explanations provided after completion.

### 🔄 Review Mistakes

Revisit previously incorrect answers to reinforce knowledge and improve retention.

### 📚 Topic Practice

Focus on individual subjects without completing a full examination.

## Knowledge Categories

| Category | Topics |
|---|---|
| Licensing | UK amateur radio regulations and licence conditions |
| Technical Theory | Electricity, components and calculations |
| Radio | Transmitters, receivers and modulation |
| Antennas | Wavelength, impedance, feeders and SWR |
| Propagation | Radio wave behaviour and frequency characteristics |
| Operating | Callsigns, repeaters and operating procedures |
| EMC | Electromagnetic compatibility and interference |
| Safety | Electrical and RF safety |

## Learning Philosophy

The application was developed around a simple principle:

**Learn by answering, understand by making mistakes, and improve through repetition.**

Rather than requiring learners to study extensive theoretical material before attempting questions, Foundation Lab encourages practical engagement from the beginning.

The objective is not simply to memorise correct answers, but to understand the underlying concepts and identify gaps in knowledge.

## Getting Started

### Online

Open the application through the project's GitHub Pages website.

### Offline

1. Download `index.html` from this repository.
2. Open the file in a modern web browser.
3. Select a training mode and start learning.

No installation, account or internet connection is required for offline use.

## Progress and Privacy

All learning progress is stored locally in your browser using LocalStorage.

- No user account required.
- No central database.
- No external analytics or tracking.
- No personal learning data transmitted to a server by the application.

Use **Export Progress** to create a JSON backup of your learning history.

Use **Import Progress** to restore your progress or transfer it between compatible installations.

Exporting your progress is recommended before clearing browser data or switching devices.

## Technical Architecture

Foundation Lab is intentionally built using lightweight web technologies.

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Interface design and responsive layout |
| Vanilla JavaScript | Learning engine and application logic |
| LocalStorage | Persistent learning progress |
| JSON | Question data and progress backups |
| SVG | Visual elements and diagrams |

The entire application is contained within a single HTML file.

No frameworks. No external libraries. No unnecessary complexity.

## Roadmap

Potential future improvements include:

- Expanded question bank.
- More detailed RF and antenna illustrations.
- Additional practical scenarios.
- Improved adaptive learning algorithms.
- Spaced repetition.
- Enhanced performance analytics.
- Intermediate Licence training.
- Progressive Web App support.

## Disclaimer

Foundation Lab is an independent educational project and is not affiliated with, endorsed by or certified by the Radio Society of Great Britain (RSGB) or Ofcom.

The questions are independently generated practice materials and are not taken from the confidential official examination question bank. The question bank includes variations of numerical exercises.

Although the application aims to support Foundation Licence preparation, its content has not been independently certified or comprehensively verified against every current licence condition.

Users should consult the official RSGB syllabus, mock examinations and current Ofcom licence documentation before taking the examination.

## Official Resources

- [Radio Society of Great Britain](https://rsgb.org/)
- [RSGB Mock Examinations](https://rsgb.org/main/clubs-training/training-resources/mock-exams/)
- [Ofcom](https://www.ofcom.org.uk/)

## Feedback and Contributions

Suggestions, corrections and feature requests are welcome through GitHub Issues.

If you identify an incorrect answer, outdated regulation or ambiguous question, please report it so the learning material can be improved.

---

**Foundation Lab — Learn smarter. Understand radio. Get licensed.**

Built with simplicity, curiosity and practical learning in mind.
