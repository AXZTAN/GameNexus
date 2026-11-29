# GameNexus

A futuristic gaming command center that runs entirely in your browser. It brings live free-game offers, giveaways and the latest games news into one glass-style dashboard set against a deep-space background.

Built with plain HTML, CSS and vanilla JavaScript. No build step, no dependencies, no API keys. Hosted for free on GitHub Pages.

<!-- Add a screenshot here, for example: ![GameNexus screenshot](screenshot.png) -->

## Features

- **Nexus core**: a compact overview panel with total offers, combined value, top platform, platforms covered, the news story count and an offers-by-platform bar chart.
- **Free games and giveaways**: live offers with cover art, worth and platform. Filter buttons let you narrow the list to PC, Steam, Epic Games Store or any other platform in the data.
- **Game News**: a vertical panel on the right with a featured story, then picture cards with a short summary, author and topic tags, newest first. A "Show more news" button loads more stories.
- **Auto update**: offers and news sync together every 10 minutes while the page is open. A "Next sync" countdown in the header shows the time left, and selecting it syncs straight away. Unchanged data is not redrawn, so the page does not jump.
- **Live data with cached fallback**: if the network or an API fails, the page shows the last saved data instead of an empty screen. A status pill shows Live data, Cached data or Offline sample.
- **Cosmic glass interface**: frosted, rounded glass panels with glowing edges over a dark animated space background, with twinkling stars, shooting stars and drifting nebula clouds. A floating glass header stays at the top as you scroll.
- **Interactive details**: cards and panels light up and tilt slightly toward the cursor, buttons lean toward it, the GameNexus title shimmers, and sections fade in one after another as you scroll.
- **Responsive layout**: works on desktop, tablet and phone.
- **Accessible motion**: animations and cursor effects stop for visitors who have reduced motion turned on.

## Tech

| Part | Choice |
| --- | --- |
| Markup, styling, logic | HTML, CSS and vanilla JavaScript in one `index.html` |
| Font | Chakra Petch from Google Fonts, with a system font fallback |
| Offers data | GamerPower public giveaways API |
| News data | Game news RSS feeds read as JSON through rss2json, with r/Games as backup |
| Hosting | GitHub Pages |

## How data loading works

**Offers** (saved copy stays fresh for 30 minutes)

1. Use the saved copy if it is fresh.
2. Otherwise call the GamerPower API with an 8-second timeout.
3. If that fails, use the last saved copy.
4. If nothing was ever saved, show three built-in sample offers.

**News** (saved copy stays fresh for 15 minutes)

1. Use the saved copy if it is fresh.
2. Otherwise fetch every feed in parallel, merge them, remove duplicates and sort newest first. A feed that fails is skipped.
3. If every feed fails, fall back to r/Games.
4. If that fails too, use the last saved copy.

Saved copies live in the visitor's browser `localStorage`. GameNexus has no server of its own.

## Run locally

Open `index.html` in a browser. Some browsers restrict network requests from `file://` pages, so a small local server is more reliable:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy to GitHub Pages

1. Create a GitHub repository and add `index.html`, `README.md` and `LICENSE` to the root.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select your main branch and the `/ (root)` folder, then save.
4. After a minute, your site is live at `https://<your-username>.github.io/<repository-name>/`.

## Customize

Settings are near the top of the script and in the `:root` block of the CSS.

| What | Where |
| --- | --- |
| Colours | CSS variables in `:root` (`--cyan`, `--gold`, `--magenta`, `--violet`, `--lime`, `--amber`) |
| Auto update interval | `SYNC` in the script (default 10 minutes) |
| Offers cache time | `TTL` in the script (default 30 minutes) |
| News cache time | `NTTL` in the script (default 15 minutes) |
| News sources | the `FEEDS` list, where each entry is a name and a feed address |
| Stories per feed | paste a free rss2json key into `RSSKEY` to request 20 items per feed instead of 10 |
| Stories shown at a time | `PAGE` (default 12) |
| Offers source | the `API` constant |

## Limits

- Without an rss2json key, each news feed returns up to 10 items. A free key allows 10,000 requests a day.
- Third-party APIs can change, rate limit or block browser requests. If a news feed never appears, check its address in `FEEDS`.
- News images load from the original sites, so a site that blocks hotlinking will show a placeholder instead.
- The blur and background effects can be heavy on older phones.

## Roadmap

- Split the page into separate CSS and JavaScript files
- Save favourite games
- More sections and pages

## Credits

- Offer data from [GamerPower](https://www.gamerpower.com)
- News feeds converted with [rss2json](https://rss2json.com)
- Font: [Chakra Petch](https://fonts.google.com/specimen/Chakra+Petch)

## License

Released under the [MIT License](LICENSE).
