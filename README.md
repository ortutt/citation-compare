# Citation Compare

**Live tool:** [ortutt.github.io/citation-compare](https://ortutt.github.io/citation-compare/)

Citation Compare is a lightweight web tool for looking up how an academic article's citation count compares to other publications in the same context. Enter a DOI or article URL to get instant citation benchmarking from two independent data sources.

---

## What It Does

For any article identified by DOI or URL, Citation Compare retrieves:

- **Citation count** from CrossRef and OpenAlex
- **Journal percentile** (CrossRef): where the article ranks among all articles published in the same journal and year, based on CrossRef citation counts
- **Subfield percentile** (OpenAlex): where the article ranks among all articles in the same subfield and year, normalized by OpenAlex's `citation_normalized_percentile`
- **Article metadata**: title, authors, journal, and publication year
- A direct link to the article's OpenAlex page

---

## Data Sources

| Source | What it provides |
|---|---|
| [CrossRef](https://www.crossref.org) | Article metadata, citation count, journal/year percentile |
| [OpenAlex](https://openalex.org) | Citation count, subfield-normalized percentile, subfield classification |

Both APIs are free and open. No API key is required.

**Note:** CrossRef and OpenAlex citation counts often differ. CrossRef indexes citations deposited by participating publishers; OpenAlex draws on a broader set of sources including PubMed, institutional repositories, and preprint servers. Neither is a complete count.

---

## How to Use

### Basic lookup
1. Go to [ortutt.github.io/citation-compare](https://ortutt.github.io/citation-compare/)
2. Paste a DOI (e.g. `10.1017/S0003055422000338`) or a full article URL into the search box
3. Click **Look up** or press Enter

### Pre-filled link
You can link directly to a pre-loaded result by appending the DOI as a query parameter:

```
https://ortutt.github.io/citation-compare/?doi=10.1017/S0003055422000338
```

This also accepts full article URLs:

```
https://ortutt.github.io/citation-compare/?doi=https://doi.org/10.1017/S0003055422000338
```

---

## Limitations

- Percentile calculations are based on articles indexed in CrossRef and OpenAlex respectively; journals or articles with incomplete indexing may yield inaccurate percentiles
- Very recently published articles may have few or no citations in either database
- The tool is designed for journal articles; other work types (books, chapters, preprints) may return partial results

---

## How to Cite

If you use Citation Compare in your research or reference it in academic work, please cite it as:

> Tuttnauer, O. (2025). *Citation Compare* [Web application]. Retrieved from https://ortutt.github.io/citation-compare/

Or in BibTeX:

```bibtex
@misc{tuttnauer2025citationcompare,
  author       = {Tuttnauer, Or},
  title        = {Citation Compare},
  year         = {2025},
  howpublished = {\url{https://ortutt.github.io/citation-compare/}},
  note         = {Web application}
}
```

---

## Author

Developed by [Or Tuttnauer](https://www.ortuttnauer.com), Postdoctoral Fellow at the Mannheim Centre for European Social Research (MZES), University of Mannheim, with assistance from Claude (Anthropic).
