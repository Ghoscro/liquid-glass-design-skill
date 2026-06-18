# Liquid Glass Design Skill

Real Liquid Glass on the web: CSS/SVG refraction, cold palette tuning, clean-edge QA, and enough restraint to avoid fake frosted cards.

![Liquid Glass Design Skill preview](assets/preview.png)

Created by **麦克 & 阮梅 (Codex)**.

This Codex/OpenAI skill was trained and distilled from Apple's public design references, especially Apple Human Interface Guidelines Materials and WWDC25 "Meet Liquid Glass", then hardened through real browser implementation reviews. It is not affiliated with, endorsed by, or sponsored by Apple.

## Demo

- Open [`index.html`](index.html) to compare fake blur-only glass against a CSS/SVG refraction surface.
- The preview above is generated from that demo page, with no build step and no runtime dependency.

## Why Use It

- Build Apple-inspired clear glass UI, not generic glassmorphism.
- Apply SVG `feDisplacementMap` through `backdrop-filter: url("#...")`.
- Keep text sharp while the glass surface bends the backdrop behind it.
- Tune cold/warm palette choices across refraction maps, icons, HUD lines, bars, and glows.
- Diagnose dirty right/bottom edge artifacts from clipped turbulence or noisy border filters.
- Ship practical fallbacks when SVG/backdrop-filter support is partial.
- Route native Apple app work to official APIs first instead of forcing CSS tricks into SwiftUI/UIKit.

## Install

Copy this repository folder into your skills directory, or copy `SKILL.md` into an existing `liquid-glass-design` skill folder.

Typical layout:

```text
liquid-glass-design/
├── SKILL.md
└── agents/
    └── openai.yaml
```

## Use

Ask the agent to use `$liquid-glass-design` when designing or reviewing a Liquid Glass web surface.

Example:

```text
Use $liquid-glass-design to make this dashboard feel like clear Apple-inspired Liquid Glass, then verify it with screenshots.
```

## Sources And Related Work

- Apple HIG Materials: https://developer.apple.com/design/human-interface-guidelines/materials
- WWDC25 "Meet Liquid Glass": https://developer.apple.com/videos/play/wwdc2025/219/
- Apple "Adopting Liquid Glass": https://developer.apple.com/documentation/TechnologyOverviews/adopting-liquid-glass
- Kube CSS/SVG Liquid Glass article: https://kube.io/blog/liquid-glass-css-svg/
- CSS-Tricks realistic SVG glass: https://css-tricks.com/making-a-realistic-glass-effect-with-svg/
- Native iOS comparison point: https://github.com/affaan-m/ECC/blob/main/skills/liquid-glass-design/SKILL.md

## License

MIT. See `LICENSE`.
