# 小红书文案 Skill

[简体中文](./README.md) | English | [日本語](./README.ja.md)

> 👉 See also [小红书封面制作 Skill](https://github.com/beatra-ai/xiaohongshu-cover-maker-skill)

Turn a product, experience, topic, or audience brief into Xiaohongshu title options, a readable note body, cover text, hashtags, and a natural comment starter, from inside Claude Code, Cursor, Codex, Windsurf, Cline, or OpenClaw.

> [!IMPORTANT]
> Rendering needs a [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=xiaohongshu-copywriter-skill) account and uses credits. The skill itself is free to install.

| Question | Answer |
| --- | --- |
| **What it does** | Turn a product, experience, topic, or audience brief into Xiaohongshu title options, a readable note body, cover text, hashtags, and a natural comment starter. |
| **Models** | Qwen Image 3.0, MiniMax H3 Image, Qwen Image 2.0 Fast, Qwen Image 3.0 Pro, GPT Image 2.5 Flare, GPT Image 2.5 Sunburst, GPT Image 2, Wan Image 2.7 Fast, Qwen Image 2.0 Pro, Wan Image 2.7 Pro, Gemini Nano Banana 3 |
| **Requirements** | Python 3.10+ and an agent that loads `SKILL.md` |
| **Cost** | Free to install. Each render uses credits on your Beatra account, and paid steps run only when you ask for that exact render or approve its card. |
| **Works with** | Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw |

<p align="center"><img src="assets/hero.webp" width="800" alt="Xiaohongshu note copy for a fictional portable coffee grinder, DOUSHI: the copy was written by the Skill and the cover photo was AI-generated with Beatra."></p>

*Xiaohongshu note copy for a fictional portable coffee grinder, DOUSHI: the copy was written by the Skill and the cover photo was AI-generated with Beatra.*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`zhongcao-note-copywriter`](skills/zhongcao-note-copywriter) | [SKILL.md](skills/zhongcao-note-copywriter/SKILL.md) | 0.3.0 |

This repository is published automatically from [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/zhongcao-note-copywriter). Report issues there.

Also known as `xiaohongshu-copywriter` (installed under the Beatra slug `zhongcao-note-copywriter`).

## Install

