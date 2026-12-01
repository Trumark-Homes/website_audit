# Audit Criteria by Page Type

Source: Trumark Website Audit Template (rev. 01/07/26) and the Division Website
Audit Checklist, extended with the Trumark Homes Style Guide (Jan 2026).

## How to read this file

Every criterion carries a check method:

- **[AUTO]** — determinable from the fetched page text. Claude decides.
- **[AUTO*]** — determinable but with a known failure mode noted inline. Report
  the finding and flag the caveat.
- **[HUMAN]** — cannot be determined from the live page. Never report as Pass or
  Fail, and never count toward the pass-rate denominator. As of 2026-08-05 these
  items are **recorded in the audit log only and do not appear in the deck** —
  manual verification is being scoped as a separate audit. Keep tagging them
  accurately regardless; the tagging is what keeps the pass rate honest.

Severity is in brackets at the end of each line: [P1], [P2], [P3].

**The Cross-cutting checks section below overrides page-type markings where the
two conflict.** In particular, when a syndication feed is supplied, several
[HUMAN] items become [AUTO].

## Status conditions

Requirements branch on selling status. Read the status from the division index
card before applying anything below.

| Status | Gallery requirement | Sales office hours format | Site map |
|---|---|---|---|
| Coming Soon | 5–10 assets: overview → amenities → lifestyle → renderings | "Coming Soon!" | Not required |
| Actively selling | 22–27 assets (community), 22+ (neighborhood, plan, available home) | Day ranges with times, e.g. "Mon-Tues: 10am-6pm" | Required |

"Actively selling" covers Now Selling, Models Now Open, Models Now Selling,
Final Opportunity, and Newly Priced Homes.

## Standing exceptions

Do not report these as failures:

- Coming Soon communities using renderings or proxy images of similar product.
- Shared assets between communities where the description copy contains
  "Representative Photos."
- Available Homes caption format is forward-looking only — do not fail existing
  images that predate the standard.
- Any community on the user-supplied exceptions list for the current week.

Note that these exceptions do **not** extend to the Fair Housing checks. A
Coming Soon community may use renderings and proxy imagery; it may not lead with
stock photography.

---

# Community Overview Page

## Hero
- Gallery asset count matches status band. **[AUTO]** — neighborhood and plan pages print the total as "View All N Images" beneath the hero strip. Read N from there rather than counting rendered thumbnails, which are lazy-loaded and undercount. If that string is absent, fall back to [HUMAN]. [P2]
- Image flow follows overview video → amenities → products (or the Coming Soon flow). **[AUTO*]** order is inferable from caption sequence when captions exist. [P3]
- First five images are strong, distinct visuals representing the community. **[HUMAN]** [P2]
- Stock imagery limited and never the lead image. **See Fair Housing in Cross-cutting checks — that section governs and carries [P1].**
- "Representative Photos" label present when assets are shared. **[AUTO]** [P3]
- Caption format `[community-name] | [plan-or-amenity] | [image-type]`. **[AUTO*]** captions may sit in a JS payload; if not present in fetched text, mark [HUMAN]. [P3]
- **Separator is a pipe character `|`.** Divisions widely use a capital letter "I" instead. This is a finding, not an accepted convention — flag every instance. Report it as one grouped finding per page with a count, not one finding per image, or a single page will generate thirty rows. **[AUTO]** [P3]
- Captions include community name and plan number, state the room or feature. **[AUTO*]** [P3]
- No repetitive or generic captions across images. **[AUTO*]** [P3]
- No image left without a caption. **[AUTO*]** [P3]
- Alt text present on all images. **[AUTO]** [P3]
- Alt text ≤125 characters. **[AUTO]** run `check_copy.py`. [P3]
- Alt text descriptive of actual content. **[AUTO]** generic strings, filenames, and bare community names fail. [P3]

## FAQs and Pre-Qual
- Branded Sales Procedures & FAQs PDF complete and uploaded. **[HUMAN]** [P2]
- Lender details, phone, NMLS ID present on Pre-Qual page. **[AUTO]** [P1]
- Pre-Qualify CTA links to the ICON loan application for the correct neighborhood. **[AUTO*]** link target is visible; correctness of the neighborhood mapping is [HUMAN]. [P1]

