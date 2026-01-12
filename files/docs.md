# Noridoc: Image Assets

Path: @/files

### Overview

This directory contains the original GIF image assets from the 1996 Space Jam website, including the animated starfield background and all navigation button images.

### How it fits into the larger codebase

These assets are referenced by the HTML implementations in the root directory. The `bg_stars.gif` is used as a tiled background in [index.html](../index.html) and [index_tiled.html](../index_tiled.html) with [style_tiled.css](../style_tiled.css). The navigation button GIFs (p-*.gif) are displayed as `<img>` elements in the tiled versions, while the screenshot-based version ([index_cheating.html](../index_cheating.html)) uses these assets only as reference for positioning clickable areas.

### Core Implementation

- **bg_stars.gif**: Animated starfield background that tiles across the page. Used in the tiled implementation with specific background positioning (`background-position: -108px -108px`) to align with the original layout.

- **p-*.gif files**: Navigation button images for each section:
  - `p-jamlogo.gif`: Main Space Jam logo (center)
  - `p-pressbox.gif`: Press Box Shuttle
  - `p-jamcentral.gif`: Jam Central (Earth)
  - `p-bball.gif`: Planet B-Ball (basketball)
  - `p-lunartunes.gif`: Lunar Tunes (blue planet)
  - `p-lineup.gif`: The Lineup (pink planet)
  - `p-junior.gif`: Junior Jam (green striped)
  - `p-souvenirs.gif`: Stellar Souvenirs (cyan ball)
  - `p-sitemap.gif`: Site Map (swirl)
  - `p-behind.gif`: Behind the Jam (blue striped)
  - `p-jump.gif`: Jump Station (green ball)
  - `p-studiostore.gif`: Warner Studio Store (orange)

### Things to Know

These are original 1996 assets with period-appropriate compression and color palettes. The `bg_stars.gif` tile doesn't perfectly match compression artifacts present in the reference screenshot, which is why the screenshot-based implementation was created for pixel-perfect accuracy.

Created and maintained by Nori.
