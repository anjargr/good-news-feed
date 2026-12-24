# The Good Feed ☀️

A social feed that only shows good things happening in the world. Real, verifiable
positive stories from around the globe — no account, no tracking, mobile-friendly.

Built for the [poidh](https://poidh.xyz/) bounty
*"Build a social feed that only shows good things happening in the world"*.

## How it works

- **Sourcing:** stories come from [Good News Network](https://www.goodnewsnetwork.org/)'s
  public RSS feeds (`/feed/` and `/category/news/feed/`). Every card shows the
  headline, a summary, the source, the date, and a link to the original article
  so anyone can verify the story.
- **Auto-refresh:** the page re-fetches the feeds every 15 minutes and re-renders,
  so fresh stories appear without reloading. Duplicates across feeds are removed
  and stories are sorted newest-first.
- **CORS:** the feed is fetched through the public `api.rss2json.com` converter,
  with a fallback that fetches the raw RSS through a public CORS proxy and parses
  it locally with `DOMParser`.
- **Categories:** stories are auto-tagged (Heroes & kindness, Animals, Planet,
  Science & breakthroughs, Kids & community) from their RSS categories and
  headline, and can be filtered with the chips at the top.
- **Stack:** one static `index.html` (HTML/CSS/JS, no build step, no dependencies),
  hosted on Vercel at https://good-news-feed.vercel.app.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## License

MIT — see [LICENSE](LICENSE). Story content belongs to its original publishers;
this app only displays headlines/summaries and links back to the source.
