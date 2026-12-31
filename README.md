# Nick Fotsch

I build local-first desktop apps for project teams. They read scanned documents with offline OCR, and I package them as Mac and Windows installers.

## Currently building

A beta desktop app for reviewing bids. It lines up each bidder's totals, revised bids, exclusions, and missing prices, and links every finding to its source page.

```text
bid documents (typed PDFs, scans)
  -> extract text (Tesseract OCR for scans)
  -> extract totals, line items, exclusions
  -> cross-check written amounts and line-item math
  -> review screen, Excel, PDF (each finding cites a page)
```

- Runs offline by default (No AI). Teams can choose Standard AI or Company-Approved AI.
- Uncertain totals get flagged for the PM to check. A missing price stays blank, never $0.
- It compares bids. It doesn't rank bidders or pick a winner.

## AI-to-rules distillation

I use AI to teach the No AI code. When AI catches something the rules missed, I distill it into a deterministic rule, so the offline app keeps improving without needing AI at run time.

## How I work

Coding agents write most of the code. I write the evals and answer keys, and I approve each change after comparing before-and-after scores. A separate harness grades every change on held-out bids, to catch fixes that only work on the documents I tuned them on.

Stack: Python, JavaScript, Tesseract OCR, Mac and Windows installers.

Background: Petroleum engineer (50+ refinery, pipeline, and terminal projects at Par Pacific; the $1.2B+ Red Hill defueling mission at NAVFAC), then B2B and federal sales. [LinkedIn](https://www.linkedin.com/in/nick-fotsch-0a84b4b5)

