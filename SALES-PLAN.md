# LD Air Cargo Solutions: sales and conversion review

Source: `index.html` in this repo, which serves www.ld-aircargo.com through CNAME. I couldn't reach the live domain from the review environment, so this review covers the code only.

## 1. What the site sells today

- **Offer:** a neutral B2B air-export desk for freight forwarders, based at Oradea Airport (OMR). It covers flight options and rates, booking follow-up, documents, AOG and urgent shipments, charters, and road feeder service (RFS) to 10 gateways (OTP, BUD, VIE, LNZ, MUC, FRA, AMS, LHR, LGW, LIS).
- **Strongest angle:** "Your customer relationship stays yours," backed by white-label support and customer protection. Forwarders care most about this, so lead with it.
- **Conversion path:** a single RFQ form. It doesn't submit anywhere. It builds a `mailto:` email to office@ld-aircargo.com.
- **Languages:** EN, DE, RO, switched client-side on one page.

## 2. What is costing you RFQs (by impact)

| # | Problem | Why it hurts | Fix |
|---|---------|--------------|-----|
| 1 | **The RFQ form only opens an email client** ("Prepare RFQ email"). | Many office PCs have no mail client configured, and web-mail users get a dead click. Every extra step loses leads, and you never learn who dropped off. | Post the form to a real endpoint, for example Formspree, Basin, or a Netlify/Vercel function, so it lands straight in the inbox. Keep "Copy text" as a fallback. Send an instant auto-reply: "Received. Rates within X working hours." |
| 2 | **"GSSA" with no airline named.** | Buyers expect a GSSA to represent specific carriers. With none listed, the claim reads as vague or overstated. | Either name the carriers or interline partners you can sell (even "via partners"), or reword it as "Air cargo sales agent / export desk." Don't leave it ambiguous. |
| 3 | **No proof.** The page shows no IATA/CASS number, DGR certification, regulated-agent status, insurance, client logos, testimonials, case studies, or shipment count. | Forwarders won't hand over a customer's cargo to an unknown desk without proof. The only stats are "2 modes" and "3 languages," which are filler. | Replace those stats with concrete numbers: response time, shipments handled, years of ops experience, destinations served. Add certifications you actually hold (DGR Cat. 6, etc.), 2–3 anonymised case studies ("AOG part OMR→LIS in 19 h"), and a forwarder quote. |
| 4 | **No quote-speed promise.** | Speed is what sells for urgent and AOG work. | Put "Rates within 2 working hours · AOG 24/7: +40 745 909 199" in the hero and next to the form. |
| 5 | **No WhatsApp, click-to-call, or LinkedIn link.** | Romanian, German, and Austrian forwarders often work over WhatsApp for urgent cargo. | Add `wa.me/40745909199`, `tel:` links, and a LinkedIn company page link. Add a sticky "Urgent? Call / WhatsApp" button on mobile. |
| 6 | **One page with JS language switching. No hreflang, OG tags, or structured data.** | Google only indexes the EN text, so DE and RO searches ("Luftfracht Rumänien Spedition", "transport aerian marfă Oradea") can't find you. Links shared on LinkedIn and WhatsApp show no preview card. | Publish `/de/` and `/ro/` static pages with `hreflang`. Add `og:title`, `og:description`, and `og:image` (use the apron sunset image). Add `LocalBusiness` / `Organization` JSON-LD. |
| 7 | **No analytics.** | You can't tell which lanes, languages, or campaigns produce RFQs. | Add Plausible or GA4 and track the RFQ submit as a conversion event. |
| 8 | **The capability cards lean on "subject to availability" wording.** | The hedging is legally sensible, but it repeats on almost every card and dilutes the pitch. | State it once near the form or in the footer. Make the cards about outcomes. |

## 3. Who to sell to (ICP)

1. **Forwarders in Western Romania** (Oradea, Arad, Timișoara, Cluj) without their own air desk. They currently send everything to OTP brokers. Pitch: "Your local air desk, 0 km away."
2. **German and Austrian forwarders with Romanian export customers** (automotive Tier-1 and Tier-2 suppliers around Timișoara and Arad, electronics, machinery). Pitch: German-speaking, neutral, one desk for RO pickup plus RFS to MUC, FRA, VIE, or LNZ.
3. **Hungarian forwarders (BUD) and AOG / aerospace logistics providers** that need fast cross-border trucking to the airport.
4. **Airlines and GSSAs without Romanian sales coverage.** This is the real GSSA play: sign one carrier and the "GSSA" claim becomes true.

## 4. Outreach kit (ready to send)

**Cold email: DE forwarder**

> Betreff: Luftfracht-Export ab Rumänien – neutraler Desk in Oradea
>
> Guten Tag {Name},
>
> holen Sie Luftfracht für Ihre Kunden in Rumänien ab? Wir sind ein neutraler Cargo-Desk am Flughafen Oradea: Raten, Buchung, Dokumente und RFS nach MUC/FRA/VIE/BUD – alles im Hintergrund, Ihre Kunden bleiben Ihre Kunden.
>
> Senden Sie uns Ihre nächste Anfrage zum Vergleich – Angebot innerhalb von 2 Stunden.
>
> Leonard Tirban · +43 660 2341183 · office@ld-aircargo.com

**Cold email: EN forwarder**

> Subject: Air export ex Romania – a neutral desk next to your shipper
>
> Hi {Name}, when a customer of yours ships air cargo out of Western Romania, we can handle rates, booking, docs and the truck to OTP/BUD/VIE behind the scenes. We never approach your customer. Send the next RFQ for a benchmark; we reply within 2 working hours.

**LinkedIn connect note (under 300 characters)**

> Hi {Name} – I run an air-export desk at Oradea Airport supporting forwarders with RO pickups, RFS to VIE/MUC/BUD and charters, strictly white-label. Happy to be on your RFQ list for Romania.

**Follow-up cadence:** day 0 email, day 3 LinkedIn, day 7 short bump with a lane example, day 14 call. Stop after four touches.

## 5. 30-day plan

| Week | Actions |
|------|---------|
| 1 | Real form backend and auto-reply, WhatsApp and click-to-call, a quote-speed promise in the hero, OG tags, and analytics. |
| 2 | Proof: certifications, 3 case studies, real stats. Settle the GSSA wording. |
| 3 | Build a list of 150 forwarders (RO West, DE/AT with RO lanes, HU) and start the email + LinkedIn sequence. |
| 4 | Publish `/de/` and `/ro/` pages with hreflang. Approach 2–3 airlines or GSSAs about Romanian sales representation. |

**KPIs:** RFQs per week, time from RFQ to quote, RFQ-to-booking rate, and the number of forwarders that have you on their request list.
