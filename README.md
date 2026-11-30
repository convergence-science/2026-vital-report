# The VIT^L Research Framework

**How a new way of sharing research can make science easier to check and build on**

VIT^L (pronounced "vital") describes the properties research outputs should have: **Versioned,
Interoperable, Timely, Auditable, AI-Actionable, Attributable,** and **Linked**. This report comes
from an Action Collaborative of the US National Academies' Roundtable on Aligning Incentives for
Open Scholarship: researchers, funders and infrastructure builders who met over a year to set out
the framework. Their two main components are **Research Assembly** (packaging modular,
machine-actionable research outputs with a visible version history) and **Signals** (auditable
checks and reviews attached to those outputs).

- **Read it online:** <https://convergescience.org/reports/vital-framework>
- **Download the PDF:** <https://convergescience.org/reports/vital-framework.pdf>

> [!IMPORTANT]
> **The report is open for public comment.** We are actively seeking feedback to fold into future
> versions. Please leave your comments on the
> [public comment version of the report (Google Doc)](https://docs.google.com/document/d/1cmiu7zyC4pGoo816T_Mj3FKXis74Jf6P9MlRVsBkjmc/edit?tab=t.z8kqz5y8r66a#heading=h.p6ayezruz3qm).
> You can also continue the conversation with us at the
> [Convergence Conference in Montreal in June 2027](https://convergescience.org).

The report is written in [MyST Markdown](https://mystmd.org/guide), previewed locally with the
Curvenote CLI, and published to the `reports` collection of the `convergence` site on
[Curvenote](https://curvenote.com) by GitHub Actions. The Convergence website reads it from
Curvenote and shows it at `/reports/<slug>`, with the article bar (date, DOI, PDF, cite), every
author, and the backmatter (acknowledgements, license, references).

## What's here

| File                  | What it is                                                            |
| --------------------- | --------------------------------------------------------------------- |
| `index.md`            | The report                                                            |
| `appendix.md`         | Appendix: background (its own page, `/reports/<slug>/appendix`)       |
| `myst.yml`            | Title, description, license, authors and affiliations, the PDF export |
| `references.bib`      | Bibliography for the citations                                        |
| `images/`             | Figures and logos                                                     |
| `vital_framework.pdf` | The built PDF, offered as the report's download                       |

The report is [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/) and open access.

## Set up

You need [Node.js](https://nodejs.org) 18 or newer. Then install the Curvenote CLI:

```bash
npm install -g curvenote
curvenote --version
```

To build the PDF you also need [Typst](https://typst.app) (`brew install typst` on a Mac).

To run the same checks as the GitHub Actions (optional), log in with a Curvenote API token from
your Curvenote account settings:

```bash
curvenote token set
```

## Edit the report

- **Text:** `index.md` and `appendix.md`. MyST is Markdown with extras for figures, callouts,
  cross-references and citations; see the [MyST guide](https://mystmd.org/guide).
- **Citations:** add the entry to `references.bib` and cite it with `[@key]` or `@key`.
- **Authors and affiliations:** in `myst.yml`, under `project.authors` and `project.affiliations`
  (with ORCID and ROR IDs where there are ones). Every author is listed on the website.
- **Acknowledgments:** keep them as the `### Acknowledgments` section; the website moves it into
  the backmatter at the end of the report.
- **The project ID** (`project.id` in `myst.yml`) links this repository to its Curvenote
  submission, so **never change it**.

## Preview locally

From the repository root:

```bash
curvenote start
```

Open <http://localhost:3000>. The page reloads as you edit. The preview uses a generic theme, so it
won't look exactly like the website, but the content, figures and any errors or warnings in the
terminal are the same.

To run the Curvenote checks the Actions run:

```bash
curvenote check convergence --kind report --collection reports
```

## Build the PDF

The PDF uses the
[Convergence PDF template](https://github.com/convergence-science/convergence-pdf-template)
(Typst) and includes both `index.md` and `appendix.md`:

```bash
curvenote build --pdf
```

It writes `vital_framework.pdf`. Commit the rebuilt PDF along with the change, so the download
matches the text.

## Publish

Publishing happens through GitHub; you don't run `curvenote submit` yourself.

1. Push your changes on a branch and open a pull request to `main`.
2. The **Curvenote preview** workflow builds a draft on Curvenote and comments on the PR with a
   preview link and the check results. Pushing more commits updates the draft.
3. Merge the PR. The **Curvenote publish** workflow submits the new version to the `convergence`
   site and publishes it straight away (there is no editorial review step on Curvenote, so review
   happens on the PR).
4. The website shows the new version within a few minutes. Curvenote keeps the earlier versions.

The report's URL on the website is its Curvenote slug (`/reports/vital-framework`), set on the
work in Curvenote; `/articles/<work id or DOI>` redirects there. While the submission is tagged
`draft` in Curvenote, the report is reachable by its URL but isn't listed on the website's Updates
page or in its sitemap.

The workflows are in `.github/workflows/` and use the `CURVENOTE_TOKEN` repository secret: an API
token for a Curvenote user who can submit and publish to the `convergence` site.
