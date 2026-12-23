<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/media/larder-lockup-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/media/larder-lockup-light.svg" />
  <img alt="Larder" src="docs/media/larder-lockup-light.svg" height="52" />
</picture>

### Local-first calorie, nutrition, kitchen planning, and workout ledger.

Official Android release distribution repository for **Larder** — zero paywalls, offline-first, and designed to feel fast and calm.

[![Latest Release](https://img.shields.io/github/v/release/QuantumTan/larder?label=Download%20APK&color=121316&style=flat-square)](https://github.com/QuantumTan/larder/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/QuantumTan/larder/releases/latest)
[![Local-First](https://img.shields.io/badge/Privacy-Local--First%20%26%20Free-C9422F?style=flat-square)](#local-first-privacy--ownership)

[Watch Promo Film](#promotional-film) · [Download](#download) · [Features](#features) · [Screens](#screens)

</div>

---

## Promotional Film

<div align="center">
  <a href="https://github.com/QuantumTan/larder/releases/download/v1.0.3/larder-promo-landscape.mp4">
    <img src="docs/media/promo-poster.png" alt="Watch the Larder Promotional Film" width="840" />
  </a>
  <br />
  <sub>
    Click the preview above to watch the 44-second promotional film (1080p MP4 with audio):
    <br />
    <strong><a href="https://github.com/QuantumTan/larder/releases/download/v1.0.3/larder-promo-landscape.mp4">Watch Landscape (16:9 · 1080p)</a></strong>
    &nbsp;·&nbsp;
    <strong><a href="https://github.com/QuantumTan/larder/releases/download/v1.0.3/larder-promo-android.mp4">Watch Vertical / Mobile (9:16 · 1080×1920)</a></strong>
  </sub>
</div>

---

## Download

Get the latest signed Android APK from the **[Releases](https://github.com/QuantumTan/larder/releases/latest)** page.

Larder also checks this repository automatically to notify you and install new updates in-app.

### Verifying Downloads

Each release includes a `SHA256SUMS.txt` checksum file so you can verify the APK integrity before installing:

```bash
sha256sum -c SHA256SUMS.txt
```

---

## Features

### Today & Mindful Tracking
- **Tactile Daily Overview** — Focal calorie ring, chunky Protein / Carbs / Fat micro-ring cards, weekly adherence ring strip, and meals right above the fold.
- **Hydration & Fasting** — One-tap water carafe logging (`+250 ml`) and an intermittent fasting chronometer (`16:8` or custom windows).
- **Mindful Mode (Numbers Hidden)** — Hide calorie and macro counts whenever you want to track meals, hydration, and routines without numeric pressure.

### Multi-Modal Food Logging
- **AI Camera Scanner** — Snap a full table, plate, or single dish. Dishes lift right off the plate as interactive cutouts with estimated portions and macros — plus a dedicated **Nutrition Label Mode**.
- **Natural-Language Compose** — Type everyday meals like `"2 eggs, garlic rice, iced coffee"` to parse quantities instantly offline or refine with Gemini AI.
- **Visual Plate Builder** — Drag four interactive quadrants (*Protein*, *Complex Carbs*, *Greens & Fiber*, *Healthy Fats*) to balance a meal visually.
- **Curated & Offline Food Catalog** — Built-in Filipino everyday, regional, fast-food, snack, and pantry entries alongside USDA catalog data, Open Food Facts barcode scanning, Quick kcal, favorites, and custom foods.

### Kitchen & 7-Day Meal Planning
- **Multi-Ingredient Recipes** — Create reusable recipes with apothecary-style nutrition labels and one-tap logging.
- **7-Day Planner & Grocery Aggregator** — Plan meals across the week and generate an aisle-grouped shopping list (`Produce`, `Proteins & Fish`, etc.) in one tap.

### Train & Offline Exercise Studio
- **Routines, Splits & Live Workouts** — Organize routines into folders, track weekly split adherence, run live workouts with rest timers, and calculate barbell plates & warm-up sets.
- **81 Bundled Offline Exercise Animations** — Instant animated exercise demonstrations with Reduce Motion static frames — zero internet required in the gym.
- **Anatomical Muscle Distribution & PRs** — Front/back muscle volume heatmaps across `7D`, `30D`, `90D`, and `All` timeframes with automatic personal record detection.

### Insights & Adaptive Metabolism
- **Trends & Consistency** — 7-day calorie adherence bars, daily nutrition score, EMA weight trend, hydration tracking, and consistency heatmaps.
- **Adaptive TDEE & Safe-Pace Guardrails** — Targets adapt to your logged intake, workouts, and weight trends within healthy weekly pace bounds.

### Local-First Privacy & Ownership
- **Offline by Default** — Your nutrition and workout ledger stays on your device, with zero ads and zero subscription paywalls.
- **Encrypted Backups & Optional Cloud Sync** — Export AES-encrypted backups anytime, or optionally sign in with Google to sync across devices.

---

## Screens

### Today & Food Logging

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docs/media/today-light.png" alt="Today Dashboard (Light)" width="260" /><br />
      <sub><strong>Today Dashboard</strong> — Calorie halo, macro rings, hydration &amp; meals</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/media/today-mindful-dark.png" alt="Mindful Mode (Dark)" width="260" /><br />
      <sub><strong>Mindful Mode (Dark)</strong> — Track nourishment with numbers hidden</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/media/log-search-light.png" alt="Food Search & Catalog" width="260" /><br />
      <sub><strong>Food Catalog</strong> — Curated Filipino, USDA &amp; custom foods</sub>
    </td>
  </tr>
</table>

### Smart Logging & Kitchen Planning

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docs/media/log-compose-light.png" alt="Natural-Language Compose" width="260" /><br />
      <sub><strong>Natural-Language Compose</strong> — Local NLP + Gemini AI parsing</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/media/plate-builder-light.png" alt="Visual Plate Builder" width="260" /><br />
      <sub><strong>Visual Plate Builder</strong> — Drag quadrants to balance macros</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/media/kitchen-grocery-light.png" alt="Kitchen & Grocery List" width="260" /><br />
      <sub><strong>Kitchen &amp; Grocery List</strong> — Auto-grouped aisles from 7-day plans</sub>
    </td>
  </tr>
</table>

### Training & Insights

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docs/media/train-workout-dark.png" alt="Train Routines (Dark)" width="260" /><br />
      <sub><strong>Train &amp; Weekly Split</strong> — Quick start, splits &amp; routine folders</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/media/train-muscles-dark.png" alt="Anatomical Muscle Distribution" width="260" /><br />
      <sub><strong>Anatomical Muscle Map</strong> — Front/back set volume &amp; balance</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/media/insights-dark.png" alt="Insights Analytics (Dark)" width="260" /><br />
      <sub><strong>Insights</strong> — 7-day calories, score, weight EMA &amp; hydration</sub>
    </td>
  </tr>
</table>

### Adaptive Desktop Layout

<div align="center">
  <img src="docs/media/today-desktop-light.png" alt="Larder Adaptive Desktop Layout" width="840" />
  <br />
  <sub><strong>Adaptive Wide Layout</strong> — Responsive two-column studio layout for tablet, web, and desktop</sub>
</div>