## Community Description
- ≤2000 characters. **[AUTO]** [P3]
- Product type stated (single-family, townhome, attached, detached). **[AUTO]** [P2]
- Location benefits — nearby conveniences, attractions, lifestyle. **[AUTO]** [P2]
- Amenities within the community described. **[AUTO]** [P2]
- Schools mentioned where applicable. **[AUTO]** [P3]
- Does not restate beds, baths, garage, square footage. **[AUTO]** [P3]
- Community name not repeated excessively. **[AUTO]** more than 3 occurrences flags. [P3]
- No fluff language: stunning, luxurious, perfect, thoughtfully designed. **[AUTO]** [P3]
- No pressure language, per the brand voice DON'T list. **[AUTO]** [P3]
- **Syndication description field** — no bullet points, no incentive language. **[AUTO]** [P1]
  Homefiniti holds two separate description fields. The **website description**
  renders on the page and **may use bullet points**. The **syndication
  description** feeds Zillow and partners and may not. Bullets rendered on the
  live page are therefore NOT a finding — they are the front-end field behaving
  correctly. Only flag bullets found in the syndication field, which means only
  when a feed has been supplied. Without a feed, mark this [HUMAN] rather than
  inferring it from the page.
- Typography matches brand guidelines. **[HUMAN]** [P3]

## Explore the Area
- Amenities description 200–250 words. **[AUTO]** [P3]
- Benefit-driven, lifestyle-focused copy. **[AUTO]** [P3]
- 4–6 photos present. **[AUTO*]** [P3]
- Each photo has title, caption, and alt text. **[AUTO*]** [P3]
- Amenity images are Trumark-owned. **See Fair Housing in Cross-cutting checks. [P1]**

## Listings
- Neighborhood cards display. **[AUTO]** [P1]
- **Every card carries a valid selling status.** The status slot must contain one
  of: Coming Soon, Now Selling, Models Now Open, Models Now Selling, Final
  Opportunity, Newly Priced Homes. Flag the card if the slot is empty, or if it
  holds anything else — an incentive snipe such as "Ask About Our Rate Promo!"
  or "Quick Move-Ins Available!" occupying the status position means a buyer
  scanning the index cannot tell whether the neighborhood is selling. Incentive
  messaging belongs in the snipe field, not the status field. **[AUTO]** [P2];
  empty status on an actively selling neighborhood is [P1]. [P1]
- Available homes cards display where applicable. **[AUTO]** [P1]
- Hero images vary across elevation, interior, exterior. **[AUTO*]** infer from alt text diversity. [P3]

## Video Highlights
- Community overview, floor plan walkthroughs, around the area, grand opening / preview event present. **[AUTO*]** embeds are visible; completeness of the set is [HUMAN]. [P2]
- Caption format `[Community Name] | [Video Title]`. **[AUTO*]** [P3]

## Site Map
- Present for actively selling communities. **[AUTO]** [P2]
- One overall community map, functioning correctly. **[HUMAN]** [P2]

## Around the Area Map
- Essentials and entertainment populated. **[AUTO*]** [P3]
- Selection turns orange, correct icons display. **[HUMAN]** [P3]

## Sales Office
- Address present (or cross streets for Coming Soon) and correctly linked. **[AUTO]** [P1] — missing address disables syndication automatically.
- GMB (Google Business Profile) link added and tested for actively selling. **[AUTO*]** presence is auto; link accuracy is [HUMAN]. [P2]
- Latitude and longitude accurate in Homefiniti. **[HUMAN]**, or **[AUTO]** when a syndication feed is supplied. [P1]
- Hours present and correctly formatted for status. **[AUTO]** [P2]

## Contact
- OSC photo displays. **[AUTO]** [P2]
- OSC phone number visible and accurate. **[AUTO*]** presence auto, accuracy [HUMAN]. [P2]
- Division phone number correct. **[HUMAN]** [P2]
- Contact form and CTAs functional. **See Lead capture in Cross-cutting checks. [P1]**

## Syndication — Homefiniti back end
- Heating system, heating fuel, cooling system, HOA, tour hours, amenities complete. **[HUMAN]**, or **[AUTO]** when a syndication feed is supplied. [P2]

---

# Neighborhood Page

Inherits Hero, Description, Sales Office, Contact, and Syndication rules above,
with these changes and additions.

## Hero
- 22+ high-res professional images minimum, mixing home exteriors, interiors, and area imagery. **[AUTO*]** [P2]
- Flow: neighborhood overview video → community amenities → products. **[AUTO*]** [P3]
- Caption format `[neighborhood-name] | [plan-or-amenity] | [image title]`. **[AUTO*]** [P3]

