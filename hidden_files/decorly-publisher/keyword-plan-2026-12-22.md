# Decorly — Keyword List + Content Plan (AI Agent Brief)
Prepared 22 Dec 2026. Hand this whole file to the executing AI agent. Companion CSV: decorly-keywords-2026-12-22.csv (140 keywords).

## 1. Mission
Get traffic to https://www.decorly.homes/ from Pinterest first, Google/Bing search second. Fix invisibility, then publish 1 quality post/day + pins. Do NOT publish 5/day.

## 2. Site facts (verified 22 Dec 2026)
- Static site on Vercel. Tagline: Beautiful homes on a renter's budget.
- ~330 sitemap URLs, ~2 months old, publishing ~5 posts/day in Dec, almost no traffic.
- Categories: /small-spaces/ (~107 posts), /rental-friendly/ (~112), /greenery-decor/ (~104). About/Contact/Privacy exist (200).
- Posts sampled: ~2,360-2,390 words, 15-16 images, internal links, BlogPosting+Breadcrumb schema, OG tags, affiliate disclosure, Amazon links. Content quality is NOT the main problem.
- Homepage thin (~283 words). Category pages are card dumps, not curated pillars. Generic author (no named person/photo).
- Images 1200x630 landscape (OG format), NOT Pinterest 1000x1500. No Save-to-Pinterest button. Pinterest domain-verify meta present (claimed).
- GA4 present, Google site verification present.
- Index check 22 Dec: `site:decorly.homes` returned no results in web search. Treat indexation as ~zero until Search Console/Bing Webmaster prove otherwise.

## 3. CRITICAL FIX FIRST — canonical host (before any new post)
Canonical, og:url, sitemap <loc>, robots.txt Sitemap line all use https://decorly.homes/ (non-www), but the server 308-redirects non-www -> https://www.decorly.homes/. Every canonical/sitemap URL redirects. This is the #1 suspected indexation killer.
Fix: pick ONE host = **www** (server already redirects there). Change canonical, og:url, twitter:url, sitemap, robots, feed, and all absolute internal links to https://www.decorly.homes/... Verify: curl homepage + a post + sitemap, no canonical URL redirects. Then resubmit sitemap in Google Search Console and Bing Webmaster, check coverage + manual actions, add IndexNow key file and ping only changed/new URLs.

## 4. Keyword data — sources and how to read them
- Google Keyword Planner (US, Dec 2025-Nov 2026, no-spend account): monthly search RANGES only (100k-1m / 10k-100k / 1k-10k / 100-1k / 10-100). Competition High for almost all home terms (advertiser competition, not SEO difficulty).
- PinClicks (Pinterest keyword tool, extracted 21-22 Dec): volumes as shown, period/unit unlabelled — use for RANKING Pinterest demand only, never quote as monthly.
- Bing Webmaster API (US, last 4 weeks, Broad/Strict): small numbers; Bing is minor for home decor. Use IndexNow, don't optimise for Bing alone.
- Full list: decorly-keywords-2026-12-22.csv (140 keywords with source volumes + cluster).

