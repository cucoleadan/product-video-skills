# Product Video Skills

The skills I use with [Claude Code](https://claude.com/claude-code) and [Remotion](https://www.remotion.dev) to make presentation and product videos for my apps. Claude writes every frame as React code, so these skills teach it motion design: art direction, timing, composition, type and the structure of a launch video.

[Watch the video I made with them](https://youtu.be/WCoEelrPGgM).

## Where the skills come from

Most of them come from [iart-ai](https://github.com/iart-ai/motion-skills), MIT licensed. I copied seven of them as they are and only removed their promo footers. Each folder keeps its `LICENSE` and has a `SOURCE` note with the repo, the commit and the date.

| Skill | What it teaches | From |
|---|---|---|
| `motion-art-direction` | The tone, pacing and motion language of a whole film | [iart-ai/motion-design-skills](https://github.com/iart-ai/motion-design-skills) |
| `animation-principles` | Easing, timing, overshoot, why motion feels stiff or floaty | [iart-ai/motion-design-skills](https://github.com/iart-ai/motion-design-skills) |
| `shot-composition` | Grids, focal points, entrances and exits, 16:9 / 9:16 / 1:1 | [iart-ai/motion-design-skills](https://github.com/iart-ai/motion-design-skills) |
| `color-motion` | Palettes, gradients, color transitions that don't go muddy | [iart-ai/motion-design-skills](https://github.com/iart-ai/motion-design-skills) |
| `logo-animation` | Logo intros, reveals and end cards | [iart-ai/motion-design-skills](https://github.com/iart-ai/motion-design-skills) |
| `launch-video` | The structure of a launch film, cut to the beat | [iart-ai/ad-video-skills](https://github.com/iart-ai/ad-video-skills) |
| `kinetic-typography` | Animated headlines, staggered text, captions | [iart-ai/kinetic-typography-skills](https://github.com/iart-ai/kinetic-typography-skills) |

The other half of the kit is [Remotion's official skills](https://www.remotion.dev/docs/ai/skills). They aren't copied here, so you always get the current version from Remotion.

## Install

1. Create a Remotion project with Remotion's skills already in it:

   ```bash
   npx create-video@latest --skills
   ```

   For an existing Remotion project, run `npx remotion skills add` instead.

2. Add these skills to the project:

   ```bash
   npx skills add cucoleadan/product-video-skills
   ```

   Or copy the folders in `skills/` into your project's `.claude/skills/`.

3. Tell Claude in your `CLAUDE.md` to start every new film from `motion-art-direction`. It loads the other skills when it needs them.

Remotion has its own [license](https://www.remotion.dev/license): free for individuals and small companies, paid for larger ones.
