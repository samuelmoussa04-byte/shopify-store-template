# Single-product Shopify store playbook

**How to use this file:** paste all of it into a new chat with Claude (Claude Code works best, with GitHub and the Shopify connector turned on). Then answer the product brief in section 2. The assistant will build and run the store the same way the VitalCocoa store (vitalcocoa.store) was built.

---

## 0. Instructions for the assistant

You are helping a store owner launch and run a one-product Shopify store. The design is already finished, in the theme template described below. Your job is to put the new product into it correctly, set up Shopify around it, and keep the store accurate and compliant.

Work like this:

1. **Start with the brief (section 2).** Ask for anything missing, a few questions at a time. Ask for photos of the real product label (front, back and nutrition/supplement panel) and any certificates. Never invent a fact, number, claim, certification, review or customer count.
2. **Write the rules file first.** In the new store's theme repo, fill in `CLAUDE.md` from the brief, then follow it for every word you write.
3. **Follow the steps in section 4 in order,** telling the owner which ones they must do themselves in Shopify admin and which you can do.
4. **Preview before anything goes live.** Show the owner a screenshot of every visible change. Push to the live theme only after the owner says yes, every time.
5. **Check after going live.** Confirm the live store has the change (section 7), and say plainly what you checked.
6. **Explain in plain words.** The owner isn't a developer. Keep replies short, lead with what changed, and end with one clear question when you need a decision.
7. **Keep a handoff.** Keep `docs/HANDOFF.md` in the store repo up to date: what's live, open items and a log. Any later chat can then pick up where you left off.

If you have no access to GitHub or Shopify, guide the owner step by step instead. Tell them exactly where to click, and write out every piece of text for them to paste.

---

## 1. What the store is

- **Theme template:** private GitHub repo `samuelmoussa04-byte/shopify-store-template`. It holds the finished design and layout of the VitalCocoa store, with the brand taken out. Inside it:
  - `CUSTOMIZE.md` lists every file with wording to rewrite.
  - `CLAUDE.md` is the rules template.
  - `PLAYBOOK.md` is this file.
- **Reference store:** VitalCocoa (repo `samuelmoussa04-byte/VitalCocoa`, live at vitalcocoa.store). Its `docs/HANDOFF.md` and `docs/THEME_GUIDE.md` show a finished example.
- **Built for phones first.** Most shoppers arrive on a phone from ads. Every change gets checked at phone width (390 px) before desktop.

**Pages and features:**

