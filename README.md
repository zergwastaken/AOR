# 🗺️ Area of Responsibility (AOR) Readiness Website

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![Status](https://img.shields.io/badge/status-Active-success.svg)
![Environment](https://img.shields.io/badge/environment-Air_Gapped_Compatible-green.svg)

The **AOR Readiness Website** is a specialized geographic assessment and operational mapping platform designed for Federal, State, and Local response agencies (Military, Police, Fire/EMS). 

In high-stakes environments, hesitation is a liability. This tool was engineered to ensure dispatchers, patrol officers, and watchstanders can instantly identify jurisdictional lines, search and rescue (SAR) zones, and critical sectors through rigorous, rapid-recall testing.

---

## 🎯 Core Features

### 1. Instructor Studio (`make-test.html`)
A fully-featured, browser-based geographic drawing suite. Instructors and Training Officers can:
*   **Draw & Map:** Plot custom geographic zones (Polygons, Rectangles) and visual boundary lines directly onto a live map.
*   **Nest Jurisdictions:** Assign "Child" zones within "Parent" zones (e.g., mapping a specific anchorage inside a larger bay).
*   **Edit & Refine:** Import existing `.json` files to update boundaries or fine-tune specific latitude/longitude coordinates via the Coordinate Plotting tool.
*   **Export:** Instantly generate formatted `.json` files complete with metadata (Author, Category, Description) ready to be dropped into the central repository.

### 2. Custom Evaluation Engine (`take-test.html`)
A randomized, interactive testing environment featuring three distinct difficulty modes:
*   📍 **Locate Mode:** Trainees are given a zone name and must correctly click its geographic location on the map.
*   👁️ **Identify Mode:** A zone is highlighted on the map, and trainees must select its correct name from a multiple-choice list.
*   ⌨️ **Typing Mode:** A zone is highlighted, and trainees must accurately type the zone's name from memory.

### 3. Official AOR Repository (`library.html`)
A centralized, searchable database of standardized geographic evaluations. Trainees can instantly launch tests or enter **Study Mode** (`study.html`) to review a fully labeled map before taking an exam.
