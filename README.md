readme_content = """# World Jersey Cattle Bureau Website — Readme & Architecture Guide

Welcome to the documentation for the **World Jersey Cattle Bureau (WJCB)** single-page website framework. This document outlines the static site map architecture, explains how components are linked, and serves as a step-by-step developer guide for adding, modifying, or managing text content, metrics, style parameters, and functional sections.

---

## 1. System & Architecture Overview

The system architecture is a highly optimized, fully responsive single-page application built using native web technologies (**HTML5**, **CSS3 Custom Properties**, and **Vanilla JavaScript**). 

### Essential Tech Stack Specs
* **Fonts**: Loaded via Google Fonts API using the `Cormorant Garamond` serif family for elegant structural typography/headings and `Jost` sans-serif for clean, geometric body elements.
* **Style Framework**: Encapsulated inside a single, unified `<style>` tag leveraging localized functional CSS variables (`:root`) to allow swift globally synchronized branding updates.
* **Routing Engine**: Driven by custom event actions hooked directly to inline JavaScript parameters (`onclick="showPage('page_id')"`). Section rendering toggles visibility properties smoothly via dynamic class binding (`.page.active`).

---

## 2. Comprehensive Site Map & Functional DOM Sections

The system maps out all pages into distinct `id`-addressed layout containers (`<div id="page-[id]" class="page">`). Below is the hierarchy and functional breakdown of every section available in the architecture:

* **Main Directory & Institutional Context**
    * `home` (Home): The global landing zone. Includes the main full-bleed image hero block (`.hero`), direct call-to-actions, high-impact numerical performance metrics panels, a truncated preview of latest publications/announcements, and immediate dynamic event registration cards.
    * `about` (About Us): Deep-dive documentation on the historical context, legal status, geographic scope, and organizational quick-facts panel. Features a specialized grid highlighting structural core values (Sustainability, Science, Collaboration, Education).
    * `vision` (Purpose & Vision): Core positioning workspace. Separates structural declarations into independent, prominent visual status boards for the *Purpose*, *Vision*, and *Mission* statements. Contains an interactive accordioned framework detailing tactical macro-objectives.
    * `history` (Our History): An asymmetric, linear, drop-shadow gradient timeline grid layout mapping the operational evolution of the breed from its 18th-century island isolation to modern cross-border multi-nation initiatives.
    * `governance` (Governance): Structural map of global leadership. Incorporates modular portrait components (`.person-card`) for administrative officers coupled with structured operational tabular matrix data mapping expiration loops for elected terms.
* **The Jersey Breed Attributes Workspace**
    * `breed` (Breed Profile): Explains physical specifications, physiological output ratios, and premium market advantages. Integrates progress bar indicator bars mapping structural fat, protein, and feeding efficiency metrics.
    * `genetics` (Genetics & Science): A highly visible engineering interface documenting international semen exchange channels, climate-smart genetic adjustments, and participant indices for reference animal groups.
    * `sustainability` (Sustainability): Environmental optimization interface layout. Features specific quantitative documentation regarding lower methane footprints, reduced deep-soil water usage, and high land-use efficiency ratios.
    * `nutrition` (Nutrition & Milk): Highlights compositional metrics (such as the premium A2A2 beta-casein variant percentages) paired with graphic text components describing health and processing benefits.
    * `research` (Research Hub): A dedicated catalog of scientific white papers, literature reviews, and peer-reviewed reference points distributed inside a clean, high-efficiency icon card list structure.
* **Global Membership Framework**
    * `membership` (Member Nations): Continental directory grids classifying member countries via geographical distribution badges.
    * `join` (Become a Member): Structural application pipeline split into a list of programmatic member criteria and an interactive, clean data collection input form.
    * `directory` (Member Directory): A centralized structural matrix indexing primary institutional registries, specific digital points of entry, and administrative clearance states.
* **Programmes & Development Channels**
    * `youth` (Youth Development): Structural entry gate for international evaluation tournaments, global student exchange slots, and operational scholarship application pipelines.
    * `advocacy` (Advocacy): Tracks strategic priorities within global platforms (such as the FAO and IDF) focusing on agricultural trade policies and livestock welfare compliance.
    * `awards` (Awards & Recognition): Visual framework recognizing excellence among active breeders, publishing scientists, and legacy lifetime contributors.
    * `shows` (Shows & Events): Centralized agenda scheduling system highlighting international summits, farm tours, and judging windows through clear typography badges and direct action parameters.
* **Resources & Public Channels**
    * `news` (News & Media): Chronologically items containing categorical taxonomy markers, excerpts, press-contact access parameters, and digital newsletter entry lines.
    * `publications` (Publications): An optimized layout matrix serving as a public library for structural reference papers, legal standards, and downloadable metrics packages.
    * `gallery` (Photo Gallery): An fully adaptive, responsive multi-column layout engine housing structural image assets.
    * `data` (Statistics & Data): A data workspace tracking live animal metrics, operational trends, and international cow-population growth vectors.
    * `contact` (Contact Us): Direct communication layout combining structured corporate address indexes, telecommunication protocols, a contact submission form, and map canvas overlays.

---

## 3. Developer Implementation Guide: How to Make Updates

### A. Updating the Global Style Framework (Theme & Colors)
The entire visual language of the workspace is parameterized at the apex of the file inside the CSS `:root` selector. Changing a color hex code in this location automatically recompiles all downstream elements across all pages.
