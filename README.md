# 50 Before 50

Planning my 50 before 50.

A strategic US travel atlas with 50 states, 72 trip options, 419 experiences, 76 seasonal entries, 27 preference categories and 11 research bookmarks migrated from the existing planning workbook.

## Run locally

No dependencies or build step. Clone the repository, then run `python3 -m http.server 8000` in the repository root and open http://localhost:8000. Do not open index.html via file:// because the app loads data.json using fetch.

## Deploy

GitHub Settings → Pages → Deploy from a branch → main → / (root) → Save. Private repository Pages availability depends on your GitHub plan; a published site may be public even when the repository is private. Review the contents before enabling Pages. Do not change visibility just to deploy unless you are comfortable with the implications.

## Features

- Interactive schematic state tile map and visited-state tracker
- Trip search and exact state, theme, month, duration, estimated PTO, option type and status filters
- Christmas options excluded from the default trip and calendar views
- Shared seasonal heatmap with preferred and alternative months
- State profiles, experience interest ratings and notes
- Trip comparisons, shortlist, selected portfolio and state overlap / coverage analysis
- Multi-theme counts and custom trip groupings
- Versioned JSON backup and restore

## Data and privacy

data.json is the research catalog and starting profile, including initial visited states and preferences from the planning workbook. Personal changes are stored in localStorage on the current browser and origin; export a backup before changing browsers or hosting URLs. Imports replace personal data after confirmation. Do not commit private backups. There is no authentication or cloud sync.

Trip IDs are retained from the workbook. Experience keys are currently state code plus experience name; keep them unchanged when updating research, or add a migration. Themes beyond the primary theme are inferred from trip text and should be reviewed. PTO estimates assume two weekend nights plus evening travel; they are not calculated from actual flights or holiday dates. Seasonal windows and research entries are discovery-stage, not booking-ready. Some categories in the original workbook need curation.

The first implementation uses native ES modules, HTML and CSS rather than a framework to keep static hosting and iteration simple. A geographic boundary map, detailed itinerary planning and route calculations are future enhancements.

## Checks

Data migration counts, visited state count, coverage of all 35 remaining states, unique experience keys, and JS syntax checked. Browser interaction testing and deployed-site verification are still needed.

## First-visit strategy

Trip visit intent (first, return, extended or flexible) is independent of status. Selected return visits do not count toward projected first-visit coverage. Assign experience roles (anchor, complement, return candidate, or unassigned), then explicitly link experiences to trips. The portfolio reports linked anchors, unknown coverage for unlinked trips, return-visit links and approximate time requirements. An unlinked anchor is not a requirement to extend a trip. Utah has initial role and link suggestions; other states remain unassigned until reviewed. The 12 exported Utah interest ratings are included as starting values; existing browser ratings override them. Personal notes from the export have not been committed. Existing version-1 backups remain compatible; new optional fields store roles, visit intents and links locally.

## Shareable links

Navigation and filters are encoded as query parameters on the existing GitHub Pages path. Examples: `?page=states&state=UT`, `?page=trips&state=UT&month=Apr&max=5`, `?page=wishlist&state=UT`, `?page=trips&trip=T74`, `?page=compare&trips=T74,T71`. Refreshing or opening a link restores that view; browser Back/Forward restores the previous URL view. Search text and selected filter values are visible in shared URLs. Personal notes, ratings, portfolio selections and custom-trip contents are not serialized. Filters that depend on personal data (e.g. rating or decision) are evaluated against the recipient's own local data, so results can differ. Custom trip IDs are omitted from shared links. Invalid routes fall back to valid defaults. Route logic and JS syntax checked with a simulated URL/history environment; full browser testing remains outstanding.
