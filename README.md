# Web Application VAPT: Method, Classification and Reporting

How I run a web application assessment: the order of the work, how I decide what counts as a finding, and how I write it up so that someone else can act on it.

Ahmed Salah Helmy. Third-year Artificial Intelligence student at Menoufia University, Egypt, focused on offensive security.

## What this repository demonstrates

- A repeatable workflow that starts at authorisation and ends at a report, with the artifact each phase produces.
- A classification discipline that keeps what was proven separate from what was suspected.
- A report structure that a client can act on, including severity, impact and evidence.
- Scope and authorisation handling, including the case where reconnaissance finds an asset nobody agreed to test.
- Two worked examples: a complete report, and a write-up of what was tested and not found.

The point of the repository is restraint. A tester who reports two findings they can prove is more useful than one who reports ten they cannot, and the second tester is a liability.

## Contents

| File | What it covers |
|---|---|
| [METHODOLOGY.md](METHODOLOGY.md) | The workflow end to end, phase by phase, with the artifact each phase leaves behind |
| [REPORT-TEMPLATE.md](REPORT-TEMPLATE.md) | The report skeleton: section order, the per-finding block, the evidence index |
| [FINDINGS-TAXONOMY.md](FINDINGS-TAXONOMY.md) | Confirmed, potential and informational, how to tell them apart, and how CVSS scores the confirmed ones |
| [SCOPE-AND-AUTHORISATION.md](SCOPE-AND-AUTHORISATION.md) | Scope definition, rules of engagement, and what to do with an asset outside the boundary |
| [examples/example-report.md](examples/example-report.md) | A complete report on a fictional target, with four invented findings |
| [examples/negative-results.md](examples/negative-results.md) | How to write up what was tested and not found, and why it belongs in the report |
| [docs/img/](docs/img/) | The five diagrams, as SVG, used in the documents above |

![Repository layout: README, methodology, report template, findings taxonomy, scope and authorisation, an examples folder with two files, and a docs folder of diagrams.](docs/img/repo-structure.svg)

*Figure 1. Repository layout. The four documents are read in the order of an assessment: scope first, then method, then classification, then the report.*

## How the documents fit together

An assessment moves in one direction. Scope and authorisation decide what may be touched. The methodology decides what gets looked at and in what order. The taxonomy decides what survives into the report and in which class. The template decides how it is written. The examples show all four applied to one fictional target.

If you are reading this as a hiring manager, the two files worth your time are `FINDINGS-TAXONOMY.md` and `examples/negative-results.md`. They show the part of testing that is judgement rather than tooling.

## A note on the examples

Every target, hostname, finding, CVSS vector and evidence file in `examples/` is invented. The example target `acme-portal.example` uses `.example`, a top-level domain reserved by [RFC 2606](https://www.rfc-editor.org/rfc/rfc2606) for documentation, so it cannot resolve to a real system.

No client name, real hostname, IP address, storage bucket or finding from any real engagement appears anywhere in this repository, in the prose or in the diagrams. That is deliberate. Findings belong to the client who authorised the test, and publishing them is their decision, not mine.

## What this repository is not

- It is not a claim of production experience. These are constructed examples, not client work.
- It is not a scanner walkthrough. Tools appear in the methodology because they are part of the workflow, but the method is about what you do with their output.
- It is not a complete testing guide. It covers web applications at the level I have worked at, and says so where coverage stops.