### Top keywords
| Keyword | Google US/mo | PinClicks | Bing US 4wk | Cluster |
|---|---|---|---|---|
| home decor | 100k-1m | 3,471,908 | 106,580 broad/2,166 strict | Pillar |
| home decor ideas | 10k-100k | 1,596,320 | 2,899/687 | Home Decor |
| indoor plants | 100k-1m | 299,200 | 2,918/646 | Plants |
| snake plant | 100k-1m | — | — | Plants |
| peace lily | 100k-1m | — | — | Plants |
| houseplants | 100k-1m | — | — | Plants |
| indoor planter | 100k-1m | — | — | Plants |
| small bedroom ideas | 10k-100k | — | 92/92 | Small Spaces |
| bedroom decor ideas | 10k-100k | — | 777/310 bedroom ideas | Rooms |
| living room decor ideas | 10k-100k | 184,015 decor home living room | 962/542 living room ideas | Rooms |
| bathroom decor ideas | 10k-100k | — | 91/91 | Rooms |
| boho home decor | 10k-100k* | — | — | Styles |
| christmas decorations ideas | 10k-100k | 730,181 christmas decorations | 70,149/12,004 christmas decorations | Seasonal |
| best indoor plants | 10k-100k | 11,055 | — | Plants |
| low light indoor plants | 10k-100k | — | — | Plants |
| wall art for living room | 10k-100k | — | — | Rooms |
| room decor ideas | 10k-100k | — | — | Home Decor |
| fall decor | 10k-100k | — | — | Seasonal |
| indoor garden | 10k-100k | — | — | Plants |
| money plant | 10k-100k | — | — | Plants |
| small apartment decorating | 1k-10k | 215,625 | 39/0 | Small Spaces |
| small apartment ideas | 1k-10k | 78,299 | 42/42 | Small Spaces |
| apartment decor ideas | 1k-10k | 16,943 small apartment decor | 17/13 | Small Spaces |
| studio apartment ideas | 1k-10k | 65,569 small studio apartment ideas | 21/12 | Small Spaces |
| dorm room ideas | 1k-10k | 1,300 dorm room christmas | 249/173 | Small Spaces |
| kitchen decor ideas | 1k-10k | 4,561 small apartment kitchen decor | 144/42 | Rooms |
| vintage home decor | 1k-10k | 715,428 | — | Styles |
| cozy bedroom ideas | 1k-10k | — | — | Rooms |
| indoor plants decor | 1k-10k | 95,904 | — | Plants |
| earthy cottage home decor | — | 741,820 | — | Styles |
| garden ideas | — | 850,573 | — | Garden |
| desk setup | — | 594,358 | 1,186/18 desk setup ideas | Desk/Office |
| home office decor | — | 72,076 | 36 | Desk/Office |
| cozy desk setup | — | 51,545 | — | Desk/Office |
| cozy home decor | 100-1k | 36,683 | 30/30 | Styles |
| budget home decor | 100-1k | — | 35/0 | Budget |
| earthy home decor | 100-1k | — | — | Styles |
| plant decor ideas | 100-1k | — | — | Plants |
| rental friendly decor | 10-100 | 3,691 rental home decor | 0 | Rental |
| small apartment living room | — | 62,732 | 126/124 small living room ideas | Small Spaces |
| small apartment interior | — | 143,409 | — | Small Spaces |
| wall decor ideas | — | — | 190/80 | Rooms |
| home decor inspo | — | 722,780 | — | Home Decor |
| decoration home | 100k-1m | — | — | Home Decor |
| indoor houseplants | 100k-1m | — | — | Plants |

### Strategy lessons from the data
1. Pinterest demand is head-term + aesthetic/cozy/vintage/cottage: home decor 3.47M, home decor ideas 1.60M, garden ideas 850K, earthy cottage 742K, vintage 715K, christmas decorations 730K, desk setup 594K, indoor plants 299K, small apartment decorating 216K (PinClicks).
2. Google demand is plants + rooms: indoor plants / snake plant / peace lily / houseplants / indoor planter 100k-1m; home decor ideas, small bedroom, bedroom/living room/bathroom decor, boho, best/low-light indoor plants 10k-100k.
3. "Rental friendly decor" is tiny everywhere (Google 10-100/mo, PinClicks 3,691, Bing 0). NEVER use it as a head keyword. Use rental-friendly as the ANGLE inside head-term posts ("...for renters", "no-drill", "under $50").
4. Existing slugs are ultra long-tail seasonal with near-zero demand and short expiry. Stop that pattern.
5. Seasonal: publish/pin 60-90 days ahead (Valentine Dec-Jan, spring Jan-Feb, fall Aug, Christmas Sep-Nov).

