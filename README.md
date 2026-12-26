<div align="center">

# Quick Civil Lab Suite

**Soil mechanics lab calculators that run in the browser, with no build step.**

![Platform](https://img.shields.io/badge/platform-web-blue)
![License](https://img.shields.io/badge/license-MIT-green)

[Open the suite](https://quick-civil-lab-suite.vercel.app/) · [Tools](#tools) · [Run it locally](#run-it-locally)

</div>

A set of browser-based soil mechanics calculators for civil engineering work: Atterberg limits, Proctor compaction, sand cone density, sieve analysis, soil classification and stress calculations. Each tool is a single static page, so it opens instantly and works offline once loaded.

## Tools

| Page | What it calculates |
| --- | --- |
| `index.html` | The hub that links every tool. |
| `atterberg.html` | Atterberg limits: liquid limit, plastic limit and plasticity index. |
| `proctor.html` | Proctor compaction test. |
| `sand_cone.html` | Sand cone field density. |
| `sieve.html` | Sieve analysis and grain size distribution. |
| `soil_class.html` | Soil classification. |
| `stress_test.html` | Stress calculations. |

## Run it locally

Open `index.html` in a browser, or serve the folder with any static server. There is no build step and no dependency to install.

## Requirements

- Any modern browser.
- Nothing else: no server, no account, no build tools.

## Project structure

```
quick-civil-lab-suit/
├── index.html        the hub page
├── atterberg.html    Atterberg limits
├── proctor.html      Proctor compaction
├── sand_cone.html    sand cone field density
├── sieve.html        sieve analysis
├── soil_class.html   soil classification
├── stress_test.html  stress calculations
└── CNAME             the Vercel domain
```

## Branches and releases

`main` is the only branch. The site is deployed from the repository root on Vercel as a static project with no build command, so every push to `main` is the release.

## License

MIT.

<div align="center">

**brought to you by [Instinct](https://instinct.com)**

</div>
