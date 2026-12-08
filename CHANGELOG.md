# Changelog

All notable changes to the Shortlist Price Index dataset. Snapshots are taken monthly; each entry lists the snapshot date and what changed.

## 2026-12-08: copies of provider pages removed from the dataset

- **What.** The folder `data/us-dump/2026-10-01` is no longer part of the dataset. It held 40 screenshots,
  47 page texts and one index file of provider pricing pages, captured on 1 October 2026 from a United States
  connection.
- **Why.** These are copies of third-party pages. They were never part of the price series and do not fall under
  the CC BY 4.0 licence of this dataset.
- **What it means for the series.** Nothing. No observation, price or index value changes.

## 2026-12-01: aloSIM leaves the measured travel eSIM set (method `esim-v4-2026-12`)

- **Why.** Since late November 2026 aloSIM sells its Europe plans by trip length (our reading of
  24 November still showed the 5 GB plan, the reading of 25 November did not). For 30 days it now
  offers 3 GB, 10 GB, 20 GB, 50 GB and an unlimited plan, and no 5 GB plan. The reference unit of
  this category is 5 GB for 30 days in Europe, so there is no price left to measure. We saw the new
  line-up in four readings: on 25, 26 and 30 November from a United States connection and on
  1 December from the Netherlands.
- **What changes.** From the December 2026 run the category is measured over five providers:
  BNESIM, Jetpac, Nomad, Roamless and Saily. Observations from this run carry `scraper_version`
  `prijsmeter-1.0.0/esim-v4-2026-12`. The reference unit itself is unchanged: 5 GB, 30 days, Europe,
  and price per GB is the plan price divided by 5.
- **What it means for the series.** The November 2026 set had six providers, of which five were
  read (Roamless could not be read that month, see `n_missing`). The December 2026 set has five.
  The two months cover different providers even where `providers_tracked` shows the same number, so
  do not read a change across that boundary as a price movement.
- **Coming back.** aloSIM returns to the measured set as soon as its own page shows a 5 GB plan for
  30 days in Europe again. It stays in the comparison on esimshortlist.com, without a reference
  price.

## 2026-11-18: seven misread observations withdrawn; corrected averages for password managers, website builders and SEO tools

- **What was wrong.** Seven observations had read the wrong number from the vendor's page and were
  published as clean, so they were part of the monthly averages:
  - Password managers, August 2026: Bitwarden's yearly amount ("Billed annually at $19.80") was read
    as a monthly price. LastPass was read from the Business Max tile (a business plan priced per
    user) instead of Premium, the plan this index follows ($36 per year).
  - Password managers, September and October 2026: LastPass was again read from the Business Max
    tile (€10.00 per user per month). This was noted internally on
    17 September 2026, but the rows were never withdrawn.
  - Website builders, August 2026: Squarespace `EUR 14` from the page's JSON-LD is a monthly eurozone
    price and was read as yearly, giving $1.34 per month (see the entry of 8 September 2026).
  - SEO tools, July and August 2026: Surfer's "Save €120" was read as the price of the Discovery
    plan, which costs 49 EUR per month. That gave $137.02 and $137.82 per month.
- **What changed.** The seven rows stay in `observations/` as a record, with their raw text and
  values untouched. Their `status` is now `under_review`, their `flags` read `ingetrokken_meetfout`
  (withdrawn as a misread) and the cause is added to `reason`. The six `validation.json` files were
  updated by hand to match and carry a `handmatig_bijgewerkt` field that says so. The averages were
  recomputed over the remaining observed rows with the same formula as before, and checked again
  independently for `data/` and `data-nl/`. All amounts are USD per month:

| Category | Month | Published (average / median / providers) | Corrected |
|---|---|---|---|
| Password managers | 2026-08 | 7.08 / 3.99 / 6 | withheld: 4 of 9 providers verified, below the 60 percent floor |
| Password managers | 2026-09 | 4.18 / 3.23 / 8 | 3.12 / 2.99 / 7 |
| Password managers | 2026-10 | 4.06 / 2.99 / 7 | 2.86 / 2.74 / 6 |
| Website builders | 2026-08 | 14.51 / 13.78 / 13 | 15.61 / 14.39 / 12 |
| SEO tools | 2026-07 | 68.35 / 50.00 / 13 | 62.63 / 44.50 / 12 |
| SEO tools | 2026-08 | 68.61 / 50.00 / 13 | 62.84 / 44.50 / 12 |

