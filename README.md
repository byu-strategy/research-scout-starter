# Research Scout: Starter Kit

Build a live literature-scanner web app with Claude Code. This is the hands-on exercise for the AOM 2026 PDW "When Anyone Can Build" (Session 17524). Full instructions: https://byu-strategy.github.io/aom-2026-pdw/

## What you'll build

A web app where you type a research topic and get back real papers from OpenAlex (the open index of ~250M scholarly works): titles, authors, venues, years, citation counts, DOIs, plus a chart of publication volume by year. Save papers to a shortlist. Export BibTeX. Deploy it to a live URL.

## Quick start

1. Open this folder in VS Code, start Claude Code, and paste the starter prompt:

> Build a single-page web app called Research Scout. It lets me type a research topic and search the OpenAlex API for academic papers, showing title, authors, venue, year, citation count, and DOI for each result, sorted by citations. API pattern: `https://api.openalex.org/works?search=TOPIC&filter=from_publication_date:2022-01-01&sort=cited_by_count:desc&per-page=25`. No API key needed. Keep it one HTML file with inline CSS/JS, clean and readable design.

2. Open the file it builds. Search something. It works.
3. Iterate. Ideas, in rough order of wow:
   - A publication-trend bar chart by year (add `&group_by=publication_year` to the API call)
   - Filter by venue or year range
   - A "shortlist" pane: star papers, they persist in localStorage
   - Export the shortlist as BibTeX
   - Compare two topics side by side
   - Make it look good on your phone
4. Deploy: ask Claude Code to push the project to a new GitHub repo, then import it at vercel.com. You now have a live URL. Open it on your phone.

## If the conference wifi dies

`sample-data.json` in this folder contains 37 real papers (with abstracts) on AI and the future of work, pulled from OpenAlex. Format: `{ "works": [ { title, authors, year, venue, cited_by_count, doi, abstract, ... }, ... ] }`. Ask Claude Code to load results from this file instead of the API; it is a one-line swap. Bonus: these 37 papers are the evidence base for this workshop's research-questions discussion, so browsing them in your own app is not wasted time.

## Requirements

Laptop, VS Code with Claude Code working (see the setup page on the workshop site), and a GitHub + Vercel account for the deploy step. No coding experience needed.
