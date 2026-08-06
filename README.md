# claude-skill-play-store-rankings

A [Claude and agent skill](https://agentskills.io/specification) for play store rankings, powered by the [Google Play API](https://apify.com/johnvc/google-play-api?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Run one search per keyword per storefront and get the ranked app list with position, title, developer, rating, and package name. Successive runs become an ASO rank history for your app and every competitor, per country and language. Pay per result.

## Install

```bash
npx skills add johnisanerd/claude-skill-play-store-rankings
```

The skill lives in the `apify-play-store-rankings/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Google Play API](https://apify.com/johnvc/google-play-api?fpr=9n7kx3&fp_sid=skillrepo) (pay per event, MCP-ready)
- Companion skill: [claude-skill-google-play-scraper](https://github.com/johnisanerd/claude-skill-google-play-scraper)

## License

MIT
