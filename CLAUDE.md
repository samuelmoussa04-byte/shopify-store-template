# Store rules for every session

Fill this in for the new store before changing any copy, using the owner's answers to the product brief in `PLAYBOOK.md`. Every word on the site must follow it. Replace each `[...]`.

Store: [handle].myshopify.com, live at [domain]. Pushing to `main` updates the live theme, so push to `main` only after the owner says yes. How to set up and run the store: `PLAYBOOK.md`. What to rewrite in the theme: `CUSTOMIZE.md`.

## 1. Product facts you may use (and nothing beyond these)

| Fact | Value | Source and notes |
|---|---|---|
| Product name | [ ] | |
| Key number 1 | [ ] per serving | Label panel. Theme setting `flavanol_mg` (rename or relabel) |
| Key number 2 | [ ] per serving | Theme setting `total_mg` (rename or relabel) |
| Serving size and servings | [ ] | Label panel. Setting `servings` |
| Sugar / calories | [ ] | Only if the owner wants them shown |
| Ingredients | [ ] | Supplier ingredient list on file |
| Directions | [ ] | Setting `serving_directions` |
| Caffeine | [ ] | Leave blank if unknown, and the line hides |
| Guarantee | [ ] days, [terms] | Settings `guarantee_days`, `guarantee_text`. Must match the refund policy |
| Shipping | [ ] | Settings `shipping_time`, `free_ship_threshold`. Must match the checkout rates |
| Sale | [name], [price] until [date], then [price] | Settings `sale_name`, `launch_last_day`, `launch_later_price` |
| Certifications | [ ] | Only with the document on file. Settings `cert_*` |
| Prices | 1: [ ], 2: [ ], 3: [ ] | Pull them from the product variants. Never hardcode prices |

**Never state:** [anything on the label the owner doesn't want shown, numbers the label contradicts, banned badges, "FDA approved", "made in USA" unless proven, and so on].

## 2. Who we sell to and how we sound

**Buyers:**
1. [Main buyer: age, worry, what they've tried, what they need to hear]
2. [Second buyer]
3. [Third buyer]

**Voice rules (keep unless the owner changes them):**
- Plain everyday words at a 5th to 7th grade reading level. Short concrete words.
- Full natural sentences. No choppy fragments ("Pure. Tested. Proven.") and no "That's not X. That's Y." pairs.
- Numbers instead of adjectives.
- Warm, never cute. No exclamation marks in body copy and no emojis.
- Never use: revolutionary, miracle, game-changer, superfood, detox, clinically proven, doctor recommended, #1, best.
- Never mock the buyer.
- Luxury comes from restraint: lots of white space, few words per screen, and the gold accent used sparingly.

## 3. Compliance: hard limits

For a US dietary supplement (FDA/FTC). Adjust for other product types and countries.

**Allowed claims (each needs an asterisk and the footnote):**
- [structure/function claim 1].*
- [structure/function claim 2].*

**Footnote:** render it on every page that has a starred claim, and in the footer:
"*These statements have not been evaluated by the Food and Drug Administration. This product is not intended to diagnose, treat, cure, or prevent any disease."

**Never:**
- Claim it treats, cures, prevents or reverses any disease, or lowers blood pressure, cholesterol or blood sugar.
- Compare it to medication, or say "replace your medication".
- Say "clinically proven" or "doctor recommended" about the product.
- Say a study tested this product unless it did. Whenever a study is mentioned, also say the product was not part of it.
- Make timed promises ("results in 2 weeks").
- Use fake countdowns, fake stock counts, fake reviews, fake ratings, fake customer counts or fake "as seen in" logos.
- Show reviews without the customer's consent on file, or reviews that make disease claims.