## 5. Pillar / cluster structure
Build 5 pillars, each a curated page (intro 600-900 words + top posts + FAQ), linked from homepage/nav:
1. Home Decor Ideas (pillar) -> room decor, styles (vintage/boho/earthy cottage/cozy), wall decor, budget finds.
2. Small Apartment Decorating (pillar) -> studio, dorm, small living room, small bedroom, storage, layout.
3. Indoor Plants (pillar) -> best/low-light/low-maintenance lists, plant care (snake plant, peace lily, money plant, fiddle leaf, lucky bamboo), plant decor/styling, indoor garden/herbs.
4. Rental-Friendly Decor (angle pillar, low volume but brand identity) -> no-drill wall decor, gallery wall, bathroom/kitchen renter upgrades.
5. Desk Setup & Home Office (pillar) -> cozy desk setup, tiny home office.
Every post: link UP to its pillar + 3-4 related cluster posts (descriptive anchors, not "click here"). Pillars link DOWN to every cluster post. No orphan posts. Homepage: 600-900 words, pillar links, best/latest posts.

## 6. 60-post content calendar (ranked, 1/day in this order)
Pin title = same as post title unless shortened to ≤100 chars for Pinterest. Internal links column applies to every row.
| # | Post title (H1) | Target keyword | Category | Pin title | Pinterest board | Internal links |
|---|---|---|---|---|---|---|
| 1 | 27 Home Decor Ideas That Make Any Room Look Expensive | home decor ideas | Small Spaces | 27 Home Decor Ideas That Make Any Room Look Expensive | Home Decor Ideas | Pillar + 3 related cluster posts |
| 2 | Small Apartment Decorating Ideas That Actually Fit | small apartment decorating | Small Spaces | Small Apartment Decorating Ideas That Actually Fit | Small Apartment Decorating | Pillar + 3 related cluster posts |
| 3 | Indoor Plants Decor Ideas for Every Corner | indoor plants decor | Plants & Greenery | Indoor Plants Decor Ideas for Every Corner | Indoor Plants Decor | Pillar + 3 related cluster posts |
| 4 | Best Indoor Plants for Low Light Apartments | best indoor plants / low light indoor plants | Plants & Greenery | Best Indoor Plants for Low Light Apartments | Indoor Plants Decor | Pillar + 3 related cluster posts |
| 5 | Snake Plant Care: Light, Water and Styling Ideas | snake plant | Plants & Greenery | Snake Plant Care: Light, Water and Styling Ideas | Indoor Plants Decor | Pillar + 3 related cluster posts |
| 6 | Peace Lily Care and Decor Ideas for Small Homes | peace lily | Plants & Greenery | Peace Lily Care and Decor Ideas for Small Homes | Indoor Plants Decor | Pillar + 3 related cluster posts |
| 7 | Small Bedroom Ideas Under $100 | small bedroom ideas | Small Spaces | Small Bedroom Ideas Under $100 | Small Bedroom Ideas | Pillar + 3 related cluster posts |
| 8 | Bedroom Decor Ideas for a Cozy, Calm Sleep Space | bedroom decor ideas | Small Spaces | Bedroom Decor Ideas for a Cozy, Calm Sleep Space | Small Bedroom Ideas | Pillar + 3 related cluster posts |
| 9 | Living Room Decor Ideas That Make Small Rooms Feel Bigger | living room decor ideas | Small Spaces | Living Room Decor Ideas That Make Small Rooms Feel Bigger | Small Living Room Ideas | Pillar + 3 related cluster posts |
| 10 | Bathroom Decor Ideas for Small Rental Bathrooms | bathroom decor ideas | Rental-Friendly | Bathroom Decor Ideas for Small Rental Bathrooms | Home Decor Ideas | Pillar + 3 related cluster posts |
| 11 | Vintage Home Decor Ideas on a Budget | vintage home decor | Small Spaces | Vintage Home Decor Ideas on a Budget | Vintage Home Decor | Pillar + 3 related cluster posts |
| 12 | Earthy Cottage Home Decor Ideas, Cozy and Calm | earthy cottage home decor | Small Spaces | Earthy Cottage Home Decor Ideas, Cozy and Calm | Earthy Cottage Decor | Pillar + 3 related cluster posts |
| 13 | Boho Home Decor Ideas for Renters | boho home decor | Rental-Friendly | Boho Home Decor Ideas for Renters | Home Decor Ideas | Pillar + 3 related cluster posts |
| 14 | Studio Apartment Ideas: Sleep, Work and Live in One Room | studio apartment ideas | Small Spaces | Studio Apartment Ideas: Sleep, Work and Live in One Room | Studio Apartment Ideas | Pillar + 3 related cluster posts |
| 15 | Apartment Decor Ideas for First Apartments | apartment decor ideas | Small Spaces | Apartment Decor Ideas for First Apartments | Small Apartment Decorating | Pillar + 3 related cluster posts |
| 16 | Small Apartment Ideas, Room by Room | small apartment ideas | Small Spaces | Small Apartment Ideas, Room by Room | Small Apartment Decorating | Pillar + 3 related cluster posts |
| 17 | Cozy Desk Setup Ideas for Small Apartments | cozy desk setup / desk setup | Small Spaces | Cozy Desk Setup Ideas for Small Apartments | Desk Setup Ideas | Pillar + 3 related cluster posts |
| 18 | Home Office Decor Ideas for Tiny Corners | home office decor | Small Spaces | Home Office Decor Ideas for Tiny Corners | Home Office Decor | Pillar + 3 related cluster posts |
| 19 | Small Balcony Garden Ideas for Renters | garden ideas | Plants & Greenery | Small Balcony Garden Ideas for Renters | Garden Ideas | Pillar + 3 related cluster posts |
| 20 | Cozy Home Decor Ideas for Winter Nights | cozy home decor | Small Spaces | Cozy Home Decor Ideas for Winter Nights | Cozy Home Decor | Pillar + 3 related cluster posts |
| 21 | Houseplants for Beginners: 15 Easy Indoor Plants | houseplants | Plants & Greenery | Houseplants for Beginners: 15 Easy Indoor Plants | Indoor Plants Decor | Pillar + 3 related cluster posts |
| 22 | Indoor Planter Ideas That Double as Decor | indoor planter | Plants & Greenery | Indoor Planter Ideas That Double as Decor | Indoor Plants Decor | Pillar + 3 related cluster posts |
| 23 | Wall Art for Living Room: Sizes, Layouts, No-Drill Hanging | wall art for living room | Rental-Friendly | Wall Art for Living Room: Sizes, Layouts, No-Drill Hanging | Small Living Room Ideas | Pillar + 3 related cluster posts |
| 24 | Room Decor Ideas for Every Budget | room decor ideas | Small Spaces | Room Decor Ideas for Every Budget | Home Decor Ideas | Pillar + 3 related cluster posts |
| 25 | Kitchen Decor Ideas for Small Rental Kitchens | kitchen decor ideas | Rental-Friendly | Kitchen Decor Ideas for Small Rental Kitchens | Home Decor Ideas | Pillar + 3 related cluster posts |
| 26 | Dorm Room Ideas That Feel Like Home | dorm room ideas | Small Spaces | Dorm Room Ideas That Feel Like Home | Small Apartment Decorating | Pillar + 3 related cluster posts |
| 27 | Cozy Bedroom Ideas with Layers, Light and Texture | cozy bedroom ideas | Small Spaces | Cozy Bedroom Ideas with Layers, Light and Texture | Small Bedroom Ideas | Pillar + 3 related cluster posts |
| 28 | How to Style Indoor Plants Like a Designer | indoor plants styling | Plants & Greenery | How to Style Indoor Plants Like a Designer | Indoor Plants Decor | Pillar + 3 related cluster posts |
| 29 | Money Plant Care and Styling Ideas Indoors | money plant | Plants & Greenery | Money Plant Care and Styling Ideas Indoors | Indoor Plants Decor | Pillar + 3 related cluster posts |
| 30 | Indoor Garden Ideas for Apartments Without a Balcony | indoor garden | Plants & Greenery | Indoor Garden Ideas for Apartments Without a Balcony | Garden Ideas | Pillar + 3 related cluster posts |
| 31 | Small Apartment Living Room Layout Ideas | small apartment living room | Small Spaces | Small Apartment Living Room Layout Ideas | Small Living Room Ideas | Pillar + 3 related cluster posts |
| 32 | Small Apartment Interior Ideas on a Renter Budget | small apartment interior | Small Spaces | Small Apartment Interior Ideas on a Renter Budget | Small Apartment Decorating | Pillar + 3 related cluster posts |
| 33 | Budget Home Decor: 25 Finds Under $25 | budget home decor | Rental-Friendly | Budget Home Decor: 25 Finds Under $25 | Budget Home Decor | Pillar + 3 related cluster posts |
| 34 | No-Drill Wall Decor Ideas for Renters | wall decor ideas | Rental-Friendly | No-Drill Wall Decor Ideas for Renters | Rental Friendly Decor | Pillar + 3 related cluster posts |
| 35 | Home Decor Inspo: Aesthetic Rooms to Copy | home decor inspo | Small Spaces | Home Decor Inspo: Aesthetic Rooms to Copy | Home Decor Ideas | Pillar + 3 related cluster posts |
| 36 | Rental Friendly Decor: The Complete Guide | rental friendly decor | Rental-Friendly | Rental Friendly Decor: The Complete Guide | Rental Friendly Decor | Pillar + 3 related cluster posts |
| 37 | Low Maintenance Indoor Plants That Survive Busy Weeks | low maintenance indoor plants | Plants & Greenery | Low Maintenance Indoor Plants That Survive Busy Weeks | Indoor Plants Decor | Pillar + 3 related cluster posts |
| 38 | Air Purifying Plants for Bedrooms and Living Rooms | air purifying plants | Plants & Greenery | Air Purifying Plants for Bedrooms and Living Rooms | Indoor Plants Decor | Pillar + 3 related cluster posts |
| 39 | Fiddle Leaf Fig Care in Small Apartments | fiddle leaf fig | Plants & Greenery | Fiddle Leaf Fig Care in Small Apartments | Indoor Plants Decor | Pillar + 3 related cluster posts |
| 40 | Lucky Bamboo Care and Placement Ideas | lucky bamboo | Plants & Greenery | Lucky Bamboo Care and Placement Ideas | Indoor Plants Decor | Pillar + 3 related cluster posts |
| 41 | Small Bathroom Decor Ideas Under $50 | small bathroom decor | Rental-Friendly | Small Bathroom Decor Ideas Under $50 | Home Decor Ideas | Pillar + 3 related cluster posts |
| 42 | Wall Decor for Living Room Without Drilling | wall decor for living room | Rental-Friendly | Wall Decor for Living Room Without Drilling | Small Living Room Ideas | Pillar + 3 related cluster posts |
| 43 | Kitchen Decor Ideas Renters Can Undo in an Hour | kitchen decor | Rental-Friendly | Kitchen Decor Ideas Renters Can Undo in an Hour | Home Decor Ideas | Pillar + 3 related cluster posts |
| 44 | Small Living Room Decorating Ideas That Add Storage | small living room decorating ideas | Small Spaces | Small Living Room Decorating Ideas That Add Storage | Small Living Room Ideas | Pillar + 3 related cluster posts |
| 45 | Bedroom Decoration Ideas for Warm, Layered Rooms | bedroom decoration | Small Spaces | Bedroom Decoration Ideas for Warm, Layered Rooms | Small Bedroom Ideas | Pillar + 3 related cluster posts |
| 46 | Indoor Herb Garden Ideas for a Sunny Windowsill | indoor herb garden | Plants & Greenery | Indoor Herb Garden Ideas for a Sunny Windowsill | Garden Ideas | Pillar + 3 related cluster posts |
| 47 | Fall Decor Ideas for Small Apartments (publish Aug) | fall decor | Small Spaces | Fall Decor Ideas for Small Apartments (publish Aug) | Home Decor Ideas | Pillar + 3 related cluster posts |
| 48 | Christmas Decorations for Small Apartments (publish Sep, pin Sep-Nov) | christmas decorations ideas | Small Spaces | Christmas Decorations for Small Apartments (publish Sep, pin Sep-Nov) | Christmas Decorations | Pillar + 3 related cluster posts |
| 49 | Valentine's Decor Ideas for Small Apartments (publish Dec-Jan) | valentines decor | Small Spaces | Valentine's Decor Ideas for Small Apartments (publish Dec-Jan) | Home Decor Ideas | Pillar + 3 related cluster posts |
| 50 | Spring Home Decor Ideas, Fresh and Budget (publish Jan-Feb) | spring decor | Small Spaces | Spring Home Decor Ideas, Fresh and Budget (publish Jan-Feb) | Home Decor Ideas | Pillar + 3 related cluster posts |
| 51 | Small Apartment Storage Ideas That Hide Clutter | small apartment storage ideas | Small Spaces | Small Apartment Storage Ideas That Hide Clutter | Small Apartment Decorating | Pillar + 3 related cluster posts |
| 52 | Entryway Decor Ideas for Apartments With No Entryway | entryway decor | Small Spaces | Entryway Decor Ideas for Apartments With No Entryway | Home Decor Ideas | Pillar + 3 related cluster posts |
| 53 | Reading Nook Ideas for Small Corners | reading nook ideas | Small Spaces | Reading Nook Ideas for Small Corners | Cozy Home Decor | Pillar + 3 related cluster posts |
| 54 | Gallery Wall Ideas for Renters, No Nails Needed | gallery wall ideas | Rental-Friendly | Gallery Wall Ideas for Renters, No Nails Needed | Rental Friendly Decor | Pillar + 3 related cluster posts |
| 55 | Curtain Ideas That Make Small Rooms Look Taller | curtain ideas | Small Spaces | Curtain Ideas That Make Small Rooms Look Taller | Home Decor Ideas | Pillar + 3 related cluster posts |
| 56 | Rug Ideas for Small Living Rooms and Bedrooms | rug ideas | Small Spaces | Rug Ideas for Small Living Rooms and Bedrooms | Small Living Room Ideas | Pillar + 3 related cluster posts |
| 57 | Lighting Ideas for Dark Rental Apartments | lighting ideas | Rental-Friendly | Lighting Ideas for Dark Rental Apartments | Cozy Home Decor | Pillar + 3 related cluster posts |
| 58 | Plant Shelf Ideas for Windows and Empty Walls | plant shelf ideas | Plants & Greenery | Plant Shelf Ideas for Windows and Empty Walls | Indoor Plants Decor | Pillar + 3 related cluster posts |
| 59 | Hanging Plants Indoor: Styling Without Ceiling Hooks | hanging plants indoor | Plants & Greenery | Hanging Plants Indoor: Styling Without Ceiling Hooks | Indoor Plants Decor | Pillar + 3 related cluster posts |
| 60 | Desk Setup Ideas for Students in Small Rooms | desk setup ideas | Small Spaces | Desk Setup Ideas for Students in Small Rooms | Desk Setup Ideas | Pillar + 3 related cluster posts |


