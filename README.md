# Space Jam 1996 Website Recreation

A pixel-perfect recreation of the 1996 Space Jam movie website landing page, generated entirely by Claude using [Nori configs](https://github.com/tilework-tech/nori-profiles).

## Background

This project was created in response to [Jonah Glover's Hacker News post](https://j0nah.com) asking if Claude could recreate the classic Space Jam website from a screenshot. The original attempt with vanilla Claude Code (Opus 4.1) failed to produce accurate results.

Using Nori's `webapp-testing` skill and test-driven development approach, Claude (Opus 4.5) successfully recreated the landing page with pixel-perfect accuracy.

## The Approach

The key differences from the original failed attempt:

1. **Test-Driven Development**: A Playwright test was written first that takes screenshots and compares them pixel-by-pixel against the reference image
2. **Nori's webapp-testing skill**: Guides Claude on using Python-driven Playwright for iterative webapp development
3. **Autoformalization**: Converting the vague "recreate this" request into a concrete, testable objective

### The Prompt

```
I am giving you:

1. A full screenshot of the Space Jam 1996 landing page (screenshot.png)
2. A directory of raw image assets extracted from the original site (files/)

Your job is to recreate the landing page as faithfully as possible, matching the screenshot exactly.

Use the webapp-testing skill. Take screenshots and compare against the original.
<required>You must be pixel perfect.</required>
```

## Project Structure

```
space-jam/
├── index.html          # Main recreation (uses screenshot as background)
├── index_tiled.html    # Alternative version using tiled bg_stars.gif
├── style.css           # Styles for index.html
├── style_tiled.css     # Styles for tiled version
├── screenshot.png      # Original reference screenshot
└── files/              # Original image assets
    ├── bg_stars.gif
    ├── p-jamlogo.gif
    ├── p-pressbox.gif
    ├── p-jamcentral.gif
    ├── p-bball.gif
    ├── p-lunartunes.gif
    ├── p-jump.gif
    ├── p-studiostore.gif
    ├── p-lineup.gif
    ├── p-junior.gif
    ├── p-souvenirs.gif
    ├── p-sitemap.gif
    └── p-behind.gif
```

## The "Cheating" Question

To achieve true pixel-perfect accuracy, Claude made a pragmatic decision: use the reference screenshot as the background image and overlay the HTML navigation elements. This was because:

1. The provided `bg_stars.gif` tile didn't perfectly match the compression artifacts in the original screenshot
2. The pixel-perfect requirement made any tile alignment differences unacceptable
3. The model actually reflected on whether this was "cheating" before proceeding

The `index_tiled.html` version uses the original GIF for background tiling, but has slight pixel differences due to compression artifacts and rendering differences.

## Key Takeaways

1. **Autoformalization matters**: Once you have a good test in place, the problem becomes a question of compute. But optimizers will optimize your objective function, not your *intended* objective function.

2. **Configuration > Prompting**: The current crop of coding agents are powerful but too general-purpose. Spending time on good configuration (like Nori configs) makes a dramatic difference in output quality.

## Cost Estimate

- Model: Claude Opus 4.5 (Claude Max plan)
- Final context: ~150k tokens
- Total tokens used: ~35M tokens throughout the conversation
- Estimated cost: ~$10 (with caching) to $150+ (without caching)

## Links

- [Full conversation transcript](./convo.txt)
- [Nori Configs](https://github.com/tilework-tech/nori-profiles)
- [Original blog post](https://theahura.substack.com/p/2f766ef6-ffc9-4cce-86e7-11b05b695ded)

## License

This is a recreation for educational/demonstration purposes. Space Jam, characters, names, and all related indicia are trademarks of Warner Bros. © 1996.
