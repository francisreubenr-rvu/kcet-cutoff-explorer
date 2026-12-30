<p align="center">
  <img src="docs/images/banner.webp" alt="KCET Cutoff Explorer: 7,821 course records. Your rank in, your options out." width="100%">
</p>

Enter your KCET rank and reservation categories, and see which colleges and courses in Karnataka were within reach in 2023, 2024 and 2025. It runs in one HTML page, with no account and no server, and your rank stays in your browser.

![Engineering cutoffs for rank 15,000 across three categories](docs/images/engineering.webp)

## What it covers

| Programme | Course records | College codes |
|---|--:|--:|
| Engineering and architecture | 3,339 | 264 |
| BSc Nursing | 3,653 | 676 |
| B.Pharma | 707 | 164 |
| Pharm.D | 122 | 43 |

Cutoffs are listed by allotment round (mock, round 1, round 2 and final) and by category. Not every college has every round.

## What it does

- **Marks every cutoff against your rank.** Green is within reach, amber missed by 2,000 ranks or fewer, and grey is out of reach.
- **Compares categories side by side.** Pick any of the 24 reservation categories and each becomes a column.
- **Filters and sorts.** Search by college, course or code, then narrow by location, round or eligible seats only.
- **Shares by link.** Your ranks, categories, tab and round live in the address, so a bookmark or a sent link opens the same view.
- **Works from the keyboard.** `/` searches, the left and right arrows change page, and `Esc` clears.

<details>
<summary>BSc Nursing view</summary>

![BSc Nursing cutoffs](docs/images/nursing.webp)

</details>

## Run it

There is nothing to install or build. The page loads its data with `fetch`, so open it through a local server rather than by double-clicking the file:

```bash
git clone https://github.com/francisreubenr-rvu/kcet-cutoff-explorer.git
cd kcet-cutoff-explorer
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Files

```text
index.html      the whole app: markup, styles and script
data.json       cutoffs for all four programmes
docs/images/    pictures used on this page
```

Each record in `data.json` looks like this. Ranks sit under a round, then a category code:

```json
{
  "code": "E005",
  "college": "R. V. College of Engineering Bangalore",
  "course": "Mechanical Engineering",
  "location": "Bangalore",
  "distance": "15",
  "nirf": "13",
  "cutoffs": { "2025 Final": { "gm": 5812, "2ag": 19179, "3bg": 9690 } }
}
```

## Before you rely on it

This is an independent project, not a Karnataka Examinations Authority service. Past cutoffs are a guide and never a guarantee of a seat, and some colleges appear twice because the source records spell them differently. Check the [KEA website](https://cetonline.karnataka.gov.in/kea/) before you lock in options.
