# Gaul's Campaigns: player site

Player documents for every campaign in the Campaigns vault, published at https://gaul-haus.github.io/campaigns/.

Built with [Quartz 4](https://quartz.jzhao.xyz) (MIT licence, see `LICENSE.txt`) and deployed by the GitHub Action in `.github/workflows/deploy.yml` on every push to `main`.

## How content gets here

Don't edit `content/` by hand. In Obsidian, mark a note with `visibility: Players` and run **Publish player site** (command palette). That runs `_player-site/publish.sh` in the vault, which rebuilds `content/` from the vault and pushes it here.

## Changes from stock Quartz

- `quartz.layout.ts`: no graph view; the contents list only shows the campaign you're reading.
- `quartz/components/scripts/search.inline.ts`: search results stay inside the current campaign.
- `quartz/styles/custom.scss`: a look per campaign (The Crooked Moon, Barovia) keyed on the page path.
- `quartz/components/Head.tsx`: loads the campaign fonts.
- Barovia headings: Grenze Gotisch throughout (Light small caps for titles and H1, heavier mixed case for H2 and smaller).
- `quartz.config.ts`: site name, colours, no SPA navigation, no analytics.