## Neighborhood Description
- ≤2000 characters, covering product type, location benefits, neighborhood amenities, schools. **[AUTO]** [P2]
- Same avoid-list and syndication rules as Community, including the two-field distinction. **[AUTO]** [P1/P3]

## Available Homes
- **All available homes are listed.** There is no minimum of three. If the
  neighborhood has two homes available, the site should show exactly two — that
  is a pass, not a shortfall. The check is completeness against actual inventory,
  not a count threshold. **[AUTO]** when a feed is supplied (site count must equal
  feed count); **[HUMAN]** without one, since the true inventory is unknowable from
  the page. [P1] for a mismatch.
- Zero homes displayed on an actively selling neighborhood. **[AUTO]** [P1] —
  still a finding regardless of inventory, since it means either the listings are
  broken or the neighborhood is mis-statused.
- Every MLS-listed home also listed on the site with MLS listing connect populated. **[HUMAN]**, or **[AUTO]** when a syndication feed is supplied. [P1]
- Status banner present with dates on all listings; incentive snipe correct if shown. **[AUTO]** [P1]
- Hero image is professional front elevation of the actual homesite, or a rendering / proxy model photo. No empty image slots. **[AUTO]** [P1] for empty slots, [P2] otherwise.

## Floor Plans
- Floor plan cards use varied visuals, not one repeated rendering. **[AUTO*]** [P3]
- Every card shows plan name, beds, baths, square footage, garage count before publishing. **[AUTO]** [P2]

## Site Map
- Displays both community overview and neighborhood layout. **[AUTO*]** [P2]
- Loads and links correctly on desktop and mobile; legends and color-coding accurate. **[HUMAN]** [P2]

## Included Features
- Appliance packages, solar, and other included features populated. **[AUTO]** [P2]

---

# Plan Page

## Hero
- 22+ professional photos. Flow: plan overview video → exterior → interior → amenities. **[AUTO*]** [P2]
- Five-image layout balanced across exteriors, interiors, and hero video. **[HUMAN]** [P3]
- Caption and alt text rules as Community. **[AUTO/AUTO*]** [P3]

## Plan Description
- ≤1500 characters. **[AUTO]** [P3]
- Walkthrough covers each level in sequence including outdoor spaces. **[AUTO]** [P2]
- Key buyer-relevant features highlighted. **[AUTO]** [P2]
- Measurable details present (island size, pantry style, appliance brands). **[AUTO]** [P3]
- Layout details called out (open-concept great room, first-floor suite entry). **[AUTO]** [P3]
- Flex space uses explained. **[AUTO]** [P3]
- Design options included if still accessible. **[AUTO]** [P3]
- Does not restate beds, baths, garage, square footage. **[AUTO]** [P3]
- No fluff or pressure language. **[AUTO]** [P3]
- Syndication compliant. **[AUTO]** [P1]

## Plan Assets
- Matterport virtual tour present and functional. **[AUTO*]** presence auto, functionality [HUMAN]. [P2]
- Video tour or promo embedded. **[AUTO]** [P2]
- At least one photo per elevation offered. **[AUTO*]** [P3]

## Floor Plan
- Floorplan asset included, printable, clearly displayed. **[AUTO*]** [P2]
- Square footage, bedroom count, and distinguishing features shown. **[AUTO]** [P2]

## Available Homes
- Every available home for this plan listed with lot number, price, estimated completion, options. No minimum count — completeness against actual inventory. **[AUTO]** with a feed, **[HUMAN]** without. [P2]
- "Available Homes" links current and accurate. **[AUTO*]** [P1]

## Additional Floorplans
- Other plans at the neighborhood shown and linked. **[AUTO]** [P3]
- Navigation between plans is clear. **[HUMAN]** [P3]

---

# Available Homes Page

## Hero
- 22+ professional photos, exterior → interior → amenities. **[AUTO*]** [P2]
- Four Square layout balanced, e.g. 2 exteriors and 2 interiors. **[HUMAN]** [P3]
- Walkthrough flow: exterior → main living → kitchen → primary suite → secondary spaces. **[AUTO*]** [P3]
- First five images showcase four distinct spaces plus entry point or living room. **[HUMAN]** [P3]
- Real photography of the actual home encouraged. **[HUMAN]** [P3]
- Caption format `[homesite #] | [image-type]`. Forward-looking standard — do not fail legacy images. **[AUTO*]** [P3]
- Alt text present, ≤125 characters, descriptive. **[AUTO]** [P3]

