# The American Renewal Agenda

**A complete governing plan for healthcare, education, and infrastructure. Scored, sourced, costed, and written into draft bills. Free for anyone to use.**

*Fix the Foundations · Same Rules for Everyone · Build What Lasts*

**December 2026 edition** · 112 proposals · 16 draft bills + 6 standalone bills · 661 sources · 252 pages

![The American Renewal Agenda at a glance](images/ARA-at-a-glance-01.png)

---

## What this is

A detailed, sequenced plan that is ready on day one beats improvising. The American Renewal Agenda takes that method and aims it at the things that make an ordinary life affordable.

- **Three pillars:** healthcare, education, and infrastructure, with housing counted as part of infrastructure.
- **Six commitments:** each one comes with the limit it doesn't cross.
- **112 proposals:** each one is scored on the evidence and tied to a bill. Each also has a place in a thirty-year sequence.
- **A Core Agenda:** twelve first-term priorities, each with evidence of support across party lines.
- **A published fiscal ledger:** it comes with a model you can rerun yourself.
- **A constitutional and procedural review** of every bill.

**No permission, fee, or membership required.** Run on all of it, the Core, one pillar, or a single proposal. Attribution is appreciated but not required.

## Download

Get the files from **[the latest release](../../releases/latest)**, or straight from this repository.

## Start here

| If you have | Read |
|---|---|
| Two minutes | One-Page Summary |
| Five minutes | At a Glance (eight infographics) |
| Ten minutes | Candidate Brief |
| An afternoon | Parts I–III of the full document, starting with the Core Agenda |
| A reason to doubt it | Part VI (the money), Part VII (the law), and the Source Reference Guide |

## Files

| File | What it is |
|---|---|
| `The American Renewal Agenda.pdf` | The full document. The fiscal model is attached inside the PDF (open your reader's attachments panel). |
| `The American Renewal Agenda.md` | The same document as plain text, for searching, quoting, and reuse. |
| `The American Renewal Agenda - One-Page Summary.pdf` | The whole agenda on one page. |
| `The American Renewal Agenda - Candidate Brief.pdf` | Four pages for candidates and staff: the ask, the twelve priorities, the fiscal case, and answers to hard questions. |
| `The American Renewal Agenda - At a Glance.pdf` | Eight one-page infographics: the big picture, the pillars, the commitments, the first-term priorities, healthcare, the build sequence, the money, and how to check the work. |
| `images/` | The same eight infographics as images sized for social feeds (1080 × 1350). Free to post. |
| `The American Renewal Agenda - Source Reference Guide.md` | Every source in the register with a link and what it says. It shows where the agenda cites each one and the result of a full audit, including every correction made. |
| `The American Renewal Agenda - Fiscal Model.zip` | The program, inputs, workbook, and results behind Part VI. |
| `The American Renewal Agenda - Build Kit.zip` | The scripts that build the document, the revision record, and the source audit tools. |

## How the full document is organized

| Section | Parts | What's in it |
|---|---|---|
| The Case | I–II | The argument, the principles, and the six commitments |
| The Platform | III–V | The Core Agenda, all 112 proposals at a glance, the implementation sequence, and each proposal in depth |
| The Analysis | VI–VII | The fiscal case, and the constitutional and procedural review |
| The Texts | VIII–IX | Model executive actions and the draft bills, each with notes for counsel |
| Reference | X–XII | Scoring method, source register, authorship, and glossary |

## The money, briefly

- **Ten-year cost:** the agenda adds about $1.5 trillion to deficits over FY2030–2039, interest included. The likely range is $1.1 to $1.9 trillion. For comparison, CBO puts the 2025 tax law at $4.1 trillion, and all 20,000 simulated outcomes for this agenda come in below that.
- **Taxes:** no income-tax rate rises for anyone earning under $400,000.
- **Social Security:** the payroll tax applies to earnings above $250,000. That closes about 57% of the long-range gap and protects every current benefit.

To check it yourself:

```
unzip "The American Renewal Agenda - Fiscal Model.zip" && cd fiscal-model
pip install numpy scipy openpyxl
python3 fiscal_model.py     # rebuilds the tables
python3 gen_part6.py        # rebuilds the text of Part VI
```

Every amount, factor, and source number lives in `ara_fiscal_inputs.json`. Change an assumption and rerun to see what happens to the totals.

## What this is not

- **Not legislation ready to introduce.** The bills are drafts. Amounts, rates, thresholds, and dates marked `[TBD]` are left for legislative counsel and CBO.
- **Not an official score.** The fiscal review follows CBO's conventions and shows its work. Only CBO and the Joint Committee on Taxation produce official scores.
- **Not legal advice.** None of the texts has been reviewed by government or legislative counsel. Each bill notes where its legal risks are.
- **Not a party platform or an organization to join.**

Facts, figures, and legal status are current as of October 2026 unless a later date is given. A full source audit was completed in November 2026, and the Source Reference Guide lists each correction.

## How it was made

This agenda was built with heavy use of AI. A human author set the direction, made the policy choices, and made the final calls. Claude (Anthropic) did most of the research, drafting, structure, and editorial review. GPT (OpenAI) gave independent review. Legislation on AI safety is reserved for human drafting.

Because AI gets things wrong, every claim points to a numbered source you can check.

## Corrections, criticism, and forks

This document is meant to be checked and argued with.

- **Found an error?** Open an issue. Name the page or part, quote the claim, and give the source that contradicts it. Corrections backed by evidence get made and recorded.
- **Disagree with a policy?** Also welcome. Open an issue and make the case.
- **Want your own version?** Fork it. Take what works, fix what doesn't, and publish it.

---

**Public document. Free to distribute. The ideas belong to anyone willing to fight for them.**
