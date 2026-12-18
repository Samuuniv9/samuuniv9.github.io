# Samuel Nubéry: portfolio

Data Engineer in Training | Market and Territorial Data Systems

I build data systems that turn fragmented operational and market data into clear decisions for small businesses and local governments.

Based in Guadeloupe, France. OpenClassrooms Data Engineer program, expected May 2027.

## Projects

OpenClassrooms program: 5 projects validated out of 12. The Seattle project still needs its API online.

| Project | Main result | Status | Evidence |
|---|---|---|---|
| [North Star Business (NSB), Cycle 1](projects/nsb-cycle-1.html) | 169 survey responses, 1,337 product votes, 4 of 25 drinks shortlisted | Consumer discovery completed, bakery pilot in design | [Survey gateway](https://github.com/Samuuniv9/nsb-gateway), Zenodo release in preparation |
| [NSB dashboard](projects/nsb-dashboard.html) | Interactive decision rule, product names hidden | Published as totals only | None |
| [Bakery survey](projects/bakery-survey.html) | 8 answers from bakeries, 39 shops tracked since 2024 | Published as totals only | None |
| [Bakery Product Test Network](projects/bakery-pilot.html) | None yet | Pilot in design | None yet |
| [SuperSmartMarket](projects/supersmartmarket.html) | €9,057 revenue gap traced to 1,379 late entries | Completed and validated | [Code](https://github.com/Samuuniv9/supersmartmarket-sales-audit) |
| [Medical data migration](projects/medical-migration.html) | 55,500 admissions migrated, 24 automated tests | Completed and validated | [Code](https://github.com/Samuuniv9/migration-donnees-medicales-mongodb) |
| [NosCités](projects/noscites.html) | 105,858 listings on a two-shard cluster | Completed and validated | [Code](https://github.com/Samuuniv9/noscites-mongodb) |
| [Laplace Immo](projects/laplace-immo.html) | 34,169 property sales in four tables | Completed and validated | [Code](https://github.com/Samuuniv9/laplace-immo-sql) |
| [Academy EdStats](projects/academy-edstats.html) | 216 countries and territories narrowed to 10 | Completed and validated | [Code](https://github.com/Samuuniv9/edstats-market-preselection) |
| [Seattle building energy](projects/seattle-energy.html) | Test R² of about 0.67 | Model complete, API going online next | Not yet published |

## How the evidence is organized

- **Portfolio:** business problem, method, results and lessons
- **GitHub:** code, architecture, tests and history
- **Zenodo:** citable releases and anonymized or aggregated data (first release in preparation, no DOI yet)

Names, phone numbers, raw answers, supplier terms, margins and private bakery data are never published.

## Preview locally

Open `index.html` in a browser, or run:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Structure

```
index.html        English home page
projects/         English project pages
fr/               French version of every page
assets/           styles, fonts and diagrams
```

Plain HTML and CSS, with no build step. Fonts are Archivo and Source Sans 3, under the SIL Open Font License.