## Description
- ≤1500 characters. **[AUTO]** [P3]
- Walkthrough, key features, measurable details, layout details, flex space uses. **[AUTO]** [P2]
- No repeated metrics, no fluff, no pressure language. Syndication-field rules per Community. **[AUTO]** [P1/P3]

## Plan Assets and Floor Plan
- Matterport present. **[AUTO*]** [P2]
- Video highlights embedded. **[AUTO]** [P2]
- Elevation photos, one per elevation. **[AUTO*]** [P3]
- Floor plan interactive, showing the correct plan, printable. **[AUTO*]** correct-plan match is [HUMAN]. [P2]

## Accuracy and Maintenance
- Pricing up to date. **[AUTO]** via feed-vs-site parity when a feed is supplied. [P1]
  Weekly comparison against internal systems was removed by decision on 2026-08-05.
  Note the residual risk: parity confirms feed and site agree with each other, so a
  price entered wrong in Homefiniti passes clean in both. Recommend a quarterly
  spot-check against internal records to cover it.
  Do not attempt to scrape Zillow for price comparison — their Terms of Use
  prohibit automated collection and their listing pages are bot-protected. Whether
  Zillow actually ingested the feed is answered by the Zillow builder partner
  portal, not by fetching consumer listing pages.
- Location, address, plan, and lot number accurate. **[HUMAN]** [P1]
- Lot overview details accurate — beds, baths, square footage, garage count reflecting current construction stage. **[HUMAN]** [P1]
- "Date available" populated and consistent with internal systems. **[AUTO]** for populated, **[HUMAN]** for consistency. [P1]

## Syndication
- MLS listing ID added in Homefiniti where the home is MLS-listed. **[HUMAN]**, or **[AUTO]** with a feed. [P1]
- Rich details added to the Amenities: XML Broadcast component — walk-in closets, fireplaces, vaulted ceilings and similar. **[HUMAN]**, or **[AUTO]** with a feed. [P2]
- Latitude and longitude reflect the exact lot, not the community center or sales office. **[HUMAN]**, or **[AUTO]** with a feed. [P1]

# Cross-cutting checks

These apply to every page type and every division, every week — they are not
scoped to the rotation. Three of them (Fair Housing, lead capture, archived URLs)
carry the heaviest P1 load in the audit, so expect slide 4 to be dominated by
this section rather than by page-specific findings.

## Fair Housing and image rights

The style guide treats stock photography as a **Fair Housing compliance** matter,
not a quality preference. This supersedes the softer "limit stock imagery"
language in the Community Overview hero section — where the two conflict, this
section governs and the severity here applies.

- Stock imagery is never the primary focus. Hero images and community listing
  cards showcase the product or the place — homes, neighborhood, amenities.
  Stock may support storytelling but never leads. **[AUTO]** [P1]
- Stock imagery reflects a diverse mix of family types, ages, genders, and
  ethnicities. **[HUMAN]** [P1]
- No editorial-use-only licensed images in marketing contexts. **[HUMAN]** [P1]
- All amenity-section images are Trumark-owned with usage rights. Nothing
  sourced from Google or third-party sites. **[HUMAN]** [P1]
- Equal Housing Opportunity mark present. **[AUTO]** [P1]
- State licensing / DRE number present where required. **[AUTO]** [P1]

Detection for the automated checks: alt text or image URL containing stock,
istock, unsplash, shutterstock, getty, or adobe stock on a lead visual or listing
card. The Ocean Breeze cards on the Southern California index currently trip this
with alt text reading "Ocean Breeze Stock Images."

Report Fair Housing findings by division and page, never by person, and route
them to the division marketing manager rather than the specialist. The category
warrants a manager in the loop.

## Lead capture

Nothing else in the audit verifies that the site can capture a lead. On an
actively selling neighborhood that is the entire purpose of the page, so a
silently broken form passes every other check clean.

- Contact form renders with all expected fields. **[AUTO]** [P1]
- Form submits successfully and routes to the correct division OSC (Online Sales
  Counselor). **[HUMAN]** [P1]
- Phone numbers are live `tel:` links, not plain text. **[AUTO]** [P2]
- Pre-Qualify CTA resolves without error. **[AUTO]** [P1]
- "Schedule an appointment" and VIP-list CTAs resolve. **[AUTO]** [P1]

Do not submit test leads as part of the automated run — that puts junk in the CRM
and wastes OSC time. Form submission stays [HUMAN] and goes to the human-verify
queue with a note naming which neighborhoods need a test submission this week.
Rotate which ones so every neighborhood gets a live submission test once a
quarter.

## Archived neighborhood URLs

