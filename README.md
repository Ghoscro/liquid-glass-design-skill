# Liquid Glass Design Skill

A Codex/OpenAI skill for building Apple-inspired Liquid Glass web interfaces with real CSS/SVG refraction, clear visual hierarchy, and screenshot-based QA.

Created by **麦克 & 阮梅 (Codex)**.

This skill was trained and distilled from Apple's public design references, especially Apple Human Interface Guidelines Materials and WWDC25 "Meet Liquid Glass", then hardened through real web implementation reviews. It is not affiliated with, endorsed by, or sponsored by Apple.

## What It Helps With

- Apple-like clear glass UI, not generic frosted glass.
- SVG `feDisplacementMap` and `backdrop-filter: url("#...")` refraction.
- Avoiding fake glass made from blur plus a shine overlay.
- Palette discipline across refraction maps, icons, HUD lines, progress bars, and glows.
- Screenshot QA for dirty right/bottom edge artifacts caused by clipped turbulence filters.
- Practical browser fallbacks when Liquid Glass effects are not supported.

## Sources

- Apple HIG Materials: https://developer.apple.com/design/human-interface-guidelines/materials
- WWDC25 "Meet Liquid Glass": https://developer.apple.com/videos/play/wwdc2025/219/
- Kube CSS/SVG Liquid Glass article: https://kube.io/blog/liquid-glass-css-svg/
- CSS-Tricks realistic SVG glass: https://css-tricks.com/making-a-realistic-glass-effect-with-svg/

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

## License

MIT. See `LICENSE`.
