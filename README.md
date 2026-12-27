# CommunityOne Navigator: Claude mockup

A clickable mockup of a new homepage for [CommunityOne Navigator](https://www.communityone.com), "a nonprofit, nonpartisan navigator for your local government."

It is one page (`index.html`) plus pictures (`pics/`). There is nothing to build or install.

## Open it

- **On the web, once GitHub Pages is on:** https://jcbowyer.github.io/navigator-claude-mockup/
- **On a computer:** run `python3 -m http.server 8000` in this folder, then open http://localhost:8000

An internet connection is needed for React and the fonts.

## Reviewing it with an AI

Read [TESTING.md](TESTING.md) first. It says what to look at, what is real, and what is known to be unfinished.

## Pages

| Page | What it does |
|---|---|
| Feed | Recent local decisions in plain words |
| Reels | Six meetings cut into short moments |
| Reels, then Topic map | What came up, when, and where in the city |
| Your town | A local front page for one town |
| Maps | Figures by state, and by county for Alabama |
| Meetings | A list with filters, and a details page for each |

<details>
<summary>Where the content comes from</summary>

- Decisions, transcripts and meeting pictures: communityone.com, city recordings and city minutes
- City, county and state outlines: U.S. Census Bureau
- Place lookups: U.S. Census Bureau and OpenStreetMap contributors
- Subject counts were sorted by AI and contain mistakes

</details>
