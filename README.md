# GameNexus

A futuristic gaming command center that runs entirely in the browser. It shows live free-game offers and giveaways, platform stats and the latest games news in one dashboard.

Built with plain HTML, CSS and vanilla JavaScript. No build step, no dependencies, no API keys. Hosted for free on GitHub Pages.

## Features

- **Nexus core**: an animated hub that shows how many offers are live, with orbiting lights, a radar sweep, data beams and shortcuts to each section.
- **Free games and giveaways**: live offers with cover art, worth and platform, with filter buttons for PC, Steam, Epic Games Store and any other platform in the data.
- **Stats**: total offers, combined value, top platform, platforms covered, and an offers-by-platform chart.
- **Live games news**: picture cards from several game news sites, newest first, with a "Show more news" button.
- **Live data with cached fallback**: if the network or an API fails, the page shows the last saved data instead of an empty screen. A status pill shows Live data, Cached data or Offline sample.
- **Responsive layout**: works on desktop, tablet and phone.
- **Accessible motion**: all animations stop for visitors who have reduced motion turned on.

## Tech

| Part | Choice |
| --- | --- |
| Markup, styling, logic | HTML, CSS, vanilla JavaScript in one `index.html` |
| Font | Chakra Petch from Google Fonts, with system font fallback |
| Offers data | GamerPower public giveaways API |
| News data | Game news RSS feeds, read as JSON through rss2json. r/Games is the backup |
| Hosting | GitHub Pages |

## How data loading works

**Offers** (cache lifetime 30 minutes)

1. Use the saved copy if it is fresh.
2. Otherwise call the GamerPower API with an 8-second timeout.
3. If that fails, use the last saved copy.
4. If nothing was ever saved, show three built-in sample offers.

**News** (cache lifetime 15 minutes)

1. Use the saved copy if it is fresh.
2. Otherwise fetch every feed in parallel, merge them, remove duplicates and sort newest first. A feed that fails is skipped.
3. If every feed fails, fall back to r/Games.
4. If that fails too, use the last saved copy.

Saved copies live in the visitor's browser `localStorage`. Nothing is sent to a server of your own.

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

All settings are near the top of the script, or in the `:root` block of the CSS.

| What | Where |
| --- | --- |
| Colours | CSS variables in `:root` (`--cyan`, `--magenta`, `--violet`, `--lime`, `--amber`) |
| Offers cache time | `TTL` in the script |
| News cache time | `NTTL` in the script |
| News sources | the `FEEDS` list: each entry is a name and a feed address |
| Stories per feed | paste a free rss2json key into `RSSKEY` to request 20 items per feed instead of 10 |
| Stories shown per page | `PAGE` |
| Offers source | the `API` constant |

## Limits

- Without an rss2json key, each news feed returns up to 10 items. A free key allows 10,000 requests a day.
- Third-party APIs can change, rate limit or block browser requests. If a news feed never appears, check the address in `FEEDS`.
- Images load from the original sites, so a site that blocks hotlinking will show a placeholder instead.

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
