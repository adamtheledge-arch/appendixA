# Appendix A — Python Source Code

## Overview

A professionally formatted, self-contained HTML document containing all 24 Python scripts from the EV Charging Project dissertation. The document is fully offline-capable with embedded styling, syntax highlighting, and interactive features.

**Location:** `appendix_code.html`  
**Size:** 513.7 KB  
**Format:** Valid HTML5  
**Scripts Included:** 24  
**Lines of Code:** 12,408

---

## Features

### Layout & Navigation
- **Fixed Left Sidebar** (250px wide) — Always visible table of contents
- **Scrollable Main Content** — Full-width code viewing area
- **Chapter Organization** — Scripts grouped by dissertation chapter
- **Active TOC Tracking** — Sidebar updates as you scroll
- **Back-to-Top Button** — Fixed bottom-right navigation
- **Responsive Design** — Works on tablets and mobile devices

### Code Display
- **Custom Syntax Highlighting** — Python keywords, strings, comments, numbers, decorators, built-ins
- **Line Numbers** — Left gutter with line-by-line numbering
- **Copy Button** — One-click code copying to clipboard
- **HTML-Escaped Content** — Safe rendering of all special characters
- **Fixed-Width Font** — Professional monospace code display

### Professional Styling
- **Dark Theme** — Easy on the eyes, matches dissertation theme
- **Cyan Accent Color** (#00a8e8) — Teal theme consistent with dissertation
- **Color-Coded Syntax**:
  - Keywords: Blue (#89b4fa)
  - Strings: Green (#a6e3a1)
  - Comments: Grey (#6c7086)
  - Numbers: Orange (#fab387)
  - Decorators: Pink (#f38ba8)
  - Built-ins: Teal (#94e2d5)

### Offline Capability
- **No External Dependencies** — All CSS and JavaScript embedded
- **No CDN Required** — Works completely offline
- **Self-Contained** — Single HTML file, no auxiliary files needed
- **Browser Compatible** — Works in all modern browsers (Chrome, Firefox, Safari, Edge)

---

## Content Organization

### Chapter 1 — Introduction (1 script)
- **A.1** fig2_coincident_demand.py — Coincident EV demand overlay with GB system demand

### Chapter 4 — Demand Characterisation (15 scripts)
- **A.2** fig4_uncontrolled_baseline.py — DS1 uncontrolled baseline Mon–Thu load profile
- **A.3** fig5_daytype_comparison.py — Day-type stratification
- **A.4** fig6_7_seasonal.py — Summer vs winter seasonal comparison
- **A.5** fig_seasonal_temperature.py — Temperature vs demand OLS regression
- **A.6** fig8_plugin_time_histogram.py — Session plug-in time distribution
- **A.7** fig9_last_trip_endtime.py — Last trip end time from GPS records
- **A.8** fig10_energy_distribution.py — Per-session energy distribution
- **A.9** fig11_flexibility_window.py — Session flexibility window distribution
- **A.10** fig12_daily_kwh_by_dow.py — Daily fleet energy by day of week
- **A.11** fig13_temp_vs_peak_scatter.py — Temperature vs evening peak scatter
- **A.12** fig14_monthly_temp_vs_demand.py — Monthly temperature vs mean demand
- **A.13** fig15_temp_vs_efficiency.py — Temperature vs session efficiency
- **A.14** fig16_coincidence_factor.py — Coincidence factor profile
- **A.15** fig17_load_duration_curve.py — Load duration curve (uncontrolled)
- **A.16** fig18_peak_demand_distribution.py — Daily peak demand distribution

### Chapter 5 — Controlled Charging Strategies (8 scripts)
- **A.17** fig19_tou_deferral.py — Time-of-use deferral strategy
- **A.18** fig20_departure_distribution.py — Fleet departure time distribution
- **A.19** fig21_op_latest_start.py — Latest-start strategy simulation
- **A.20** fig22_valley_filling.py — Valley-filling strategy simulation
- **A.21** fig23_cost_optimised.py — Cost-optimised overnight deferral
- **A.22** fig24ab_tariff_demand_overlay.py — Tariff structure overlays
- **A.23** fig25_load_duration_curve.py — Five-strategy load duration comparison
- **A.24** fig26_ws2_validation.py — DS2 Royal Mail cross-validation

---

## How to Use

1. **Open in Browser**: Simply open `appendix_code.html` in any modern web browser
   - No server required
   - No installation needed
   - Works offline

2. **Navigate**:
   - Use the left sidebar to jump to any script
   - Click chapter headings to expand sections
   - Scroll main content area to browse code

3. **Copy Code**:
   - Click the "Copy" button above any code block
   - Code is automatically copied to clipboard
   - Visual feedback confirms successful copy

4. **Search**: Use browser's Find function (Ctrl+F / Cmd+F)
   - Searches across entire document
   - Highlights all matches

---

## Technical Details

### Syntax Highlighting Engine
- Custom regex-based Python tokenizer
- Handles:
  - Keywords (35+ Python keywords)
  - Single, double, and triple-quoted strings
  - Line comments (#)
  - Numbers (integers and floats)
  - Decorators (@)
  - Built-in functions and types
  - Escaped characters in strings

### Interactive Features
- **IntersectionObserver API** — Efficient scroll tracking for active TOC
- **Clipboard API** — Modern copy-to-clipboard functionality
- **CSS Custom Properties** — Easy theme customization
- **CSS Grid/Flexbox** — Responsive layout

### Browser Support
- Chrome/Chromium 76+
- Firefox 63+
- Safari 12+
- Edge 79+
- Mobile browsers (iOS Safari, Chrome Mobile)

---

## Customization

To modify colors, edit the CSS variables in the `<style>` section:

```css
:root {
    --bg-main: #1e1e2e;      /* Main background */
    --bg-sidebar: #13131f;   /* Sidebar background */
    --bg-code: #0d0d1a;      /* Code block background */
    --accent: #00a8e8;       /* Accent color */
    --text: #cdd6f4;         /* Text color */
    --kwd: #89b4fa;          /* Keywords */
    --str: #a6e3a1;          /* Strings */
    --cmt: #6c7086;          /* Comments */
    --num: #fab387;          /* Numbers */
    --dec: #f38ba8;          /* Decorators */
    --blt: #94e2d5;          /* Built-ins */
}
```

---

## Generation

This document was generated using Python 3 with:
- Built-in `html` module for escaping
- Regex for syntax highlighting
- Standard library only (no external dependencies)

**Generator Script:** `tmp_gen.py`

---

## Document Metadata

- **Title:** Appendix A — Python Source Code
- **Subtitle:** Data-Driven Modelling of Smart EV Charging Aggregation for Low-Voltage Distribution Networks
- **Author:** Adam Hiel
- **Institution:** BEng Final Year Project, University of Edinburgh
- **Generated:** 2026-03-07

---

## Notes

- All code is HTML-escaped for safe rendering
- Line numbers are for reference only and not included in code copies
- The document maintains the exact formatting and content of original scripts
- All import statements and dependencies are preserved as written
- File is completely self-contained for easy sharing and archival

---

**Status:** Ready for production use as dissertation appendix.
