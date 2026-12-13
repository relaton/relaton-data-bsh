# relaton-data-bsh

Relaton dataset of the nautical publications of the Bundesamt für
Seeschifffahrt und Hydrographie (BSH), harvested from the public
bsh.de catalogue.

**Private repository — client data.** The records are grounded in public
bsh.de pages; each record cites its source URL and fetch date. Scraping
guardrails: public pages only, robots.txt/ToS respected, rate-limited;
copyright of the source pages stays with the BSH.

## Files

- `data/series.yaml` — the BSH-Nr. series inventory (the identifier
  scheme of the nautical publications);
- `data/<bsh-nr>-<slug>.yaml` — one record per publication edition.

## Identifier scheme

The BSH-Nr. is the document number of the publication (e.g. 20061 for
the Nordsee-Handbuch, südöstlicher Teil). Catalogue URL pattern:
`https://www.bsh.de/DE/PUBLIKATIONEN/_Anlagen/Downloads/Nautik_und_Schifffahrt/<taxonomy>/<Nr.>-<Titel>.html`.