Seasonal rows: keep order but move #47 fall to August, #48 Christmas to September, #49 Valentine to Dec-Jan, #50 spring to Jan-Feb if the calendar date doesn't fit; fill the gap with the next evergreen row.

## 7. SEO rules per post
- Title tag: target keyword near start, ≤60 chars where possible, unique. Meta description 140-160 chars with keyword + benefit. H1 = post title, one H1 only. Slug: short, keyword-based, no dates, no "under-25" unless price is the angle.
- 1,500-2,500 words, human informational tone, headings every 200-300 words, intro answers the query in first 100 words. No SEO-worksheet wording visible ("Target keyword:" etc. never in public text).
- Images: hero 1200x630 for OG + at least 8-12 in-post images with keyword alt text (descriptive, not stuffed), lazy load, compressed. PLUS 1 Pinterest pin image 1000x1500 per post (see §8).
- Schema: BlogPosting + BreadcrumbList, named author with bio/photo (add author to About + posts; no generic "we").
- Internal links: pillar + 3-4 related + category. External links only to genuinely useful sources; affiliate links disclosed, rel sponsored/nofollow.
- Canonical on www host (see §3). Add post to sitemap, ping IndexNow (new URL only).
- E-E-A-T: real measurements/prices where claimed, budget breakdowns, renter constraints (deposit-safe, removable), update date when refreshed.