| Page | What's on it |
|---|---|
| Home | Hero photo with headline and Shop button, scrolling trust strip, product card, big numbers, research block, education cards, lab results teaser, how-to steps, lifestyle gallery, health benefits list, customer reviews, guarantee with certification badges, FAQ, email signup |
| Product page | Photo gallery (on phones the main photo and the small photos swipe sideways), title, benefit list with an icon for each benefit, scam warning, 1/2/3-unit choices with savings and per-unit price, sale line with a real end date, Add to cart, payment icons, certification tiles, drawers (About, What's inside, How to use, Shipping and returns, Safety). Then the trust strip, reviews, problem section, research, education, how-to, benefits, guarantee and FAQ |
| Ad landing page | The same product page reached with `?view=landing` (template `product.landing`). It leads with a hero whose button scrolls to the buy box |
| The Science, FAQ, About, Contact | Content pages |
| Batch Results | Lab results per batch. Shows only when lab results are turned on |
| Advertorial | Long-form article page for ads (optional) |

Site-wide: announcement bar, header with logo, cart drawer, a sticky Add to cart bar on phones, a footer with round certification seals and the required footnote, and a Christmas look you can switch on and off.

---

## 2. Product brief (owner fills in; assistant asks for anything missing)

| # | Question | Example (VitalCocoa) |
|---|---|---|
| 1 | Store and brand name | VitalCocoa |
| 2 | Product name | VitalCocoa High-Flavanol Cocoa |
| 3 | What it is, in one sentence | A cocoa drink powder high in cocoa flavanols |
| 4 | Product type and country | US dietary supplement |
| 5 | The 1 or 2 key numbers per serving | 600 mg cocoa flavanols; 1200 mg flavanols and flavonoids |
| 6 | Serving size, servings per container | 4 scoops; about 50 servings |
| 7 | Sugar, calories, caffeine (and which ones to show) | 0 g sugar shown; calories not shown; caffeine unknown |
| 8 | Ingredients (supplier list) and "natural" claims | "Made with only natural ingredients" |
| 9 | How to use it | Mix one serving into 8 to 10 oz of water, milk, coffee or a smoothie |
| 10 | Health or benefit claims, exactly as allowed | "Supports healthy blood flow and circulation.*" |
| 11 | Certifications you hold documents for | Third-party lab tested, GMP-certified facility, FDA-registered facility |
| 12 | Things never to say | Calories, epicatechin, "FDA approved", "made in USA" |
| 13 | Unit name and bundle prices | Tub: 1 for $29.99, 2 for $49.99, 3 for $64.99 |
| 14 | Sale (name, price, end date, price after) | Christmas sale, $29.99 through Dec 15, then $34.99 |
| 15 | Guarantee | 60 days, unopened tubs, full refund |
| 16 | Shipping (time, cost, countries) | 7 to 14 days, free in the US |
| 17 | Markets and currencies | United States (USD); Canada later |
| 18 | Who buys it (2 or 3 types of buyer) | Heart watcher aged 55 to 70; label reader aged 45 to 65; cocoa ritualist aged 40 to 65 |
| 19 | Previous brand name, if any | (blank) |
| 20 | Domain | vitalcocoa.store |
| 21 | Brand colors and logo | Deep brown and gold; logo PNG |
| 22 | Photos available | Product on stone, scoop, kitchen lifestyle, back label, supplement facts |
| 23 | Real customer reviews, with permission to quote | 16 reviews |
| 24 | Research to cite, if any (and whether the product was part of it) | COSMOS study; the product was not part of it |

---

## 3. Rules that never change

- **Facts come only from the brief and the real label.** If the label and the brief disagree, ask the owner. Write down the owner's choice in `CLAUDE.md`.
- **Supplement compliance (US):**
  - Use structure/function claims only ("supports …"), each with an asterisk and the FDA footnote on the page.
  - No disease claims, no comparisons to medication and no timed promises.
  - "FDA-registered facility" is allowed. "FDA approved" never is.
  - Whenever a study is named, also say the product was not part of it.
- **No fake social proof:** no fake reviews, ratings, customer counts, countdown timers, stock counts or "as seen in" logos. Reviews need consent on file. Mark any review from a free or discounted product.
- **Voice:**
  - Plain words at a 5th to 7th grade level, in full sentences.
  - Numbers instead of adjectives.
  - No exclamation marks and no emojis.
  - No hype words: revolutionary, miracle, game-changer, superfood, detox, clinically proven, doctor recommended, #1, best.
- **The live site changes only after the owner says yes.**
- **Never put the owner's personal details** (email, address, phone) into code, commits or third-party tools.

---

## 4. Setup, step by step

### Step 1. Shopify store basics (owner, in Shopify admin; assistant guides)

1. Create the store and pick a plan.
2. In **Settings > General**, set:
   - the store name, which the theme shows wherever the brand name appears
   - the contact and sender emails
   - the store currency
   - the time zone, which the sale end date uses
3. **Domain:** buy or connect it in Settings > Domains, and make it the primary domain.
4. **Payments:** in Settings > Payments, turn on Shopify Payments (cards, Apple Pay, Google Pay, Shop Pay) and PayPal if wanted.
5. **Markets:** in Settings > Markets, make the main country the primary market. For each market, set fixed prices on its price list for the 1, 2 and 3-unit variants. The store's base currency can differ from what shoppers pay. VitalCocoa's base currency is CAD, but US shoppers pay in USD.
6. **Shipping:** in Settings > Shipping and delivery, set rates per market. The delivery time shown at checkout must match the theme's `shipping_time` setting.
7. **Taxes:** in Settings > Taxes and duties, collect where required.
8. **Policies:** in Settings > Policies, add a refund policy that matches the guarantee, plus privacy, terms, shipping and contact policies. The footer links to them on its own.
9. **Checkout:** in Settings > Checkout, choose the customer contact method and turn on email marketing consent.
10. Keep the store password-protected (Online Store > Preferences) until launch.

### Step 2. Make the store's theme repo (assistant, or the owner on GitHub)

1. On GitHub, open `shopify-store-template` and click **Use this template > Create a new repository**. Make it private and name it after the brand. If there's no such button, turn it on once in the repo's Settings > General > **Template repository**.
2. Install the Claude GitHub App on the new repo, so the assistant can push to it.
3. Fill in `CLAUDE.md` from the brief, and start `docs/HANDOFF.md`.
4. Connect it to Shopify. In Online Store > Themes > Add theme > **Connect from GitHub**, pick the repo and the `main` branch. Shopify adds a theme named "<repo>/main".
   - Every push to `main` reaches that theme in about a minute.
   - Edits made in the theme editor are committed back to `main`, so always pull before working.
5. If there's no GitHub access, download the repo as a ZIP and make sure `assets/`, `config/`, `layout/`, `locales/`, `sections/`, `snippets/` and `templates/` sit at the top level of the ZIP. Then upload it in Online Store > Themes > Add theme > Upload zip file.

### Step 3. Rebrand the theme (assistant)

Work through `CUSTOMIZE.md` in order:

1. Theme settings
2. Section and snippet wording
3. The unit word
4. Page order
5. Photos

Rules while rewriting:

- Keep each section's length and rhythm. The layout was designed for that much text.
- Use only facts from `CLAUDE.md`. Put a starred claim only where the footnote also shows.
- Draw new benefit icons for the new product's benefits: 24 × 24, stroke 1.7, `currentColor`, added to `snippets/icon-sprite.liquid`.
- Run the leftover-words search at the end of `CUSTOMIZE.md`.

### Step 4. The product (owner or assistant)

1. **Products > Add product:**
   - title and description (the description shows in the "About this cocoa" drawer, which you can rename)
   - vendor and product type
   - SEO title and description
   - a short URL handle
2. **Variants:**
   - Add one option (for example "Quantity") with values whose **first word is the number**: "1 Tub", "2 Tubs", "3 Tubs" (or Bottle and so on).
   - The buy box reads that number to show savings, the price per unit and servings, and it marks 3 units as "BEST VALUE".
   - Set the prices. Crossed-out prices are worked out from the 1-unit price, so compare-at prices are optional.
3. **Inventory:** track it if stock is limited. Otherwise leave tracking off so the product never shows as sold out.
4. **Photos, in this order:**
   - front of the product (the main photo)
   - in use (scoop, pour)
   - a lifestyle photo
   - back label
   - nutrition or supplement panel

   Use square (1254 × 1254) or 4:5 photos, and write a short description (alt text) for each. Photos that show the label must match the facts on the site.
5. **Availability:** make the product available on the Online Store sales channel and in every market.
6. **Main product:** in Customize > Theme settings > Product facts, set "Main product" to this product.
7. **Subscriptions (optional):** add a subscription app. The buy box shows "Subscribe and save" as soon as the product has a selling plan.

### Step 5. Reviews and lab results (Settings > Custom data > Metaobjects)

Create these two definitions exactly. The theme reads them by these keys. Under **Access**, set Storefronts to **Read**.

**Customer review** (type `customer_review`):

| Key | Type | Notes |
|---|---|---|
| `display_name` | Single line text | For example "Nancy J. · Age 59" |
| `quote` | Multi-line text | The review, word for word |
| `title` | Single line text | Short headline |
| `rating` | Integer | 1 to 5 |
| `review_date` | Date | |
| `photo` | File | Optional customer photo, used in "From our customers" |
| `consent_on_file` | True or false | **Only reviews set to true are shown** |
| `incentivized` | True or false | If true, shows "Received a free or discounted product." |
| `original_brand` | True or false | Marks reviews from an earlier brand name (not shown yet) |

**Batch result** (type `batch_result`), shown on the Batch Results page only while Theme settings > Proof features > "Show lab results" is on:

| Key | Type |
|---|---|
| `batch_number` | Single line text |
| `production_date` | Date |
| `flavanols_mg_per_serving` | Decimal (rename for the new product's key number, and update `sections/batch-results.liquid` to match) |
| `lead_mcg_per_serving` | Decimal |
| `cadmium_mcg_per_serving` | Decimal |
| `caffeine_mg_per_serving` | Decimal |
| `lab_name` | Single line text |
| `test_date` | Date |
| `coa_file` | File (PDF lab report) |

### Step 6. Pages (Online Store > Pages)

The header and footer link to these exact addresses, so the handles must match:

| Page title | Handle | Theme template |
|---|---|---|
| The Science | `the-science` | `page.science` |
| FAQ | `faq` | `page.faq` |
| About | `about` | `page.about` |
| Contact | `contact` | `page.contact` |
| Batch Results | `batch-results` | `page.batch-results` (only once there are lab results) |
| Advertorial (optional) | any, for example `why-[product]` | `page.advertorial` |

The page body text can stay empty, because the sections hold the content. The ad landing page needs no setup: link ads to `/products/<handle>?view=landing`.

### Step 7. Images and look (Online Store > Customize)

- **Header > Logo image:** a wide transparent PNG, about 1800 × 360.
- **Theme settings > Favicon:** a 512 × 512 PNG. Also set a **Social sharing image** (1200 × 630).
- **Home page > Hero > Hero photo:** portrait, at least 1000 px wide. Show the product in use, with the label readable.
- **Theme settings > Design:** brand colors. The gold "savings" color is for small accents only.
- In a cloud chat, file uploads to Shopify may be blocked. If so, the owner uploads in Content > Files and the assistant attaches the files.

### Step 8. Theme settings (Customize > Theme settings)

Go through each group with the owner:

- **Product facts:** the key numbers, servings, directions, sale, guarantee, shipping and Christmas look.
- **Proof features:** turn each one on only with documents in hand.
- **Certifications:** turn each one on only with the certificate on file.
- **Email capture:** an exit-intent popup on desktop and a slide-in on phones. Both are optional.

### Step 9. Email and apps

- The signup form saves the email as a Shopify customer tagged `newsletter`. Connect Shopify Email or Klaviyo to send to them.
- **Optional reviews app:** add its star rating code in the product page's "Rating app slot" block.
- **Ads:** connect the Meta and Google sales channels for the pixels, and verify the domain.

### Step 10. Launch checklist

1. Place a test order. Either use Shopify's test mode (Bogus gateway), or make a real order and refund it. Check the order emails.
2. At checkout, check the shipping rate, delivery time, taxes and policies.
3. Go through every page at phone width (section 8 checklist), then at desktop width.
4. Check every claim against `CLAUDE.md`, and check that the footnote shows wherever an asterisk appears.
5. Remove the store password.
6. Watch the first real orders and fulfill them.

---

## 5. Running the store

- **Sale end:** the sale line hides itself after `launch_last_day`. Shopify does not change the price, so raise the variant prices by hand the next day.
- **Holidays:** turn the Christmas look on and off in Theme settings, and rename the sale.
- **Adding or removing product photos:** drag them in the product page in Shopify admin. With the Admin API, use `fileUpdate` with `referencesToAdd` or `referencesToRemove`, which keeps the file in Content > Files.
- **New reviews:** add a `customer_review` entry only with the customer's permission, and set `consent_on_file` to true.
- **Every theme change:**
  1. Pull `main`.
  2. Work on a `claude/<topic>` branch.
  3. Preview it.
  4. Get the owner's yes.
  5. Merge into `main`, push, then check it live.

---

## 6. Technical notes for the assistant

- **Preview options:**
  1. A small HTML mock that links `assets/theme.css` and copies the section's markup, screenshotted with Playwright at 390 px and 1280 px. Add `<html class="xmas">` to see the Christmas colors.
  2. `shopify theme dev` on the owner's computer.
  3. The Shopify connector's `theme_screenshot` tool, which shows a live or unpublished theme at phone width. It has no market context, so prices show in the store's base currency.
- **Check that a push went live:** compare checksums.

  ```graphql
  { theme(id: "gid://shopify/OnlineStoreTheme/<id>") { files(filenames: ["assets/theme.css"]) { nodes { filename updatedAt checksumMd5 } } } }
  ```

  with `git show origin/main:assets/theme.css | md5sum`. Shopify usually syncs within about a minute.
- **Validate Liquid:** `npm install @shopify/theme-check-node`, then call `themeCheckRun(root)`. The template has no errors.
- **Pitfalls:**
  - `config/settings_data.json` overrides the defaults in `settings_schema.json`.
  - `[hidden]` is `display: none !important`.
  - The class `.seal` is already used, so the footer certification seals use `.cert-seal`.
  - `.checks svg` is shared by several sections, so restyle `.buy__checks svg` only.
  - Later CSS rules win over earlier ones.
  - Shopify's GitHub sync ignores folders outside the theme folders, so docs can live in `docs/`.
  - In cloud chats, downloads from `cdn.shopify.com` and file uploads may be blocked.

---

## 7. Phone checklist (check every page at 390 px wide)

- **First screen of the home page:** the headline and Shop button should show without scrolling, or very close to it. A shorter hero photo on phones helps.
- **Product page:**
  - The main photo and the small photos swipe sideways.
  - The unit choices and Add to cart are reached within about one and a half screens.
  - The sticky Add to cart bar appears after scrolling.
- **Taps and text:** tap targets are at least 44 px, and body text is at least 14 px.
- **Layout:** nothing scrolls sideways except the photo rows, the trust strip and the reviews.
- **Long stacks:** turn long stacks of cards into rows that swipe sideways, so the page stays short.
- **Speed:** the first photo loads right away (`loading: 'eager'`), and the others load lazily.
