# Anime Character Profiles

*Entertainment analytics · Text & semi-structured data*

139,497 MyAnimeList characters. Their free-text 'attributes' JSON was parsed into structured fields (blood type, height, age, birthday) to see what typical character profiles look like.

**[Open the interactive dashboard](https://mgonella-alt.github.io/anime-character-analysis/)** · [Findings deck (PDF)](deck/anime-character-analysis-findings.pdf) · [PowerPoint](deck/anime-character-analysis-findings.pptx)

![Dashboard screenshot](images/dashboard.png)

## At a glance

| Characters | With a real biography (10+ words) | With structured attributes | Median height |
|---|---|---|---|
| **139,497** | **42%** | **8.6%** | **167 cm** |

## Key findings

- Only 8.6% of characters have structured attributes, and only 42% have a biography of 10+ words; 52% just say 'No biography written.'
- Type A is the most common character blood type (32%), though below its ~40% share of Japan's population. Type AB is the most over-represented (18% vs ~10%).
- Listed male characters are taller (median 177 cm) than female characters (160 cm), each a few cm above real Japanese adult averages.
- 41% of characters with a stated age are 13–17, reflecting the medium's focus on school-age protagonists.
- 'Age', 'Height' and 'Birthday' are the most commonly filled fields; labels are inconsistent (e.g. 'Blood type' vs 'Blood Type') and needed normalising.

## Data & method

- Treated the placeholder 'No biography written.' as missing; a real biography needs 10+ words (excludes stubs like 'Appears in episode 1.').
- Parsed the 'attributes' JSON string per character with json.loads; malformed entries skipped.
- Normalised field names (case, synonyms such as Birthday/Birthdate); extracted cm heights by regex, keeping 50–250 cm.
- Gender comes from the attribute where stated; blood types matched to A/B/O/AB only.
- Japan blood-type shares are widely cited approximations (A 40%, O 30%, B 20%, AB 10%) for comparison only.

**Source:** mal_characters_detailed.csv (MyAnimeList)

## Dashboard features

- KPI cards, 6 charts and a **gender filter** that recomputes everything
- Hover tooltips, a table view for every chart, light/dark mode
- Colour-blind-safe palette, no dual axes, values formatted for reading

## Repository contents

```
index.html                 interactive dashboard (self-contained, Chart.js)
data/                      raw data used
analysis/                  Python: cleaning, metrics and dashboard build
deck/                      findings deck (.pptx and .pdf)
images/dashboard.png       screenshot
```

## Reproduce

```bash
pip install -r analysis/requirements.txt
python analysis/build.py      # rebuilds index.html from data/
```

## Tools

Python (pandas, NumPy) · Chart.js · PowerPoint (native, editable charts) · GitHub Pages

---
Michael Gonella · Data Analytics Portfolio
