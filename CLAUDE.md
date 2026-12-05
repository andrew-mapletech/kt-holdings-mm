# KT Holdings MM website

Corporate website for KT Holdings MM, the Yangon-based parent company of KT's businesses in Myanmar. It is a plain static site (HTML and CSS, no build step, no framework). Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Who this is for

The owner runs KT. The site speaks to all audiences equally: retailers and ice cream shops, merchants and partner stores, banks, e-wallet providers and investors. C-suite executives will use the domain for email.

Domain plan: ktholdingsmm.com (main, matches the group name). Contact email on the site: info@ktholdingsmm.com.

## Business facts (all stated by the owner; do not invent anything beyond these)

**Group**
- KT Holdings MM is the parent group. Headquartered in Yangon.
- Four sectors: FMCG, Telecom, Fintech, Digital (shown on the site in that order).
- No street address is to be shown yet. Do not add one.

**FMCG: "KT Ice-cream cones and Accessories"** (use exactly this name)
- Number 1 distributor of ice cream cones in Myanmar. Competitors are locally produced.
- Cones are imported from KCL TRADING CO.,LTD, number 1 in Thailand (https://www.kcltrading.com/product/detail/icecreamcones/11). KCL is contracted to sell only to KT, so KT is the only importer of foreign ice cream cones in Myanmar.
- Best seller: small wafer cones.
- Also sells disposable cups, plates, lids, food coloring, milkshake powders and boba. The owner does not want detailed product lists on the site; keep it to a "number 1 in Myanmar" message, in the style of the KCL website.
- One main storefront in downtown Yangon and two warehouses across Yangon.

**Telecom: "M3 Electronics"** (use exactly this name, with no legal suffix)
- Distributor for Skynet and Canal+ (streaming TV platforms with live channels).
- Partnered with all four mobile operators: U9 (formerly Ooredoo), ATOM (formerly Telenor), MPT and Mytel.
- Major distributor for the Yangon Region. Most people in Myanmar use prepaid SIMs and top up by any amount.
- Runs the operation of partner stores: loads e-bill balance into each partner store's account so the store can top up customers.
- In charge of mobile e-reload inside the KBZPay app.
- Also does B2B plans and door-to-door (D2D) marketing.
- Used to supply and deliver scratch-off reload cards; these are no longer widely used (not shown on the site).
- Do not claim the pre-COVID "biggest Ooredoo distributor" record: that was before the business was registered as M3 Electronics. No track record section.

**Fintech: "Shining KT Co.,Ltd"** (use exactly this name; not "Shining KT Company")
- Super distributor and major partner of the e-wallets in Myanmar.
- Manages and runs dedicated KBZPay branches (not KBZ Bank branches).
- Recruits merchants to accept QR payments, and recruits and manages partner stores that handle cash-in and cash-out.
- Plays a part in making MMQR happen by helping to develop its infrastructure (MyanmarPay MMQR, the national QR standard set by the Central Bank of Myanmar). The partners section has a short "How it works" diagram: customer scans with their wallet, MMQR connects the wallets, merchant receives in their own wallet. One QR can take payment from different wallets, for example a KBZPay customer paying an AYA Pay merchant QR.
- Major e-wallet partners: KBZPay, Wave Pay, AYA Pay. They are not the only partners. The section is titled "Major e-wallet partners".
- The owner does not want the fintech section elaborated further. Keep it short.

**Digital** (two apps, both KBZPay mini apps, compatible only with the KBZPay wallet for now)
- Why they exist: Visa and Mastercard are inefficient and error-prone for online payments in Myanmar.
- **Player Pocket**: easy in-game purchases such as Mobile Legends Diamonds and PUBG UC, through APIs from multiple providers supporting hundreds of games. First launch planned for mid-December 2026.
- **Second app**: name not confirmed (planned as "digital pocket"). Sells premium subscriptions such as Spotify, Netflix, Canva and ChatGPT. In planning, no release date.

## Design decisions (the owner changed direction several times; this is where it ended up)

- Black and gold. The owner tried black and blue and went back to gold.
- Must look like a real, professional corporate site, not AI-generated. Avoid: glowing gradients, frosted glass, icon tiles above every heading, a card for every item, fade-in on every section, all-caps eyebrow labels, numbered markers on non-sequential content, accenting a single word in a headline.
- Typography: Red Hat Display (headings) and Red Hat Text (body), loaded from Google Fonts. Rounded letterforms to suit the owner's wish for a rounded look. Keep the corner radius modest and consistent (`--r: 12px`).
- Layout: near full-screen photo hero, facts row, About, a plain table of businesses, one section each for cones, telecom, fintech and digital, partner logos, contact, footer.
- One flat gold (`--gold: #c9a34e`). Gold is used for the logo, the main button, thin rules and key text.
- Respect `prefers-reduced-motion`, keep visible keyboard focus, and keep it responsive down to phone width.
- English only.

## Files

```
index.html          page content
css/styles.css      all styles (CSS variables at the top)
assets/
  hero.jpg          lobby photo used behind the headline (AI-generated, see open items)
  kt-logo.png       KT mark, transparent background, used in header and footer
  favicon.png       64px favicon
  player-pocket-logo.svg / .png   draft logo made for Player Pocket
  partners/         KBZPay, Wave Pay, AYA Pay, MyanmarPay MMQR logos (rounded tiles)
  source/           original files as supplied, untouched
```

The Player Pocket logo is also inlined in `index.html` as SVG.

## Open items (need real information from the owner)

- Leadership and company history section. Needs founding year, milestones, and leader names and titles. Do not invent any.
- Real photos: storefront, warehouses, products, KBZPay branches, team. The lobby photo is AI-generated and is the biggest remaining "looks generated" signal. Its on-screen sign text is garbled, which is why the hero darkens the left side.
- Second digital app: confirmed name and logo.
- Phone number for the contact section. Street address is intentionally withheld.
- Player Pocket launch details closer to mid-December 2026; update its status when it goes live.
- Before publishing: confirm the "only importer" wording matches the exclusivity contract with KCL, and confirm the partners (KBZPay, Wave Pay, AYA Pay, MMQR) are happy with their logos being shown. The footer already says third-party names and logos belong to their owners.
- Contact buttons are plain `mailto:` links. A contact form would need a backend or a form service.
- Add Open Graph tags and a share image, plus a robots.txt and sitemap, when the domain is live.

## Deploying

Static hosting is enough (Cloudflare Pages, Netlify, GitHub Pages or any web host). Upload the whole folder with `index.html` at the root, then point ktholdingsmm.com at it.
