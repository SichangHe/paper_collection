# paper collection conventions

(authored by agents unless marked 🧑)

The repository commits extracted paper text. PDFs are local working files only and are ignored by Git. Papers obtained through paywalled USC library access stay out of this public repository, including their extracted text.

Text copied into this collection comes from the literature collector's validated text files, normally produced with `pdftotext`; when a source required the workflow in `PDF_TO_MARKDOWN.md`, its Markdown was produced by the documented ChatGPT OCR conversion. Each paper uses the layout `TITLE, AUTHORS, VENUE, YEAR/TITLE, AUTHORS, VENUE, YEAR.md`.

## Which papers stay

🧑 "should be cleaned up and have only hundreds of PDFs. Things like thesis, journal papers that are not widely cited should be removed."

🧑 "aggressively pruned. We just need a record saying the paper is useless in my notes unless it is really useful."

🧑 "if the paper is useful, and especially if it's from a prestigious. Venue, we should download it without having to ask me."

The first rule that matches decides:

1. named in class notes, reading notes, one of our drafts, or running work: stays
2. thesis: goes
3. judged in the November 2026 cleanup: that decision holds, with 2 corrections
    - a kept paper goes when the October review was unsure its topic fits our research and none of our notes use it
    - a removed paper stays when November had no citation count for it, and it turns out to meet rule 5 or 6
4. used in a focused research note (one that names at most 30 papers): stays
5. strong venue, and published since 2025, downloaded for our research since November 2026, or cited at least 100 times: stays
6. cited at least 200 times, or published since 2022 with at least 30 citations per year: stays
7. everything else goes

Copies of one paper share one decision. "Goes" means moved, not deleted: text to `archive/`, with the title and reason in [ARCHIVE.md](ARCHIVE.md). Lists that name every paper we ever read, like the paper takeaways in the notes, do not count as use. Citation counts come from Semantic Scholar and Crossref.
