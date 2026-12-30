# awesome-concursos-dev

> A curated list of resources for developers building software, data and
> automation around Brazilian public-service exams (*concursos públicos*):
> official exam boards, primary sources, datasets, public APIs and open
> tools.

[Versão em português](README.md)

This is **not** a list of prep courses, study guides or "how to pass" tips.
It is a list for developers who need verifiable sources to build products,
data studies and automation about public exams — without relying on SEO
aggregators, affiliate links or edital rumours.

## Contents

- [Exam boards](#exam-boards)
- [Official sources and legislation](#official-sources-and-legislation)
- [Datasets](#datasets)
- [Public APIs](#public-apis)
- [Tools for building](#tools-for-building)
- [Maintainer projects](#maintainer-projects)
- [Editorial criteria](#editorial-criteria)
- [Contributing](#contributing)
- [License](#license)

## Exam boards

Official pages of the organizing boards. This is where the edital
(official notice), amendments, exam venues, answer keys and results live —
any automation should point here, never to a third-party copy.

- [Cebraspe](https://www.cebraspe.org.br/concursos) - Official Cebraspe exam page, with the notice, registration, answer keys and results for each selection.
- [Cesgranrio](https://www.cesgranrio.org.br/) - Official site of Fundação Cesgranrio, a frequent organizer of banking and federal exams.
- [Consulplan](https://www.consulplan.net/) - Official site of Instituto Consulplan, with notices and the candidate area for its selections.
- [FCC](https://www.concursosfcc.com.br/) - Exam portal of Fundação Carlos Chagas, common in courts, tax agencies and prosecution offices.
- [FGV Conhecimento](https://conhecimento.fgv.br/concursos) - Official FGV Conhecimento exam page, with published notices, exam papers and results.
- [FSADU](https://www.fsaduconcursos.org.br/) - Official exam site of Fundação Sousândrade, a recurring organizer in Maranhão state.
- [IBFC](https://www.ibfc.org.br/) - Official site of the Instituto Brasileiro de Formação e Capacitação, with ongoing and past selections.
- [Idecan](https://www.idecan.org.br/) - Official Idecan site, organizer of municipal, state and federal public exams.
- [Instituto AOCP](https://www.institutoaocp.org.br/) - Official Instituto AOCP site, with notices, answer keys and results for its exams.
- [Instituto Quadrix](https://quadrix.org.br/) - Official Instituto Quadrix site, frequent in professional councils and federal agencies.
- [Vunesp](https://www.vunesp.com.br/) - Official site of Fundação Vunesp, organizer of exams in São Paulo and other states.

## Official sources and legislation

Where the rules are published before they become news.

- [Diário Oficial da União](https://www.in.gov.br/) - Federal official gazette where Union authorizations, notices and appointments are published.
- [Planalto — Legislação](https://www.planalto.gov.br/ccivil_03/) - Official, updated texts of federal laws, so you cite the current rule instead of a stale copy.
- [PNCP](https://pncp.gov.br/) - National Public Procurement Portal, where hiring an exam board usually appears before the notice.

## Datasets

Public datasets for analysis, enrichment and prototyping. Always check each
dataset's license and last update before using it in production.

- [Base dos Dados](https://basedosdados.org/) - Brazilian public datalake with cleaned, queryable tables from many official sources.
- [Brasil.IO](https://brasil.io/) - Open project that collects, cleans and publishes Brazilian public datasets in reusable formats.
- [Dados Abertos do Governo Federal](https://dados.gov.br/) - Federal open-data catalogue, the starting point for locating the primary source.
- [INEP — Microdados do ENEM](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/enem) - Anonymized ENEM microdata by edition, useful for studying items, scores and exam design.
- [TSE — Dados Abertos](https://dadosabertos.tse.jus.br/) - Open electoral data from the TSE, useful for joining territory, elected offices and regional context.

## Public APIs

Interfaces for integrating Brazilian data without scraping pages that were
not built for it. Respect each service's rate limits and terms.

- [BrasilAPI](https://brasilapi.com.br/docs) - Public, open API with Brazilian data such as postal codes, company registry, holidays and banks.
- [Câmara dos Deputados — Dados Abertos](https://dadosabertos.camara.leg.br/swagger/api.html) - Official Chamber of Deputies API with representatives, bills, votes and legislative events.
- [IBGE — APIs](https://servicodados.ibge.gov.br/api/docs/) - Documentation for IBGE APIs covering localities, statistical aggregates and territorial meshes.
- [Querido Diário](https://queridodiario.ok.org.br/) - Open Knowledge Brasil platform that makes municipal official gazettes searchable, with a public API.
- [Senado Federal — Dados Abertos](https://dadosabertos.senado.leg.br/) - Official Senate open data, with senators, legislative matters and votes.

## Tools for building

Open tools that fit the typical pipeline of working with notices, exam
papers in PDF and public datasets.

- [Anki](https://apps.ankiweb.net/) - Open spaced-repetition program, a reference for building or exporting study decks.
- [Datasette](https://datasette.io/) - Open tool for exploring and publishing SQLite databases as a website and query API.
- [DuckDB](https://duckdb.org/) - Embedded analytical database that queries local CSV and Parquet, handy for large microdata.
- [Lychee](https://github.com/lycheeverse/lychee) - Fast link checker used in this list's CI to detect broken URLs.
- [pdfplumber](https://github.com/jsvine/pdfplumber) - Python library for extracting text and tables from PDFs such as notices and exam papers.
- [PyMuPDF](https://github.com/pymupdf/PyMuPDF) - Library for reading, rendering and extracting text from PDFs in document pipelines.
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) - Open OCR engine for scans and exam PDFs without a text layer.

## Maintainer projects

Transparency: the items below belong to this list's maintainer and go
through the same editorial criteria. No other project gets paid placement
or a privileged position — ordering is alphabetical in every section.

- [MetaConcursos](https://appmetaconcursos.web.app/) - The maintainer's study app for public exams, with practice questions and progress tracking.

Local projects in preparation (for example, notice metadata, Portuguese
exercises and a fitness-test calculator) do **not** get a link until they
have a public repository, a README and a license. A link to a private or
nonexistent repository is exactly the kind of item this list rejects.

## Editorial criteria

Summary; the full rules are in
[docs/criterio-editorial.md](docs/criterio-editorial.md) (Portuguese).

- **Primary source first**: exam board, agency and official gazette before any intermediary.
- **Useful to developers**: the item must help build, integrate, analyze or automate — not merely "study".
- **No spam**: no paid courses, coupons, affiliates, SEO aggregators, pass guarantees, or shortened/tracked links.
- **No piracy or personal data**: no redistributed protected material, leaked answer keys or datasets with personal data.
- **One item per PR**, with the author's relationship to the project disclosed and a factual description, without marketing superlatives.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Starter tasks are in
[docs/good-first-issues.md](docs/good-first-issues.md). Before opening a PR,
run the local validation:

```bash
python3 scripts/validate.py
python3 -m unittest discover -s tests -v
```

## License

MIT — see [LICENSE](LICENSE). The rationale for the choice (MIT instead of
CC0) is in [docs/licenca.md](docs/licenca.md) (Portuguese). Listed resources
belong to their respective owners and carry their own licenses; this list
does not represent any exam board, agency or government.
