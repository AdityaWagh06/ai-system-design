# System Design for AI Engineers

A free, simple website of AI system design interview questions, organised by company. About 120 questions, about 80 companies, each with a short summary. Search, filter by company or topic, and switch between light and dark themes.

It is a single static file (`index.html`) with no build step and no tracking.

## Run it

Open `index.html` in a browser, or host the folder on any static host. This repo is set up for GitHub Pages.

## How the data is sourced

Questions are compiled from public candidate reports and interview-prep guides. A question with a **Source** link was reported for that company in the linked page. The other company tags are questions common in that company's domain (for example visual search for Pinterest) and are not a claim about one specific interview. Interview loops change often. This project is not affiliated with any company named in it.

Some questions also link to LeetCode problems that practise the underlying building blocks (rate limiting, tries, LRU caches, and so on). LeetCode has almost no full system design problems, and CodeChef and HackerRank have none that match these, so only genuine building-block problems are linked.

## Add or fix a question

All data lives in the `D` array near the bottom of `index.html`. Each item looks like this:

```json
{"t":"Design a rate limiter","s":"One-line summary.","k":"Core infrastructure","c":["Google","Amazon"],"u":"sd"}
```

- `t` title, `s` summary, `k` topic, `c` companies
- `u` (optional) key into the `SRC` object for a source link
- `p` (optional) list of `[label, url]` practice links

Pull requests that add a question with a public source are welcome.

## Support

If it helps you, you can [buy me a coffee](https://www.buymeacoffee.com/). Set `COFFEE_URL` in `index.html` to show the button; it stays hidden until you do.

## License

MIT, see [LICENSE](LICENSE).
