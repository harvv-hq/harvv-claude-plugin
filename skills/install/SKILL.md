---
name: install
description: Install the Harvv analytics pixel into any website or web app. Detects dead clicks, rage clicks, scroll patterns, Core Web Vitals, JS errors, and 50+ behavioral signals. Use when setting up analytics, adding tracking, or when a user wants to understand why their site isn't converting.
allowed-tools: Read Write Edit Bash Glob Grep
---

# Install Harvv Pixel

Install the Harvv behavioral analytics pixel into this project. The pixel loads async (never blocks paint), captures 50+ behavioral signals, and requires zero configuration.

## Instructions

1. **Detect the project type** by looking for these files:
   - `package.json` with `next` dependency → **Next.js**
   - `package.json` with `gatsby` → **Gatsby**
   - `package.json` with `nuxt` → **Nuxt**
   - `shopify.theme.liquid` or `layout/theme.liquid` → **Shopify**
   - `wp-content/` or `functions.php` → **WordPress**
   - `index.html` at root → **Static HTML**
   - `app/layout.tsx` or `app/layout.js` → **Next.js App Router**
   - `pages/_document.tsx` or `pages/_document.js` → **Next.js Pages Router**

2. **Get the pixel key** (in this order):
   - If the user provided a pixel key (16 characters, 0-9 and a-f), or a Harvv script line that contains one, use it.
   - Otherwise ask for their **email address** and auto-register:
     ```bash
     curl -s -X POST https://harvv.com/v1/register \
       -H "Content-Type: application/json" \
       -d '{"email":"THEIR_EMAIL","domain":"THEIR_DOMAIN","project_type":"DETECTED_TYPE","source":"claude_plugin"}'
     ```
   - The answer (201) carries `pixel_key` for the install below and a `message`: Harvv has emailed them a link that opens their dashboard and confirms the site is theirs. Relay that, and tell them to open it the same day: the link works for 24 hours (20 minutes if they already have an account), and a site nobody confirms stops recording after 7 days. There is no API key and no sign-in link in the answer (since 2026-11-13 a key is made only after sign-in).
   - A 202 with `code: "check_inbox"` means the domain is already tracked or the mail is held: ask them to check their email, or for their existing pixel key.
   - For /harvv:issues, /harvv:fix and /harvv:why they make an API key once they are signed in: Settings, Integrations, API keys, Read only, Create key. Suggest saving it as `HARVV_API_KEY` (never echo it back fully: show `hk_live_xxxx...` only).
   - NEVER ask the user to type a password in this chat, and never offer to set one for them.
   - If they hit the rate limit (429), wait a few minutes or ask for their existing pixel key.

3. **Install based on project type**:

### Next.js (App Router)
Add to `app/layout.tsx` or `app/layout.js` inside `<head>`:
```html
<script src="https://harvv.com/px/PIXEL_KEY/pixel.js" async></script>
```
Or use `next/script`:
```jsx
import Script from 'next/script'
// In the layout component:
<Script src="https://harvv.com/px/PIXEL_KEY/pixel.js" strategy="afterInteractive" />
```

### Next.js (Pages Router)
Add to `pages/_document.tsx` inside `<Head>`:
```jsx
<script src="https://harvv.com/px/PIXEL_KEY/pixel.js" async />
```

### Shopify
Add to `layout/theme.liquid` before `</head>`:
```liquid
<script src="https://harvv.com/px/PIXEL_KEY/pixel.js" async></script>
```

### WordPress
Add to `functions.php`:
```php
function harvv_pixel() {
  echo '<script src="https://harvv.com/px/PIXEL_KEY/pixel.js" async></script>';
}
add_action('wp_head', 'harvv_pixel');
```

### Static HTML
Add before `</head>` in `index.html`:
```html
<script src="https://harvv.com/px/PIXEL_KEY/pixel.js" async></script>
```

### React (Vite/CRA)
Add to `index.html` before `</head>`:
```html
<script src="https://harvv.com/px/PIXEL_KEY/pixel.js" async></script>
```

4. **Verify**: After installing, tell the user:
   - "Pixel installed! Deploy your changes, then visit your site to generate the first session. In Europe, say yes in your consent banner first: a new site sends nothing for visitors in Europe until they do."
   - "View your dashboard at https://harvv.com/newdashboardui"
   - "Harvv looks for issues several times a day, once your site has some visits."

5. **Subdomains**: Ask the user if their site has any subdomains:
   - "Does your site have any subdomains (like app.yoursite.com, shop.yoursite.com)?"
   - **If yes**, explain:
     - If the subdomains share the same codebase (monorepo, same theme, etc.), the pixel you just installed will cover them automatically via first-party cookies on the root domain
     - If they're separate codebases/deployments, install the pixel on each one with this same pixel key. I can help with that: open the other project in Claude and run `/harvv:install PIXEL_KEY`
   - **If no**, say: "Great, you're all set."

## What the pixel captures (50+ signals)
- Dead clicks (clicks on non-interactive elements)
- Rage clicks (frustrated repeated clicking)
- Scroll depth, skim-vs-read velocity, and patterns
- Hover intent on CTAs
- Form field interactions and abandonment (which field they quit on)
- Core Web Vitals (LCP / INP / CLS / FCP / TTFB) and long tasks
- JS errors and network failures (failed or slow requests)
- Mobile UI defects (tap-target size, edge taps, readability, overflow)
- SEO page audit (title / meta description / H1 / canonical / schema)
- Page navigation patterns (SPA soft-navs, back-button)
- GA4 hit interception (mirrors the site's own gtag events)
- Orders (value and products), country, device, and where the visit came from

Not captured: names, email addresses, phone numbers, form field values, typed text and session recordings. The pixel sets first-party cookies: a random visitor ID kept for 2 years, plus short session cookies. It mirrors them in the browser's local storage. Privacy laws treat that ID as personal data, so say all of this when the user asks about privacy. Whether your site needs a consent banner depends on the laws that cover your visitors. In the EU and UK it does. By default, a new site sends nothing for visitors in Europe until they say yes in that banner.
