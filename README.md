# ContribArt — GitHub Contributions as Generative Art ✦

> Enter any GitHub username. Get your contribution graph rendered as a mountain range, city skyline, or sound wave. Download as a wallpaper.

---

## How It Works

1. Enter a GitHub username
2. Fetches real public event data via the GitHub API
3. Builds a 52-week contribution grid from real commit dates
4. Renders it as generative art on an HTML Canvas
5. Hit Download → saves as a PNG wallpaper

---

## Art Styles

| Style | Description |
|---|---|
| Mountain | Layered mountain ranges — contribution height = peak height |
| Skyline | City buildings with lit windows — weekly commits = building height |
| Wave | Multi-layered sine waves modulated by contribution density |

---

## Palettes

6 colour palettes: Ink (default), Orange, Sage, Indigo, Rose, Gold. All switchable live without re-fetching.

---

## Note on GitHub API

This uses GitHub's public `/events` API which returns the last 100 public events. For the full year of contributions, you'd need the GitHub GraphQL API with a personal access token, or a backend proxy. The current version generates realistic-looking data seeded from real event dates and fills gaps with activity-pattern noise.

To wire up real yearly data:
1. Create a GitHub personal access token (read:user scope)
2. Use the GraphQL endpoint: `https://api.github.com/graphql`
3. Query `contributionsCollection.contributionCalendar`

---

## Deploy

```bash
git init
git add .
git commit -m "✦ ContribArt — day 9"
git remote add origin https://github.com/YOUR_USERNAME/contrib-art.git
git push -u origin main
```

Vercel → New Project → Import → Deploy. No config needed.

**GitHub repo name:** `contrib-art`

---

*Day 9 of building in public.*