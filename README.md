# RIS 2026 program

A cleaner, filterable program for Reviving the Islamic Spirit 2026 (December 25 to 27).

## Updating the program

All content lives in `data.json`. Edit it on GitHub (pencil icon), commit, and the site updates within a minute or two.

- `sessions`: each has `day` (YYYY-MM-DD), `start`/`end` (24h HH:MM, EST), `code`, `title`, `speakers` (names must match `speakers`), `category` (a category `id`), `themes`, `subjects`, `notes`, `venue`, `link`.
- `categories`: `id`, `name`, `color`, `order`.
- `speakers`: `name`, `bio`, `youtube`, `ris`.
- `updated`: the date shown at the top of the page.

Times and sessions come from risconvention.com and are tentative.
