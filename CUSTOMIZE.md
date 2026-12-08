# Customize this template for a new product

This theme is the layout of the VitalCocoa store (a high-flavanol cocoa) with the brand taken out. The **design and structure** are finished and tested. The **wording** is still VitalCocoa's, left in as example copy so each section shows the tone and length it was written for. Rewrite every item below for the new product, using only facts the owner has confirmed (see `CLAUDE.md`).

The store name shows automatically wherever the brand name appeared (`{{ shop.name }}`), so set the store name in Shopify admin > Settings > General first.

Search for leftover example words when you are done:

```bash
grep -rniE "cocoa|flavanol|flavonoid|cosmos|dutch|chocolate|epicatechin|\btubs?\b" sections snippets config templates
```

## 1. Theme settings (`config/settings_schema.json`)

Change the defaults here, or set the values in Shopify admin > Online Store > Customize > Theme settings. Settings saved in the editor are stored in `config/settings_data.json` and override these defaults.

| Group | Setting | What to do |
|---|---|---|
| Design | colors, `use_display_font` | Set the brand colors. The CSS variables come from `snippets/css-vars.liquid` |
| Product facts | `flavanol_mg`, `total_mg` | These are the product's two key numbers (VitalCocoa: 600 mg cocoa flavanols, 1200 mg flavanols and flavonoids). Relabel them for the new product, or rename the IDs everywhere (`grep -rn "settings.flavanol_mg\|settings.total_mg"`) |
| Product facts | `servings`, `serving_directions`, `caffeine_mg` | From the label |
| Product facts | `customer_proof` | Leave blank unless sales records back the number |
| Product facts | `sale_name`, `launch_last_day`, `launch_later_price` | Sale line under the price. It's hidden while `launch_last_day` is blank |
| Product facts | `holiday_theme` | Christmas lights, snow and colors. Off by default |
| Product facts | `guarantee_days`, `guarantee_text`, `shipping_time`, `free_ship_threshold`, `ships_48h`, `old_brand_name` | Match the store's policies |
| Proof features | `show_lab_results`, `natural_ingredients`, `non_alkalized_confirmed`, `nothing_artificial_confirmed` | Turn on only with documents in hand. `non_alkalized_confirmed` is cocoa-only: repurpose or remove it |
| Certifications | `cert_lab_tested`, `cert_gmp`, `cert_fda_registered` | Off by default. Turn on only with the certificate or registration on file |

## 2. Sections and snippets with product wording

| File | What it holds |
|---|---|
| `sections/announcement-bar.liquid` | Top bar messages |
| `sections/header.liquid` | Nav links: Shop, The Science, FAQ, About, Batch Results (only when lab results are on). The logo is set in the theme editor |
| `sections/hero.liquid` | Home and landing hero. The copy lives in the schema defaults (eyebrow, heading, underlined end, line under the heading, text) and can also be edited in the theme editor |
| `sections/trust-strip.liquid` | The scrolling strip of short facts under the hero |
| `sections/product-showcase.liquid` | "Our cocoa" product card on the home page |
| `sections/stats-row.liquid` | Three big numbers |
| `sections/the-dose.liquid` | Research numbers (VitalCocoa used the COSMOS study). Replace them with the new product's own evidence, or remove the section from `templates/index.json` |
| `sections/flavanol-guide.liquid` | Four short education cards |
| `sections/problem-dutching.liquid` | The problem section: why ordinary products fall short, with a bar chart comparing them to ours |
| `sections/how-it-works-steps.liquid` | "How to drink it": three steps for using the product |
| `sections/comparison-table.liquid` | "Health benefits" (what your daily cup supports): the benefit list and key numbers. Claims need the asterisk and footnote |
| `sections/ritual-gallery.liquid` | Lifestyle photo gallery |
| `sections/guarantee.liquid` | Guarantee block with certification tiles |
| `sections/batch-lookup.liquid`, `sections/batch-results.liquid` | Lab results teaser and table (reads `batch_result` metaobjects) |
| `sections/science-page.liquid`, `sections/what-flavanols-do.liquid`, `sections/standard.liquid` | The Science page and supporting blocks |
| `sections/about-page.liquid` | About page story |
| `sections/advertorial-body.liquid` | Long-form ad page (optional) |
| `sections/main-contact.liquid` | Contact page intro and form topics |
| `snippets/buy-box.liquid` | The product page: sub line, lede, benefit list with icons, scam notice, tub choices, Add to cart row, and the drawers (About, What's inside, How to use, Shipping and returns, Safety) |
| `snippets/faq-list.liquid` | FAQ questions and answers (used on the home page and the FAQ page) |
| `snippets/email-form.liquid` | Email signup heading and text |
| `snippets/launch-offer.liquid` | Sale line wording ("1 tub for …") |
| `snippets/cert-badges.liquid` | The three certification badges and the round footer seals (including the US flag on the lab seal). Change them to match the new product's real certifications |
| `snippets/fda-footnote.liquid` | US supplement disclaimer. Keep it for a supplement; remove it for other products |
| `snippets/icon-sprite.liquid` | Icons. The benefit icons are cocoa-themed (bean, chocolate bar, mug, scoop), so draw new ones on the same 24 × 24 grid with stroke 1.7 |
| `snippets/holiday-decor.liquid` | Christmas lights and snow |

## 3. The unit word ("tub")

The buy box sells 1, 2 or 3 units, and calls the unit a "tub". To sell bottles, bags or boxes instead:

- Name the product variants with the number first, such as "1 Bottle", "2 Bottles", "3 Bottles". The buy box reads the first word to work out the price per unit, the savings and the servings. The 3-unit option gets the "BEST VALUE" flag.
- Replace "tub" and "tubs" in `snippets/buy-box.liquid` (the fallback "1 Tub", "a tub", "single tubs", "Choose your tubs", "on the tub"), `snippets/launch-offer.liquid`, `sections/announcement-bar.liquid`, `sections/trust-strip.liquid`, `sections/product-showcase.liquid`, `sections/standard.liquid`, `sections/about-page.liquid`, `sections/advertorial-body.liquid` and `sections/main-product.liquid` (a setting label).
- `snippets/tub-image.liquid` is the product photo with a placeholder fallback. Its name doesn't show to shoppers, so it can stay.

## 4. Page order

`templates/*.json` list the sections on each page, in order. Remove a section by deleting it from both `sections` and `order`. `templates/product.landing.json` also sets its own hero heading and problem heading, so rewrite those too. See `PLAYBOOK.md` section 6 for the pages and their handles.

## 5. Photos

The template has no photos. Upload them in Shopify (Content > Files or the product page):

- **Product photos:** square (about 1254 × 1254) or 4:5 portrait (about 1122 × 1402). The first one is the main photo. On phones they swipe sideways.
- **Home hero photo:** portrait, at least 1000 px wide. Set it in Customize > Home page > Hero.
- **Logo:** a wide transparent PNG, about 1800 × 360. Set it in Customize > Header.
- **Favicon:** a 512 × 512 PNG. Set it in Theme settings > Favicon.
- **Social sharing image:** 1200 × 630.
