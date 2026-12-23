
---
title: "Intelligent Document Processing"
date: 2026-12-23
draft: false
description: "An intelligent document processing system for import/export customs declarations: PDF parsing, cross-document validation, and multi-template Excel automation."
tags:
  - Python
  - pdfplumber
  - Excel COM
  - Tkinter
  - Selenium
  - SharePoint
showToc: true
TocOpen: true
---

**An intelligent document processing system for import/export customs declarations**

A Windows desktop tool that helps the customs team automatically cross-check and transcribe daily invoice (CI) and packing list (PL) PDFs into the multiple Excel templates required by customers and customs brokers, then publishes the results back to OneDrive. This used to be done by hand, cell by cell.

<!--more-->

## Situation

The customs team used to manually cross-check quantities, unit prices, weights, and item codes on PDF documents, then transcribe them cell-by-cell into several different Excel templates (Custom declarations, Export Notices, Booking forms, SI shipping instructions, etc.). This was error-prone and slow, especially at higher document volumes.

What makes this hard is that customer PDF formats aren't fixed: two layouts show up mixed together, fields are occasionally missing, and line-wrapping is inconsistent. On top of that, the operator isn't technical and can't be expected to read a stack trace, while the customs broker only cares whether the final Excel file is correct, not how it was produced.

## Target

The goal was a desktop tool that automatically cross-checks and fills in the required templates, freeing the customs team from manual transcription. Given the constraints, the core design principle had to be: **when in doubt, reject rather than silently produce a wrong or incomplete result** — because the output is an official customs document, and a silent error there is far more costly than the system stopping and asking for manual review.

## Action

### 1. Workflow

1. **Input source**: Local folder, or a OneDrive / SharePoint link with a list of delivery note numbers to process. The link path triggers a login only when needed, and PDFs are deleted right after use — nothing is cached locally, per the customer's data-handling requirements.
2. **Pairing**: Each delivery note number must have exactly one CI (invoice) and one PL (packing list). After pairing by delivery note number, order numbers and invoice numbers are cross-checked to make sure the right documents are matched.
3. **Parsing**: PDF text is extracted into structured fields — item code, quantity, unit price, weight, country of origin, etc. The parser has to handle two customer document layouts, detected from content rather than filename.
4. **Export + Excel**: Based on the templates the operator selects (Custom / Notice / Booking / SI / Customs_C), data is written into a fresh copy of the template via Excel COM, then every cell is re-verified before the file is published — if verification fails, nothing gets published.
5. **Summary & Publish**: Produces a batch summary for the customs broker (which documents were processed, which were skipped and why), and a detailed processing log for maintainers; results are published to a local folder or uploaded back to OneDrive.

### 2. Key Challenges & Design Decisions

**Real-world documents are messier than expected**

The same customer's PDFs mix two different layouts; item codes and country names sometimes get hard-wrapped across two or three lines because of column width; some documents are missing a field; one case even had a file named "CI" that was actually a PL.

These are document-level inconsistencies, not code logic bugs — there's no single generic error-handling trick that fixes them once and for all; the patterns only emerge from a large number of real samples. The approach: detect layout from content, not filename, and record every parsing rule's origin — which real case triggered it — in an `AGENTS.md` business-rule changelog, so future maintainers know why a rule exists and don't remove it carelessly.

**"Reject rather than guess"**

For example, some documents simply provide no way to compute weight per item code — only a batch total. Once the system starts guessing or splitting evenly, a wrong guess ends up in an official customs document, which is a far worse outcome than the system erroring out and asking for manual intervention.

