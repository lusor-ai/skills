# Lusor skills

Lusor is mobile infrastructure for AI agents. This is the catalog of its skills, in the [Agent Skills](https://agentskills.io) format. Core skills teach an agent to use Lusor's MCP server on your own iPhone or Android. App skills teach it to use one phone app. Claude Code, Cursor and OpenAI Codex can also install the catalog as a plugin.

This repository is a distribution catalog. Each release copies every folder under `skills/` from its source repository. Install skills from here, and open pull requests in the source repository.

## Install

```bash
npx skills add lusor-ai/skills
```

This opens a picker over the whole catalog. To install one skill by name:

```bash
npx skills add lusor-ai/skills --skill <name>
```

## Catalog layout

| Path | What it holds | Source |
|---|---|---|
| [`skills/core/`](./skills/core) | MCP and workflow skills: running phone tasks, reading app data, connecting a phone | [`lusor-ai/plugins`](https://github.com/lusor-ai/plugins) |
| [`skills/apps/`](./skills/apps) | Phone app skills: where things are in an app, which steps work, and the traps to avoid | [`lusor-ai/lusor`](https://github.com/lusor-ai/lusor/tree/main/skills) |

## Where to open a pull request

- **Phone app skills** go to [`lusor-ai/lusor`](https://github.com/lusor-ai/lusor). New app skills start in `skills-unverified/`. The README in `skills/` there explains the format, the scope rules and how a skill is verified on a real phone.
- **MCP and workflow skills** go to [`lusor-ai/plugins`](https://github.com/lusor-ai/plugins), under `plugins/lusor/skills/`.

Each release replaces this whole repository, so pull requests here are not merged.

## Skills

### Core

| Skill | Description |
|---|---|
| [`lusor`](./skills/core/lusor) | Use when the user asks to control their iPhone or Android phone, run a task in a mobile app, read or extract data from a phone app, inspect a phone screen, or connect a phone to Lusor. Picks the right lusor_* MCP tool across app data (lusor_map, lusor_scrape, lusor_crawl, lusor_interact), phone agent tasks (lusor_agent), direct screen control (lusor_screenshot, lusor_screen_state, lusor_phone_action), and phone setup (lusor_connect_phone). |
| [`phone-app-data`](./skills/core/phone-app-data) | Use when extracting text, structured JSON, screenshots, or multi-page listings from real iPhone or Android apps with Lusor's app-data MCP tools (lusor_map, lusor_scrape, lusor_crawl, lusor_check_crawl_status, lusor_interact, lusor_interact_stop). |
| [`phone-setup`](./skills/core/phone-setup) | Use when the user has no phone connected to Lusor yet, wants to pair their own iPhone or Android phone, or hits an offline or disconnected phone while using Lusor MCP tools. |
| [`phone-tasks`](./skills/core/phone-tasks) | Use when handing a multi-step job on the user's iPhone or Android phone to Lusor's autonomous phone agent (lusor_agent, lusor_agent_status, lusor_agent_reply, lusor_stop), installing free apps from the App Store or Play Store, or combining agent runs with direct screen checks. |

### Apps

An app skill is verified when a Lusor run on a real phone completed its tasks. The run record is in `verification.json` beside the skill.

| Skill | Platform | Verified on a real phone | Description |
|---|---|---|---|
| [`airbnb`](./skills/apps/airbnb) | Android, iPhone | Verified 2026-12-08 | Search and compare stays in the Airbnb app on Android and iPhone. Use when the task involves finding a place to stay by destination, dates and guests, filtering by price or amenities, reading a listing's price, rating or details, or switching between the map and the list. |
| [`amazon-shopping`](./skills/apps/amazon-shopping) | Android, iPhone | Verified 2026-12-08 | Navigate and automate the Amazon Shopping app on Android and iPhone. Use when the task involves searching Amazon, filtering results by price, browsing products, adding to cart, or checking out. |
| [`google-account`](./skills/apps/google-account) | Android | Verified 2026-12-08 | Add or sign in to a Google account on the Android phone (Settings → Accounts → Add account → Google, or any app's "Sign in with Google" / "Continue with Google"). Use when a task needs the user's own Google account signed in on the device or inside an app. |
| [`instagram`](./skills/apps/instagram) | Android, iPhone | Verified 2026-12-08 | Navigate and automate the Instagram app on Android and iPhone. Use when the task involves browsing profiles, liking posts, following accounts, searching users, or viewing stories and reels. |
| [`settings`](./skills/apps/settings) | Android, iPhone | Verified 2026-12-08 | Navigate the phone's own Settings app on Android and iPhone. Use when the task asks to check or change Wi-Fi, Bluetooth, notifications, battery, storage, display, sound, accessibility or an app's permissions, or to read the phone's model, OS version or software update status. |
| [`tiktok`](./skills/apps/tiktok) | Android, iPhone | Verified 2026-12-08 | Browse and read the TikTok app on Android and iPhone. Use when the task involves the For You or Following feed, watching or reading videos, likes, comments, saves, shares, a creator's profile, a sound, or searching TikTok. |
| [`web-browser`](./skills/apps/web-browser) | Android, iPhone | Verified 2026-12-08 | Open websites in a phone web browser such as Safari, Chrome, Brave, Samsung Internet, Firefox, Edge, Opera or DuckDuckGo, on Android or iPhone. Use when the task names a website, web address or URL (such as example.com), or asks to open, visit, go to or browse a site or the web in any browser. |
| [`youtube`](./skills/apps/youtube) | Android, iPhone | Verified 2026-12-08 | Search, watch and read video and Shorts details in the YouTube app on Android and iPhone. Use when the task involves finding a video or channel, reading a video's title, views, likes or comments, browsing Shorts, or checking subscriptions. |

## Plugins

The repository root is a plugin for three coding agents. Each plugin installs every skill in `skills/core/` and `skills/apps/` and connects Lusor's MCP server.

| Agent | Manifest |
|---|---|
| Claude Code | [`.claude-plugin/`](./.claude-plugin) |
| Cursor | [`.cursor-plugin/`](./.cursor-plugin) |
| OpenAI Codex | [`.codex-plugin/`](./.codex-plugin) |

In Claude Code:

```text
/plugin marketplace add lusor-ai/skills
/plugin install lusor@lusor-skills
```

## MCP server

The core skills call Lusor's hosted MCP server at `https://mcp.lusor.ai/mcp`. `.mcp.json` and `mcp.json` hold its address. You sign in with your Lusor account the first time an agent uses it. The [setup guide](https://docs.lusor.ai/connect) has the steps for each agent.

## License

MIT. See [LICENSE](LICENSE).

[Website](https://lusor.ai) · [Docs](https://docs.lusor.ai) · [Discord](https://discord.gg/9tET4gQPV4) · [X](https://x.com/lusor_ai)