Neighborhoods are archived when they sell out. Paid search, syndication
partners, brochures, and email links may still point at the old URL.

- Every neighborhood removed from the roster since last week resolves to a 301
  redirect or a designed sold-out page, not a bare 404. **[AUTO]** [P1]
- Archived neighborhoods are not still receiving paid traffic. **[HUMAN]** [P1]

This check depends on last week's roster. With no prior audit log there is no
removal list, so state on the deck that archived-URL checking is unavailable this
run rather than reporting zero findings.

Fetch each removed URL directly and record the status: redirect target if 301,
page title if 200, or the failure if 404 or error. A 404 on a URL that was live
seven days ago is a P1 — it is almost certainly still being linked to.

## Syndication feed parity

Trumark publishes a Zillow XML feed from Homefiniti. The feed is what syndication
partners actually receive, which makes it ground truth for several things the
live site cannot show — and makes feed-vs-site parity a stronger check than
either source alone.

**The feed is robots-disallowed to general crawlers, so `web_fetch` cannot
retrieve it.** The user supplies a saved copy as an upload. If none is provided,
skip this section and say so on the deck; do not infer feed contents from the
website.

Feed location for reference: `https://xml.homefiniti.com/320-Trumark-Homes-653-zillow.xml`

### Parity checks
- Every actively selling neighborhood on the site appears in the feed. **[AUTO]** [P1]
  A neighborhood absent from the feed is invisible to Zillow regardless of how
  good its page looks.
- Every available home on the site appears in the feed. **[AUTO]** [P1]
- No archived or sold-out neighborhood still appears in the feed. **[AUTO]** [P1]
- Price in the feed matches price on the site. **[AUTO]** [P1]
- Beds, baths, square footage, garage match between feed and site. **[AUTO]** [P2]
- Status matches between feed and site. **[AUTO]** [P2]

### Backend fields the feed exposes
These are marked [HUMAN] elsewhere in this file because they live in the
Homefiniti back end. **When a feed is supplied, they become [AUTO] and the
[HUMAN] marking in the page-type sections above is overridden.**

- Latitude and longitude present, and plausible for the stated address —
  distinct per lot rather than repeated across every home in a neighborhood,
  which indicates the community center or sales office was used. **[AUTO]** [P1]
- MLS listing ID present where the home is MLS-listed. **[AUTO]** [P1]
- Date available populated. **[AUTO]** [P1]
- Rich amenity details present — walk-in closets, fireplaces, vaulted ceilings
  and similar. **[AUTO]** [P2]
- Heating system, heating fuel, cooling system, HOA, tour hours. **[AUTO]** [P2]
- Sales office address present; absent address disables syndication. **[AUTO]** [P1]

### Syndication copy compliance
The descriptions in the feed are what partners publish. Run `check_copy.py`
against the feed description text as well as the on-site copy — the two can
diverge, and the feed version is the one that reaches buyers on Zillow.

- No bullet points in feed descriptions. **[AUTO]** [P1]
- No incentive language in feed descriptions. **[AUTO]** [P1]

### Schema caveat
The field mapping above is written from the general shape of a builder feed, not
from this specific file — it could not be inspected. **On the first run with a
supplied feed, dump the element names and confirm the mapping before reporting
any findings from it.** Record the confirmed mapping in the audit log so later
runs do not have to re-derive it.
---

# Severity model

**P1 — Revenue or compliance risk.** Something is losing leads, feeding wrong
data to syndication partners, or creating a compliance exposure right now.
Broken or missing lead capture. Fair Housing and image-rights failures. A live
URL that now 404s. Missing sales office address. MLS-listed home absent from the
site or the feed. Pricing wrong. Zero available homes on an actively selling
neighborhood. Empty image slot on a listing. Missing status banner. Bullets or
incentive language in a syndicated description. Broken index page.

**P2 — Conversion drag.** The page works but underperforms. Thin galleries,
missing video or Matterport, weak or missing descriptions, missing site map,
missing OSC contact, incomplete floor plan details, phone numbers that are not
live links.

**P3 — Polish and SEO.** Accumulates into a quality and search problem but does
not cost a lead this week. Alt text, caption format and variety, character
overruns, fluff and pressure language, image ordering.

## Escalation

Any finding present in three consecutive weekly audits escalates one severity
level. A P3 that nobody has fixed in three weeks is a process problem, and the
deck should say so on the Repeat Offenders slide.

Fair Housing findings do not escalate — they open at P1 and route to the
division marketing manager immediately.

---
