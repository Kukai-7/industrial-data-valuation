# Industrial Data Valuation

**Which dataset would I improve first, and how much would I spend?**

I compare eight datasets across 17 criteria in my MSc research. I use the ranking to choose where to investigate. Then I test whether a specific improvement pays for itself.

[Try the demo](https://huggingface.co/spaces/Kukai-7/industrial-data-valuation-demo) · [Inspect the data](https://huggingface.co/datasets/Kukai-7/synthetic-industrial-data-valuation) · [Read the investment case](notebooks/03_quality_and_value.ipynb)

In a separate synthetic example, I can restore 12 missing machine IDs. At ten avoided downtime hours a year, I would fund the repair. At five hours, I would pass. The notebook shows exactly where the decision changes.

## What's in this repository

| Folder | Content |
|---|---|
| [`docs/`](docs/) | Academic summary page, published with GitHub Pages: [kukai-7.github.io/industrial-data-valuation](https://kukai-7.github.io/industrial-data-valuation/) |
| [`notebooks/`](notebooks/) | `01_valuation_framework.ipynb`, the full study on an anonymised case: 17 criteria, 8 datasets, hybrid valuation, Monte Carlo, AHP, sensitivity, top 8 improvement actions. `02_synthetic_data_generation.ipynb`, three linked synthetic tables and a worked example of the formula below. |
| [`data/`](data/) | `data/synthetic/` receives the Parquet files written by notebook 02; they are not versioned here and are published on [Hugging Face](https://huggingface.co/datasets/Kukai-7/synthetic-industrial-data-valuation) |
| [`outputs/`](outputs/) | Figures and the results table produced by notebook 01 |

## The method in one formula

The reference framework is the data valuation framework of the Horizon Europe project DATAMITE (Vyhmeister et al., 2025):

```
V = QRU × Σ(Val × ICF) / Vp
```

- **QRU**: a quality, relevance or utility score, chosen by the level of analysis. Here it is the quality side: the 17-criterion compliance score (documentation, intrinsic quality, fitness for the model).
- **Val**: the potential value of a dataset. Here it is a confidence-weighted blend of the cost, market and income approaches.
- **ICF**: the information cost fraction, which depends on how the data is used or shared (1 for a one-off transfer, below 1 for a subscription).
- **Vp**: a correction for acquisition and processing time, `Vp = 1 + tp / ta`, close to 1 when processing is light.
- **Σ**: the sum runs over the components of the portfolio (datasets, or uses of one dataset).

Notebook 01 applies the compliance score inside each approach (it adjusts the cost quality factor, the market discount and the income multiplier) rather than as an outer multiplier; notebook 02 and the [online demonstration](https://huggingface.co/spaces/Kukai-7/industrial-data-valuation-demo) apply the formula literally.

## Market context

Recent signals from outside the case point the same way as the grid: the value of data is judged first on its quality, governance and readiness for use.

- **An industry grid of the same shape.** In May 2026 Black Book Research published a European data valorisation index for healthcare IT, built from 700 IT leaders in eight markets on 18 indicators (data capture, interoperability, quality, governance, analytics, research and AI readiness, localisation, implementation). As here, value is scored criterion by criterion before it is priced.
- **A regulatory clock.** The European Health Data Space sets March 2027 for several implementing acts, before application phases in 2029 and 2031 (timeline as reported by Black Book).
- **A market taking shape.** MarketsandMarkets puts the healthcare data valorisation market at USD 0.7 billion in 2026 and USD 1.3 billion in 2031, 14.5% a year; clinical data is the largest share, cloud the fastest-growing segment.
- **Speed makes clinical data scarce, and keeps it onshore.** China hosted 45% of the new drug trials launched worldwide in 2025 (1,611 trials, Bloomberg and Norstella), with enrolment two to five times faster and costs near 30% of the usual average; Roche, AstraZeneca and Novartis now run early trials there with local partners. What a licensing partner pays for is the data package that makes a molecule credible, and two adjustments of this grid apply directly: **quality** (US and EU regulators ask to verify data collected abroad against their own standards, as the compliance score does) and **transferability** (genetic data and personal information stay under Chinese filing and export rules, so value is built on site rather than exported). A faster trial also shortens processing time, the `tp` term of `Vp`.

These are research-vendor figures for another sector, not audited: an order of magnitude and a check on method, not a price comparable. Sources: Black Book Research, ACCESS Newswire, Copenhagen, 18 May 2026; MarketsandMarkets, report on the healthcare data market, PR Newswire release 302894117, 30 September 2026; Bloomberg, 29 October 2026, as reported by Seoul Economic Daily, 30 October 2026; Morgan Lewis, *Navigating HGR and data risks in China life sciences transactions*, May 2026.

## Booking before valuing

A dataset has to be booked before it can be valued. Since 1 January 2024, China's Ministry of Finance lets companies carry qualifying data resources as intangible assets or inventory, disclosed as a roll-forward: opening, additions, reductions, closing. That is the four-column identity of the Ming state accounts, traced in [Ming–Qing Ledgers](https://github.com/Kukai-7/ming-qing-ledgers).

## What changed in autumn 2026

The watch in notebook 01 runs to November 2026. Three developments since the first version:

- **Rights registration is live but thin.** The national data property registration system has run in trial operation since 11 September 2026: 56 certificates on day one, three registration bodies, and 14 further first registrations in public notice as of 1 November. It is the link between a compliant dataset and an asset; volumes are too small to read as a market signal.
- **A new policy round.** On 3 November 2026 the national data authority announced a new three-year round of its data-use action for the next five-year plan period, with a unified national data market and market-based pricing and revenue sharing. No figures were given.
- **No move yet on international standards.** On 27 October 2026 the IASB discussed options for changing some recognition requirements of IAS 38, tested on agile software development, and took no decision. Data is still not named in the project.

Two 2026 preprints reach a similar architecture: an auditable cost basis kept apart from a commercial value that is not fair value (Blycha et al., arXiv:2606.22760), and quality modelled as management, standard conformity and realised benefit, weighted in part by AHP (Zhu et al., arXiv:2606.26186). Neither is peer-reviewed; full references are in notebook 01.

## Reproducibility

- Python 3.13; packages in [`requirements.txt`](requirements.txt).
- Fixed seed: `2026` for the Monte Carlo simulation (notebook 01) and for the synthetic data (notebook 02).
- `Run All` is enough: no external data is read, every figure is recomputed from the parameter cells.

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute notebooks/01_valuation_framework.ipynb --inplace
```

## Synthetic dataset

[huggingface.co/datasets/Kukai-7/synthetic-industrial-data-valuation](https://huggingface.co/datasets/Kukai-7/synthetic-industrial-data-valuation): three tables (`sensors`, `maintenance`, `supply_chain`) with consistent join keys, generated by notebook 02. Synthetic data generated for methodological illustration. No real industrial data.

## Known limits

- **Relative values, not a price.** Amounts rank datasets against each other; they are not an opposable price. A price would need an external benchmark.
- **Anonymised case.** The eight datasets of notebook 01 describe an anonymised industrial site; all amounts are working assumptions, consistent with each other, not accounting data.
- **The income leg dominates.** Results depend most on assumptions about future benefits; the sensitivity analysis and the Monte Carlo simulation show by how much.
- **Secondary references to check.** Some regulatory and market figures come from press reports and official statements; they are cited as published and should be checked against the primary texts.
- **Synthetic data.** The Hugging Face tables are invented for illustration and make no claim about real-world processes.

## Citation

```bibtex
@misc{kukai7_industrial_data_valuation_2026,
  title  = {Industrial Data Valuation: A Research Framework},
  author = {Kukai-7},
  year   = {2026},
  url    = {https://github.com/Kukai-7/industrial-data-valuation},
  note   = {Synthetic dataset: https://huggingface.co/datasets/Kukai-7/synthetic-industrial-data-valuation}
}
```

Citation metadata: [`CITATION.cff`](CITATION.cff).

Reference framework: Vyhmeister, E., Pietropaoli, B., Bub, U., Schneider, R. and Visentin, A. (2025). DATAMITE data valuation framework, Horizon Europe project 101092989. [arXiv:2512.07664](https://arxiv.org/abs/2512.07664).

## License

Code under the [MIT License](LICENSE). Text, figures and data under [CC BY 4.0](LICENSE-DATA.md).
