# Urvi-Upadhyay — Academic & Consultancy Portfolio

A static, dual-track portfolio website for **Urvi-Upadhyay** (Civil Engineering Educator, Researcher & Founder of Paramarsh Consultancy), hosted via **GitHub Pages** directly from the `urvibhatt2-dev/Urvi-Upadhyay` repository.

Live site: <https://urvibhatt2-dev.github.io/Urvi-Upadhyay/>

## Overview

This website presents two core profiles without requiring a new repository or build tools:

* **Academic & Teaching Track (`teaching.html`)** — 11+ years of Diploma, UG, and PG teaching experience at Parul University, education, core subjects, laboratory leadership, software/technical tools (AutoCAD, Revit MEP, Primavera P6, BIM-360, GIS, Python), FDPs, MOOC, and CEP courses.

* **Research & Textbooks (`research.html`)** — Authored textbooks with cover previews, funded R&D and AICTE grants, and Scopus/WoS/peer-reviewed publications with clickable DOI links.

* **Consultancy & Industry Track (`consultancy.html`)** — Paramarsh Consultancy and prior industry work organized by category, including **Residential**, **Industrial & Statutory Approvals**, and **Commercial & Environmental** projects.

All dynamic content is managed from a single data file: `assets/data/profile.json`.

## Authored Textbooks

| Book Cover | Details |
| :--- | :--- |
| <img src="assets/img/books/Public%20health%20Engineering.jpg" alt="Public Health Engineering" width="120"> | **Public Health Engineering: water and waste water management**<br>Authors: Vandana Pandya, Urvi-Upadhyay<br>Publisher: LAP LAMBERT Academic Publishing<br>Date: Sep 2025 |
| <img src="assets/img/books/Estimation%20costing.JPG" alt="Estimation, Costing & Valuation in Construction" width="120"> | **Estimation, Costing & Valuation in Construction**<br>Subtitle: *A Practical Approach to Project Planning and Financial Assessment*<br>Authors: Prof. Dr. Ruchi Pankaj Shrivastava, Asst. Prof. Rina Chokshi, Asst. Prof. Urvi-Upadhyay<br>Date: Oct 2025 |
| <img src="assets/img/books/Fundamental%20of%20Transportation%20enGineering.JPG" alt="Fundamental of Transportation Engineering" width="120"> | **Fundamental of Transportation Engineering** *(For Diploma Students)*<br>Author: Urvi-Upadhyay<br>ISBN: 979-888546503-8<br>Price: Rs. 185.00<br>Date: Dec 2022 |

## Repository Structure

```text
Urvi-Upadhyay/
├── index.html
├── teaching.html
├── research.html
├── consultancy.html
├── README.md
├── .nojekyll
└── assets/
    ├── css/styles.css
    ├── js/main.js
    ├── data/profile.json
    ├── docs/Urvi_Upadhyay_CV.pdf
    └── img/
        ├── photo.jfif
        └── books/
            ├── Public health Engineering.jpg
            ├── Estimation costing.JPG
            └── Fundamental of Transportation enGineering.JPG
```

## Updating Content

* **Profile Photo:** Replace `assets/img/photo.jfif` with a new image of the same name.
* **Books & DOIs:** Edit `assets/data/profile.json` and replace `"PASTE_DOI_HERE"` with the actual `https://doi.org/...` URLs.
* **Consultancy Categories:** Add or update categories (`Residential`, `Industrial & Statutory Approvals`, `Commercial & Environmental`) directly inside `assets/data/profile.json`.

## Deployment

1. Push or upload your changes to the `main` branch of `urvibhatt2-dev/Urvi-Upadhyay`.
2. Ensure **Settings → Pages → Build and deployment → Source** is set to **Deploy from a branch** (`main` / `/ (root)`).
3. Keep the empty `.nojekyll` file in the root directory so GitHub Pages serves `assets/` and JSON files directly.