## 8. Pinterest plan
- Boards (15): Home Decor Ideas · Small Apartment Decorating · Small Living Room Ideas · Small Bedroom Ideas · Indoor Plants Decor · Cozy Home Decor · Vintage Home Decor · Earthy Cottage Decor · Studio Apartment Ideas · Desk Setup Ideas · Home Office Decor · Christmas Decorations · Garden Ideas · Rental Friendly Decor · Budget Home Decor. Keyword-rich board descriptions.
- Pin image: 1000x1500 vertical, readable title text on image + decorly.homes, bright, one clear room/plant subject. 2-3 design variants for winning posts, spaced 72h+.
- Pin title ≤100 chars starting with head keyword; description 2-3 sentences with head term + related variants + rental/budget angle; link to the post (never homepage for a specific pin).
- Pace: 5 pins/day weeks 1-2 (backfill best 30 evergreen existing posts first, skip expired seasonal), then 8-10/day if no Pinterest warning. No same link twice/day. AI-generated/modified label ON if images are AI. Schedule US daytime, ~1h spacing.
- Add Save-to-Pinterest button on posts; claim domain already verified — confirm in Pinterest settings.
- Weekly: check impressions/saves/outbound clicks per pin; make variants of winners, drop losers.

## 9. Publishing pace and workflow
- Week 1: canonical fix, sitemap resubmit, IndexNow, Save button, boards, backfill pins, homepage + pillar intros, named author. NO new posts until canonical fix verified live.
- Then: 1 post/day from §6 calendar + 5-10 pins/day. Refresh 1 old evergreen post/week (better title/images/internal links) instead of a second new post.
- Report weekly: indexed count (GSC/Bing), Pinterest impressions/saves/clicks, search clicks, posts/pins shipped, top 5 URLs.

## 10. What NOT to do
- Do not publish 5/day or bulk AI posts. Do not target ultra long-tail seasonal slugs. Do not use "rental friendly" as head keyword.
- Do not rename/remove existing categories or slugs. Do not change host away from www after §3 fix.
- No paid links, PBNs, link farms, comment spam, fake reviews, copied descriptions/images. Legit backlinks only (free listings, digital PR, cross-links from owner's other sites where relevant, outreach drafts approved by owner before sending).
- Do not pin the same link twice/day, do not use landscape images as pins, do not skip AI label on AI images.
- Do not invent search volumes; cite source + range exactly as in CSV.

## 11. 90-day gates
- Week 2: canonical fixed + verified, sitemap resubmitted, indexed count rising in GSC/Bing.
- Day 30: 150+ pins live, first Pinterest impressions/saves, indexed >100 pages.
- Day 90: Pinterest outbound clicks weekly and search clicks trending up — continue/scale pins. If flat: pivot niche/angle or kill; do not return to 5 posts/day.