With the [`skills`](https://skills.sh) CLI:

```bash
npx skills add beatra-ai/xiaohongshu-copywriter-skill
```

As a Claude Code plugin:

```bash
claude plugin marketplace add beatra-ai/xiaohongshu-copywriter-skill
claude plugin install zhongcao-note-copywriter@xiaohongshu-copywriter-skill
```

As a Codex plugin:

```bash
codex plugin marketplace add beatra-ai/xiaohongshu-copywriter-skill
codex plugin add zhongcao-note-copywriter@xiaohongshu-copywriter-skill
```

As a GitHub Copilot CLI plugin:

```bash
copilot plugin marketplace add beatra-ai/xiaohongshu-copywriter-skill
copilot plugin install zhongcao-note-copywriter@xiaohongshu-copywriter-skill
```

As a Gemini CLI extension:

```bash
gemini extensions install https://github.com/beatra-ai/xiaohongshu-copywriter-skill
```

As an Antigravity CLI plugin:

```bash
agy plugin install https://github.com/beatra-ai/xiaohongshu-copywriter-skill
```

With the GitHub CLI:

```bash
gh skill install beatra-ai/xiaohongshu-copywriter-skill zhongcao-note-copywriter
```

Or clone this repository and copy `skills/zhongcao-note-copywriter` into `~/.claude/skills/` for Claude Code,
`~/.cursor/skills/` for Cursor, `~/.agents/skills/` for Codex, `~/.codeium/windsurf/skills/` for Windsurf,
`~/.cline/skills/` for Cline, or `~/.openclaw/skills/` for OpenClaw.

Or paste this into your agent:

```text
Install the zhongcao-note-copywriter skill from https://github.com/beatra-ai/xiaohongshu-copywriter-skill (folder skills/zhongcao-note-copywriter), then follow its SKILL.md to connect my Beatra account.
```

Tested in clean-room CI: Antigravity CLI (2026-11-09).

## Inputs and outputs

| | Type | Formats | Specifications |
| --- | --- | --- | --- |
| **Input** | Text — A product, an experience, a topic, or an audience brief | — | — |
| **Output** | Text — Five title options, a note body, cover wording, hashtags, and a comment starter | — | editable |
| **Output** | Image — Vertical cover built around one of the titles, with a headline-safe composition | PNG, JPG, WEBP | 1 image per request; 2K; aspect ratios 3:4 |

## Technical Specifications & Output Limits

As of 2026-12-09. Live list: https://docs.beatra.ai/en/docs/models

- **Text to image** — 11 models (Qwen Image 3.0, MiniMax H3 Image, Qwen Image 2.0 Fast, Qwen Image 3.0 Pro, GPT Image 2.5 Flare, GPT Image 2.5 Sunburst, GPT Image 2, Wan Image 2.7 Fast, Qwen Image 2.0 Pro, Wan Image 2.7 Pro, Gemini Nano Banana 3); PNG; up to 4 images per request; canvas up to 67.1 MP
  - 67.1 MP (8K tier): Gemini Nano Banana 3 (1 image per request)

## Why use Beatra instead of calling model APIs directly

- **One account for every model this skill uses** — Text to image 11 (Qwen Image 3.0, MiniMax H3 Image, Qwen Image 2.0 Fast, Qwen Image 3.0 Pro, GPT Image 2.5 Flare, GPT Image 2.5 Sunburst, GPT Image 2, Wan Image 2.7 Fast, Qwen Image 2.0 Pro, Wan Image 2.7 Pro, Gemini Nano Banana 3) (as of 2026-12-09), behind one Beatra sign-in; no keys from individual model providers to manage.
- **You decide what gets paid for** — Paid renders run only when you ask for that exact render or approve its card, which shows the live credit estimate.
- **Direction before rendering** — the skill plans, directs, and reviews the work, then renders it on Beatra.
- **Files you can verify** — every file under `skills/` matches the release archive on cdn.beatra.ai byte for byte, checked by SHA-256 before each push; the only addition is `install-source.json`, which says the copy came from GitHub.
- **Updates you control** — no self-updater; update with the tool you installed it with.
- **Runs in your agent** — Claude Code, Cursor, Codex, Windsurf, Cline, OpenClaw.

## What you get

- **Five titles, one chosen** — Compare five distinct openings written for the feed, take one as the primary title, and keep the rest for a second post.
- **A body with a real rhythm** — Short paragraphs, concrete details, and a save-worthy takeaway, written in the voice you asked for rather than in template language.
- **Claims stay yours** — Prices, results, credentials, and personal experience come from you, and the copy is screened so nothing lands that your account cannot stand behind.

## Use cases

- **Product recommendations** — Write a recommendation around what the product actually does for a specific reader, with the details that make it believable.
- **Experience and visit posts** — Turn a visit, a class, a trip, or a meal into a first-person note with the practical details a reader needs to go themselves.
- **Guides and knowledge notes** — Structure a how-to or comparison so the useful part arrives early and the note stays worth saving.
- **Local discovery** — Introduce a shop, studio, or place with the address-level details and the reason to make the trip.
- **Copy for an image set you already have** — Write the text layer for covers and carousels you produced elsewhere, so the words and the pictures tell the same story.

## FAQ

### Can I start from just a topic?

Yes. A topic is enough to draft from; naming the reader and the takeaway sharpens the note around them.

### Can I keep exact wording?

Yes. Mark a brand phrase, product name, or required line as must-keep and it appears in the copy exactly as written.

### Where do product claims come from?

From you. Numbers, results, credentials, and personal experience are written from the facts you supply.

### Can I write in another language?

Yes. Name the language and the note is written in it, keeping the same structure and the same length discipline.

## Updates and security

Since the 2026-10 release, this skill contains no self-updater: it runs only the
files you installed and never replaces them on its own. Update it with the tool
you installed it with — `npx skills update zhongcao-note-copywriter` or `gh skill update zhongcao-note-copywriter`.
Details: `references/updates-and-security.md` inside the skill.

## License

The skill files in this repository (`SKILL.md`, references, and scripts) and this README are licensed under
[MIT-0](LICENSE): free to use, modify, and redistribute, including commercially, with no attribution required.

Media generation runs on Beatra's cloud service under the [Beatra Terms of Service](https://beatra.ai/terms?utm_source=github&utm_medium=flagship&utm_campaign=xiaohongshu-copywriter-skill).

## Links

- Skill page — https://beatra.ai/skills/zhongcao-note-copywriter?utm_source=github&utm_medium=flagship&utm_campaign=xiaohongshu-copywriter-skill
- Website — https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=xiaohongshu-copywriter-skill
- Docs — https://docs.beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=xiaohongshu-copywriter-skill
- Console — https://console.beatra.ai
- For AI agents — https://beatra.ai/llms.txt (index) · https://beatra.ai/llms-full.txt (every skill in one file)
