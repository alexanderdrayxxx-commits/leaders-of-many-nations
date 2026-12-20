# Leaders of Many Nations

A men's mental health and life transformation NGO, launching in Nigeria. Its core idea is "shoulder-to-shoulder" healing: men open up more easily while doing something together, so fitness, gaming, and career networking are the front doors to peer support and clinical care.

**Stage (Dec 2026):** pre-launch. The priority is a calming vision website for fundraising and support-building, followed by NGO registration.

## What's here

| Path | What it is |
|---|---|
| [`docs/concept-brief-v1.md`](docs/concept-brief-v1.md) | Concept Brief v1.0: problem, thesis, five pillars, blind spots, roadmap, open founder questions |
| [`docs/nigeria-landscape-report.md`](docs/nigeria-landscape-report.md) | Nigeria men's mental health landscape research (Nov 2026): data gaps, law, regulation, competitors |
| [`docs/decisions.md`](docs/decisions.md) | Decisions and status log |
| [`website/index.html`](website/index.html) | Vision website v1: night-to-dawn sky, breathing exercise, five pillars, roadmap, founding-circle signup |
| [`website/samples/`](website/samples/) | 3D (Three.js) design directions: Tidewater, Cairn Circle, Above the Clouds, Shoreline, Good Company |
| `website/samples/v1/` | First versions of the 3D samples, before the art upgrade |
| `website/samples/previews/` | Screenshots of the upgraded samples |
| `website/samples/assets/` | Founder avatar photo and head-turn video used by Good Company |

## Viewing the website

Every page is a single self-contained HTML file with no build step. Open it in a browser, or serve the folder:

```sh
cd website && python3 -m http.server 8000
# then open http://localhost:8000 and http://localhost:8000/samples/shoreline.html
```

The 3D samples load Three.js from a CDN, so they need an internet connection.

## Known gaps
- The signup form does not save anything yet; no mailing service is connected.
- The footer points to emergency services (112) only; there is no live helpline yet.
- The name and the amber/night palette are provisional.
