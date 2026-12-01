# Claude skill: landing page from a short text brief

A custom [Claude Code](https://docs.claude.com/en/docs/claude-code) skill that turns a short text brief (brand, product, audience, price, goal) into a finished single-file landing page, with no mockups or visual references.

## What the skill makes Claude do

1. Write a short creative direction first: who the buyer is, the one job of the page, and the brand's "world".
2. Define design tokens (colours by role, fonts, type and spacing scales) before any component CSS, with light and dark themes.
3. Avoid design defaults that look AI-generated (purple gradient hero, same rounded card everywhere, emoji icons and so on).
4. Build the page in a direct-response order with one primary call to action.

The full rules are in [`SKILL.md`](SKILL.md).

## Example

Input: [`example/brief.md`](example/brief.md), a fictional supplement brand "Selvaro", 6 lines of text.
Output: [`example/index.html`](example/index.html), open it in a browser.

## How to use

Copy `SKILL.md` to `.claude/skills/landing-page-design/SKILL.md` in your project (or `~/.claude/skills/...` for all projects) and ask Claude:

> Use the landing-page-design skill. Build the page from this brief: …