The resolution: whenever a value can't be derived or doesn't reconcile, reject the whole document or batch by default, with a clear Chinese-language reason. For the rare, genuinely unavoidable gaps (a field that truly can't be split), the system writes an explicit `N/A` placeholder that's obviously not real data, rather than silently leaving it blank or fabricating a number.

**Excel isn't a "file" — it's a live Office application**

Excel COM automation runs into a long list of intermittent issues: files locked and returned read-only, objects returned without type information when Excel is busy (causing confusing Python errors), merged cells that can't be cleared directly, protected sheets that block formatting changes — none of which reproduce reliably on demand. On top of that, the tool can't use openpyxl to edit the template directly, since that would break controls/formatting the customer requires the template to retain.

The approach: always copy a fresh template before writing (never reuse a file that might be half-broken), auto-retry known COM errors with backoff, wrap COM objects with a dedicated type-repair layer, and only overwrite formulas in explicitly whitelisted cells — leave every other formula cell untouched.

**Templates and business rules change — the code can't be repackaged every time**

Customers and the business side periodically adjust template columns, rows, and reference tables — sometimes replacing a whole reference table. If field positions were hardcoded, every template change would require a code change, a repackage, and a reinstall for the operator — slow and risky.

The approach: locate key template fields by finding header text and applying an offset, rather than hardcoding cell addresses, so a config file can be dropped in on-site to adjust rules without a new release. Any genuine code change still gets documented first in `AGENTS.md` — why it changed, which real case triggered it — so rules stay traceable and don't drift.

**Different roles need different information**

The operator isn't technical and a stack trace only causes panic; the customs broker only cares about the final file. The system layers information by role: the operator's UI only shows "done / partially done / failed" with a human-readable Chinese reason; all technical detail goes into a separate processing log for maintainers; the batch summary handed to the customs broker only answers "which documents weren't processed, why, and where the PDF is" — no internal implementation detail is exposed.

## Result

### What Was Built

- Automatic detection of two customer PDF layouts, with mixed-layout batches processed without error.
- Support for 5 output template categories: Custom declarations, Export Notices (further split into Truck / Cassette / HKLC variants), Booking forms (multiple templates by destination), SI shipping instructions (Air HK / HKLC channels), and Customs_C statements (mapping item codes to material types via a reference table, with automatic aggregation of quantity/weight by material).
- Both local-folder and OneDrive / SharePoint link input sources, with on-demand login and no local caching for the link path.
- Per-document failure isolation within a batch — one bad document is skipped without affecting the rest, and the broker-facing summary clearly flags what was skipped and why.
- A maintainer-facing processing log covering every step from download through parsing, export, and publish, distinguishing document/template issues from actual software bugs.
- Packaged as a standalone Windows `.exe` so non-technical operators can run it with a double-click, with no dependency beyond Python and Excel.
- A test suite covering real-world scenarios (multiple item codes, wrapped fields, row-overflow insertion, Excel COM verification, etc.), run as a regression check before and after changes.

### Technology Stack

| Category | Technologies |
|---|---|
| PDF Parsing | pdfplumber, regular expressions |
| Excel Automation | openpyxl, pywin32 (Excel COM) |
| Desktop UI | Tkinter |
| Cloud Integration | Selenium, SharePoint REST API, Requests |
| Language | Python |

### Limitations and Future Work

- The parsing rules are built reactively from real documents seen so far; new customers or document formats will likely require new rules — this isn't a system that's "done" and maintenance-free.
- A few fields are explicitly flagged for manual review by deliberate business decision (e.g. certain legacy fields in older templates) — not a technical limitation, but a conscious choice to keep them manual for now.
- EDI-related functionality currently exists only as a UI placeholder; which downstream system to integrate with and what output format to produce is still pending business requirements.

### Lessons Learned

This project confirmed a principle I now treat as non-negotiable: **in any automation system that produces official business documents, rejecting is always safer than guessing.** Once a system starts making judgment calls on a human's behalf, the real risk isn't insufficient efficiency — it's silently producing a document that looks fine but is wrong, an error that usually only surfaces once it reaches the customs broker or customer, far more costly than the system stopping and asking for a human to step in. The other takeaway is that rule traceability matters just as much: if the real-world case behind each parsing rule isn't documented, even the original author eventually forgets why the rule exists, and nobody feels safe changing it.
