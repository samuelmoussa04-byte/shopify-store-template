# Single-product Shopify store template

The design and layout of the VitalCocoa store (vitalcocoa.store), ready to reuse for a new product. It's a complete Shopify theme with no photos, no store IDs and the brand name taken out. Wherever the brand appeared, the store's name now shows automatically.

## Start a new store

1. Open **`PLAYBOOK.md`** and paste it into a new Claude chat. Then answer the product brief. It walks through the whole setup: Shopify settings, the theme, the product, reviews, pages, launch and running the store.
2. On GitHub, click **Use this template** to make a private repo for the new brand. If the button is missing, tick Settings > General > Template repository once. Then connect that repo to the new Shopify store (Online Store > Themes > Add theme > Connect from GitHub).
3. Fill in **`CLAUDE.md`** (the rules for what the site may say), then rewrite the example wording using **`CUSTOMIZE.md`**.

## What's inside

| Path | What it is |
|---|---|
| `layout/`, `templates/`, `sections/`, `snippets/`, `config/`, `locales/`, `assets/theme.css`, `assets/theme.js` | The theme |
| `PLAYBOOK.md` | Full setup and running instructions. Paste it into any chat |
| `CUSTOMIZE.md` | Every file with product wording, settings and unit words to change |
| `CLAUDE.md` | Rules template: product facts, voice and compliance |

Keep this repo as the clean template. Make changes for a specific store in that store's own repo. Improve the design here only when every future store should get the change.
