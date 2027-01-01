# CrunchME visual notebooks

This repository contains the public, reproducible Python notebooks behind selected CrunchME
visuals. Each notebook is available in [`notebooks/`](notebooks/) and can be opened directly in
Google Colab from this repository.

## Using a notebook

1. Open a notebook through its Google Colab link on the corresponding CrunchME visual.
2. Replace `your.email@example.org` with a valid contact email before making PubMed Entrez API
   requests.
3. Run the notebook. Its output is an analysis snapshot; source records can change over time.

The notebooks intentionally contain no personal contact details, access tokens, API keys, or
private Drive paths. The separate CrunchME website repository is the canonical working source;
this is its public notebook release.

## Licensing

- Executable code in notebook code cells is licensed under the [MIT License](LICENSE-CODE).
- Notebook prose, methodology, and generated visual content are licensed under
  [CC BY 4.0](LICENSE-CONTENT.md). Attribute content to CrunchME and link to the applicable
  visual or this repository.
- Data obtained from external sources remains subject to the terms of those sources.

### Six country publication comparisons: 2026-11-30-01 to 2026-11-30-06

These notebooks reproduce the 2000–2025 first-author comparisons for the United States,
Australia, Germany, Netherlands, Norway and Austria. Each independently recounts all
260 plotted points from an embedded factual disease–PMID list. No credentials or private
files are needed. They do not repeat live retrieval or automatically reclassify author
affiliations. Global search IDs were frozen on 23 November 2026; additional metadata and
country evidence were reviewed through 30 November. Missing or ambiguous affiliations
are excluded. Global coverage checks do not measure national recall. Country and disease
memberships can overlap, so totals must not be added. No article prose or author addresses
are distributed. Dated NLM attribution, non-endorsement and source-rights notices are
included in each notebook. The UK comparison was subsequently reviewed on 1 January 2027.

## Contents

### December country publication comparisons: 2026-12-10-01 to 2026-12-10-08

The eight notebooks cover Canada, Sweden, Finland, France, Spain, Portugal, Italy
and New Zealand, in that order. Each recounts 260 annual and cumulative values
from an embedded list of disease and PubMed identifiers for 2000–2025. Country
means a qualifying first-author affiliation, not every country that contributed
to the research. The notebooks use the same frozen global search as the November
series; no credentials or private files are needed to reproduce the chart.

### Swiss publication comparison: 2026-11-30-07

The Switzerland extension uses the same frozen global PubMed search population
and 2000–2025 scope. Its executed notebook recounts all 260 plotted points from
11,309 factual disease–PMID memberships, including 32 papers mentioning M.E.
An additional Swiss local-language and historical-institution address review
applies to every disease. Rules and public source links are recorded in the
method. Pooled mixed-country addresses remain excluded. No author addresses,
abstracts or full text are distributed. Global coverage diagnostics are not
national recall estimates. The earlier six country snapshots are unchanged.

[`notebook-manifest.json`](notebook-manifest.json) maps each published CrunchME visual ID to its
notebook file. The public repository deliberately excludes notebooks that do not yet underpin a
published visual.

### UK clinical trials: 2026-10-29-01

The UK trial-registration notebook downloads current records from ClinicalTrials.gov, ISRCTN
and the EU Clinical Trials Register when run. It contains no bundled registry extract or quoted
source passages. The published visual uses records retrieved on **29 October 2026**; later runs
can differ as registrations are added, updated or corrected. Changed review cases stop export
pending reconciliation. Runtime downloads remain subject to each registry's terms.

No Drive mount or local source files are needed. Brutel fonts are optional and must be supplied
under an appropriate licence; a free font fallback is available. Only the chart, aggregate tables
and run metadata are exported by default. Private frozen inputs and record-level audits are not
published in this repository.

### Global charity income: 2026-11-14-01

This notebook reproduces the selected-charity income overview for financial years
ending 2000–2024, using the source-linked snapshot reviewed on 18 November 2026.
It needs no BigQuery access, private files or credentials. It includes whole-charity
income, not research spending or a complete worldwide funding census. Earlier
coverage is thinner and some transfers remain unresolved. The notebook preserves
reported amounts, derived period-average ECB conversion factors and signed
adjustments separately. Source documents are linked, not redistributed.

ECB rates are available free from the
[ECB](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html).
Conversion factors and converted income are CrunchME calculations, not ECB charity
statistics. ECB material retains its own reuse conditions, including notices for
paid distribution; CrunchME's content licence does not override them.

### UK-led publications: 2026-11-23-01

This notebook reproduces the 2000–2025 cumulative UK-first-author publication
comparison from a reviewed list of PubMed IDs retrieved on 23 November 2026.
Revision 2026-11-23-01.02 uses the same worldwide search as the other countries.
The 1 January 2027 affiliation review identified 984 eligible ME/CFS papers.
It needs no private files or credentials. Its embedded factual list contains no
article abstracts, full text or author addresses. It recounts all 260 plotted
points, with saved queries and historical coverage checks. It does not repeat live
searches or automatically resolve author affiliations. Refreshing the source
evidence requires a new retrieval and review.

Source: PubMed, US National Library of Medicine. This snapshot may not reflect
NLM's most current or accurate data. NLM does not endorse or warrant the analysis.
Author-location checks use PubMed Central and ROR, with GeoNames location
information. [Full sources and terms](https://crunchme.org/visuals/2026-11-23-01/uk-me-cfs-publications-comparison).

## Contact

Rory Preston — [rory@crunchme.org](mailto:rory@crunchme.org)
