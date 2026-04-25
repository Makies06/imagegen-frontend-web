# imagegen-frontend-web

A Claude Skill for generating premium, anti-generic website design references.

Uses combinatorial variation, an explicit prompt-construction template, and a self-critique regeneration gate to avoid AI-default aesthetics. Optimized for cinematic hero minimalism, image-led composition, generous spacing, and implementation-friendly clarity — the kind of reference a developer or coding model can actually recreate.

## What it does

Given a request like "design a hero for a high-craft architecture studio" or "8-section fintech landing page," this skill:

1. Picks a coherent visual direction (theme, typography, hero architecture, signature components, brand archetype, surface finish)
2. Constructs the image prompt from a strict six-block template
3. Generates the reference image at the right aspect ratio
4. Runs a self-critique gate and regenerates once if it drifts into AI defaults

## Install

Drop the `SKILL.md` into your Claude Code skills directory, or package it with Anthropic's `package_skill.py` and install the resulting `.skill` file.

## Author

Built by [Makis](https://github.com/Makies06).
