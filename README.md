# Nick Fotsch

I build local-first AI tools for project teams. They run on a laptop, keep sensitive files private, and show where every answer came from, so users can trust what they see.

**Background:** Petroleum engineer. Five years running 50+ refinery, pipeline, and terminal projects at Par Pacific, then the $1.2B+ Red Hill defueling and closure mission at NAVFAC, then B2B and federal sales. I've sat on both sides of a bid.

**What I'm building now:** a desktop app that helps project managers review bids on public infrastructure projects.
- Reads every bid, including scanned pages, and lines up bidders side by side: totals, revised bids, exclusions, and missing prices (blank, never $0).
- Links every finding to the exact page in the bid, so a PM can check it in one click.
- Works fully offline with no AI, or with AI the team chooses, including AI their company has already approved.

**Stack:** Python, JavaScript, offline OCR (Tesseract), Mac and Windows installers.

**AI-to-rules distillation:** I run AI and the rules-only version on the same real bids and grade both against answer keys (evals). When AI catches something the rules missed, I distill it into a deterministic rule, test it on bids it's never seen, and keep it only if nothing else breaks. The offline version keeps getting smarter without sending anything to AI.

[LinkedIn](https://www.linkedin.com/in/nick-fotsch-0a84b4b5)
