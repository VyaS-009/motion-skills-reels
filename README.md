# motion-skills-reels

A Claude Code skill for making short motion-graphics videos. Start with a reference reel or an original brief. The skill walks through visual analysis, motion direction, storyboarding, frame review, export verification, and caption writing. Use your own brand, copy, and assets.

## Install in Claude Code

Clone this repository into your personal skills folder:

```sh
git clone https://github.com/VyaS-009/motion-skills-reels.git ~/.claude/skills/motion-skills-reels
```

Local reference analysis uses yt-dlp, FFmpeg, and FFprobe. For an editable render, the skill uses Remotion when the project has it available.

## Try it

> Analyze this reel. Then plan a vertical motion-graphics version with my colors and wording. Preserve the wipe timing and prepare a frame sheet for review.

- [Skill instructions](SKILL.md)
- [Motion direction and G0–G5 review](references/motion-direction.md)
- [Production and delivery checks](references/production-checks.md)
- [Example evaluation prompts](evals/evals.json)