- The cheapest price in each month is unchanged. The Dutch mirror `data-nl/wachtwoordmanagers/`
  follows: August withheld, September 2.68 EUR (median 2.57), October 2.55 EUR (median 2.44). The
  monthly history in the feeds of passwordshortlist.com, wachtwoordkiezer.nl, websiteshortlist.com
  and seoshortlist.com carries the same corrected figures, and so do the `price-index-current.json`
  copies here.
- **`n_under_review` in these six months** also counts the withdrawn rows. For them it means
  "withdrawn after review", not "waiting for a check".
- **Two price-change claims withdrawn in the category files.** The entry of 8 September 2026
  announced both withdrawals, but until today the events still stood in `events`. They now sit in
  the `ingetrokken` list of `data/antivirus/change-events.json` (Norton, 2026-09) and
  `data/website-builders/change-events.json` (Squarespace, 2026-09), with the documented cause in
  `reden`. Both September measurements themselves stand.
- **Corrections to earlier entries in this file.**
  - 8 September 2026, "What is NOT affected": "The monthly aggregates are unchanged" was not true for
    website builders in August 2026, which contained the misread Squarespace row. Corrected above.
  - 8 September 2026: the Squarespace event is in the `ingetrokken` list of
    `data/website-builders/change-events.json` only from today.
  - 1 August 2026 (later the same day): "Surfer (EUR 120.00 in both months)" was the discount
    amount, not the price. Dropping that event was right, but no price was measured at all.
  - The withdrawal reasons for LastPass 2026-09 (`password-managers`) and Surfer 2026-08 (`seo`) in
    `change-events.json` stated the misread as fact ("LastPass did go up", "the price in EUR stayed
    120"). Both are corrected. The old text is kept in a field ending in `_oud`, with
    `gecorrigeerd_op`.
- **Two July 2026 corrections reach `monthly-index.csv` only now.** The README has described both
  since 2 August 2026, but the file still carried the old rows. Web hosting July 2026 now reads 9.11
  (median 3.30) over 9 providers, was 8.32 (3.15) over 10. The cloud backup July 2026 row is removed,
  because that aggregate is withheld. The Dutch hosting mirror follows: 7.97 EUR, was 7.28.
- **Still under review.** These readings in published rows are known or suspected to be wrong and
  are not corrected yet. They are listed so that nobody reads these series as fully clean:
  - Screaming Frog (SEO tools) looks misread in every month, by tier or currency. The +5.03 percent
    event for 2026-08 (EUR 199 to EUR 209 per year, listed as real in the entry of 1 August 2026) is
    part of this review. Do not cite it until it is resolved.
  - Shopify (website builders): the "€1/month for 3 months" offer is the configured amount, while
    the validator treats such a figure as a promotional price. This touches every month and the
    cheapest price of August 2026 (1.15).
  - Split decimals: Jimdo 12.20 read as 12, Wix "$ 17 .77" read as 17 (and probably not a USD
    price), Semrush 117.33 and €112.52 read as 117 and 112. Each moves an average by about 0.1 at
    most.
  - `data/us/` 2026-08 to 2026-11: Surfer carries `intro: 120`, the same "Saving $120" amount.
  - Surfer from September 2026 is read from the page as served in the Netherlands (49 EUR) and
    converted to USD, while the US page shows 49 USD. That is a method question, not a misread.

## 2026-10-23: travel eSIMs are measured over a fixed set of six providers (method `esim-v3-2026-11`)

- **Why.** The travel eSIM aggregate was withheld for September and October 2026. Both runs read
  the 5 GB / 30-day reference plan for 5 of the 15 listed providers, and a citable average needs at
  least 60 percent of the tracked set. The other ten either sell no such plan or show it only after
  a click, which a reader that does not interact with the page cannot see. Keeping them on the list
  would withhold every month for a reason that has nothing to do with prices.
- **What changes.** From the November 2026 run the category is measured over a fixed set: aloSIM,
  BNESIM, Jetpac, Nomad, Roamless and Saily. The first five were read in both September and October.
  Jetpac joins from November: its product page had moved and was found again on 23 October 2026, and
  our separate price check has read the reference plan there since early October. Observations from
  this run carry `scraper_version` `prijsmeter-1.0.0/esim-v3-2026-11`. The reference unit itself is
  unchanged: 5 GB, 30 days, Europe, and price per GB is the plan price divided by 5.
- **Not in the measured set, and why.** These providers stay in the comparison on esimshortlist.com;
  they are only left out of the measured average.
  - Airalo and GigSky: the reference plan appears only after selecting a tab. The September and
    October runs found no price for it, also after rendering the page.
  - Instabridge and Flexiroam: the regional page carries no bundle price, also after rendering.
  - Ubigi: sells 5 GB for Europe only with 15 days of validity or as a monthly subscription, not as
    a 30-day plan.
  - Holafly: unlimited data per day, so there is no price per GB.
  - Firsty: a free service with a daily speed cap, not a paid plan.
  - Yesim: its robots.txt disallows the page, so it is not read.
  - Maya Mobile: the site refused automated requests on 1 September 2026, and the later runs found
    no price for the reference plan.
- **What this means for the figures.** In a measured eSIM row, `providers_tracked` counts the
  providers observed within this set and `n_missing` the set members that could not be read.
  Providers outside the set are not counted as missing. An average from November 2026 onward covers
  a different population than the June 2026 curated baseline of 11 providers. **Do not read a
  difference between them as a price movement.**
- **Coverage gates.** The floor is unchanged: at least 60 percent of the tracked set must be
  verified. The check against the running median now compares only months measured under the same
  method version, because coverage under a different unit or a different provider list says nothing
  about this one. The first month under `esim-v3-2026-11` therefore has no earlier month to compare
  with, and only the floor applies. The rule holds for every category, but so far only travel eSIMs
  have months under more than one method version.
- **Back into the set.** A provider returns to the measured set once its reference plan can be read
  from its own page without interaction. That change will be recorded here.
- **Two pipeline faults fixed on the way.** The promotion step could not fill the per-GB columns of
  `data/esim/monthly-index.csv` and refused every eSIM month, which is why no measured eSIM row has
  appeared in that file so far. The export step would also have written a measured eSIM month with
  empty price columns. Promotion now derives the per-GB figures from the measured reference-plan
  prices, and the export carries them over.
  August 2026 stays without a measured row: it was measured with the earlier method (the lowest paid
  plan rather than the reference plan), and dividing those amounts by five would give a figure in
  the wrong unit.

## 2026-10-20: recruitment software removed

- **The category is discontinued.** `data/recruitment-software/` had no comparison site behind it and was last
  verified on 8 July 2026, so its figures were more than three months old. A dataset that is republished
  monthly should not carry a category that is not. The index now covers ten categories plus the Dutch mirror.
- **Nothing is lost.** The last published files remain in the git history of this repository (up to commit
  88e8db5) and in earlier Kaggle and Zenodo versions.
- **Also changed.** The Zenodo metadata names the publisher, Orai Media, as creator.

## 2026-09-09: a withdrawn claim is now actually removed, not just blocked

- **The Squarespace event was still published.** The publication gate added on 2026-09-08 stopped
  the claim from being made *again*, but the merge that writes `data/wire-events.json` only ever
  added and overwrote entries; it never removed one. So
  `website-builders|squarespace|basic|2026-09` (`$1.34 -> $19`, +1317.9%) remained in the
  published file for another day. A dataset other people cite must not leave a retracted claim
  standing.
- **What changed.** `scripts/price-wire.mjs` now withdraws an already published event when the
  gate rejects it on a later run. The gate's reason for this one is more precise than "implausible
  jump": `muntwissel` — the August reading was in EUR and the September reading in USD, and two
  readings of the same plan in different currencies are two readings, not a price movement.
- **Where the record lives.** Every withdrawal is appended to `data/ingetrokken-events.json` with
  the original event, the date, and the reason, so a reader who meets the old claim elsewhere can
  find out why it was pulled. Nothing is deleted silently.
- **Guardrail on the guardrail.** The withdrawal matches on `niche|provider|month` because the
  gate's records carry no plan id. That prefix was verified to be unambiguous across all 358
  provider-month combinations in the dataset (none has more than one plan), and the code still
  refuses to act unless exactly one event matches. Ambiguity leaves the event in place and logs it.
- **Also corrected in this commit.** Eighteen fields across the September observations read the
  literal string `undefined` where the review date and reviewer belong (for example *"beoordeeld op
  undefined door undefined"*). They now carry the real date and source. One `undefined` remains in
  `data/learning-platforms/beoordelingen.json` and is deliberate: it quotes what the archived
  Udacity page literally rendered, as evidence of what could not be verified from that snapshot.

## 2026-09-08: two price-change events withdrawn; a change of reading is not a change of price

- **`website-builders|squarespace|basic|2026-09` is WITHDRAWN.** It claimed *"squarespace raised
  the price of its basic plan from $1.34 to $19 per month (+1317.9%)"*. Squarespace did not touch
  its price. The August reading took `EUR 14` from the page's JSON-LD, which is a **monthly** price
  from the eurozone market, and the vendor config says the page quotes **yearly**, so that amount
  was divided by twelve a second time: $1.34 per month. The September reading takes `USD 228` per
  year for the same plan (`Basic - Annually`), which is $19.00 per month and matches the
  `expected_renewal` already recorded for that vendor row. The difference is entirely in our
  reading. **Do not cite that figure.** The event is kept, with the reason, in
  `data/INGETROKKEN-2026-09-08-squarespace.json` and in the `ingetrokken` list of
  `data/website-builders/change-events.json`; it has been removed from `data/wire-events.json` and
  `data/change-ledger.json`.
- **`antivirus / norton / 2026-09` is WITHDRAWN** for the same class of defect. It reported
  10 → 2.50 USD per month, that is -50.01 percent in the vendor's own currency next to -75 percent
  in USD, two numbers that are not about the same thing. The anchor amount was 59.99, the
  **struck-through** list price shown next to the actual 29.99 for the first year, and the
  comparison base did not come from August at all but from July and from a different product
  (Norton 360 Deluxe at 119.99 per year). The measurement itself is right: the page reads
  *"50% OFF* $59.99 $29.99 first yr. It works out as $2.50 /month"*.
- **What is NOT affected.** Both September measurements stand: Squarespace Basic is $19.00 per
  month and Norton AntiVirus Plus is $2.50 per month, and both were reviewed and approved on their
  own merits. What is withdrawn is only the derived claim that the vendor *changed* its price. The
  monthly aggregates are unchanged.
- **Enforcement (`scripts/prijsmeter/publicatiepoort.mjs`).** Two rules now stand between a
  measurement and a published price-change claim, and both writers of claims pass through them
  (`price-wire.mjs` for `wire-events.json` and `change-ledger.json`, `promote.mjs` for the
  per-category `change-events.json`):
  1. **No list price with a period, no event.** Both months must name the same currency, both must
     yield a readable amount in that currency, both must state a period of `month` or `year` and the
     same one, and both must carry a usable exchange rate. A currency that changes between two
     measurements of the same plan is a change of reading, not a movement of price; that is exactly
     what happened here, and it was previously the reason the currency check was *skipped*.
  2. **A jump of 50 percent or more is undetermined, not a fact.** The largest movement this index
     has ever confirmed as real is +33.4 percent (ExpressVPN). Everything it has ever seen above 50
     percent was an artefact of its own reading. Such a case is reported for a human to read back
     rather than published. The validator's own `suspect_jump` flag sits at 40 percent: measuring is
     allowed there, asserting is not.
  The gate has its own test (`node scripts/prijsmeter/publicatiepoort.mjs --zelftoets`), which runs
  it against both withdrawn events (must be refused) and against the four events that are real
  (must stay).

## 2026-08-02 (later the same day): price changes are stated in the vendor's own currency

- **16 of the 19 published price-change events have been WITHDRAWN.** They were not price changes.
  Whether a price had changed was decided on the USD figure, and 40 percent of the amounts in this
  index are not quoted in USD, so that figure moved with the exchange rate every month. The withdrawn
  events reported "changes" of 0.1 to 0.9 percent for vendors whose own price card was untouched:
  pCloud, Dropbox, iCloud, MEGA and Tresorit (cloud backup), DreamHost and SiteGround (web hosting),
  Sitebulb, SE Ranking, Surfer, Peec AI and Ahrefs (SEO tools), CyberGhost, NordVPN, Mozilla VPN and
  Mullvad (VPN). **Any of those figures published or quoted before this date should not be cited.**
- They are not deleted. Each sits in an `ingetrokken` list in its category's `change-events.json`
  with the reason and the amount that did not move, so the record of what was published and taken
  back stays intact.
- **The three real events have been recomputed in the vendor's own currency** and were each
  overstated by roughly half a percentage point: Screaming Frog 5.7 to 5.03 percent, Surfshark 9.2 to
  8.73, ExpressVPN 33.9 to 33.44. The citation lines changed with them. Screaming Frog's used to read
  "$18.93 to $20 per month"; the vendor charges €199 and €209 per year, and that is what it now says.
- New fields in the event files: `currency`, `old_own`, `new_own`, `delta_pct_own` and
  `delta_pct_usd`. `data/wire-events.json` also carries `lijstprijs` (the amount and term as the
  vendor lists them) and `fx_naar_usd` (the rate used per month), so the USD figures can be checked
  rather than trusted.
- **The `reason` column of every observation now records the basis of the comparison**, for example
  `vergeleken in EUR: 87.2 -> 87.2 per maand; de dollarwaarde ging wel 99.56 -> 100.15 en dat is
  wisselkoers, geen prijs`. Where the vendor's own currency could not be established for both months,
  the row says so and falls back to USD, rather than leaving that difference invisible.
- **Peec AI is withdrawn from `data/seo/history-archive.csv`** for the same root cause. The
  calibration gate compared the archived amount in the page's currency against a measurement in USD:
  EUR 89 against USD 80.40 looked like 11 percent, while EUR 89 against a measured EUR 70 is 27
  percent, outside the tolerance. Its three rows stay in the file with `withdrawn` in the new `status`
  column and the reason, so the contradiction they document remains visible. Archive coverage for SEO
  tools is therefore 3 of 15 vendors, 20 percent, not 4 of 15.
- **Enforcement.** A gate (`geld-poort`) recomputes every published percentage from the raw
  observations in the vendor's own currency, recomputes the archive calibration, and refuses any
  comparison where the currency, the period or the exchange-rate date is not established: the answer
  is then "undetermined" rather than a number. It runs before publication and weekly. Exchange rates
  come from the European Central Bank and are stored per date, because converting a 2019 euro price
  at a 2026 rate is a second error on top of the first.

## 2026-08-02 (evening): every published month re-checked against the current rules

- **The cloud backup aggregate for JULY 2026 is withdrawn.** It contained the same three readings
  that caused August to be withheld on 1 August: pCloud's one-off lifetime payment, MEGA's
  excess-storage charge per TB, and Filen's fragment of page furniture. They had been there all
  along. **Any cloud backup average for July 2026 published before this date should not be cited.**
  Cloud backup now has no published measured aggregate; the June row is a hand-compiled baseline.
- **The web hosting aggregate for JULY 2026 is corrected, not withdrawn.** Removing the Hetzner
  reading left enough coverage to publish. Average $8.32 to $9.11, median $3.15 to $3.30, providers
  10 to 9; the cheapest entry price is unchanged. Replace any figure taken from the old row.
- **Root cause, and the reason this went unnoticed for four weeks.** Validation had the month
  hard-coded to today. A rule added on 1 August therefore applied only from 1 August onward and could
  not look at what was already published. Validation and promotion now take the month as an argument,
  and a new check (`herkeuring`) re-applies the current rules to every published aggregate, failing
  if any contains a reading that would be rejected today. It runs before publication and weekly. The
  rules themselves moved into the shared config, so the validator and the check cannot drift apart.
- **A second defect found while fixing this.** Promotion wrote its own field names into a file that
  uses different column headers, which produced a row of empty values rather than an error. Measured
  by trying it: the July web hosting row came out as `,,2026-07,,,,,,,2,2`. It now translates to the
  file's own schema and refuses to write at all when a numeric column cannot be filled.
- **Hetzner is a gap, not a correction.** Its plan prices are absent from its pricing page even after
  rendering the page in a real browser; the only amounts present are the per-GB overage, a per-domain
  fee and a storage add-on. It stays in the tracked set and is reported as a gap. Inventing a
  plausible number is the failure this index exists to avoid.

## 2026-08-02: web hosting, August aggregate withheld

- One of the thirteen readings that month was not a plan price: Hetzner returned €1.09, which its
  page describes as the charge per GB per month for storage above the plan allowance. Same class of
  error as the three cloud backup readings withdrawn on 1 August; the rule that catches it had never
  been re-applied to this category. Removing it left coverage below the floor required to publish a
  citable average, so the August aggregate is withheld. The raw observations, including the rejected
  row and its reason, remain published. July is unaffected.

## 2026-08-02: archive-based price history for SEO tools, published as a separate series

- **New file: `data/seo/history-archive.csv`.** Thirteen rows covering the calendar years 2019 to
  2026 for four SEO vendors (Frase, Peec AI, Semrush, Serpstat), reconstructed from the Internet
  Archive. Every row carries a public `web.archive.org` link to a snapshot it rests on, so any figure
  in it can be re-checked by anyone without our cooperation.
- **It is a separate series and must not be merged with `monthly-index.csv`.** Different method,
  different reliability. The monthly index reads live vendor pages with a versioned scraper; this
  file reads whatever the archive happened to save. A difference between the two is not a price
  movement.
- **Coverage is 4 of the 15 tracked SEO vendors, which is 27 percent**, and the README states that as
  a number rather than as an impression. The other eleven were dropped by a calibration gate: the
  harvester is asked to reproduce each vendor's known current price from that vendor's most recent
  readable archived snapshot, within 25 percent, and a vendor whose own current price it cannot
  reproduce does not get to supply its historical prices. The whole vendor is dropped, not just the
  failing snapshot. Re-checked on 2 August 2026 the eleven split into six that read a wrong amount,
  three where no snapshot yielded any amount, two whose own current measurement is under review, and
  one with no archived snapshots at all.
- **Two contradictory rows are published on purpose and flagged, not removed.** For 2025 Peec AI
  appears both at USD 29 and at EUR 89, and no exchange rate reconciles those, so both rows carry a
  `TEGENSPRAAK` (contradiction) label in `confidence` instead of one being quietly chosen.
- Two measured limits of the calibration gate are documented in the README as well: the comparison is
  made in the archived page's own currency against a current measurement in USD, which is how Peec AI
  passed at a nominal 11 percent where the converted gap is 27 percent; and which snapshot counts as
  the most recent readable one varies by the day, which puts Frase at the edge of the tolerance on a
  re-check even though the snapshot it was calibrated on matches the measured price exactly.

## 2026-08-01 (later the same day): event feed REBUILT on measurement, plus two README corrections

- **The event feed is back, rebuilt on the basis promised in the withdrawal note above.** An event
  is now generated only from `data/<category>/observations/`, and only when all of the following
  hold: both months are measured for that category, the months are consecutive, the record is for
  the *same* `provider_slug` **and** `plan_id`, and both observations have an `observed_*` status.
  A basket change can therefore no longer become an event, because a different plan simply does not
  join. Each event carries both run IDs and the vendor source URL.
- **Currency gate added.** A vendor that prices in euros and left its euro figure untouched has not
  changed its price, even though the USD value moves with the exchange rate. Events are now dropped
  when the amount in the original currency is unchanged. This removed two of five candidates for
  August: SE Ranking (EUR 87.20 in both months) and Surfer (EUR 120.00 in both months), where the
  only thing that moved was the rate, from 1.1418 to 1.1485.
- Three events survived for August 2026, each verifiable on the vendor's own pricing page for the
  same plan: Screaming Frog SEO Spider (EUR 199 to EUR 209 per year), Surfshark Starter (EUR 2.29 to
  EUR 2.49 per month) and ExpressVPN Advanced (EUR 2.99 to EUR 3.99 per month).
- **README correction 1.** The README described web hosting, VPN services and cloud backup as the
  measured categories. Seven categories are measured and pass the validation gate: those three plus
  SEO tools, newsletter tools, password managers and website builders. Three further categories
  (antivirus software, learning platforms, travel eSIMs) are measured but have their aggregate
  withheld because too few providers were verified. A status table has been added, and
  `scripts/price-index-statuscheck.mjs` now fails if that table drifts from the validation files.
- **README correction 2.** The README stated that measured categories use an extended, more
  transparent schema in `monthly-index.csv` (`n_observed`, `n_missing`, `n_under_review` and
  renewal columns). No category used that schema; the column headers were and are the simple set.
  The claim has been removed, and the differing meaning of `providers_tracked` between curated and
  measured months is now documented explicitly, because that column silently changes definition.
- **Antivirus comparability note.** Until 21 July 2026 this category tracked each vendor's premium
  suite; it was then corrected to the entry-level plan to match the measurand (lowest paid
  individual plan). July and August therefore describe different products and must not be compared.
  Comparable antivirus series begin with the September 2026 run.

## 2026-08-01: price-change event feed WITHDRAWN

- **`data/wire-events.json` and `data/change-ledger.json` have been emptied and are withdrawn.**
  Any price-change figure published in those two files before this date should not be cited.
  Full explanation in `data/WITHDRAWN-price-change-events.md`.
- Reason: the generator did not measure vendors. It compared this project's own published index
  between two months, read from our own site endpoints, so a correction to our own data was
  recorded and quoted as a price change by the vendor. For the same plan in the same two months,
  the independent measurements are flat where the feed claimed moves of -73% (Ahrefs), +98.5%
  (SE Ranking), +50% (WP Engine) and -45.6% (Hetzner).
- A second defect compounded it: in six of the ten categories the comparison month had never been
  measured, so the delta compared a hand-compiled estimate against a measured value. That is a
  change of method, not of price.
- **The monthly snapshots are unaffected and remain valid.** `monthly-index.csv`,
  `price-index-current.json` and `providers-current.csv` are unchanged. They are documented as
  compiled from public vendor pricing pages, with four categories additionally verified by direct
  measurement; this withdrawal concerns only the derived claim that a vendor *changed* its price.
- The feed returns only when an event is generated from `data/<category>/observations/` for the
  same `provider_slug` and the same `plan_id` in both months, carrying both source URLs.

## 2026-08 (snapshot taken 2026-08-01)

- Monthly snapshot for all categories. Ten categories were measured directly this month
  (median of three runs per vendor): hosting, VPN, backup, SEO, password managers, website
  builders, newsletter tools, eSIM, learning platforms and antivirus. Six of those are measured
  here for the first time, so they have no comparable prior month.
- Out-of-band and disputed readings were held back by the validation gate rather than published
  (for example Mangools $519.58 and Keeper $0.36, both flagged and excluded).

## 2026-07-08 (later the same day): recruitment software + Dutch mirror

- Added an eleventh category: **recruitment software (ATS)**, maintained directly in this repository. July 2026 baseline: $109.54 average / $87 median / $15 cheapest entry price across 8 vendors with public USD pricing (Manatal, Jobsoid, JazzHR, Crelate, CATS, VivaHR, Breezy HR, Workable). Extra columns record pricing basis (flat vs per user) and billing (monthly vs annual). Vendors without public USD pricing are excluded by methodology.
- Added a **Dutch mirror** (`data-nl/`, EUR): VPN-diensten (15), webhosting (13), leerplatformen (11), wachtwoordmanagers (9) and nieuwsbrieftools (10), sourced from the Dutch Kies sites, history back to June 2026.

## 2026-07-08: dataset expanded from four to ten categories

- Added six categories, each with full history back to June 2026: antivirus software, newsletter tools, password managers, VPN services, learning platforms and travel eSIMs.
- Baseline entry prices for the new categories (average / median / cheapest, USD per month, July 2026):
  - Antivirus software: $4.44 / $4.17 / $2.42 (18 providers)
  - Newsletter tools: $17.41 / $15.00 / $9.00 (11 providers)
  - Password managers: $2.58 / $1.99 / $0.83 (9 providers)
  - VPN services: $3.55 / $2.99 / $1.99 (15 providers)
  - Learning platforms: $38.22 / $19.00 / $7.99 (11 providers)
  - Travel eSIMs (USD per GB, 5 GB reference plan): $3.83 / $3.80 / $1.80 (11 providers)
- The travel eSIM category uses price per gigabyte instead of a monthly plan price; its `monthly-index.csv` carries per-GB columns.
- Total: 138 providers tracked across ten categories.
- Current payloads (`price-index-current.json`) now mirror the live endpoints directly, so their `updated` field reflects the latest live verification date.

## 2026-07 (snapshot taken 2026-07-02)

- Added the July 2026 snapshot for all four categories: cloud backup, web hosting, SEO tools and website builders.
- 63 providers tracked in total: 17 cloud backup, 13 web hosting, 15 SEO tools, 18 website builders.
- No entry-price changes versus June 2026: average, median and cheapest entry price unchanged in all four categories (backup avg $8.25, hosting avg $7.19, SEO tools avg $65.69, website builders avg $13.13).

## 2026-06 (snapshot taken 2026-06-16)

- First public snapshot and start of the index.
- Baseline entry prices per category (average / median / cheapest, USD per month):
  - Cloud backup: $8.25 / $8.99 / $4.17 (17 providers)
  - Web hosting: $7.19 / $2.99 / $1.00 (13 providers)
  - SEO tools: $65.69 / $52.00 / $2.25 (15 providers)
  - Website builders: $13.13 / $12.40 / $1.58 (18 providers)
- Repository structure established: per category a `monthly-index.csv`, `providers-current.csv` and `price-index-current.json`, published under CC BY 4.0.
