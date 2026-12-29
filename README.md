# Harvv plugin for Claude Code

Detect dead clicks, rage clicks, and conversion killers on your website. One pixel, AI-powered fix suggestions, delivered right in your editor.

[Harvv](https://harvv.com) is a behavioral analytics platform that captures 50+ behavioral signals from your site with one async pixel (live size at [harvv.com/public/facts](https://harvv.com/public/facts)), detects UX issues automatically, and generates fix suggestions. This plugin brings that data directly into Claude Code so you can install the pixel, view detected issues, and apply AI-generated fixes without leaving your editor.

## Install

Two commands in Claude Code (the first registers the marketplace, once per machine):

```
/plugin marketplace add harvv-hq/harvv-claude-plugin
/plugin install harvv@harvv-claude-plugin
```

> **Where this works:** Claude Code in your terminal, and JetBrains, which runs Claude Code in its own terminal. Installed that way, the plugin is also there in VS Code and in the desktop app's local sessions on the same computer. For claude.ai/code, add it to your account at [claude.ai/customize/plugins](https://claude.ai/customize/plugins) instead. If you see "/plugin isn't available in this environment", run the two commands in the terminal.

**No plugin system? Use plain skills instead.** Copy the folders from this repo's `skills/` directory into your project's `.claude/skills/`. The commands then load on every Claude Code surface, with no marketplace needed:

```bash
git clone https://github.com/harvv-hq/harvv-claude-plugin /tmp/harvv-plugin
mkdir -p .claude/skills && cp -R /tmp/harvv-plugin/skills/* .claude/skills/
```

(With plain skills the commands are `/install`, `/issues`, `/fix`, `/why` and `/setup`, without the `harvv:` prefix.)

## Setup

The plugin works in two stages:

### Stage 1: Install the pixel (no account required)

```
/harvv:install
```

Claude will:
1. Detect your project type (Next.js, Shopify, WordPress, React, etc.)
2. Ask for your email
3. Register your site with Harvv (free) and get its pixel key
4. Inject the pixel into the right file for your project

Harvv then emails you a link that opens your dashboard and confirms the site is yours. Open it the same day: the link works for 24 hours (20 minutes if you already have an account), and a site nobody confirms stops recording after 7 days.

### Stage 2: API key

The other commands read your data, so they need a key. Sign in from that email, or to the account you already have, and make one once:

1. In Harvv, open Settings, Integrations, API keys, and pick Read only
2. Click "Create key" and copy the `hk_live_xxx` key
3. Set it as `HARVV_API_KEY` in your environment (or tell Claude when prompted)

## Commands

| Command | What it does | API key required |
|---------|-------------|:----:|
| `/harvv:install` | Install the pixel into your project. Auto-detects Next.js, Shopify, WordPress, React, Vue, static HTML, and more. | No |
| `/harvv:issues` | List the top UX issues on your site(s), with status, sessions affected and fix suggestions. | Yes |
| `/harvv:fix 123` | Fetch issue #123, find the relevant element in your codebase, and apply an AI-generated fix. | Yes |
| `/harvv:why` | Full conversion diagnosis. Shows exactly where users get stuck with prioritized quick wins. | Yes |
| `/harvv:setup` | Onboarding: checks what Harvv has observed (pixel, Shopify checkout pixel, GA4, Search Console, Slack), collects what only you know, and turns "send me this every Monday" into a scheduled task. Needs the Harvv MCP connector, not the API key. Also runs in claude.ai as `harvv-setup.skill` from harvv.com/docs/claude-skill. | No (MCP) |

## What Harvv detects

- **Dead clicks**: users clicking elements that do nothing
- **Rage clicks**: frustrated repeated clicking on the same element
- **Scroll drop-offs**: where users stop scrolling
- **Hover hesitation**: users hovering on buttons but not clicking
- **Form friction**: abandoned form fields
- **Slow network requests**: API calls that slow your pages down
- **Layout issues**: nav wrapping, content offset, horizontal overflow
- **Conversion blockers**: pricing cards that look clickable but aren't

## Configuration

The commands read one setting from your environment:

| Setting | Description | Required |
|---------|-------------|----------|
| `HARVV_API_KEY` | Your Harvv API key (format: `hk_live_xxx`, Read only is enough). Made in Harvv under Settings, Integrations, API keys. | Only for `/harvv:issues`, `/harvv:fix`, `/harvv:why` |

Claude Code may also ask for this key when you install the plugin. You can leave that empty: it goes into Claude Code's own credential store, which the commands can't read, so they use `HARVV_API_KEY` or ask you.

The API key authenticates calls to `https://harvv.com/v1/tools/<tool>`, the same tools and answers as the Harvv MCP connector, metered with the same Credits. See the [API docs](https://harvv.com/docs/api) for details.

## Privacy & Security

**What the Harvv pixel records, and what it doesn't:**
- It records how people use your pages: clicks, scroll depth, hovers, errors, page speed, and which element was used. It also records orders (value and products), country, device, and where the visit came from.
- It takes no names, email addresses, phone numbers, form field values, typed text or session recordings.
- The pixel sets first-party cookies: a random visitor ID kept for 2 years, plus short session cookies. It mirrors them in the browser's local storage. Privacy laws treat that ID as personal data.
- Harvv receives each visitor's IP address to limit abuse, check for bots and look up the country. It is not stored with events. Our load balancer's security log keeps it for 400 days.
- No selling of data. No advertising use. No cross-site tracking.
- Whether your site needs a consent banner depends on the laws that cover your visitors. In the EU and UK it does. By default, a new site sends nothing for visitors in Europe until they say yes in that banner.
- The full policy: https://harvv.com/privacy

**The API key:**
- The commands read it from `HARVV_API_KEY` in your environment, or ask you for it. A key you type into the chat stays in that conversation, so the variable is the safer choice
- Reaches your own sites only. Pick Read only when you make it: this plugin needs no more
- Revocable at any time in Harvv under Settings, Integrations, API keys

**What this plugin sends to Harvv:**
- Your email, your site's domain and the project type, such as Next.js (during `/harvv:install` only)
- Your API key (in the `Authorization` header, for `/harvv:issues`, `/harvv:fix`, `/harvv:why`)
- What you tell `/harvv:setup`: your role, notes about your business or client, its names and its goal (through the Harvv MCP connector). It reads each one back to you and saves it only after you agree

**What this plugin does NOT send:**
- Your source code
- Files from your repository
- Any data beyond what's explicitly requested by the commands

## How it works

1. **Install**: `/harvv:install` adds a single `<script>` tag to your project's HTML. The pixel loads asynchronously (it never blocks rendering); its current size is published at https://harvv.com/public/facts.
2. **Capture**: once deployed, the pixel records 50+ behavioral signals from real visitors.
3. **Detect**: Harvv checks the data several times a day and flags UX issues once enough visits show them.
4. **Query**: `/harvv:issues` pulls the detected issues via API and shows them in your terminal.
5. **Fix**: `/harvv:fix 123` reads a specific issue, searches your codebase for the affected element, and applies a code fix with Claude.
6. **Verify**: once your fix is live, set the issue to In QA in Harvv. About a week later Harvv compares the numbers from before and after, so you can see whether it helped.

## Example usage

```
# Install the pixel in your Next.js project
> /harvv:install
✔ Detected Next.js project
✔ Enter your email: you@example.com
✔ Site registered. Pixel key: a1b2c3d4e5f60718
✔ Injected into app/layout.tsx
✔ Check your email for the link to your dashboard

# After some traffic, check what's broken
> /harvv:issues
Site: example.com, 3 issues detected

#142 [open] Product title links are not clickable
  847 sessions affected
  Fix: Wrap the <h3> in an <a> tag...
  View: https://harvv.com/newdashboardui#/site/xxx/issue/142

#143 [open] Pricing card body triggers no action
  412 sessions affected
  ...

# Apply the fix
> /harvv:fix 142
✔ Found element in components/ProductCard.tsx:24
✔ Applied fix: wrapped h3 in <Link> component
Deploy your changes, then set the issue to In QA in Harvv to compare before and after.
```

## Links

- **Dashboard:** https://harvv.com/newdashboardui
- **API Docs:** https://harvv.com/docs/api
- **Privacy:** https://harvv.com/privacy
- **Security:** https://harvv.com/trust
- **GitHub:** https://github.com/harvv-hq/harvv-claude-plugin
- **Support:** hello@harvv.com

## License

MIT, see [LICENSE](./LICENSE)
