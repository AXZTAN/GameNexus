# GameNexus – Game Deals & Gaming News

GameNexus is a simple gaming website that brings **free game deals, giveaways, and the latest gaming news** together in one place.

Find games currently available for free, explore gaming offers, and keep up with news from popular gaming websites.

## Features

### 🎮 Free Game Deals & Giveaways
- Browse currently available game giveaways.
- View game titles, estimated values, platforms, and offer types.
- Open the original giveaway page to claim an offer.
- Filter giveaways by gaming platform.
- View an overview of available offers and platform statistics.

Game giveaway information is retrieved from the [GamerPower API](https://www.gamerpower.com/api).

### 📰 Latest Gaming News
- Browse gaming news from multiple gaming publications.
- Read article headlines, summaries, and publication details.
- Open the original articles from their publishers.
- Load more articles using the **Show More News** option.
- Refresh news manually.

News sources include:
- IGN
- GameSpot
- PC Gamer
- Eurogamer
- Rock Paper Shotgun
- Polygon

Reddit's r/Games feed is also used as a fallback when RSS news data is unavailable.

### 🔄 Automatic Updates & Caching
- Automatically synchronizes game deals and news.
- Refreshes data every 10 minutes while the website is active.
- Stores cached data in the browser using Local Storage.
- Uses previously cached data when live requests fail.
- Displays sample giveaway entries when neither live nor cached giveaway data is available.

### ✨ Design & Experience
- Dark futuristic visual design.
- Responsive layout for desktop and mobile devices.
- Animated backgrounds and visual effects.
- Interactive cards and hover effects.
- Scroll-based reveal animations.
- Reduced-motion support for users who prefer fewer animations.

## Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript
- Fetch API
- Local Storage
- Intersection Observer API

No frontend framework or build system is required.

## Data Sources & External Services

| Service | Purpose |
|---|---|
| [GamerPower API](https://www.gamerpower.com/api) | Free game deals and giveaways |
| [RSS2JSON](https://rss2json.com/) | Retrieves gaming news from RSS feeds |
| [Reddit r/Games](https://www.reddit.com/r/Games/) | Fallback news source |
| [Google Fonts](https://fonts.google.com/) | Chakra Petch font |

## Getting Started

1. Download or clone this repository.
2. Open `index.html` in your web browser.
3. Make sure you have an internet connection to retrieve live game deals, news, and external resources.

## GitHub Pages Deployment

GameNexus can be hosted using GitHub Pages.

1. Open the repository on GitHub.
2. Navigate to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder.
5. Save your settings.

GitHub Pages will publish the website.

## Important Notes

- Game deals and gaming news depend on external services being available.
- Cached information may be displayed when live data cannot be retrieved.
- Sample giveaway entries are placeholders and do not represent real offers.
- Estimated game values are provided as displayed by the giveaway data source.
- Always check the original publisher or giveaway website for the latest information and offer conditions.
- GameNexus is an independent project and is not affiliated with the gaming websites or services listed above.

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

**GameNexus – Discover Game Deals. Stay Updated.**
