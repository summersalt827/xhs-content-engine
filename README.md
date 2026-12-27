# xhs-content-engine

**AI Content Factory** — one command turns your automation pipeline into a 6-card Xiaohongshu post set. Install, describe your pipeline, publish.

> Agent Skill for [Claude Code](https://claude.com/claude-code): `gh skill install summersalt827/xhs-content-engine`

## Triggers

- `生成 AI 内容工厂卡片` (generate AI content factory cards)
- `帮我做一套工具介绍的卡片` (make a tool-intro card set)
- `把我的自动化管道做成小红书` (turn my automation pipeline into Xiaohongshu cards)

## What you get

- 6 card PNGs (cover + p1–p5), 1080×1440 @2x
- Ready-to-publish Xiaohongshu copy (title + body + hashtags)
- Unified purple "AI Skills" design system (`#2f4bf0`)

## Card structure

| Card | Content |
|------|---------|
| cover | Dual-engine preview + pipeline tagline |
| p1 | From manual to automated (Before/After) |
| p2 | Engine 1: core pipeline deep dive |
| p3 | Engine 2: auxiliary pipeline deep dive |
| p4 | Comparison table + shared infrastructure |
| p5 | 3-step install guide |

## Component library

`title-block` `cn-block` `compare-row` `steps-list` `layers` `pipes` `insight-blue` `insight-box` `engines` `reqs` `code-block` `choices`

## Customize

- **Colors**: change the `--accent` variable
- **Card count**: 6 by default, add or remove
- **Pipelines**: 1–3 engines supported

## Who this is for

Content creators and indie builders running AI automation pipelines (newsletters, report generators, knowledge workflows) who want a zero-effort content distribution layer. Reusable across any pipeline — swap the description, regenerate the cards.

## License

MIT
