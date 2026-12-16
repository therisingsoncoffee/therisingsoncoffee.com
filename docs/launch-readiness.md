# Rising Son Coffee — Launch Readiness

Last structured: 2026-12-04

## GREEN — completed / proven
- Custom-domain HTTPS enabled in GitHub Pages by owner on 2026-09-22; independently reverified 2026-09-27: HTTPS apex, `/founding40/`, `/robots.txt` and `/sitemap.xml` returned `200`; HTTP apex and HTTPS `www` resolved to the HTTPS apex with valid certificate verification.
- Public GitHub repository and GitHub Pages deployment pipeline
- Custom domain committed via CNAME
- Four GitHub Pages apex A records entered in Porkbun
- www CNAME changed to therisingsoncoffee.github.io
- Responsive launch landing page
- Founding 40 interest form code and thank-you page
- Privacy and terms launch pages
- Sitemap, robots.txt and custom 404
- Founding 40 first-customer operating playbook, reservation funnel, campaign guardrails and tracking fields
- Permanent hosted mailbox purchased
- hello@therisingsoncoffee.com mailbox created
- Incoming IMAP tested successfully
- Outgoing SMTP tested successfully
- External send-and-reply path tested successfully
- Live sender-address test delivered to Gmail from hello@therisingsoncoffee.com (2026-09-20)
- Gmail authentication results passed SPF, DKIM (selector `default`) and DMARC for the live sender test (2026-09-20)
- Public SPF and DMARC TXT records resolved through Google Public DNS (2026-09-20)
- Webmail sender identity set to `Rising Son Coffee` with a minimal brand signature (2026-09-20)
- Founding 40 FormSubmit activation completed and a labeled test submission delivered to hello@therisingsoncoffee.com (2026-09-20)
- HTTP apex serves from GitHub Pages and HTTP www redirects to apex (verified 2026-09-20)
- Keyboard-accessible Founding 40 choices and visible focus states
- Explicit signup privacy disclosure linked beside the form
- Checkout integration safety gate prepared and reverified 2026-09-27: `checkout-config.js` has `enabled: false` and an empty payment link; the public checkout remains disabled
- Supplier outreach evidence tracker prepared
- Initial no-spend supplier inquiries sent from hello@therisingsoncoffee.com to Liberty Beans Coffee and La Vela Coffee Roasters (2026-09-20)
- Expanded private-label/direct-fulfillment inquiries sent from hello@therisingsoncoffee.com to 11 suppliers on 2026-09-23: Liberty Beans, La Vela, Koffee Kult, Temecula Coffee Roasters, CoffeeAM, Luna Gourmet, Roastify, Brandywine Coffee Roasters, Eldorado Coffee, Capital City Roasters and Ghost Roast
- Written FDACS classification request sent from hello@therisingsoncoffee.com to the official Division of Food Safety address on 2026-09-23 for the exact supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped model; FDACS acknowledged it and requested county/ZIP, but no classification has been issued
- Launch assortment defined conceptually as Original + Decaf; whole bean/ground are variants subject to supplier capability/economics
- Value-first product economics framework established, including delivered $/oz and contribution analysis; shipping-allocation contribution formulas were corrected and independently documented on 2026-09-24
- Drive supplier/economics tracker reconciled through 2026-10-07: contacted statuses corrected; Old Chicago and Matchbox Coffee added as public-screen contingencies; Roastify added as a contacted public-capability/economics screen; Supliful, Legacy Farms, Black Ink Coffee and Joe's Garage Coffee added as research-stage screens; Capital City added as a contacted but unresolved program screen; and JavaMania Partner Connect added as a research-stage public-capability/economics screen. JavaMania publicly advertises no recurring/setup fee, custom-label blind fulfillment, one-business-day handling and a 50%-of-retail coffee-cost rule; its illustrative $9.50 coffee plus public average shipping screens at $16.20 for one bag, $28.80 for two and $38.30 for three before omitted costs. Capital City's public no-MOQ dropship terms conflict with its typical approximately 400-bag launch model. Black Ink's standard program requires a 25-bag monthly billed minimum, $150 onboarding, a one-year commitment, customer-supplied pre-labeled bags and separate postage/add-ons. Joe's Garage publicly identifies its Kent, Washington facility, claims FDA registration/approval and displays SQF/AIB and other certification marks, but no current certificates, scope/expiration evidence or complete commercial quote has been retained. These public figures and claims are not Rising Son quotes or verified compliance evidence. None of these suppliers is a verified primary or backup
- Subscription-ready economics framework established; no discount/savings claim until verified
- Supplier due-diligence framework expanded for direct fulfillment, variants, recurring orders, traceability and exception policies
- Order/fulfillment SOP expanded for subscription, metadata, AI/human service and professional fulfillment
- Customer/commerce data architecture defined from Founding 40 through order, fulfillment, service, reorder and subscription
- Founding 40 public messaging aligned around free reservation -> verified offer -> qualifying purchase -> activated Founding Customer
- Planned numbered tumbler documented as a pending, non-guaranteed Founding benefit and separate acquisition expense
- Founding 40 reservation campaign messaging and advertising guardrails prepared
- Dedicated /founding40/ acquisition page and /story/ brand-story page implemented
- Mobile primary navigation made persistently visible
- Homepage reservation form aligned with dedicated Founding 40 interest-level qualification (Interested / Very Interested / First Shot) (2026-09-20)
- Privacy and Terms CTAs aligned to the dedicated Founding 40 page; Terms corrected to current reservation -> verified offer -> qualifying purchase activation model (2026-09-20)
- Optional Founding 40 product-intelligence survey implemented on homepage and dedicated acquisition page; owner confirmed live mobile rendering looks good (2026-09-21)
- Reservation-intelligence decision framework documented for demand, price/size, decision drivers, acquisition, later conversion and retention analysis (2026-09-21)
- Privacy notice expanded to disclose the detailed optional market-research fields and their use in product/size/pricing/fulfillment launch decisions (2026-09-22)

## SEO and domain check — 2026-09-29
- Published sitemap cleanup: current modification dates for the legal pages; removed change frequency and priority hints that crawlers do not use.
- Corrected Organization structured data: the promotional social card is not asserted as a business logo. Home, Founding 40 and Story JSON-LD parse successfully.
- A repository scan found no broken local HTML asset or navigation paths.
- Search indexing and Search Console verification remain unproven. Do not report a search ranking or indexed-page count until measured.
- Direct browser verification on 2026-09-29 confirmed the HTTPS apex and `/founding40/` loaded successfully; HTTPS `www` and HTTP apex resolved to the HTTPS apex. The public homepage visibly retained the disabled checkout button and no-payment message. The current browser blocked direct `.txt`/`.xml` rendering, so the last independent live `200` verification for `/robots.txt` and `/sitemap.xml` remains 2026-09-27; their repository contents remain valid. Live Home and Founding 40 pages and repository canonicals use the HTTPS apex host. No DNS or mail records were changed; preserve working MX/SPF/DKIM.

## Launch infrastructure check — 2026-10-06
- Browser verification confirmed that the HTTPS apex homepage and `/founding40/` render successfully.
- HTTP apex and HTTPS `www` redirect to the HTTPS apex. The live homepage and Founding 40 canonicals point to the correct apex URLs.
- The public homepage still shows a disabled “Checkout Locked” control. Repository `checkout-config.js` remains `enabled: false` with an empty payment link.
- Direct browser access to `/robots.txt` and `/sitemap.xml` was blocked by the current browser client, so their last independent live `200` verification remains 2026-09-27. Repository copies remain valid and reference the HTTPS apex.
- `CNAME` remains `therisingsoncoffee.com`. No DNS, MX, SPF or DKIM records were changed.
- Automation capacity review on 2026-10-06 found four enabled core tasks (Launch Ops, Supplier/Product, CRM and Finance). Growth remains paused, so capacity exists and no additional task was paused or swapped.

## Launch infrastructure check — 2026-11-22
- Live browser verification confirmed that the HTTPS apex homepage and `/founding40/` render successfully.
- HTTPS `www` redirects to the HTTPS apex. The live homepage canonical is `https://therisingsoncoffee.com/`; the Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`.
- Live `/robots.txt` is public, allows crawling, disallows `/thanks.html`, and references the HTTPS-apex sitemap. Live `/sitemap.xml` is public and lists Home, Founding 40, Story, Privacy and Terms on the HTTPS apex.
- The public homepage still shows a disabled “Checkout Locked” control and “No orders or payments are being accepted.” No checkout or payment setting was changed.
- Repository `CNAME` remains `therisingsoncoffee.com`. Mail-related DNS records were not changed. The runtime could not independently repeat raw A/MX/TXT/DKIM queries during this check, so prior verified MX/SPF/DKIM evidence remains the last mail-DNS authority; do not infer new mail-record status from the successful web checks.
- Automation capacity review found four enabled core tasks: Original Trend Content, Launch Ops, Supplier/Product and Finance. The other Rising Son CRM/growth/DNS-watch tasks remain paused. No task was paused, restored or swapped because the four enabled tasks are active and nonredundant and no higher-value temporary task required a slot.
- Connected Gmail was rechecked on 2026-11-22: the FDACS query returned only the outbound classification request, selected supplier-domain searches returned no inbound messages, and no verified PPIB/insurance response was found. This does not rule out messages in the separate hosted `hello@therisingsoncoffee.com` mailbox. No email was sent.


## Launch infrastructure and regulatory check — 2026-11-30
- Live browser verification on 2026-11-30 confirmed the HTTPS apex homepage and `/founding40/` render successfully. HTTP apex and HTTPS `www` resolve to the HTTPS apex. Live `/robots.txt` is public, allows crawling, disallows `/thanks.html` and points to the apex sitemap. Live `/sitemap.xml` is public and lists Home, Founding 40, Story, Privacy and Terms.
- Repository canonicals remain the HTTPS apex URLs for Home and Founding 40. `CNAME` remains `therisingsoncoffee.com`. The public homepage continues to display a disabled “Checkout Locked” control and “No orders or payments are being accepted”; `checkout-config.js` remains `enabled: false` with an empty payment link.
- Google Public DNS returned all four GitHub Pages apex A records (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) and `www` CNAME `therisingsoncoffee.github.io`. Mail protections remain present: MX `10 fwd1.porkbun.com` and `20 fwd2.porkbun.com`; SPF `v=spf1 include:_spf.porkbun.com ~all`; selector `default` DKIM TXT present; DMARC `p=quarantine`. No DNS, MX, SPF, DKIM or DMARC record was changed.
- Written FDACS classification for the exact supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped model remains pending. General FDACS retail-food pages describe permitting for establishments that sell food directly to consumers, but they do not classify this no-home-handling model or establish its precise permit/fee. Do not budget or apply for a permit until FDACS answers the specific written request. Official references: https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Retail-Food-Establishment-Permit and https://www.fdacs.gov/Business-Services/Food-Establishments .
- Insurance review remains separated into three questions. No controlling Florida or federal authority located in the 2026-11-30 review established a universal general-liability or product-liability insurance mandate for this exact model. Florida DFS materials identify workers’ compensation as legally required for covered employers and discuss other business coverage as risk protection; SBA lists general/product liability among common coverage after legally required insurance. This is not a final legal opinion and does not resolve supplier, platform, lease or contract requirements. Prudent products/completed-operations coverage and actual comparable quotes remain open. Official references: https://www.myfloridacfo.com/division/wc/employer and https://www.sba.gov/counseling/launch-your-business/ .
- Automation capacity review found four enabled, active, nonredundant core tasks: Original Trend Content, Launch Ops, Supplier/Product and Finance. CRM, growth and prior DNS/mail watchers remain paused. No task was paused, restored or swapped because there is no idle enabled task and no higher-value temporary task requires a slot.


## Compact command center — 2026-11-30

### Verified state / substantive changes
- Supplier and Finance confirm **no verified primary, contingency 1 or contingency 2**, no supplier-issued complete Original/Decaf quote and no complete delivered-cost economics.
- White Coffee Corporation is a research-stage public-capability screen only. Its public private-label, direct-ship, Decaf and food-safety claims are not a Rising Son quote or current certificate, COI, facility-registration, final-label or blind-fulfillment proof.
- Connected Gmail showed no new supplier reply after 2026-11-28. Known CoffeeAM and Temecula replies remain in the separate hosted mailbox and must be reviewed before follow-up. No outreach, sample order, payment, agreement, product selection or volume commitment occurred.
- Infrastructure, DNS and checkout gates were reverified above. No web, DNS, payment or automation setting was changed.

### Blocking evidence
- Hosted `hello@therisingsoncoffee.com` Inbox/Sent access, duplicate reconciliation and a received-header self-test proving the delivered From identity.
- Complete SKU-specific Original/Decaf quote and terms, including product, packaging, label, setup, storage, pick/pack, integration, subscription, shipping/surcharges, payment, SLA, substitution and replacement inputs.
- Supplier legal/facility roles and licences/FDA status; food-safety/allergen controls; lot-to-customer traceability; recall procedure/contact/mock-recall result; current audit certificates with scope/expiry; products/completed-operations COI; additional-insured/indemnity; final label and written responsibility allocation.
- Written FDACS model classification and any exact permit/fee/renewal; insurer-issued comparable indications with premium, deductible/SIR, limits, exclusions, nationwide eligibility and optional recall/cyber.

### Locked owner decisions / operating gates
- Checkout stays disabled; no paid coffee orders before verified supplier economics, compliant final label, written FDACS classification and an explicit insurance decision.
- Do not select a final product/supplier, order paid samples, accept terms, form an entity, bind insurance or publish unverified product, price or shipping claims.
- Continue the supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-to-customer model; no home handling.

### Next three priorities
1. Restore authenticated hosted-mailbox visibility, prove delivered `From: hello@therisingsoncoffee.com`, and reconcile CoffeeAM/Temecula plus Inbox/Sent before outreach.
2. Obtain FDACS’s written classification for ZIP 33325/Broward and one complete supplier quote/evidence package; continue until two viable backups are documented.
3. Use verified supplier/FDACS facts to obtain comparable insurer indications and finish delivered COGS, margin, bag-size, Founding 40 tumbler and cash-to-open scenarios before pricing or insurance decisions.

## Launch infrastructure check — 2026-12-01
- Live browser verification confirmed the HTTPS apex homepage and `/founding40/` render successfully. HTTP apex and HTTPS `www` both resolve to `https://therisingsoncoffee.com/`.
- Live Home canonical is `https://therisingsoncoffee.com/`; live Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`. Live `robots.txt` allows crawling, disallows `/thanks.html` and names the HTTPS-apex sitemap. Live `sitemap.xml` lists Home, Founding 40, Story, Privacy and Terms.
- The live homepage still exposes a disabled **Checkout Locked** control and states that no orders or payments are being accepted. Repository `checkout-config.js` remains `enabled: false` with an empty payment link.
- GitHub reports Pages enabled for the public repository; repository `CNAME` and the live custom-domain routing remain consistent with the apex site. Google Public DNS returned all four GitHub Pages apex A records and the `www` CNAME `therisingsoncoffee.github.io.`.
- Mail DNS is intact: MX `10 fwd1.porkbun.com.` and `20 fwd2.porkbun.com.`; SPF `v=spf1 include:_spf.porkbun.com ~all`; selector `default` DKIM TXT present; DMARC policy `p=quarantine`. No Pages, DNS, MX, SPF, DKIM, DMARC, checkout or payment setting was changed.
- Automation capacity review found fourteen tasks: four enabled core tasks, six paused and four completed. The enabled Launch Ops, Supplier/Product, Finance and Original Trend Content tasks are active and nonredundant. No task was paused, restored, created or swapped because no idle enabled task or higher-value temporary slot need was identified.

## Compact command center — 2026-12-01

### Verified facts / changes
- **Launch gate: RED for paid orders.** Checkout remains disabled pending verified supplier economics, supplier-reviewed compliant final labels, written FDACS classification, an explicit insurance decision and owner authorization.
- **Supplier reconciliation:** JavaMania Partner Connect was added after the prior command-center refresh as a research-stage screen. Its public materials describe 12 oz/2 lb/5 lb sizes, a 50%-of-current-retail coffee-cost rule, no public catalog-order MOQ, included partner labeling, actual-carrier shipping and one-business-day handling. These are public screening claims—not a Rising Son quote, sensory approval, compliance file, COI, final-label approval or proof of legal roles. Verified primary: none; verified contingency 1: none; verified contingency 2: none.
- **Mail visibility:** targeted connected-Gmail searches after November 30 found no new FDACS, CoffeeAM/Temecula/JavaMania/private-label or insurance/PPIB message. This does not establish that the separate hosted `hello@therisingsoncoffee.com` mailbox has no new message.
- **Finance reconciliation:** no supplier-issued complete Original/Decaf quote, regulator-issued classification or insurer-issued Rising Son indication was added. Delivered COGS, margins, final bag-size economics, Founding 40 tumbler cost, cash-to-open, break-even, subscription economics and final prices remain unverified.
- **Regulatory:** Florida section 500.12 and FDACS general permit materials do not classify this exact Florida online seller with all sourcing, roasting, Rising Son packaging, storage and direct shipping performed by the supplier and no home handling. Written FDACS classification, permit status, exact fee and renewal term remain pending and unbudgeted.
- **Insurance:** no reviewed controlling Florida or federal authority establishes a universal requirement for this exact model to purchase general or product liability insurance. That limited research finding does not resolve tort exposure, supplier/platform contract requirements or prudent products/completed-operations protection; insurer-issued comparable indications remain missing.
- **Supplier compliance evidence missing:** legal manufacturer/packer/distributor and facility identity; applicable licences/FDA status; food-safety and allergen controls; lot-to-customer traceability; recall procedure/contact and mock-recall evidence; current audit certificates with scope/expiry where applicable; products/completed-operations COI; additional-insured and indemnity terms; final label and written allocation of label/recall responsibility.

### Exact blockers
1. Supported access to hosted `hello@therisingsoncoffee.com` Inbox/Sent, duplicate-thread reconciliation and a received-header self-test proving delivered From identity.
2. Written FDACS classification for Broward County / ZIP 33325 with exact permit, fee and renewal term if applicable.
3. One complete supplier-issued primary package plus two independently viable contingencies, followed by quote-level economics, final-label review and insurer-issued comparable indications.

### Owner decisions
- **No new decision required today.** Keep checkout disabled.
- Later, after evidence is complete: select supplier/products, decide insurance scope, approve final prices/Founding 40 offer and explicitly authorize commercial launch.

### Next three priorities
1. Restore hosted-mailbox visibility and reconcile FDACS, CoffeeAM, Temecula, insurance and delivery-failure threads before duplicate outreach.
2. Obtain and archive FDACS's written exact-model classification and one complete supplier quote/evidence package while continuing qualification to two backups.
3. Convert verified supplier and regulatory inputs into delivered unit economics, final-label approval, Founding 40 tumbler/cash scenarios and comparable insurance indications.

### Owner decision log
- No spend, signature, entity formation, permit application, supplier selection, insurance binding, payment activation, checkout change, DNS change or commercial promise occurred.

## Compact command center — 2026-12-02

### Verified facts / changes
- **Launch gate remains RED for paid orders.** The HTTPS apex and `/founding40/` returned `200`; HTTP apex and HTTPS `www` redirected to the HTTPS apex. Live Home and Founding 40 canonicals remain the correct HTTPS-apex URLs. Live `robots.txt` allows crawling, disallows `/thanks.html` and points to the apex sitemap; live `sitemap.xml` lists Home, Founding 40, Story, Privacy and Terms.
- **Checkout remains disabled.** The live homepage shows **Checkout Locked** and “No orders or payments are being accepted.” Repository `checkout-config.js` remains `enabled: false` with an empty payment link.
- **Pages and DNS were inspected before any edit.** Repository `CNAME` remains `therisingsoncoffee.com`; public DNS returned all four GitHub Pages apex A records and `www` CNAME `therisingsoncoffee.github.io.`. Mail records remain present: Porkbun MX 10/20, SPF `v=spf1 include:_spf.porkbun.com ~all`, selector `default` DKIM and DMARC `p=quarantine`. No Pages, DNS, MX, SPF, DKIM, DMARC, payment or checkout setting was changed.
- **Supplier/Product coordination:** Berk’s Beans is the current first held qualification priority, not a selection. Its official dropship and private-label pages present conflicting setup/minimum/deposit/label terms that require written program-specific reconciliation. Verified primary: none; verified contingency 1: none; verified contingency 2: none. Hosted-mailbox access remains unavailable, so known CoffeeAM/Temecula replies and sent history have not been reconciled and no outreach was sent.
- **Finance coordination:** no supplier-issued complete Original/Decaf quote, insurer-issued Rising Son indication or written FDACS classification has been retained. Delivered COGS, margins, bag-size optimization, Founding 40 tumbler cost, break-even, cash-to-open, subscription economics and final prices remain unverified.
- **Regulatory:** 2026 Florida section 500.12 requires a permit for a business operating a covered food establishment and annual renewal, with activity-classified fees. FDACS’s general retail materials do not classify this exact supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model. The public $55.10 retail application/initial-review amount is not treated as Rising Son’s permit or final fee. Written FDACS classification, exact permit status, precise fee and renewal term remain pending and unbudgeted.
- **Insurance:** the current Florida DFS small-business guide says workers’ compensation and commercial automobile may be the only coverages required by Florida law, while local or licensed activities may add requirements. No reviewed controlling Florida or federal authority establishes a universal general- or product-liability purchase mandate for this exact model. This is an evidence-limited operational finding, not legal clearance; supplier/platform contract requirements and prudent products/completed-operations protection remain separate gates.
- **Automation capacity:** fourteen tasks were inspected: four enabled, active, nonredundant core tasks (Original Trend Content, Launch Ops, Supplier/Product and Finance), six paused and four completed. No task was paused, restored, created or swapped because no enabled task is idle or redundant and no higher-value temporary slot need exists.

### Exact blockers
1. Supported access to the hosted `hello@therisingsoncoffee.com` Inbox/Sent, reconciliation of known supplier/FDACS/insurance threads and a received-header self-test proving the delivered From identity.
2. Written FDACS classification for Broward County / ZIP 33325, including whether Rising Son needs a permit and the exact permit, fee and renewal term if applicable.
3. One complete supplier-issued primary package plus two independently viable contingencies, including quote-level Original/Decaf economics, legal/facility roles and applicable licences/FDA status, food-safety/allergen controls, lot-to-customer traceability, recall evidence/contact, current audit evidence where applicable, products/completed-operations COI, additional-insured/indemnity terms, final label and written label/recall responsibility allocation; then insurer-issued comparable indications.

### Owner decisions
- **No new decision required today.** Keep checkout disabled.
- Later, after evidence is complete: select supplier/products, decide insurance scope, approve final pricing/Founding 40 offer and explicitly authorize commercial launch.

### Next three priorities
1. Restore supported hosted-mailbox visibility and reconcile FDACS, CoffeeAM, Temecula, insurance and delivery-failure threads before any duplicate follow-up.
2. Obtain and archive FDACS’s written exact-model classification and Berk’s complete program-specific quote/evidence package while continuing Ross Street and Raptis as independent contingency screens.
3. Convert verified supplier/regulatory inputs into delivered unit economics, final-label approval, Founding 40 tumbler/cash scenarios and comparable insurer indications.

### Owner decision log
- No spend, signature, entity formation, permit application, supplier selection, insurance binding, payment activation, checkout change, DNS change or commercial promise occurred.

Official sources reviewed 2026-12-02:
- https://wwwo.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599%2F0500%2FSections%2F0500.12.html
- https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Retail-Food-Establishment-Permit
- https://www.fdacs.gov/Business-Services/Food/Food-Establishments
- https://www.fda.gov/food/food-industry/how-start-food-business
- https://www.myfloridacfo.com/docs-sf/consumer-services-libraries/consumerservices-documents/understanding-coverage/consumer-guides/small-business-guide.pdf

## YELLOW — waiting / verification
- Mail visibility: rechecked 2026-09-27; a targeted recent-message search found no FDACS, CoffeeAM, Temecula, PPIB/insurance or delivery-failure messages in the connected Gmail account. The connector accesses only `therisingsoncoffee@gmail.com`, while `hello@therisingsoncoffee.com` is a distinct Porkbun hosted IMAP mailbox that appears in the owner's Gmail phone app. The hosted mailbox has supplier and FDACS replies absent from connector search. Set a Porkbun webmail filter (Settings > Filters > Create) that keeps messages in hosted inbox and forwards copies to Gmail; then verify with a unique inbound test and confirm full original sender/attachments are preserved. Do not change MX/SPF/DKIM or redirect ownership. Porkbun documents this at https://kb.porkbun.com/article/290-how-to-redirect-a-porkbun-hosted-email-account-to-another-email-address . Attempted webmail access in the agent browser on 2026-09-23 returned 403 Forbidden, so filter is NOT configured or tested. Gmail POP fetching is being phased out; do not use it as the durable solution. Existing hosted messages need separate review/backfill.
- FDACS replied asking for county and ZIP. Owner supplied 33325 (Broward County) on 2026-09-23; a reply from the hosted mailbox remained unverified as of 2026-09-27. This ZIP is current operating locality, not an LLC principal-office street address.
- Customer-side Founding 40 confirmation redirect/fallback after one real submission delivered successfully by email but did not visibly redirect; fallback deployed, controlled retest deferred by owner
- Expanded survey end-to-end field rendering in delivered FormSubmit email, especially multi-select `decision_factors[]`; controlled test deferred by owner
- Supplier quote/product facts; 11 expanded inquiries were sent on 2026-09-23. Owner's phone screenshot later showed replies from CoffeeAM and Temecula plus an undelivered-mail notice in the hosted mailbox, but these were absent from the connected Gmail connector and their full contents remain unread. Matchbox Coffee remains an uncontacted public-capability contingency. Roastify's public screen establishes direct-fulfillment architecture and illustrative costs, but it is not a Rising Son quote; it also publicly requires a legal business name and valid non-PO-box business address for the label. Capital City's official pages conflict between a no-MOQ dropship offer and a typical approximately 400-bag private-label launch model, so its program and economics require written reconciliation before use. Black Ink's public 25-bag monthly minimum, $150 onboarding, one-year commitment, customer-supplied pre-labeled packaging and separate postage make it a poor immediate low-volume fit unless written pilot terms materially differ. Across all candidates, final Original/Decaf availability, exact program eligibility, food-safety and allergen controls, traceability/recall, COI/additional-insured terms, indemnity, label responsibility, replacements and peak timing remain unverified. Do not say there were no replies overall
- Product samples / sensory fit against intended Original and Decaf profiles
- Direct/private-label fulfillment capability and complete delivered costs
- Product unit economics, bag-size optimization and final retail pricing
- Subscription cadence/discount/shipping offer (requires verified economics; need not launch on day one)
- Refund/replacement public terms (requires supplier policy/economics)
- Legal entity / LLC formation
- EIN
- Stripe business verification and bank connection
- Checkout test
- Social-sharing artwork and final owner art-direction approval
- Final browser-based desktop launch QA (repository/static QA and endpoint verification completed; visual desktop review remains)
- Written FDACS classification for the exact Florida e-commerce/private-label/supplier-direct model, including whether Rising Son needs a permit and any precise permit/fee; official request sent 2026-09-23, response pending
- Liability-insurance decision: no universal legal mandate should be claimed without controlling authority; separately resolve legal requirement, supplier/contract requirement and prudent products/completed-operations coverage before paid orders. A nonbinding PPIB inquiry was submitted 2026-09-23; no response was visible in the connected Gmail search on 2026-09-27, and eligibility, limits, exclusions, deductibles and actual pricing remain pending.

## RESERVATION CAMPAIGN STATUS
- Copy/offer structure: READY
- Form activation/backend delivery: proven
- Public mobile page load and expanded survey rendering: owner-observed and proven 2026-09-21
- A prior live mobile reservation reached the custom Rising Son confirmation page on 2026-09-20; a later real reservation was delivered by email but the customer reported no visible post-submit confirmation, so redirect UX remains YELLOW pending retest
- Checkout/payment: intentionally disabled
- Founding 40 reservation funnel: advertising-capable for free reservations; monitor redirect UX and avoid asking already-delivered prospects to resubmit
- Advertising may collect free reservations only; coffee orders/payments remain locked until the separate commerce launch gates pass

## RED — do not activate yet
- Do not accept coffee orders or payments
- Do not publish unverified price, origin/roast, bag size, inventory, shipping time, fulfillment, savings or subscription claims
- Do not display a Founding 40 claimed-spots number without a maintained data source
- Do not plan owner-home coffee storage/packing as the launch fulfillment method
- Do not let AI/service automation authorize exceptions outside approved policy/financial limits

## Locked working decisions
- Launch coffee assortment: Original + Decaf only
- Whole bean and ground offered when supplier capability/economics make both practical
- Product philosophy: more good coffee for your money; quality threshold first, then optimize quantity/value and sustainable margin
- Bag size is an economics/value variable, not predetermined
- Decaf should resemble Original where quality permits; quality takes priority over forced similarity
- Launch fulfillment should be supplier-direct or another professional arrangement
- Subscription architecture is desired and should provide a real economic customer benefit; launch timing remains economics-dependent
- Brand/customer-service voice: polished independent company with owner personality underneath
- Routine service may become AI-handled within defined authority; unusual/high-risk exceptions escalate
- Metadata/data continuity is a core operating principle, with privacy minimization
- Checkout remains disabled until launch gates are intentionally cleared
- Address privacy is a launch constraint: do not use the owner's residential address for the LLC principal office, mailing address, registered agent or public-facing product label where a legitimate alternative is permitted; flag any step that could publish it before proceeding

## Checkout architecture
Planned path:
Rising Son product page -> Stripe-hosted checkout -> payment confirmation -> structured order record -> professional/supplier fulfillment -> tracking -> delivery -> follow-up/reorder/subscription data.

Stripe is selected as the intended initial processor, but live activation is intentionally deferred until business identity/tax setup and supplier economics are ready.

## Remaining launch gates
1. Supplier product facts, food-safety/recall/lot-traceability evidence and samples verified
2. Written FDACS classification obtained; any required permit and exact fee/renewal identified
3. Final compliant label and responsibility allocation verified
4. Product/general-liability requirement separated from supplier/contract requirements and prudent coverage; insurance decision approved
5. Professional/direct fulfillment method and complete delivered costs verified
6. Original/Decaf product choices approved
7. Bag size, delivered $/oz, retail price and contribution economics approved
8. Shipping approach approved
9. Refund/replacement terms approved
10. Business structure + EIN completed as appropriate
11. Stripe activated and bank connected
12. Checkout + order notification + fulfillment test passed end to end
13. Human art-direction/design pass
14. Final desktop QA
15. Final launch authorization

Subscription is architecture-ready but is not a blocker to initial one-time-purchase launch unless owner later makes it a day-one requirement.

## Work-mode handoff priorities
When using Work mode, batch tasks to minimize user interruptions:
- Audit repository and deployed site for functional/accessibility/mobile issues.
- Resolve/verify HTTPS and Founding 40 redirect behavior where possible without owner action.
- Monitor replies from all 11 contacted suppliers and build a sourced comparison; never infer missing commercial terms.
- Monitor the written FDACS classification request and preserve the agency response as compliance evidence.
- Build unit-economics scenarios immediately from verified supplier data.
- Evaluate samples against the documented sensory target when evidence/user tasting becomes available.
- Prepare checkout integration in disabled/test state until launch gates are met.
- Maintain the customer/order data architecture and avoid unnecessary vendor lock-in.
- Audit DNS/HTTPS/email authentication and report only verified state.
- Perform final copy/design QA with a handmade, independent-coffee-company feel; avoid generic AI/SaaS visual language.
- Keep homepage and dedicated Founding 40 form fields semantically aligned so CRM reporting does not split equivalent intent data.
- Produce one consolidated exception list of items that genuinely require the owner's identity, payment, legal choice or authorization.

## Owner-required items
Reserve interruptions for:
- LLC/legal formation and filing/payment, including approval of a legitimate non-residential public-record address solution
- EIN application identity questions/attestation
- supplier sample/order/contract acceptance or payment
- Stripe identity/business/bank verification
- any new paid service
- final product/bag-size/pricing/shipping approval
- final public refund/subscription offer approval
- final launch authorization

The maintained consolidated list is `docs/owner-actions.md`.


## Launch operations check — 2026-10-09
- GitHub source verification confirmed `CNAME`, repository `robots.txt`, `sitemap.xml`, homepage and Founding 40 canonicals remain correctly linked to the HTTPS apex.
- Repository `checkout-config.js` remains `enabled: false` with an empty payment link. The homepage retains its disabled checkout control and no-payment message. No payment path or commercial gate was activated.
- The external public-site checker could not access the apex, Founding 40, HTTP, `www`, robots or sitemap URLs during this run. This is not evidence of an outage; live HTTPS/redirect status remains last independently verified on 2026-10-06, while repository source integrity was verified today.
- TiA Coffee is now reflected across supplier and finance tracking as a strong research-stage prospect. Public—not quoted—terms indicate supplier roasting/packing, branded bags, whole-bean/ground formats, Swiss-Water Decaf, direct-to-consumer fulfillment and a 50 lb minimum per house blend. Its advertised 50 lb production reference of roughly $585–$625 (about $8.85–$9.45 per 12 oz bag) excludes labels, freight, handling, customer shipping and other launch costs. Separate Original/Decaf minimum exposure, warehousing, per-order handling, 1/2/3-bag shipping, samples, compliance evidence, traceability/recall, COI, indemnity and label-responsibility terms remain unresolved. TiA is not a verified primary or backup.
- Automation review found three enabled, distinct core tasks: Launch Ops, Supplier/Product and Finance. Existing unused capacity means no task was paused, resumed or swapped.
- No DNS, MX, SPF or DKIM record was changed. Checkout remains locked.

## Launch operations check — 2026-10-08
- GitHub source verification confirmed `CNAME`, repository `robots.txt`, `sitemap.xml`, homepage and Founding 40 canonicals remain correctly linked to the HTTPS apex.
- Repository `checkout-config.js` remains `enabled: false` with an empty payment link. No payment path or commercial gate was activated.
- The external public-site checker again could not access the apex, Founding 40, HTTP, `www`, robots or sitemap URLs. This is not evidence of an outage; live HTTPS/redirect status remains last independently verified on 2026-10-06, while repository source integrity was verified today.
- JavaMania Partner Connect is now reflected in supplier and finance tracking as a strong public-capability prospect. Its public no-fee architecture and multi-bag cost screen are promising, but the figures are not a Rising Son quote. Exact Original/Decaf eligibility, samples, destination costs, legal facility/entities, state/FDA documentary evidence, food-safety/allergen controls, lot traceability, recall procedures, COI/additional-insured terms, indemnity, label responsibility, replacements and subscriptions remain UNKNOWN. JavaMania is not a verified primary or backup.
- Four core operational tasks remain enabled and distinct. Existing unused capacity means no task was paused, resumed or swapped.
- No DNS, MX, SPF or DKIM record was changed. Checkout remains locked.

## Launch operations check — 2026-10-07
- GitHub source verification confirmed `CNAME` remains `therisingsoncoffee.com`; repository `robots.txt`, `sitemap.xml`, homepage and Founding 40 canonicals remain apex-linked.
- Repository `checkout-config.js` remains `enabled: false` with an empty payment link, and the homepage retains its disabled checkout control and no-payment message.
- The external public-site checker could not access the apex, Founding 40, HTTP or `www` URLs during this run. This is not evidence of an outage; live HTTPS/redirect status therefore remains last independently verified on 2026-10-06 rather than being falsely re-certified today.
- Joe's Garage Coffee now has stronger public facility/compliance evidence: the company identifies a Kent, Washington facility, publicly claims FDA registration/approval, displays SQF/AIB and other certification marks, advertises U.S.-focused service and Net 30 only after credit approval. Current certificates, registration number, audit scope/grade, expiration dates, exact Original/Decaf coverage, low-volume blind fulfillment, complete costs, COI, traceability/recall and label-responsibility evidence remain UNKNOWN. It is a research-stage contingency, not a verified backup.
- Four core operational tasks remain enabled and distinct (Launch Ops, Supplier/Product, CRM and Finance). Available capacity exists because Growth remains paused; no task was paused, resumed or swapped.
- No DNS, MX, SPF or DKIM record was changed. No commercial gate was cleared.

## Launch operations check — 2026-10-02
- Live browser verification succeeded for the HTTPS apex homepage and `/founding40/`; both rendered normally and retained the correct HTTPS-apex canonical.
- HTTPS `www` and HTTP apex both resolved to `https://therisingsoncoffee.com/`.
- The browser again blocked direct navigation to `robots.txt` before `sitemap.xml` could be checked in the same run; this is a client-side limitation, not evidence of a site outage. Repository copies remain present, internally valid and apex-linked. Their latest independent live `200` verification remains 2026-09-27.
- Checkout remains visibly locked on the public homepage. Repository configuration remains `enabled: false` with an empty payment link.
- `CNAME` remains `therisingsoncoffee.com`; homepage and Founding 40 repository canonicals remain on the HTTPS apex. No DNS, MX, SPF or DKIM setting was changed.
- Roastify's public program evidence was incorporated into supplier and finance tracking. Public reference economics are $12 per 12 oz bag plus $4.50 first-item shipping and $1.25 per additional item, with a $15/month Base or $49/month Pro plan. These are not Rising Son quotes and omit processing, insurance, refunds/replacements and Founding 40 costs. One-bag economics remain tight.
- Roastify's label requirements create a sequencing dependency: a legal business name and valid non-PO-box business address must be resolved before production labels can be finalized. This does not authorize LLC formation or choosing an address.
- Automation review found four enabled core tasks: Launch Ops, Supplier/Product, Finance and CRM. Founding 40 Growth is already disabled after its 2026-10-02 run, leaving capacity free; no additional task was paused or swapped because no higher-priority temporary task is currently blocked solely by capacity.
- No commercial gate was cleared. Written FDACS classification, hosted-mailbox evidence, supplier quote/compliance evidence, insurance decision, LLC/EIN, label address, payments setup, commerce testing and owner authorization remain pending.


## Launch operations check — 2026-10-10
- Direct live-browser verification succeeded for the HTTPS apex homepage and `/founding40/`; both rendered normally and published the correct HTTPS-apex canonical.
- HTTP apex and HTTPS `www` both redirected to `https://therisingsoncoffee.com/`.
- Direct browser navigation to `robots.txt` and `sitemap.xml` was blocked by the browser client. This is not evidence of an outage; repository copies remain present, internally valid and apex-linked, while their latest independent live `200` verification remains 2026-09-27.
- Repository `checkout-config.js` remains `enabled: false` with an empty payment link. The live homepage visibly shows “Checkout Locked” and “No orders or payments are being accepted.” No payment path or commercial gate was activated.
- Javabooch is now reflected in supplier due diligence as an inquiry-ready, fulfillment-capable research prospect. Public claims support supplier-controlled sourcing/roasting/packing, whole-bean or ground retail bags from 8 oz to 5 lb, and Jacksonville direct-to-consumer pick/pack. Exact Original fit, private-label Decaf, unit/setup/label/storage/fulfillment/shipping economics, numeric MOQ, samples, legal facility identity, food-license/FDA evidence, SQF/HACCP documentation, traceability/recall, COI, additional-insured terms, indemnity and label/recall allocation remain UNKNOWN. Its “FDA-certified” wording requires clarification because facility registration is not FDA approval or certification. Javabooch is not a verified primary or backup.
- Automation review found three enabled, distinct core tasks: Launch Ops, Supplier/Product and Finance. Unused capacity remains, so no task was paused, resumed or swapped.
- No DNS, MX, SPF or DKIM record was changed. Checkout remains locked.


## Launch operations check — 2026-10-11
- Independent HTTP verification succeeded for the HTTPS apex homepage, `/founding40/`, `robots.txt` and `sitemap.xml`; all returned `200`. HTTP apex and HTTPS `www` resolved to `https://therisingsoncoffee.com/`.
- The live homepage and Founding 40 page publish the correct HTTPS-apex canonicals. The live homepage visibly retains “Checkout Locked” and “No orders or payments are being accepted.”
- Repository `checkout-config.js` remains `enabled: false` with an empty payment link. `CNAME`, `robots.txt` and `sitemap.xml` remain internally correct and apex-linked. No payment path or commercial gate was activated.
- Solai Coffee is now documented as an inquiry-ready supplier-direct prospect. Public materials support private labeling and branded direct-to-customer fulfillment, but Rising Son-specific Original/Decaf eligibility, complete unit/packaging/storage/pick-pack/shipping economics, exact MOQ, facility/license evidence, food-safety controls, traceability/recall, COI, additional-insured terms, indemnity and label/recall responsibility remain UNKNOWN. Solai is not a verified primary or backup.
- Sonoma Roasters was screened out for the present launch architecture. Although its public low-acid Original/Decaf reference products are directionally attractive and its starting private-label minimum is 144 units per flavor/SKU, its current FAQ expressly states that it does not offer dropshipping and ships finished inventory only to Amazon FBA or the brand's facility. That fails Rising Son's mandatory supplier-stored, blind individual-customer fulfillment model.
- Automation review found three enabled, distinct core tasks: Launch Ops, Supplier/Product and Finance. Six other tasks are already paused, so capacity is available and no task was paused, resumed or swapped.
- No DNS, MX, SPF or DKIM record was changed. Written FDACS classification, complete supplier economics/compliance evidence, final label, insurance decision, LLC/EIN, payments testing and owner authorization remain pending. Checkout remains locked.


## Launch operations check — 2026-10-12
- GitHub source verification confirmed `CNAME`, repository `robots.txt`, `sitemap.xml`, homepage and Founding 40 canonicals remain correctly linked to the HTTPS apex.
- Repository `checkout-config.js` remains `enabled: false` with an empty payment link. The homepage retains “Checkout Locked” and “No orders or payments are being accepted.” No payment path or commercial gate was activated.
- The external public-site checker could not access the apex, Founding 40, HTTP, `www`, robots or sitemap URLs during this run. This is not evidence of an outage; the most recent independent live verification remains 2026-10-11, when the apex, Founding 40, robots and sitemap returned `200` and redirect/canonical behavior was correct.
- Liberty Beans Coffee has stronger current public capability evidence for Rising Son's required no-home-handling architecture: supplier sourcing/roasting, whole-bean or ground preparation, branded pouch/label/insert, zero-inventory/no-MOQ blind direct fulfillment, Decaf, Shopify/API integration and supplier-funded replacement for defects, damage or roasting errors. Freedom Blend remains only an Original sample-screen candidate. These are public claims, not a Rising Son quote or supplier selection.
- Liberty still lacks complete unit/setup/packaging/pick-pack/1–3-bag shipping economics, exact Decaf process, coffee sample terms, facility/legal-role evidence, food-safety/allergen controls, traceability/recall documents, COI/additional-insured terms, indemnity and label/recall responsibility. It remains contacted, not shortlisted or verified as a primary/backup.
- Automation review found three enabled, distinct core tasks: Launch Ops, Supplier/Product and Finance. Capacity remains available, so no task was paused, resumed or swapped.
- No DNS, MX, SPF or DKIM record was changed. Written FDACS classification, complete supplier economics/compliance evidence, final label, insurance decision, LLC/EIN, payments testing and owner authorization remain pending. Checkout remains locked.


## Launch operations check — 2026-10-13
- GitHub source verification confirmed `CNAME`, repository `robots.txt`, `sitemap.xml`, homepage and Founding 40 canonicals remain correctly linked to the HTTPS apex.
- Repository `checkout-config.js` remains `enabled: false` with an empty payment link. The homepage retains “Checkout Locked” and “No orders or payments are being accepted.” No payment path or commercial gate was activated.
- The external public-site checker could not access the apex, Founding 40, HTTP, `www`, robots or sitemap URLs during this run. This is not evidence of an outage; the most recent independent live verification remains 2026-10-11, when the apex, Founding 40, robots and sitemap returned `200` and redirect/canonical behavior was correct.
- Automation review found three enabled, distinct core tasks: Launch Ops, Supplier/Product and Finance. Capacity remains available, so no task was paused, resumed or swapped.
- No DNS, MX, SPF or DKIM record was changed. Written FDACS classification, hosted-mailbox evidence, complete supplier economics/compliance evidence, final label, insurance decision, LLC/EIN, payments testing and owner authorization remain pending. Checkout remains locked.

## Launch operations check — 2026-10-14
- GitHub source verification confirmed `CNAME`, repository `robots.txt`, `sitemap.xml`, homepage and Founding 40 canonicals remain correctly linked to the HTTPS apex.
- Repository `checkout-config.js` remains `enabled: false` with an empty payment link. The homepage retains “Checkout Locked” and “No orders or payments are being accepted.” No payment path or commercial gate was activated.
- The external public-site checker could not access the apex, Founding 40, HTTP, `www`, robots or sitemap URLs during this run. This is not evidence of an outage; the most recent independent live verification remains 2026-10-11, when the apex, Founding 40, robots and sitemap returned `200` and redirect/canonical behavior was correct.
- Supplier and Finance findings now classify Dripshipper as a platform intermediary rather than an independent supplier contingency. Its terms say third-party suppliers manufacture, store, package and fulfill the goods, and the platform disclaims responsibility for product quality and liability. Published plan prices are platform reference costs, not a Rising Son quote.
- Dripshipper must not count toward primary-plus-two supplier redundancy until each proposed Original/Decaf SKU's underlying legal roaster/manufacturer/packer, facility, food-safety and registration evidence, lot traceability, recall process, COI/additional-insured terms, label responsibility and complete delivered economics are verified. No account, trial, payment, sample order or terms were accepted.
- Automation review found three enabled, distinct core tasks: Launch Ops, Supplier/Product and Finance. Capacity remains available, so no task was paused, resumed or swapped.
- No DNS, MX, SPF or DKIM record was changed. Written FDACS classification, hosted-mailbox evidence, complete supplier economics/compliance evidence, final label, insurance decision, LLC/EIN, payments testing and owner authorization remain pending. Checkout remains locked.


## Launch operations check — 2026-10-15
- GitHub source verification confirmed `CNAME`, repository `robots.txt`, `sitemap.xml`, homepage and Founding 40 canonicals remain correctly linked to the HTTPS apex.
- Repository `checkout-config.js` remains `enabled: false` with an empty payment link. The homepage retains “Checkout Locked” and “No orders or payments are being accepted.” No payment path or commercial gate was activated.
- The external public-site checker could not access the apex, Founding 40, HTTP, `www`, robots or sitemap URLs during this run. This is not evidence of an outage; the most recent independent live verification remains 2026-10-11, when the apex, Founding 40, robots and sitemap returned `200` and redirect/canonical behavior was correct.
- Temecula Coffee Roasters now has stronger public capability evidence and a synchronized supplier record: it identifies itself as the private-label manufacturer, says its team sources/roasts/handles production, supports individual-order fulfillment, on-demand labels, stock bags, U.S. shipping, Shopify automation, five listed package sizes and whole-bean plus multiple ground options. A reply is known to exist in the hosted mailbox but has not been reviewed.
- Temecula remains contacted, not shortlisted or selected. Exact Original/Decaf SKUs, samples, binding MOQ, full 1/2/3-bag economics, food-safety/facility evidence, traceability/recall procedures, COI/additional-insured terms, indemnity and label/recall responsibility remain UNKNOWN.
- Automation review found three enabled, distinct core tasks: Launch Ops, Supplier/Product and Finance. Capacity remains available, so no task was paused, resumed or swapped.
- No DNS, MX, SPF or DKIM record was changed. Written FDACS classification, hosted-mailbox access/evidence, complete supplier economics/compliance evidence, final label, insurance decision, LLC/EIN, payments testing and owner authorization remain pending. Checkout remains locked.


## Launch operations check — 2026-10-16
- GitHub source verification confirmed `CNAME`, repository `robots.txt`, `sitemap.xml`, homepage and Founding 40 canonicals remain correctly linked to the HTTPS apex.
- Repository `checkout-config.js` remains `enabled: false` with an empty payment link. The homepage retains “Checkout Locked” and “No orders or payments are being accepted.” No payment path or commercial gate was activated.
- The external public-site checker could not access the apex, Founding 40, HTTP, `www`, robots or sitemap URLs during this run. This is not evidence of an outage; the most recent independent live verification remains 2026-10-11, when the apex, Founding 40, robots and sitemap returned `200` and redirect/canonical behavior was correct.
- Cerca Coffee Roasters is now synchronized across the supplier tracker and due-diligence record as an inquiry-ready supplier-direct prospect. Public materials describe no-MOQ Shopify fulfillment, custom labels, 8/12/16 oz formats, whole-bean and ground choices, a Colombian Decaf option, and continental-U.S. shipping included in advertised starting costs of $12/$15/$20 plus a Shopify subscription from $20/month.
- Cerca's figures are advertised program terms, not a Rising Son quote or approved economics. Its public terms page is a placeholder, and product fit, legal manufacturer/packer/distributor identities, facility and license evidence, food-safety/allergen controls, traceability/recall procedures, COI/additional-insured terms, indemnity, label responsibility, exact per-order costs, exceptions and replacements remain UNKNOWN. It is not a verified primary or confirmed backup.
- Automation review found three enabled, distinct core tasks: Launch Ops, Supplier/Product and Finance. Capacity remains available, so no task was paused, resumed or swapped.
- No DNS, MX, SPF or DKIM record was changed. Written FDACS classification, hosted-mailbox access/evidence, complete supplier economics/compliance evidence, final label, insurance decision, LLC/EIN, payments testing and owner authorization remain pending. Checkout remains locked.

## Launch operations check — 2026-10-17
- Independent live-browser verification confirmed that the HTTPS apex homepage and `/founding40/` render successfully. HTTP apex and HTTPS `www` both resolve to `https://therisingsoncoffee.com/`.
- The live homepage and Founding 40 page publish the correct HTTPS-apex canonicals. The homepage visibly retains “Checkout Locked” and “No orders or payments are being accepted.” Repository `checkout-config.js` remains `enabled: false` with an empty payment link. No payment path or commercial gate was activated.
- Live `robots.txt` allows the public site, disallows `/thanks.html`, and points to the HTTPS-apex sitemap. Live `sitemap.xml` lists the apex home, Founding 40, Story, Privacy and Terms URLs. Repository `CNAME`, robots and sitemap remain aligned.
- Blessed Bean Coffee LLC is now documented as an inquiry-ready Florida supplier prospect. Public materials indicate private-label and dropship programs, whole-bean/ground formats, Swiss Water Process Decaf, and several directionally attractive low-acid/smooth/earthy/full-bodied Original screens. These are public marketing claims, not a Rising Son quote or verified evidence.
- Blessed Bean still lacks numeric MOQ, complete unit/setup/label/packaging/storage/pick-pack/shipping economics, blind-fulfillment details, legal manufacturer/packer/distributor confirmation, facility/license evidence, food-safety/allergen controls, traceability/recall procedures, COI/additional-insured terms, indemnity, label/recall responsibility, replacements and samples. It is not a verified primary or confirmed backup.
- Automation review found three enabled, distinct core tasks: Launch Ops, Supplier/Product and Finance. Capacity remains available, so no task was paused, resumed or swapped.
- No DNS, MX, SPF or DKIM record was changed. Written FDACS classification, hosted-mailbox access/evidence, complete supplier economics/compliance evidence, final label, insurance decision, LLC/EIN, payments testing and owner authorization remain pending. Checkout remains locked.


## Launch operations check — 2026-10-19
- Independent live-browser verification confirmed that the HTTPS apex homepage and `/founding40/` render successfully. HTTP apex and HTTPS `www` both resolve to `https://therisingsoncoffee.com/`.
- The live homepage and Founding 40 page publish the correct HTTPS-apex canonicals. The homepage visibly retains “Checkout Locked” and “No orders or payments are being accepted.” Repository `checkout-config.js` remains `enabled: false` with an empty payment link. No payment path or commercial gate was activated.
- Live `robots.txt` allows the public site, disallows `/thanks.html`, and points to the HTTPS-apex sitemap. Live `sitemap.xml` lists the apex home, Founding 40, Story, Privacy and Terms URLs. Repository `CNAME`, robots and sitemap remain aligned.
- Path Coffee Roasters is now synchronized across supplier and finance tracking as an inquiry-ready prospect. Its public materials say Path sources, roasts, labels, packs and ships direct to customers with no dropship MOQ; a 25-bag MOQ applies only when the brand self-fulfills. Public reference terms include an average $11 finished 12 oz bag and $350–$400 setup paths, plus 6 oz samples, 12 oz stock bags, 5 lb formats, Decaf/half-caf and a Port Chester, New York facility. These are advertised screening terms, not a Rising Son quote or approved economics.
- Path remains uncontacted and is not a verified primary or backup. Complete landed 1/2/3-bag costs, exact Original/Decaf eligibility, current storage or inventory fees, food-safety and facility evidence, allergen controls, lot traceability, recall procedures, COI/additional-insured terms, indemnity, label/recall responsibility, replacements and subscription support remain UNKNOWN. Its current no-monthly-fee page conflicts with an older process page describing monthly fees for customer-supplied materials, so written reconciliation is required.
- Automation review found three enabled, distinct core tasks: Launch Ops, Supplier/Product and Finance. Six other tasks remain paused; capacity is available, so no task was paused, resumed or swapped.
- No DNS, MX, SPF or DKIM record was changed. Written FDACS classification, hosted-mailbox access/evidence, complete supplier economics/compliance evidence, final label, insurance decision, LLC/EIN, payments testing and owner authorization remain pending. Checkout remains locked.


## Launch operations check — 2026-10-20
- Independent live-browser verification confirmed that the HTTPS apex homepage and `/founding40/` render successfully. HTTP apex and HTTPS `www` both resolve to `https://therisingsoncoffee.com/`.
- The live homepage and Founding 40 page publish the correct HTTPS-apex canonicals. The homepage visibly retains “Checkout Locked” and “No orders or payments are being accepted.” Repository `checkout-config.js` remains `enabled: false` with an empty payment link. No payment path or commercial gate was activated.
- Live `robots.txt` allows the public site, disallows `/thanks.html`, and points to the HTTPS-apex sitemap. Live `sitemap.xml` lists the apex home, Founding 40, Story, Privacy and Terms URLs. Repository `CNAME`, robots and sitemap remain aligned.
- Roastery of Cave Creek (ROC²) is now documented as an inquiry-ready supplier-direct prospect. Public materials say ROC² custom-roasts, packages, fulfills and ships directly to customers under the brand, roasts in-house in Cave Creek, Arizona, and publicly lists plausible Original screens plus Organic Water Processed Decaf. These are public capability and sensory-screen claims, not a Rising Son quote, supplier selection or verified backup.
- ROC² still lacks exact private-label Original/Decaf eligibility, whole-bean/ground formats, numeric MOQ, complete unit/setup/label/packaging/storage/pick-pack/1–3-bag shipping economics, legal manufacturer/packer/distributor confirmation, facility/license and FDA-status evidence, food-safety/allergen controls, traceability/recall procedures, current audit/certification documents, COI/additional-insured terms, indemnity, label/recall responsibility, samples, replacements and subscription terms.
- Automation review found three enabled, distinct core tasks: Launch Ops, Supplier/Product and Finance. Six other tasks remain paused; capacity is available, so no task was paused, resumed or swapped.
- No DNS, MX, SPF or DKIM record was changed. Written FDACS classification, hosted-mailbox access/evidence, complete supplier economics/compliance evidence, final label, insurance decision, LLC/EIN, payments testing and owner authorization remain pending. Checkout remains locked.


## Launch operations check — 2026-10-21
- Independent live-browser verification confirmed that the HTTPS apex homepage and `/founding40/` render successfully. HTTP apex and HTTPS `www` both resolve to `https://therisingsoncoffee.com/`.
- The live homepage and Founding 40 page publish the correct HTTPS-apex canonicals. The homepage visibly retains “Checkout Locked” and “No orders or payments are being accepted.” Repository `checkout-config.js` remains `enabled: false` with an empty payment link. No payment path or commercial gate was activated.
- Live `robots.txt` allows the public site, disallows `/thanks.html`, and points to the HTTPS-apex sitemap. Live `sitemap.xml` lists the apex home, Founding 40, Story, Privacy and Terms URLs. Repository `CNAME`, robots and sitemap remain aligned.
- Aldo's Coffee Company has been corrected across supplier and finance tracking. Its current official wholesale page confirms private label for qualifying accounts at a 75 lb minimum per order, replacing the stale 25–250-bag claim. Public product evidence also supports preliminary Original and Decaf sensory screens.
- Aldo's remains research-only and does not count as a verified primary or contingency. Public evidence does not establish supplier storage plus blind one-consumer-order fulfillment in Rising Son packaging, nor complete unit/setup/label/storage/pick-pack/shipping economics. Facility/license and FDA-status evidence, food-safety/allergen controls, lot-to-order traceability, recall procedure, COI/products-completed-operations/additional-insured terms, indemnity, label/recall responsibility, samples and replacement/subscription terms remain UNKNOWN.
- The supported automation inventory returned no visible tasks in this run, so enabled/paused capacity could not be independently enumerated. No automation was paused, resumed, created or swapped, and no persistent self-management claim is made.
- No GitHub Pages, DNS, MX, SPF or DKIM setting was changed. Written FDACS classification, hosted-mailbox access/evidence, complete supplier economics/compliance evidence, final label, insurance decision, LLC/EIN, payment testing and owner authorization remain pending. Checkout remains locked.


## Launch operations check — 2026-10-22
- Browser-level production verification confirmed that the HTTPS apex and `/founding40/` render successfully. The HTTP apex and HTTPS `www` redirect to the HTTPS apex; the homepage and Founding 40 canonical URLs point to their correct HTTPS apex URLs.
- `/robots.txt` and `/sitemap.xml` loaded successfully and match the repository’s HTTPS-apex crawl configuration. The sitemap includes the apex, Founding 40, story, privacy and terms URLs; robots allows public crawling, excludes `/thanks.html`, and identifies the sitemap.
- The public homepage visibly retains the disabled **Checkout Locked** control and states that no orders or payments are accepted. Repository configuration remains `enabled: false` with an empty `paymentLink`.
- Repository `CNAME` remains `therisingsoncoffee.com`. Direct GitHub Pages settings could not be read through the approved connector, so no Pages setting was changed. No DNS, MX, SPF or DKIM record was changed.
- Supplier/Finance reconciliation: Roastify’s public operating and economic screen is documented but is neither a supplier quote nor a verified contingency; its legal entity/facility, food-safety, recall, lot-traceability, COI/additional-insured, responsibility-allocation and exact Original/Decaf evidence remain unresolved. Aroma Ridge is not a current contingency because its program is closed to new partners until its stated February 2027 reopening.
- Written FDACS classification for the exact supplier-packed/stored/direct-shipped model remains missing. No universal Florida or federal liability-insurance mandate is claimed; supplier/platform contractual requirements and the prudent coverage decision remain separate unresolved workstreams.
- Automation capacity was checked: the three core Rising Son tasks are enabled and capacity is available. No automation was paused, resumed, created or swapped.
- No spend, signature, entity formation, payment activation, price commitment or checkout action occurred.

### Compact command center
- **Readiness:** approximately 75%; reservation-ready, not commerce-ready.
- **Verified today:** public reservation surface, redirects, canonical URLs, crawl files and checkout lock.
- **Owner decisions required now:** none newly created by this check.
- **Launch blockers:** written FDACS classification; hosted `hello@` mailbox access/evidence; one viable primary plus two verified supplier contingencies with complete economics and compliance evidence; compliant final label; insurance decision; payment testing and explicit owner authorization.
- **Next three priorities:** (1) obtain and archive written FDACS classification with exact permit/fee/renewal if applicable; (2) resolve hosted-mailbox access and supplier evidence gaps without duplicate outreach; (3) complete quote-level supplier economics, label review and insurance comparison before any commercial-launch decision.


## Launch operations check — 2026-10-23
- Live browser verification confirmed that the HTTPS apex and `/founding40/` render successfully. HTTP apex and HTTPS `www` redirect to `https://therisingsoncoffee.com/`. The homepage visibly retains the disabled **Checkout Locked** control and states that no orders or payments are accepted.
- Live `robots.txt` and `sitemap.xml` loaded successfully and match the repository's HTTPS-apex crawl configuration. Repository `CNAME` remains `therisingsoncoffee.com`; home and Founding 40 source canonicals remain the correct HTTPS-apex URLs.
- Repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`. No checkout, payment, Pages, DNS, MX, SPF or DKIM setting was changed.
- Official-source review on 2026-10-23 found Florida product-liability law and food-permit/labeling requirements, but no controlling Florida or federal source establishing a universal general- or product-liability-insurance mandate for this exact Rising Son supplier-packed/stored/direct-shipped model. Insurance remains a separate prudent-risk and supplier/platform-contract decision; this is not a legal determination.
- FDACS's public food-establishment pages describe permits for food establishments and wholesale/manufactured facilities but do not classify Rising Son's exact no-handling e-commerce model. Written FDACS classification is still required before any permit cost is budgeted or paid.
- Automation inventory shows the three distinct core Rising Son tasks enabled with capacity available. No task was paused, resumed, created or swapped.
- No spend, signature, entity formation, supplier selection, insurance binding, payment testing or commercial activation occurred.

### Compact command center
- **Readiness:** approximately 75%; reservation-ready, not commerce-ready.
- **Verified today:** live reservation surfaces, redirects, crawl files, repository canonicals and checkout lock.
- **Owner decisions required now:** none newly created by this check.
- **Launch blockers:** written FDACS classification; hosted `hello@` mailbox access/evidence; one viable primary plus two verified independent contingencies with complete economics, food-safety, traceability, recall, label and COI evidence; compliant final label; insurance decision; LLC/EIN; payment testing; explicit owner launch authorization.
- **Next three priorities:** (1) obtain and archive FDACS's written classification with exact permit, fee and renewal term if applicable; (2) restore hosted-mailbox access and process existing agency/supplier replies without duplicate outreach; (3) complete quote-level supplier economics, compliance package, label review and insurance comparison before any commercial-launch decision.


## Launch operations check — 2026-10-24
- Repository `CNAME` remains `therisingsoncoffee.com`; `robots.txt`, `sitemap.xml`, the homepage canonical and the Founding 40 canonical remain aligned to the HTTPS apex. The approved public checker could not access the site URLs in this run, so no live-status claim is made and this is not treated as evidence of an outage. The latest independent live verification remains 2026-10-23.
- Repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`. The homepage source retains the disabled **Checkout Locked** control and states that no orders or payments are accepted. No checkout or commercial gate was activated.
- Supplier/Finance reconciliation: Rebel Dog Coffee Co. is newly documented as an inquiry-ready supplier-direct prospect. Public evidence supports private-label roasting/packing, direct-to-customer dropshipping and no stated minimum quantity; Big Red Truck Dark Blend and Speed Limit Decaf are preliminary sensory screens only.
- Rebel Dog is not a quote, selected primary or verified contingency. Exact private-label SKU eligibility, complete unit/setup/label/packaging/storage/pick-pack/integration/subscription/1–3-bag shipping economics, legal manufacturer/packer/distributor and facility evidence, licenses/FDA status, food-safety/allergen controls, lot-to-order traceability, recall procedure, current products/completed-operations COI, additional-insured terms, indemnity, label/recall allocation, samples, lead times, payment terms and replacement terms remain UNKNOWN.
- Written FDACS classification for the exact supplier-packed/stored/direct-shipped, no-home-handling model remains missing. No universal Florida or federal general- or product-liability-insurance mandate is claimed; statutory requirements remain separate from supplier/platform contracts and prudent risk protection.
- Automation capacity was verified: Launch Ops, Supplier/Product and Finance remain the three enabled, distinct core tasks. Capacity is available; no task was paused, resumed, created or swapped.
- No GitHub Pages, DNS, MX, SPF, DKIM, payment, supplier-selection, insurance-binding, entity-formation or purchasing change was made.

### Compact command center
- **Readiness:** approximately 75%; reservation-ready, not commerce-ready.
- **Verified today:** repository domain/crawl/canonical configuration, checkout lock, supplier-tracker reconciliation and automation capacity. Live production reachability was not independently confirmed today.
- **Owner decisions required now:** none newly created by this check.
- **Launch blockers:** written FDACS classification; hosted `hello@` mailbox access/evidence; one viable primary plus two independent verified contingencies with quote-level economics and complete food-safety, traceability, recall, label and COI evidence; compliant final label; insurance decision; LLC/EIN; payment testing; explicit owner launch authorization.
- **Next three priorities:** (1) obtain and archive FDACS's written classification with exact permit, fee and renewal term if applicable; (2) restore hosted-mailbox access and process existing agency/supplier replies without duplicate outreach; (3) convert the best supplier candidates into one verified primary and two independent contingencies, then complete label and insurance review before any checkout decision.



## Launch operations check — 2026-10-25
- Independent browser verification confirmed that the HTTPS apex homepage and `/founding40/` render successfully. HTTP apex and HTTPS `www` both redirect to `https://therisingsoncoffee.com/`; the homepage and Founding 40 pages publish their correct HTTPS-apex canonical URLs.
- Live `robots.txt` allows public crawling, excludes `/thanks.html` and identifies the HTTPS-apex sitemap. Live `sitemap.xml` lists the apex, Founding 40, Story, Privacy and Terms URLs. Repository `CNAME`, robots, sitemap and canonicals remain aligned.
- The public homepage visibly retains the disabled **Checkout Locked** control and states that no orders or payments are accepted. Repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`. No checkout or commercial gate was activated.
- Supplier/Finance reconciliation: Berk's Beans Coffee is newly documented as an inquiry-ready supplier-direct prospect. Public terms describe roast-to-order private-label packaging, nationwide individual-order fulfillment, a six-bag first label run followed by one-bag dropship orders, 12 oz and 5 lb standard formats, whole-bean plus listed grind options, $9.75 per 12 oz house-blend coffee, $1 per-bag private-label cost, $3.50 pick/pack per order and actual carrier shipping. These are advertised screening terms, not a Rising Son quote or approved economics.
- Reserva Andina Tuxedo Roast and its Swiss Water Process Decaf are promising preliminary Original/Decaf screens because the published profiles emphasize low acidity, full body and chocolate/caramel/nutty notes. No product is selected and sample approval remains mandatory.
- Berk's Beans is not a verified primary or contingency. Exact 1-/2-/3-bag shipping, binding normal/peak terms, legal manufacturer/packer/distributor evidence, facility licenses and documentary FDA-registration evidence, food-safety/allergen controls, lot-to-order traceability, recall procedure, current products/completed-operations COI, additional-insured terms, indemnity, label/recall allocation, samples and replacement terms remain UNKNOWN. The prepared request remains held until authenticated hosted `hello@` access is available and prior correspondence is checked.
- Written FDACS classification for the exact supplier-packed/stored/direct-shipped, no-home-handling model remains missing. No universal Florida or federal general- or product-liability-insurance mandate is claimed; statutory requirements remain separate from supplier/platform contracts and prudent risk protection.
- Automation review found five enabled tasks overall: the three distinct Rising Son core tasks plus two imminent, unrelated one-time custody reminders. No enabled Rising Son task is idle or redundant, and the reminders are time-sensitive; no task was paused, resumed, created or swapped.
- No GitHub Pages, DNS, MX, SPF, DKIM, payment, supplier-selection, insurance-binding, entity-formation or purchasing change was made.

### Compact command center
- **Readiness:** approximately 75%; reservation-ready, not commerce-ready.
- **Verified today:** live HTTPS surfaces, redirects, crawl files, canonicals, checkout lock, Berk's Beans reconciliation and automation value.
- **Owner decisions required now:** none newly created by this check.
- **Launch blockers:** written FDACS classification; hosted `hello@` mailbox access/evidence; one viable primary plus two independent verified contingencies with quote-level economics and complete food-safety, traceability, recall, label and COI evidence; compliant final label; insurance decision; LLC/EIN; payment testing; explicit owner launch authorization.
- **Next three priorities:** (1) obtain and archive FDACS's written classification with exact permit, fee and renewal term if applicable; (2) restore hosted-mailbox access and process existing agency/supplier replies without duplicate outreach; (3) qualify Berk's Beans and the strongest existing candidates into one verified primary and two independent contingencies, then complete label and insurance review before any checkout decision.

## Launch operations check — 2026-10-26
- Independent endpoint verification confirmed that the HTTPS apex homepage and `/founding40/` return `200`. HTTP apex and HTTPS `www` resolve to `https://therisingsoncoffee.com/`; the homepage and Founding 40 pages publish their correct HTTPS-apex canonical URLs.
- Live `robots.txt` returns `200`, allows public crawling, excludes `/thanks.html` and identifies the HTTPS-apex sitemap. Live `sitemap.xml` returns `200` and lists the apex, Founding 40, Story, Privacy and Terms URLs. Repository `CNAME`, robots, sitemap and canonicals remain aligned.
- The live homepage retains **Checkout Locked** and states that no orders or payments are accepted. Repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`. No checkout or commercial gate was activated.
- Supplier/Finance reconciliation: Ross Street Roasting is now documented as an inquiry-ready supplier-direct prospect. Its official program describes roast-to-order coffee in Tama, Iowa, Rising Son-branded white/private-label packaging, free development samples, traceable sourcing and individual customer shipping conditional on the sales platform. Published screening lead times are 1–3 weeks for white label and 6–10 weeks to the first custom/private-label run.
- Jack's Feed Store and Cool It, Yo! Colombian Decaf are preliminary Original/Decaf screens only. Ross Street is not a quote, selected supplier or verified contingency. Exact product eligibility, Decaf process, bag/grind formats, numeric MOQ, coffee/packaging/storage/pick-pack/integration/shipping economics, compatible platform, blind presentation, legal manufacturer/packer/distributor and facility evidence, food licenses/FDA status, food-safety/allergen controls, lot-to-order traceability, recall procedure, current products/completed-operations COI, additional-insured terms, indemnity and label/recall allocation remain UNKNOWN.
- Written FDACS classification for the exact supplier-packed/stored/direct-shipped, no-home-handling model remains missing. No universal Florida or federal general- or product-liability-insurance mandate is claimed; statutory requirements remain separate from supplier/platform contracts and prudent risk protection.
- Automation review found four enabled tasks overall: the three distinct Rising Son core tasks and one time-sensitive, unrelated one-time court reminder. No enabled Rising Son task is idle or redundant, so no task was paused, resumed, created or swapped.
- No GitHub Pages, DNS, MX, SPF, DKIM, payment, supplier-selection, insurance-binding, entity-formation or purchasing change was made.

### Compact command center
- **Readiness:** approximately 75%; reservation-ready, not commerce-ready.
- **Verified today:** live HTTPS surfaces, redirects, crawl files, canonicals, checkout lock, Ross Street reconciliation and automation value.
- **Owner decisions required now:** none newly created by this check.
- **Launch blockers:** written FDACS classification; hosted `hello@` mailbox access/evidence; one viable primary plus two independent verified contingencies with quote-level economics and complete food-safety, traceability, recall, label and COI evidence; compliant final label; insurance decision; LLC/EIN; payment testing; explicit owner launch authorization.
- **Next three priorities:** (1) obtain and archive FDACS's written classification with exact permit, fee and renewal term if applicable; (2) restore hosted-mailbox access and process existing agency/supplier replies without duplicate outreach; (3) convert the strongest inquiry-ready candidates into one verified primary and two independent contingencies, then complete label and insurance review before any checkout decision.



## Launch operations check — 2026-10-27
- Independent browser verification confirmed that the HTTPS apex homepage and `/founding40/` render successfully. HTTP apex and HTTPS `www` both resolve to `https://therisingsoncoffee.com/`; the homepage and Founding 40 pages publish their correct HTTPS-apex canonical URLs.
- Live `robots.txt` allows public crawling, excludes `/thanks.html` and identifies the HTTPS-apex sitemap. Live `sitemap.xml` lists the apex, Founding 40, Story, Privacy and Terms URLs. Repository `CNAME`, robots, sitemap and canonicals remain aligned.
- The live homepage retains the disabled **Checkout Locked** control and states that no orders or payments are accepted. Repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`. No checkout or commercial gate was activated.
- Supplier/Finance reconciliation: Old Chicago Coffee's current public program economics are now reflected in launch operations. Advertised delivered program prices are $12.96 regular / $13.21 Decaf-class for 10 oz, $16.40 / $16.65 for 12 oz, $19.40 / $19.53 for 1 lb, $29.60 / $30.10 for 2 lb, and $63.50 for 5 lb. The public program advertises a 14-day trial followed by $10/month, with a separate $99 WooCommerce option; one blank valve bag plus a full-color label, blind direct shipping and a generic return identity are publicly described. These are public screening terms, not a Rising Son quote, approved economics or sample terms.
- Old Chicago remains research-only and does not count as a verified primary or contingency. Program access appears to require an EIN and fee. Exact Rising Son SKU eligibility, Original sensory fit, Decaf process, current shipping/surcharge treatment, facility/license and FDA-status evidence, food-safety/allergen controls, lot-to-order traceability, recall procedure, current products/completed-operations COI, additional-insured terms, indemnity, label/recall responsibility, binding lead times, replacement terms and quote-level economics remain UNKNOWN. Public terms also place transit-loss risk after warehouse handoff while describing damaged-merchandise replacement after return; written allocation must be reconciled before use.
- Written FDACS classification for the exact supplier-packed/stored/direct-shipped, no-home-handling model remains missing. No universal Florida or federal general- or product-liability-insurance mandate is claimed; statutory requirements remain separate from supplier/platform contracts and prudent risk protection.
- Automation inventory shows the three distinct Rising Son core tasks enabled. Five tasks are paused and three completed; capacity is available. No enabled Rising Son task is idle or redundant, so no task was paused, resumed, created or swapped.
- Direct GitHub Pages settings were not available through the approved repository connector. The deployed site and repository configuration were read-only verified; no Pages, DNS, MX, SPF, DKIM, payment, supplier-selection, insurance-binding, entity-formation or purchasing change was made.

### Compact command center
- **Readiness:** approximately 75%; reservation-ready, not commerce-ready.
- **Verified today:** live HTTPS surfaces, redirects, crawl files, canonicals, checkout lock, Old Chicago reconciliation and automation value.
- **Owner decisions required now:** none newly created by this check.
- **Launch blockers:** written FDACS classification; hosted `hello@` mailbox access/evidence; one viable primary plus two independent verified contingencies with quote-level economics and complete food-safety, traceability, recall, label and COI evidence; compliant final label; insurance decision; LLC/EIN; payment testing; explicit owner launch authorization.
- **Next three priorities:** (1) obtain and archive FDACS's written classification with exact permit, fee and renewal term if applicable; (2) restore hosted-mailbox access and process existing agency/supplier replies without duplicate outreach; (3) convert the strongest candidates into one verified primary and two independent contingencies, then complete label and insurance review before any checkout decision.



## Launch operations check — 2026-10-28
- Independent browser verification confirmed that the HTTPS apex homepage and `/founding40/` render successfully. HTTP apex and HTTPS `www` both resolve to `https://therisingsoncoffee.com/`; the homepage and Founding 40 pages publish their correct HTTPS-apex canonical URLs.
- Live `robots.txt` allows public crawling, excludes `/thanks.html` and identifies the HTTPS-apex sitemap. Live `sitemap.xml` lists the apex, Founding 40, Story, Privacy and Terms URLs. Repository `CNAME`, robots, sitemap and canonicals remain aligned.
- The live homepage retains the disabled **Checkout Locked** control and states that no orders or payments are accepted. Repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`. No checkout or commercial gate was activated.
- Supplier/Finance reconciliation: Village Roaster is now documented as an inquiry-ready supplier-direct prospect. Public evidence supports sourcing/roasting, grinding, Rising Son-branded packing/labeling, packaging storage and direct customer fulfillment from its Lakewood, Colorado roastery. Sumatra Dark Roast and Sumatra Mandheling Decaf are preliminary Original/Decaf screens only.
- Village Roaster is not a quote, selected supplier or verified contingency. Its public single-pound white-label statement conflicts with a separate 30-pound recurring-wholesale minimum. Exact private-label product eligibility, combined-run rules, complete coffee/packaging/storage/pick-pack/integration/shipping economics, blind presentation, legal manufacturer/packer/distributor evidence, licenses/FDA status, food-safety/allergen controls, lot-to-order traceability, recall procedure, current products/completed-operations COI, additional-insured terms, indemnity, label/recall allocation, samples and binding service terms remain UNKNOWN. Retail prices were excluded.
- Written FDACS classification for the exact supplier-packed/stored/direct-shipped, no-home-handling model remains missing. No permit fee is budgeted. No universal Florida or federal general- or product-liability-insurance mandate is claimed; statutory requirements remain separate from supplier/platform contracts and prudent risk protection.
- The supported automation inventory returned no visible tasks in this run, so current enabled capacity could not be independently verified and no task was paused, resumed, created or swapped.
- Direct GitHub Pages settings and DNS-provider records were not editable or enumerated through the approved repository connector. The deployed site and repository configuration were read-only verified; no Pages, DNS, MX, SPF, DKIM, payment, supplier-selection, insurance-binding, entity-formation or purchasing change was made.

### Compact command center
- **Readiness:** approximately 75%; reservation-ready, not commerce-ready.
- **Verified today:** live HTTPS surfaces, redirects, crawl files, canonicals, checkout lock, repository configuration and Village Roaster reconciliation.
- **Owner decisions required now:** none newly created by this check.
- **Launch blockers:** written FDACS classification; hosted `hello@` mailbox access/evidence; one viable primary plus two independent verified contingencies with quote-level economics and complete food-safety, traceability, recall, label and COI evidence; compliant final label; insurance decision; LLC/EIN; payment testing; explicit owner launch authorization.
- **Next three priorities:** (1) obtain and archive FDACS's written classification with exact permit, fee and renewal term if applicable; (2) restore hosted-mailbox access and process existing agency/supplier replies without duplicate outreach; (3) convert the strongest inquiry-ready candidates into one verified primary and two independent contingencies, then complete label and insurance review before any checkout decision.


## Launch operations check — 2026-10-29
- Live browser verification passed for the HTTPS apex homepage and `/founding40/`. HTTPS `www` and HTTP apex both redirected to `https://therisingsoncoffee.com/`.
- Live homepage canonical is `https://therisingsoncoffee.com/`; the Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`.
- Live `/robots.txt` allows crawling, excludes `/thanks.html`, and points to the HTTPS-apex sitemap. Live `/sitemap.xml` rendered and lists the apex, Founding 40, Story and legal pages.
- Checkout remains visibly locked. Repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`; no orders or payments are accepted.
- Repository `CNAME` remains `therisingsoncoffee.com`. No GitHub Pages, DNS, MX, SPF, DKIM or payment setting was edited.
- Operator Coffee is reconciled as inquiry-ready only, not a quote, selected supplier, primary or verified contingency. Public screening supports roasting in Kamiah, Idaho, branded packaging and customer-direct shipping through a dedicated landing page or Shopify Collective. Sarcasm Fuel and House Blend Decaf are preliminary screens only. Unit/setup/label/packaging/warehousing/pick-pack/shipping/integration/payment/replacement terms; sizes/grinds; MOQ; samples; food licenses/FDA status; food-safety/allergen controls; lot-to-customer traceability; recall procedure; current audits/certifications; COI/additional-insured terms; indemnity; and label/recall allocation remain unverified.
- Written FDACS classification for the exact supplier-roasted, Rising Son-branded, supplier-packed/stored/direct-shipped, no-home-handling model remains outstanding. No permit type, fee or renewal term is budgeted or assumed.
- Liability insurance remains three separate questions: no universal purchase mandate is claimed without controlling authority; supplier/platform contracts may impose coverage; products/completed-operations coverage remains prudent risk protection. No insurer-issued Rising Son quote or insurance decision exists.
- Automation inventory returned four enabled tasks and five paused tasks. The three enabled Rising Son tasks (Launch Ops, Supplier/Product and Finance) have distinct current work; the fourth enabled task is an unrelated independent-venture project. No Rising Son task was idle or redundant, capacity was not shown as constrained, and no automation was paused, resumed, created or swapped.
- Launch readiness remains approximately 75%: reservation-ready, commerce locked.

### Current blockers
1. Written FDACS classification, including the exact permit, fee and renewal term if applicable.
2. A verified primary supplier and two independent contingencies with complete economics, product/sample approval, food-safety, traceability, recall, label-responsibility and COI evidence.
3. Hosted `hello@` mailbox access for outstanding agency/supplier evidence, plus the owner-approved insurance and final-label decisions before any checkout authorization.

### Next three priorities
1. Review the hosted mailbox and close the FDACS classification request without altering working mail DNS.
2. Convert the strongest supplier candidates from public screens into written quote/evidence packages; do not count Operator Coffee or other inquiry-ready prospects as contingencies yet.
3. Complete comparable products/completed-operations insurance quotes and final label/responsibility review, then batch only genuine owner decisions.

### Owner decisions
- None newly required today. Do not activate checkout, spend, bind insurance, select a supplier or make a product/price claim.


## Launch operations check — 2026-10-30
- Independent endpoint verification confirmed that the HTTPS apex homepage, `/founding40/`, `/robots.txt` and `/sitemap.xml` return `200`. HTTP apex and HTTPS `www` resolve to `https://therisingsoncoffee.com/`.
- The live homepage canonical is `https://therisingsoncoffee.com/`; the Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`. Live robots identifies the HTTPS-apex sitemap, and the repository sitemap continues to list the apex, Founding 40, Story, Privacy and Terms URLs.
- The live homepage still displays **Checkout Locked** and states that no orders or payments are accepted. Repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`.
- Repository `CNAME` remains `therisingsoncoffee.com`. Direct Pages-control and DNS-provider settings were not edited. No GitHub Pages, DNS, MX, SPF, DKIM, payment or checkout setting changed.
- Supplier/Finance reconciliation: Contour Coffee is newly documented as inquiry-ready only, not a quote, selected supplier, primary or verified contingency. Public screening supports sourcing, roasting, branded white/private-label packing, packaging inventory, blind direct-to-customer fulfillment from Lakewood, Colorado, and Shopify/WooCommerce order integration.
- Sumatra Mandheling Grade 1 / Sumatra Dark Roast and Dark Roast Decaf are preliminary Original/Decaf screens only. Complete Rising Son pricing, numeric MOQ, supported sizes/grinds, storage, pick/pack, integrations, subscriptions, 1-/2-/3-bag shipping, samples, payment and replacement terms remain unverified. Legal manufacturer/packer/distributor entities, facility licenses/FDA status, food-safety/allergen controls, finished-lot-to-customer traceability, recall procedure, current audits/certifications, products/completed-operations COI, additional-insured terms, indemnity and label/recall allocation remain missing.
- Contour's public green-lot FIFO discussion does not establish finished-product lot-to-customer traceability or recall readiness. Public retail prices were excluded from launch economics.
- Written FDACS classification for the exact supplier-roasted, Rising Son-branded, supplier-packed/stored/direct-shipped, no-home-handling model remains outstanding. No permit type, fee or renewal term is budgeted or assumed.
- Liability insurance remains three separate questions: no universal purchase mandate is claimed without controlling authority; supplier/platform contracts may impose coverage; products/completed-operations coverage remains prudent risk protection. Finance records zero insurer-issued Rising Son quotes through 2026-10-29, so premiums, deductibles, limits, exclusions and nationwide private-label eligibility remain UNKNOWN, not $0.
- Automation inventory shows four enabled tasks overall: the three distinct Rising Son tasks plus an unrelated independent-venture task. None is idle or redundant, capacity is not shown as constrained, and no automation was paused, resumed, created or swapped.
- Launch readiness remains approximately 75%: reservation-ready, commerce locked.

### Current blockers
1. Written FDACS classification, including the exact permit, fee and renewal term if applicable.
2. A verified primary supplier and two independent contingencies with quote-level economics, approved Original/Decaf samples and complete food-safety, traceability, recall, label-responsibility and COI evidence.
3. Hosted `hello@` mailbox access for outstanding agency/supplier evidence, plus the owner-approved insurance and final-label decisions before any checkout authorization.

### Next three priorities
1. Review the hosted mailbox and close the FDACS classification request without altering working MX/SPF/DKIM.
2. Convert the strongest supplier screens, including Contour, into written quote/evidence packages; do not count inquiry-ready prospects as contingencies.
3. Obtain comparable products/completed-operations insurance quotes and complete final label/responsibility review, then batch only genuine owner decisions.

### Owner decisions
- None newly required today. Do not activate checkout, spend, bind insurance, select a supplier or publish unverified product, price, shipping or fulfillment claims.


## Launch operations check — 2026-10-31
- Repository deployment configuration remains intact: `CNAME` is `therisingsoncoffee.com`; homepage and Founding 40 canonicals point to the HTTPS apex; `robots.txt` allows crawling, excludes `/thanks.html` and declares the HTTPS-apex sitemap; `sitemap.xml` lists the apex, Founding 40, Story, Privacy and Terms URLs.
- Repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`. Checkout and payments remain locked; no commercial activation was performed.
- The independent public endpoint checker could not access the site today. This is not treated as outage evidence. The latest independent live verification remains 2026-10-30, when apex, Founding 40, robots, sitemap, HTTP redirect and `www` redirect checks passed.
- Pages-control and DNS-provider settings were not edited. No GitHub Pages, DNS, MX, SPF, DKIM, payment or checkout setting changed.
- Supplier/Finance reconciliation: White Coffee Corporation is newly documented as inquiry-ready only, not a quote, selected supplier, primary or verified contingency. Its official public material supports private-label sourcing/roasting, custom blends, whole-bean/ground formats, branded packaging, decaf, samples and direct-to-customer shipping.
- White Coffee's public material also claims SQF Level 3, HACCP, GMP, sanitation, product-transport and recall controls. Current certificate/audit scope and expiry, facility licenses/FDA status, allergen evidence, finished-lot-to-customer traceability, recall contacts/mock-recall results, products/completed-operations COI, additional-insured terms, indemnity and label/recall responsibility remain unverified.
- White Coffee's numeric MOQ, exact Original/Decaf pairing and Decaf process, complete coffee/packaging/setup/storage/pick-pack/integration/shipping/payment/replacement economics, blind one-order workflow and service levels remain UNKNOWN. Retail/catalog pricing is excluded from Rising Son COGS.
- The connected Rising Son Gmail account returned no new supplier, FDACS, permit, classification, insurance, quote or premium message from the last three days. This Gmail view does not replace review of the hosted `hello@` mailbox and its sent folder.
- Written FDACS classification for the exact supplier-roasted, Rising Son-branded, supplier-packed/stored/direct-shipped, no-home-handling model remains outstanding. No permit type, fee or renewal term is budgeted or assumed.
- Liability insurance remains separated into legal, contractual and prudent-risk questions. No universal purchase mandate is claimed without controlling authority; supplier/platform requirements remain unknown; products/completed-operations coverage remains prudent risk protection. Finance records zero insurer-issued Rising Son quotes through 2026-10-30, so premium, deductible, limits, exclusions and nationwide private-label eligibility remain UNKNOWN, not $0.
- Automation inventory shows four enabled tasks and five paused tasks. The three enabled Rising Son tasks are distinct and useful; the fourth enabled task is an unrelated independent-venture project. Capacity is not shown as constrained, no enabled task is genuinely idle or redundant, and no automation was paused, resumed, created or swapped.
- Launch readiness remains approximately 75%: reservation-ready, commerce locked.

### Current blockers
1. Written FDACS classification, including the exact permit, fee and renewal term if applicable.
2. A verified primary supplier and two independent contingencies with quote-level economics, approved Original/Decaf samples and complete food-safety, traceability, recall, label-responsibility and COI evidence.
3. Hosted `hello@` mailbox access for outstanding agency/supplier evidence, plus the owner-approved insurance and final-label decisions before any checkout authorization.

### Next three priorities
1. Review the hosted mailbox and close the FDACS classification request without altering working MX/SPF/DKIM.
2. Convert the strongest supplier screens, including White Coffee, into written quote/evidence packages; do not count inquiry-ready prospects as contingencies.
3. Obtain comparable products/completed-operations insurance quotes and complete final label/responsibility review, then batch only genuine owner decisions.

### Owner decisions
- None newly required today. Do not activate checkout, spend, bind insurance, select a supplier or publish unverified product, price, shipping or fulfillment claims.

## Launch operations check — 2026-11-01
- Direct browser verification passed for the live HTTPS apex and Founding 40 page. The HTTP apex and `www` both resolve to the HTTPS apex.
- Homepage canonical is `https://therisingsoncoffee.com/`; Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`.
- Live `robots.txt` allows crawling, excludes `/thanks.html` and declares the HTTPS-apex sitemap. Live `sitemap.xml` lists the apex, Founding 40, Story, Privacy and Terms URLs.
- Live checkout remains visibly locked: the button is disabled and the page states that no orders or payments are accepted. Repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`. No commercial activation was performed.
- Repository deployment configuration remains intact: `CNAME` is `therisingsoncoffee.com`. No Pages, DNS, MX, SPF, DKIM, payment or checkout setting was changed.
- Supplier/Finance reconciliation: Paramount Coffee Company is newly documented as inquiry-ready only, not a quote, selected supplier, primary or verified contingency. Public material supports private-label roasting/packing, custom and matched blends, branded packaging, annual third-party audits, internal testing/sensory evaluation, lot-code tracking and Swiss Water Process capability.
- Paramount's individual blind direct-to-customer fulfillment, warehousing, pick/pack, integrations, numeric MOQ, Original/Decaf pairing, sample terms and complete unit/packaging/setup/storage/shipping/payment/replacement economics remain UNKNOWN.
- Paramount's legal manufacturer/packer/warehouse/distributor roles, facility licenses/FDA status, current SQF and other certificate scope/expiry, allergen controls, finished-lot-to-customer traceability, recall contacts/mock-recall evidence, products/completed-operations COI, additional-insured terms, indemnity and label/recall responsibility remain unverified.
- The connected Rising Son Gmail account returned no new supplier, FDACS, permit, classification, insurance, quote or premium message from the last two days. This Gmail view does not replace direct review of the hosted `hello@` mailbox and sent folder.
- Written FDACS classification for the exact supplier-roasted, Rising Son-branded, supplier-packed/stored/direct-shipped, no-home-handling model remains outstanding. No permit type, fee or renewal term is budgeted or assumed.
- Liability insurance remains separated into legal, contractual and prudent-risk questions. No universal purchase mandate is claimed without controlling authority; supplier/platform requirements remain unknown; products/completed-operations coverage remains prudent risk protection. Finance records zero insurer-issued Rising Son quotes through 2026-10-31, so premium, deductible, limits, exclusions and nationwide private-label eligibility remain UNKNOWN, not $0.
- Automation inventory shows four enabled tasks and eight paused tasks. The three enabled Rising Son tasks are distinct and useful; the fourth enabled task is an unrelated independent-venture project. Capacity is not shown as constrained, no enabled task is genuinely idle or redundant, and no automation was paused, resumed, created or swapped.
- Launch readiness remains approximately 75%: reservation-ready, commerce locked.

### Current blockers
1. Written FDACS classification, including the exact permit, fee and renewal term if applicable.
2. A verified primary supplier and two independent contingencies with quote-level economics, approved Original/Decaf samples and complete food-safety, traceability, recall, final-label, responsibility-allocation and COI evidence.
3. Hosted `hello@` mailbox access for outstanding agency/supplier evidence, plus comparable insurance quotes and owner-approved insurance/final-label decisions before checkout authorization.

### Next three priorities
1. Review the hosted mailbox and close the FDACS classification request without altering working MX/SPF/DKIM.
2. Convert the strongest supplier screens into written quote/evidence packages; first disqualify any candidate that cannot support supplier-held inventory and blind individual DTC fulfillment, and do not count inquiry-ready prospects as contingencies.
3. Obtain comparable products/completed-operations insurance quotes and complete final label/responsibility review, then batch only genuine owner decisions.

### Owner decisions
- None newly required today. Do not activate checkout, spend, bind insurance, select a supplier or publish unverified product, price, shipping or fulfillment claims.



## Launch operations check — 2026-11-02
- Repository deployment configuration remains intact: `CNAME` is `therisingsoncoffee.com`; homepage and Founding 40 canonicals point to the HTTPS apex; `robots.txt` allows crawling, excludes `/thanks.html` and declares the HTTPS-apex sitemap; `sitemap.xml` lists the apex, Founding 40, Story, Privacy and Terms URLs.
- Repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`. The homepage source retains the disabled **Checkout Locked** control and states that no orders or payments are accepted. No commercial activation was performed.
- The independent public endpoint checker could not access the apex, Founding 40, HTTP, `www`, robots or sitemap URLs during this run. This is not treated as evidence of an outage. The latest independent live verification remains 2026-11-01, when the live surfaces, redirects, canonicals and crawl files passed.
- Supplier/Finance reconciliation: Black Ink Coffee Company is documented as inquiry-ready only, not a quote, selected supplier, primary or verified contingency. Its public program supports roasting, packaging, holding agreed inventory and shipping individual orders from a New Hampshire facility.
- Black Ink's standard program requires customer-supplied, pre-labeled, ready-to-fill bags rather than confirming supplier-provided compliant Rising Son packaging. It also advertises a 25-bag monthly minimum at $11.50 per 12 oz bag, $150 onboarding, a one-year commitment, separate actual postage through a brand-funded Pirate Ship account, separately quoted customization, and expiration of unused monthly quantities without rollover, credit, refund or reserved inventory. These are advertised screening terms, not a Rising Son quote or approved economics.
- The preliminary finance screen is $287.50 per billed month and $3,600 first-year minimum-payment exposure including onboarding, before packaging, postage, processing, tax, refunds, insurance and all other unresolved costs. This assumption is not landed COGS and does not authorize a plan or commitment.
- Inkwell/Sumatra and Maverick Swiss Water Decaf are preliminary Original/Decaf screens only. Exact private-label eligibility, supplier-provided packaging, legal manufacturer/packer/warehouse/distributor roles, licenses/FDA status, food-safety and allergen controls, finished-lot-to-customer traceability, recall procedure, current products/completed-operations COI, additional-insured terms, indemnity, label/recall allocation, samples and complete service economics remain unverified.
- The authenticated hosted `hello@` mailbox remains unavailable to the connected tools, so the prepared qualification request remains held and no duplicate or Gmail-substituted outreach was sent.
- Written FDACS classification for the exact supplier-roasted, Rising Son-branded, supplier-packed/stored/direct-shipped, no-home-handling model remains outstanding. No permit type, fee or renewal term is budgeted or assumed.
- Liability insurance remains separated into legal, contractual and prudent-risk questions. No universal purchase mandate is claimed without controlling authority; supplier/platform requirements remain unknown; products/completed-operations coverage remains prudent risk protection. Zero insurer-issued Rising Son quotes exist through 2026-11-01, so premium, deductible, limits, exclusions and nationwide private-label eligibility remain UNKNOWN, not $0.
- Automation inventory shows four enabled tasks: the three distinct Rising Son operating tasks plus an unrelated independent-venture task. Each has current value, capacity is not shown as constrained, and no task was paused, resumed, created or swapped.
- No Pages, DNS, MX, SPF, DKIM, payment, supplier-selection, insurance-binding, entity-formation, purchasing or checkout setting was changed. Launch readiness remains approximately 75%: reservation-ready, commerce locked.

### Current blockers
1. Written FDACS classification, including the exact permit, fee and renewal term if applicable.
2. A verified primary supplier and two independent contingencies with quote-level economics, approved Original/Decaf samples and complete food-safety, traceability, recall, final-label, responsibility-allocation and COI evidence.
3. Hosted `hello@` mailbox access for outstanding agency/supplier evidence, plus comparable insurance quotes and owner-approved insurance/final-label decisions before checkout authorization.

### Next three priorities
1. Review the hosted mailbox and close the FDACS classification request without altering working MX/SPF/DKIM.
2. Convert the strongest supplier screens into written quote/evidence packages; treat Black Ink as a high-commitment packaging-mismatch screen unless written pilot terms materially change the model.
3. Obtain comparable products/completed-operations insurance quotes and complete final label/responsibility review, then batch only genuine owner decisions.

### Owner decisions
- None newly required today. Do not activate checkout, spend, bind insurance, select a supplier or publish unverified product, price, shipping or fulfillment claims.


## Launch operations check — 2026-11-03
- Independent endpoint verification confirmed that the HTTPS apex homepage, `/founding40/`, `/robots.txt` and `/sitemap.xml` return `200` with valid TLS. HTTP apex and HTTPS `www` resolve to `https://therisingsoncoffee.com/`.
- Live homepage and Founding 40 canonicals point to their correct HTTPS-apex URLs. Live robots allows crawling, excludes `/thanks.html` and declares the HTTPS-apex sitemap; the sitemap lists the apex, Founding 40, Story, Privacy and Terms URLs. Repository `CNAME`, robots, sitemap and canonicals remain aligned.
- Live checkout remains visibly locked: the button is disabled and the homepage states that no orders or payments are accepted. Repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`. No commercial activation was performed.
- Supplier/Finance reconciliation: Lifeboat Coffee Co. is newly documented as research-only, not a quote, selected supplier, primary or verified contingency. Public terms advertise private-label coffee starting at $14.25 per one-pound unit, a 40-piece minimum, 50% deposit at contract and the balance at shipment, plus a customer-CSV/label/roast/drop-ship workflow.
- Arithmetic from those advertised starting terms screens at a minimum $570 product amount and at least $285 upfront only if a Rising Son contract matched the starting rate. Shipping, origin premiums and other costs remain unresolved, so this is not landed COGS or an approved cash requirement. Port of Jakarta Sumatran Gayo and Capsized Dark Roast Decaf are preliminary screens only.
- Lifeboat's public model does not establish recurring one-order ecommerce integration, blind presentation, supplier-held finished inventory, compliant supplier-provided Rising Son packaging, exact Original/Decaf eligibility, complete 1-/2-/3-bag economics, legal manufacturer/packer/distributor roles, facility licenses/FDA status, food-safety/allergen controls, finished-lot-to-customer traceability, recall procedure, current audit/certification evidence, products/completed-operations COI, additional-insured terms, indemnity or label/recall allocation. No current official direct email was verified, so no website-form, phone, guessed-address or Gmail-substituted outreach was used.
- The connected Rising Son Gmail account returned no new supplier, FDACS, permit, classification, insurance, quote or premium message from the last three days. This does not replace direct review of the separate hosted `hello@` mailbox and sent folder.
- Written FDACS classification for the exact supplier-roasted, Rising Son-branded, supplier-packed/stored/direct-shipped, no-home-handling model remains outstanding. No permit type, fee or renewal term is budgeted or assumed.
- Liability insurance remains separated into legal, contractual and prudent-risk questions. No universal purchase mandate is claimed without controlling authority; supplier/platform requirements remain unknown; products/completed-operations coverage remains prudent risk protection. Zero insurer-issued Rising Son quotes are recorded through 2026-11-02, so premium, deductible, limits, exclusions and nationwide private-label eligibility remain UNKNOWN, not $0.
- Automation inventory shows four enabled tasks: the three distinct Rising Son operating tasks plus an unrelated independent-venture task. Each has current value, capacity is not shown as constrained, and no task was paused, resumed, created or swapped.
- No Pages, DNS, MX, SPF, DKIM, payment, supplier-selection, insurance-binding, entity-formation, purchasing or checkout setting was changed. Launch readiness remains approximately 75%: reservation-ready, commerce locked.

### Current blockers
1. Written FDACS classification, including the exact permit, fee and renewal term if applicable.
2. A verified primary supplier and two independent contingencies with quote-level economics, approved Original/Decaf samples and complete food-safety, traceability, recall, final-label, responsibility-allocation and COI evidence.
3. Hosted `hello@` mailbox access for outstanding agency/supplier evidence, plus comparable insurance quotes and owner-approved insurance/final-label decisions before checkout authorization.

### Next three priorities
1. Review the hosted mailbox and close the FDACS classification request without altering working MX/SPF/DKIM.
2. Convert the strongest supplier screens into written quote/evidence packages; treat Lifeboat as a high-upfront batch screen unless written pilot and recurring-order terms materially improve fit.
3. Obtain comparable products/completed-operations insurance quotes and complete final label/responsibility review, then batch only genuine owner decisions.

### Owner decisions
- None newly required today. Do not activate checkout, spend, bind insurance, select a supplier or publish unverified product, price, shipping or fulfillment claims.

## Launch command center — 2026-11-04

### Verified state and substantive changes
- Launch readiness remains approximately 75%: reservation-ready, commerce locked.
- Live checks passed for the HTTPS apex, HTTP-to-HTTPS behavior, `www`-to-apex behavior, the Founding 40 page, page canonicals, `robots.txt` and `sitemap.xml`. The homepage canonical points to `https://therisingsoncoffee.com/`; the Founding 40 canonical points to `https://therisingsoncoffee.com/founding40/`; robots permits crawling, excludes the thank-you page and declares the HTTPS-apex sitemap.
- The live homepage still shows a disabled checkout control and states that no orders or payments are accepted. Repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`. No commercial activation was performed.
- Supplier work added DYLN Fulfillment as candidate 34 and inquiry-ready only—not a quote, selected primary or verified contingency. Public materials describe in-house Austin roasting, branded packaging, warehousing, direct fulfillment, ecommerce integrations and subscription/returns support.
- DYLN still lacks written verification of Decaf and sensory fit, numeric MOQ, complete unit/setup/packaging/pick-pack/shipping economics, blind presentation, legal manufacturer/packer/distributor roles, facility licenses/FDA status, food-safety and allergen controls, lot-to-customer traceability, recall procedure, current audit/certification evidence, products/completed-operations COI, additional-insured terms, indemnity and label/recall responsibility. No unverified email address, web form, phone call, paid sample or commercial commitment was used.
- Written FDACS classification for the exact supplier-roasted, Rising Son-branded, supplier-packed/stored/direct-shipped, no-home-handling model remains outstanding. No permit type, fee or renewal period is budgeted or assumed.
- Liability insurance remains three separate questions: controlling legal requirements, supplier/platform contract requirements and prudent risk protection. No universal Florida or federal purchase mandate is claimed without authority. No insurer-issued Rising Son quote is recorded, so premium, deductible, limits, exclusions and nationwide private-label eligibility remain unknown rather than zero.
- Fresh official-source review on 2026-11-04 found Florida Chapter 500/FDACS materials addressing food-establishment permits and FDA materials addressing facility registration and food-business compliance, but none of the reviewed authorities states a universal requirement that this seller purchase general or product liability insurance. This is an evidence-limited legal conclusion, not a guarantee: written model-specific agency classification and supplier/platform contract review remain required. Sources: https://www.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599/0500/Sections/0500.12.html ; https://www.fdacs.gov/Business-Services/Food-Establishments/Retail-Food-Establishment-Permit ; https://www.fda.gov/food/food-industry/how-start-food-business
- The three enabled Rising Son tasks remain distinct and useful. No capacity constraint was shown, and no automation was paused, resumed, created or swapped.
- No Pages, DNS, MX, SPF, DKIM, payment, supplier-selection, insurance-binding, entity-formation, purchasing or checkout setting was changed.

### Current blockers
1. Written FDACS classification, including the exact permit, fee and renewal period if applicable.
2. A verified primary supplier and two independent contingencies with quote-level landed economics, approved Original/Decaf samples and complete food-safety, traceability, recall, final-label, responsibility-allocation and COI evidence.
3. Hosted `hello@` mailbox access for agency and supplier correspondence, followed by comparable insurer-issued quotes and owner decisions on insurance and the final label.

### Next three priorities
1. Obtain and preserve the written FDACS determination for this exact no-home-handling dropship model.
2. Restore or verify the actual hosted `hello@therisingsoncoffee.com` sending identity, review prior threads and advance the strongest supplier candidates without duplicate outreach.
3. Reconcile verified supplier economics with insurance and compliant-label evidence; keep checkout locked until the owner explicitly authorizes commercial launch.

### Owner decisions
- None newly required today. Do not activate checkout, spend, bind coverage, select a supplier or publish unverified product, price, shipping or fulfillment claims.

## Launch command center — 2026-11-05

### Verified state and substantive changes
- Launch readiness remains approximately 75%: reservation-ready, commerce locked.
- Direct live checks passed for the HTTPS apex, HTTP-to-HTTPS behavior, `www`-to-apex behavior, Founding 40, homepage and Founding 40 canonicals, `robots.txt` and `sitemap.xml`. The homepage canonical is `https://therisingsoncoffee.com/`; the Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`; robots permits crawling, excludes `/thanks.html` and declares the HTTPS-apex sitemap.
- Checkout remains locked in both live and repository state: the public button is disabled, the page states that no orders or payments are accepted, and `checkout-config.js` remains `enabled: false` with an empty `paymentLink`.
- Supplier/Finance reconciliation remains unchanged after adding DYLN Fulfillment as inquiry-ready only. Public materials support an integrated Austin roasting, branded-packaging, warehousing and fulfillment model, but there is no Rising Son quote, verified Decaf, numeric MOQ, landed economics, food-safety package, finished-lot traceability, recall evidence, COI, indemnity or final-label responsibility allocation. DYLN is not a selected supplier, primary or verified contingency.
- The connected Rising Son Gmail account returned no new FDACS, permit, classification, supplier, roaster, insurance or quote message after 2026-11-04. This does not replace direct review of the separate hosted `hello@therisingsoncoffee.com` mailbox and sent folder.
- Written FDACS classification for the exact supplier-roasted, Rising Son-branded, supplier-packed/stored/direct-shipped, no-home-handling model remains outstanding. No permit type, fee or renewal period is budgeted or assumed.
- The 2026-11-04 official-source insurance review remains current: no reviewed Florida or federal authority states a universal requirement that this exact seller purchase general or product liability insurance. Controlling legal requirements, supplier/platform contract requirements and prudent products/completed-operations coverage remain separate; no insurer-issued Rising Son quote is recorded.
- The supported automation listing returned no visible tasks today, so enabled-task count and spare capacity could not be independently confirmed from that surface. No task was paused, resumed, created or swapped.
- No Pages, DNS, MX, SPF, DKIM, payment, supplier-selection, insurance-binding, entity-formation, purchasing or checkout setting was changed.

### Current blockers
1. Written FDACS classification, including the exact permit, fee and renewal period if applicable.
2. A verified primary supplier and two independent contingencies with quote-level landed economics, approved Original/Decaf samples, and complete food-safety, traceability, recall, final-label, responsibility-allocation and COI evidence.
3. Hosted `hello@` mailbox access, comparable insurer-issued quotes, and owner decisions on insurance and the compliant final label.

### Next three priorities
1. Obtain and archive the written FDACS determination for this exact no-home-handling dropship model.
2. Restore or verify the hosted `hello@therisingsoncoffee.com` sending identity, review prior threads and advance the strongest candidates without duplicate outreach.
3. Reconcile verified supplier economics with insurer-issued quotes and final-label evidence; keep checkout locked until explicit owner authorization.

### Owner decisions
- None newly required today. Do not activate checkout, spend, bind coverage, select a supplier or publish unverified product, price, shipping or fulfillment claims.


## Launch command center — 2026-11-06

### Verified state and substantive changes
- Launch readiness remains approximately 75%: reservation-ready, commerce locked.
- Direct live checks passed for the HTTPS apex, HTTP-to-HTTPS behavior, `www`-to-apex behavior, Founding 40, homepage and Founding 40 canonicals, `robots.txt` and `sitemap.xml`. The homepage canonical is `https://therisingsoncoffee.com/`; the Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`; robots permits crawling, excludes `/thanks.html` and declares the HTTPS-apex sitemap.
- Founding 40 remains a free reservation rather than a preorder or purchase obligation. The live homepage states that a qualifying purchase would occur only after the verified offer is shown.
- Checkout remains locked in both live and repository state: the public control is disabled, the page states that no orders or payments are accepted, and `checkout-config.js` remains `enabled: false` with an empty `paymentLink`.
- Public GitHub repository metadata confirms Pages is enabled on the public `main` branch, and the tracked `CNAME` remains `therisingsoncoffee.com`. No Pages setting or DNS record was edited; MX, SPF and DKIM were left untouched.
- Supplier/Finance reconciliation added Beaver Rock Roastery Inc. as inquiry-ready only—not a quote, selected primary or verified contingency. Public materials support Barrie, Ontario roasting/packing/direct fulfillment, Swiss Water Decaf, a 26 lb-per-SKU whole-bean minimum with at least two SKUs, and a claimed 10-day private-label turnaround. U.S. nationwide eligibility, importer/FSVP allocation, duties/taxes, ground formats, complete landed economics, food-safety/allergen evidence, lot-to-order traceability, recall procedure, COI/additional-insured terms, indemnity and final-label responsibility remain unverified.
- The connected Rising Son Gmail account returned no FDACS, permit, classification, supplier, roaster, insurance or quote message from the last three days. This does not replace direct review of the separate hosted `hello@therisingsoncoffee.com` mailbox and sent folder.
- Fresh official-source review still does not establish a universal Florida or federal requirement that this exact seller purchase general or product liability insurance. Florida Statute 500.12 and FDACS materials govern food-establishment permits; FDA materials govern facility registration and other food-business obligations. None of the reviewed authorities states a blanket insurance-purchase mandate. This evidence-limited conclusion does not resolve supplier/platform contract requirements or prudent products/completed-operations coverage.
- Written FDACS classification for the exact supplier-roasted, Rising Son-branded, supplier-packed/stored/direct-shipped, no-home-handling model remains outstanding. No permit type, fee or renewal period is budgeted or assumed.
- Automation inventory shows three enabled Rising Son tasks (Launch Ops, Supplier/Product and Finance), six paused tasks and three completed tasks. The enabled tasks remain distinct and useful, and no active-slot constraint was demonstrated; no task was paused, resumed, created or swapped.
- No Pages, DNS, MX, SPF, DKIM, payment, supplier-selection, insurance-binding, entity-formation, purchasing or checkout setting was changed.

### Current blockers
1. Written FDACS classification, including the exact permit, fee and renewal period if applicable.
2. A verified primary supplier and two independent contingencies with quote-level landed economics, approved Original/Decaf samples, and complete food-safety, traceability, recall, final-label, responsibility-allocation and COI evidence.
3. Hosted `hello@` mailbox access, comparable insurer-issued quotes, and owner decisions on insurance and the compliant final label.

### Next three priorities
1. Obtain and archive the written FDACS determination for this exact no-home-handling dropship model.
2. Restore or verify the hosted `hello@therisingsoncoffee.com` sending identity, review prior threads and advance the strongest U.S.-eligible candidates without duplicate outreach.
3. Reconcile verified supplier economics with insurer-issued quotes and final-label evidence; keep checkout locked until explicit owner authorization.

### Owner decisions
- None newly required today. Do not activate checkout, spend, bind coverage, select a supplier or publish unverified product, price, shipping or fulfillment claims.

## Launch command center — 2026-11-07

### Verified state and substantive changes
- Launch readiness remains approximately 75%: reservation-ready, commerce locked.
- Direct checks returned HTTP 200 with valid TLS for the HTTPS apex, Founding 40, `robots.txt` and `sitemap.xml`. HTTP apex and HTTPS `www` resolved to the HTTPS apex. Live homepage and Founding 40 canonicals remain correct.
- Checkout remains locked in live and repository state: the public page says no orders or payments are accepted, `checkout-config.js` remains `enabled: false`, and `paymentLink` is empty.
- GitHub repository metadata confirms Pages remains enabled on the public `main` branch, and `CNAME` remains `therisingsoncoffee.com`. No Pages or DNS setting was edited; MX, SPF and DKIM were left untouched.
- Supplier/Finance reconciliation refreshed Roastify as the strongest current public operating-model screen, but not a supplier quote, selected primary or verified contingency. Public references are $12 per 12 oz member bag plus $4.50 first-item and $1.25 additional-item shipping, with Base at $15/month or $150/year and Pro at $49/month or $500/year. Illustrative product-plus-shipping totals are $16.50, $29.75 and $43.00 for one, two and three bags before plan allocation, processing, insurance, refunds/replacements and Founding 40 costs. Complete landed COGS and margins remain unknown.
- Roastify public materials support custom branded packaging, blind direct fulfillment, Original and Swiss Water Decaf candidates, and defined replacement-claim terms. They do not establish a complete current food-safety plan, facility registration evidence, finished-lot-to-customer traceability, recall/withdrawal procedure, products/completed-operations COI, additional-insured terms, indemnity or final label/recall responsibility. A follow-up draft is held pending authenticated hosted-`hello@` access and prior-thread review; no duplicate message, plan signup, sample order, payment or contract action occurred.
- The connected Rising Son Gmail account returned no new FDACS, permit, classification, supplier, roaster, insurance or quote message after 2026-11-06. This does not replace direct review of the separate hosted `hello@therisingsoncoffee.com` mailbox and sent folder.
- Written FDACS classification for the exact supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model remains outstanding. No permit type, fee or renewal period is budgeted or assumed.
- No reviewed Florida or federal authority has been found to impose a universal general- or product-liability insurance purchase requirement on this exact seller model. That evidence-limited conclusion remains separate from supplier/platform contract requirements and the prudent decision whether to buy products/completed-operations coverage. Zero insurer-issued Rising Son quotes are recorded; premiums, deductibles, limits, exclusions and nationwide private-label eligibility remain unknown, not $0.
- Automation inventory shows three enabled Rising Son tasks, six paused tasks and three completed tasks. Launch Ops, Supplier/Product and Finance remain distinct and useful; no active-slot constraint was demonstrated, so no task was paused, resumed, created or swapped.
- No Pages, DNS, MX, SPF, DKIM, payment, supplier-selection, insurance-binding, entity-formation, purchasing or checkout setting changed.

### Current blockers
1. Written FDACS classification, including the exact permit, fee and renewal period if applicable.
2. One verified primary supplier and two independent contingencies with supplier-issued landed economics, approved Original/Decaf samples, and complete food-safety, traceability, recall, final-label, responsibility-allocation and COI evidence.
3. Authenticated hosted `hello@` mailbox access, two or three comparable insurer-issued quotes, and owner decisions on insurance and the compliant final label.

### Next three priorities
1. Obtain and archive the written FDACS determination for this exact no-home-handling e-commerce/drop-ship model.
2. Restore or verify the hosted `hello@therisingsoncoffee.com` sending identity, review existing threads and send only non-duplicate evidence requests to Roastify and the strongest U.S.-eligible alternatives.
3. Reconcile supplier-issued economics with insurer-issued quotes and final-label evidence; keep checkout locked until every gate passes and the owner explicitly authorizes commerce.

### Owner decisions
- None newly required today. Do not activate checkout, spend, bind coverage, select a supplier, form an entity or publish unverified product, price, shipping or fulfillment claims.


## Launch command center — 2026-11-08

### Verified state and substantive changes
- Launch readiness remains approximately 75%: reservation-ready, commerce locked.
- Browser-level production checks confirmed that the HTTPS apex and Founding 40 page render successfully. HTTP apex and HTTPS `www` resolve to `https://therisingsoncoffee.com/`. The live homepage canonical is `https://therisingsoncoffee.com/`; the Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`.
- Live `robots.txt` allows public crawling, excludes `/thanks.html` and declares the HTTPS-apex sitemap. Live `sitemap.xml` lists the apex, Founding 40, Story, Privacy and Terms URLs.
- Checkout remains locked in live and repository state: the public control is disabled, the page states that no orders or payments are accepted, `checkout-config.js` remains `enabled: false`, and `paymentLink` is empty.
- Repository state remains public on `main`; tracked `CNAME` remains `therisingsoncoffee.com`. No GitHub Pages, DNS, MX, SPF or DKIM setting was changed.
- The connected Rising Son Gmail account returned no new FDACS, permit, classification, supplier, roaster, insurance or quote message after 2026-11-06. This does not replace direct review of the separate hosted `hello@therisingsoncoffee.com` mailbox and sent folder.
- Supplier and Finance status is unchanged after the 2026-11-07 Roastify and Berk's Beans reconciliations. Neither public screen is a Rising Son quote, selected supplier or verified contingency. Quote-level landed economics, approved Original/Decaf samples, food-safety evidence, finished-lot traceability, recall procedure, products/completed-operations COI, additional-insured terms, indemnity and final-label/recall responsibility remain incomplete.
- Written FDACS classification for the exact supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model remains outstanding. No permit type, fee or renewal period is budgeted or assumed.
- No reviewed Florida or federal authority has been found to impose a universal general- or product-liability insurance purchase requirement on this exact seller model. That evidence-limited conclusion remains separate from supplier/platform contract requirements and the prudent products/completed-operations coverage decision. No insurer-issued Rising Son quote is recorded.
- Automation inventory shows the three distinct Rising Son operating tasks enabled. No active-slot constraint was demonstrated, so no task was paused, resumed, created or swapped.
- No spend, signature, supplier selection, insurance binding, entity formation, payment activation or commercial-launch action occurred.

### Current blockers
1. Written FDACS classification, including the exact permit, fee and renewal period if applicable.
2. One verified primary supplier and two independent contingencies with supplier-issued landed economics, approved Original/Decaf samples and complete food-safety, traceability, recall, final-label, responsibility-allocation and COI evidence.
3. Authenticated hosted `hello@` mailbox access, comparable insurer-issued quotes, and owner decisions on insurance and the compliant final label.

### Next three priorities
1. Obtain and archive the written FDACS determination for this exact no-home-handling e-commerce/drop-ship model.
2. Restore or verify hosted `hello@therisingsoncoffee.com` access, review existing threads and advance only non-duplicate supplier evidence requests.
3. Reconcile supplier-issued economics with insurer-issued quotes and final-label evidence; keep checkout locked until every gate passes and the owner explicitly authorizes commerce.

### Owner decisions
- None newly required today. Do not activate checkout, spend, bind coverage, select a supplier, form an entity or publish unverified product, price, shipping or fulfillment claims.


## Launch command center — 2026-11-09

### Verified state and substantive changes
- Launch readiness remains approximately 75%: reservation-ready, commerce locked.
- Browser-level production checks confirmed the HTTPS apex and Founding 40 page render successfully. HTTP apex and HTTPS `www` resolve to `https://therisingsoncoffee.com/`. The live homepage canonical is `https://therisingsoncoffee.com/`; the Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`.
- Live `robots.txt` allows public crawling, excludes `/thanks.html` and declares the HTTPS-apex sitemap. Live `sitemap.xml` lists the apex, Founding 40, Story, Privacy and Terms URLs.
- Checkout remains locked in live and repository state: the public control is disabled, the page states that no orders or payments are accepted, `checkout-config.js` remains `enabled: false`, and `paymentLink` is empty.
- Repository state remains public on `main`; tracked `CNAME` remains `therisingsoncoffee.com`. No GitHub Pages, DNS, MX, SPF or DKIM setting was changed.
- Supplier/Finance reconciliation now includes Raptis Coffee as inquiry-ready only—not a quote, selected supplier or verified contingency. Public materials support branded private/white-label packaging, blind customer-direct shipping, a $1.50 per-order fulfillment fee plus postage, a $5 per-SKU setup fee and same/next-business-day shipping. Public monthly-fee pages conflict ($0 versus $9 automated/$18 standard), and public retail prices are excluded from COGS. The assumption-only four-variant setup screen is $20 (4 × $5); fulfillment allocation is $1.50/$0.75/$0.50 per bag for 1/2/3-bag orders before postage. These are screening calculations, not supplier-issued quotes or launch economics.
- Raptis still requires written confirmation of the exact Original/Decaf × whole/ground offer, case quantity/MOQ, nationwide rates, legal manufacturer/packer/distributor roles, current facility licences/FDA status, food-safety and allergen controls, finished-lot-to-customer traceability, recall/withdrawal evidence, products/completed-operations COI, additional-insured terms, indemnity, final-label/recall responsibility, replacement policy and payment terms.
- The connected Rising Son Gmail account returned no new FDACS, permit, classification, supplier, roaster, insurance, quote or Raptis message after 2026-11-08. This does not replace direct review of the separate hosted `hello@therisingsoncoffee.com` mailbox and sent folder.
- Written FDACS classification for the exact supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model remains outstanding. No permit type, fee or renewal period is budgeted or assumed.
- No reviewed Florida or federal authority has been found to impose a universal general- or product-liability insurance purchase requirement on this exact seller model. That evidence-limited conclusion remains separate from supplier/platform contract requirements and the prudent products/completed-operations coverage decision. No insurer-issued Rising Son quote is recorded.
- The supported automation lookup returned no visible tasks, so enabled-task count and capacity could not be independently confirmed from that surface. No task was paused, resumed, created or swapped.
- No spend, signature, supplier selection, insurance binding, entity formation, payment activation or commercial-launch action occurred.

### Current blockers
1. Written FDACS classification, including the exact permit, fee and renewal period if applicable.
2. One verified primary supplier and two independent contingencies with supplier-issued landed economics, approved Original/Decaf samples and complete food-safety, traceability, recall, final-label, responsibility-allocation and COI evidence.
3. Authenticated hosted `hello@` mailbox access, comparable insurer-issued quotes, and owner decisions on insurance and the compliant final label.

### Next three priorities
1. Obtain and archive the written FDACS determination for this exact no-home-handling e-commerce/drop-ship model.
2. Restore or verify hosted `hello@therisingsoncoffee.com` access, review existing threads and advance only non-duplicate supplier evidence requests, including the held Raptis qualification request if no prior thread exists.
3. Reconcile supplier-issued economics with insurer-issued quotes and final-label evidence; keep checkout locked until every gate passes and the owner explicitly authorizes commerce.

### Owner decisions
- None newly required today. Do not activate checkout, spend, bind coverage, select a supplier, form an entity or publish unverified product, price, shipping or fulfillment claims.


## Launch command center — 2026-11-10

### Verified state and substantive changes
- Launch readiness remains approximately 75%: reservation-ready, commerce locked.
- Browser-level production checks confirmed that the HTTPS apex and Founding 40 page render successfully. HTTP apex and HTTPS `www` resolve to `https://therisingsoncoffee.com/`. Live homepage and Founding 40 canonicals remain correct.
- Live `robots.txt` permits public crawling, excludes `/thanks.html` and declares the HTTPS-apex sitemap. Live `sitemap.xml` lists the apex, Founding 40, Story, Privacy and Terms URLs.
- Checkout remains locked in live and repository state: the public control is disabled, the page states that no orders or payments are accepted, `checkout-config.js` remains `enabled: false`, and `paymentLink` is empty.
- The repository remains public on `main`; tracked `CNAME` remains `therisingsoncoffee.com`. No Pages, DNS, MX, SPF or DKIM setting was changed.
- Supplier/Finance reconciliation now includes Liberty Beans Coffee as a stronger public operating-model screen, but not a supplier quote, selected primary or verified contingency. Public materials support supplier sourcing/roasting, branded labeling/packing, supplier-held inventory, blind individual direct fulfillment, no public MOQ/monthly minimum/long-term contract, whole-bean and ground 12 oz products, Decaf, Shopify/manual ordering and advertised median 48-hour roast-to-ship timing.
- Liberty's account-specific unit costs, one-time setup fee, 1/2/3-bag shipping, exact Original/Decaf pairing and samples remain unverified. Public retail prices and claimed 30–45% margins are excluded from Rising Son COGS. WooCommerce/custom API are planned rather than live. A saved payment card would be required to complete a portal profile; no account, card, integration, order, sample, payment or contract action was authorized.
- Liberty's label guidance requires “Roasted by Liberty Beans Coffee” with its Charleston address. Final compliant-label allocation, legal manufacturer/packer/distributor roles, current licences/FDA status, food-safety and allergen controls, finished-lot traceability, recall/mock-recall evidence, products/completed-operations COI, additional-insured terms, indemnity and flavored-coffee ingredient/cross-contact evidence remain missing.
- Written FDACS classification for the exact supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model remains outstanding. No permit type, fee or renewal period is budgeted or assumed.
- Fresh official-source review of Florida Statute 500.12, FDACS retail/wholesale permitting materials and FDA facility-registration guidance confirms food-permit and facility obligations may apply based on classification and activities. None of those reviewed authorities states a universal requirement that this exact seller purchase general or product liability insurance. This is an evidence-limited conclusion, not legal advice, and remains separate from supplier/platform contract requirements and the prudent products/completed-operations coverage decision. No insurer-issued Rising Son quote is recorded.
- The supported automation inventory returned no visible tasks, so enabled-task count and slot capacity could not be independently confirmed. No task was paused, resumed, created or swapped.
- No spend, signature, supplier selection, insurance binding, entity formation, payment activation or commercial-launch action occurred.

### Current blockers
1. Written FDACS classification, including the exact permit, fee and renewal period if applicable.
2. One verified primary supplier and two independent contingencies with supplier-issued landed economics, approved Original/Decaf samples and complete food-safety, traceability, recall, final-label, responsibility-allocation and COI evidence.
3. Authenticated hosted `hello@therisingsoncoffee.com` mailbox access, comparable insurer-issued quotes, and owner decisions on insurance and the compliant final label.

### Next three priorities
1. Obtain and archive the written FDACS determination for this exact no-home-handling e-commerce/drop-ship model.
2. Review the hosted `hello@` Liberty thread and advance the held in-thread evidence request only if no response exists, while continuing two independent supplier contingencies.
3. Reconcile supplier-issued economics with insurer-issued quotes and final-label evidence; keep checkout locked until every gate passes and the owner explicitly authorizes commerce.

### Owner decisions
- None newly required today. Do not activate checkout, spend, bind coverage, select a supplier, create a paid supplier portal profile, form an entity or publish unverified product, price, shipping or fulfillment claims.


## Launch command center — 2026-11-11

### Verified state and substantive changes
- Launch readiness remains approximately 75%: reservation-ready, commerce locked.
- Direct browser checks confirmed that the HTTPS apex and Founding 40 page render successfully. HTTP apex and HTTPS `www` resolve to `https://therisingsoncoffee.com/`. Live homepage and Founding 40 canonicals point to the correct HTTPS-apex URLs.
- Live `robots.txt` allows public crawling, excludes `/thanks.html` and declares the HTTPS-apex sitemap. Live `sitemap.xml` lists the apex, Founding 40, Story, Privacy and Terms URLs.
- Checkout remains locked in live and repository state: the public control is disabled, the page states that no orders or payments are accepted, `checkout-config.js` remains `enabled: false`, and `paymentLink` is empty.
- Tracked `CNAME` remains `therisingsoncoffee.com`. No Pages, DNS, MX, SPF, DKIM, payment or checkout setting was changed.
- Supplier and Finance reconciliation now includes Contour Coffee as an inquiry-ready public operating-model screen, not a supplier quote, selected primary or verified contingency. Public materials describe supplier sourcing and roasting, branded bagging/labeling, supplier-managed packaging inventory, blind individual direct fulfillment from Lakewood, Shopify/WooCommerce/manual/API workflows and return of tracking data.
- Contour's preliminary product screen is Sumatra Mandheling Grade 1 Original and same-origin Swiss Water Decaf. The public flavor descriptions broadly support heavy body, low/very-low acidity, dark chocolate, cedar/forest-floor earthiness and a long savory finish. Exact bright aroma, perceived bitterness, clean aftertaste, private-label eligibility, year-round availability, variants and sample approval remain unverified.
- No Rising Son quote exists for Contour. Unit coffee, packaging/label, pick-pack, platform/integration, shipping, MOQ, sample, payment and replacement terms remain UNKNOWN. Public retail and green-coffee prices are excluded from Rising Son COGS; landed cost, margins, pricing, break-even and launch-cash requirements were not changed.
- Contour's public identity is Qahwah LLC dba Village Roaster, 9255 W Alameda Ave Unit L, Lakewood, Colorado 80226. Written evidence is still required for the exact legal manufacturer, packer, warehouse and distributor roles; current food licences/FDA status; food-safety/preventive and allergen controls; finished-lot-to-customer traceability; recall procedure/mock recall; products/completed-operations COI limits/expiry; additional-insured terms; indemnity; final-label and recall-cost allocation; and flavored-coffee ingredient/allergen evidence if offered.
- Written FDACS classification for the exact supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model remains outstanding. Florida Statute 500.12 and current FDACS retail/wholesale materials confirm permits apply to covered food establishments and that exact classification controls the permit type and fee. No permit type, fee or renewal period is budgeted or assumed without the agency's written determination.
- Fresh review of the same Florida statute, FDACS permitting materials and FDA facility-registration guidance found food-permit, facility-registration and food-safety obligations but no provision stating that this exact seller must universally purchase general or product-liability insurance. This remains an evidence-limited conclusion, not legal advice, and is separate from supplier/platform contract requirements and the prudent products/completed-operations coverage decision. No insurer-issued Rising Son quote is recorded.
- Automation capacity is not constrained: three distinct Rising Son workstreams are enabled (Launch Ops, Supplier/Product and Finance); six tasks are paused and three completed. No task was paused, restored, created or swapped.
- No outreach, sample, order, spend, signature, supplier selection, insurance binding, entity formation, payment activation or commercial-launch action occurred.

### Current blockers
1. Written FDACS classification, including whether a permit is required and the exact permit, fee and renewal period if applicable.
2. One verified primary supplier and two independent contingencies with supplier-issued landed economics, approved Original/Decaf samples and complete food-safety, traceability, recall, final-label, responsibility-allocation and COI evidence.
3. Authenticated hosted `hello@therisingsoncoffee.com` mailbox access, comparable insurer-issued quotes, and owner decisions on insurance and the compliant final label.

### Next three priorities
1. Obtain and archive the written FDACS determination for this exact no-home-handling e-commerce/drop-ship model.
2. Verify the hosted `hello@` identity and prior threads, then advance only non-duplicate evidence requests for Contour and the strongest independent candidates.
3. Reconcile supplier-issued economics with insurer-issued quotes and final-label evidence; keep checkout locked until every launch gate passes and the owner explicitly authorizes commerce.

### Owner decisions
- None newly required today. Do not activate checkout, spend, bind coverage, select a supplier, form an entity or publish unverified product, price, shipping or fulfillment claims.


## Launch command center — 2026-11-12

### Verified state and substantive changes
- Launch readiness remains approximately 75%: reservation-ready, commerce locked.
- Direct browser checks confirmed that the HTTPS apex and Founding 40 page render successfully. HTTP apex and HTTPS `www` resolve to `https://therisingsoncoffee.com/`. Live homepage and Founding 40 canonicals point to the correct HTTPS-apex URLs.
- Live `robots.txt` allows public crawling, excludes `/thanks.html` and declares the HTTPS-apex sitemap. Live `sitemap.xml` lists the apex, Founding 40, Story, Privacy and Terms URLs.
- Checkout remains locked in live and repository state: the public control is disabled, the page states that no orders or payments are accepted, `checkout-config.js` remains `enabled: false`, and `paymentLink` is empty.
- The repository remains public on `main`; tracked `CNAME` remains `therisingsoncoffee.com`. No Pages, DNS, MX, SPF, DKIM, payment or checkout setting was changed.
- Supplier and Finance reconciliation now includes Gillies Coffee Company as an inquiry-ready public screen, not a supplier quote, selected primary or verified contingency. Public terms describe private-label finished coffee, branded packaging and individual-order fulfillment; the preliminary product screen is a low-acid, heavy-bodied Indonesia Sumatra or Bleecker Street Espresso Original and a Brazil Swiss Water Decaf.
- Gillies' advertised starting terms are $9.99 per 12 oz unit, $199 label onboarding, an initial minimum of 18 units per SKU and 54×12 oz or 45×16 oz total, plus $4 per dropship order and actual FedEx postage. The assumption-only opening screen is $738.46 (54 × $9.99 + $199) before postage, order fees, processing, insurance and unresolved packaging. These are public starting terms and arithmetic, not a Rising Son quote, landed COGS or approved cash requirement.
- Gillies' published dropship program may terminate after any 15-day period without an order, which may conflict with Rising Son's low-volume launch. Written reconciliation is required together with the exact four-variant quote, 1/2/3-bag shipping, payment/replacement terms, legal manufacturer/packer/distributor roles, facility licences/FDA status, food-safety and allergen controls, lot-to-customer traceability, recall evidence, products/completed-operations COI, additional-insured terms, indemnity and final-label/recall allocation.
- Written FDACS classification for the exact supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model remains outstanding. Current Florida Statute 500.12 and FDACS retail/wholesale materials confirm permits apply to covered food establishments and renew annually, but Rising Son's written classification must identify whether a permit applies and the exact permit, fee and renewal period. No permit expense is budgeted or assumed.
- Fresh review of current Florida statutory/FDACS permitting materials and FDA facility-registration guidance identified permit, facility-registration and food-safety obligations, but no provision stating that this exact seller must universally purchase general or product-liability insurance. This is an evidence-limited conclusion, not legal advice, and remains separate from supplier/platform contract requirements and the prudent products/completed-operations coverage decision. No insurer-issued Rising Son quote is recorded.
- Automation capacity is not constrained: three distinct Rising Son workstreams are enabled (Launch Ops, Supplier/Product and Finance); six tasks are paused and three completed. The three enabled workstreams remain active and nonredundant, so no task was paused, restored, created or swapped.
- No outreach, form submission, sample, order, spend, signature, supplier selection, insurance binding, entity formation, payment activation or commercial-launch action occurred.

### Current blockers
1. Written FDACS classification, including whether a permit is required and the exact permit, fee and renewal period if applicable.
2. One verified primary supplier and two independent contingencies with supplier-issued landed economics, approved Original/Decaf samples and complete food-safety, traceability, recall, final-label, responsibility-allocation and COI evidence.
3. Authenticated hosted `hello@therisingsoncoffee.com` mailbox access, comparable insurer-issued quotes, and owner decisions on insurance and the compliant final label.

### Next three priorities
1. Obtain and archive the written FDACS determination for this exact no-home-handling e-commerce/drop-ship model.
2. Verify the hosted `hello@` identity and prior threads, then advance only non-duplicate evidence requests for Gillies and the strongest independent candidates.
3. Reconcile supplier-issued economics with insurer-issued quotes and final-label evidence; keep checkout locked until every launch gate passes and the owner explicitly authorizes commerce.

### Owner decisions
- None newly required today. Do not activate checkout, spend, bind coverage, select a supplier, form an entity or publish unverified product, price, shipping or fulfillment claims.

## Launch command center — 2026-11-13

### Verified state and substantive changes
- Launch readiness remains approximately 75%: reservation-ready, commerce locked.
- Direct browser checks confirmed that the HTTPS apex and Founding 40 page render successfully. HTTP apex and HTTPS `www` resolve to `https://therisingsoncoffee.com/`. Live homepage and Founding 40 canonicals point to the correct HTTPS-apex URLs.
- Live `robots.txt` allows public crawling, excludes `/thanks.html` and declares the HTTPS-apex sitemap. Live `sitemap.xml` lists the apex, Founding 40, Story, Privacy and Terms URLs.
- Checkout remains locked in live and repository state: the public control is disabled, the page states that no orders or payments are accepted, `checkout-config.js` remains `enabled: false`, and `paymentLink` is empty.
- The repository remains public with `main` as its default branch; tracked `CNAME` remains `therisingsoncoffee.com`. The GitHub Pages configuration endpoint was unavailable through the supported connector, but the live custom-domain deployment is serving correctly.
- Public DNS inspection resolved the four GitHub Pages apex A records and `www` CNAME to `therisingsoncoffee.github.io`. MX remains Porkbun forwarding, SPF remains `include:_spf.porkbun.com`, and the existing `default` DKIM and DMARC records resolve. No Pages, DNS, MX, SPF, DKIM, payment or checkout setting was changed.
- Supplier reconciliation now includes Joe Bean Roasters / Tailor Fit Coffee Solutions as candidate 40 and an inquiry-ready public screen, not a supplier quote, selected primary or verified contingency. Public materials describe private label/custom roasting, sourcing, retail packaging, consumables inventory, web-store integration, par-level warehousing and background pick-pack-ship.
- Tailor Fit's custom contract-manufacturing route generally requires at least 1,000 lb/month. A smaller unaltered Joe Bean white-label route is public, but its MOQ and access to the same Rising Son-branded, supplier-held, blind individual-order fulfillment are unverified. This launch-volume conflict must be resolved in writing before the candidate can qualify.
- Preliminary public product screens are Blossom Dark Roast Original and Colombia Azahar sugarcane Decaf. Private-label eligibility, whole-bean/ground variants, samples, exact sensory fit and year-round pairing remain unverified. Public consumer prices and shipping are excluded from Rising Son economics.
- Joe Bean publicly states that its facility is FDA registered and inspected and that its food-safety team is HACCP and PCQI certified. Current certificates/inspection evidence, applicable licences, food-safety and allergen-control documentation, finished-lot-to-customer traceability, recall/mock-recall evidence, products/completed-operations COI, additional-insured terms, indemnity and final-label/recall allocation remain missing.
- A three-day search of the connected Gmail account found no relevant FDACS, permit, supplier, insurance, quote or COI message. This does not inspect the separate hosted `hello@therisingsoncoffee.com` mailbox or sent history. No outreach or form submission occurred.
- The 2026 Florida Statutes and current FDACS permit pages confirm that covered food establishments require a permit before operation, that permit classification and fees depend on the activities performed, and that permits renew annually. Rising Son's exact no-home-handling e-commerce/drop-ship classification remains unanswered in writing; no permit type, fee or renewal cost is budgeted or assumed.
- Current FDA guidance places food-facility registration on facilities that manufacture/process, pack or hold food unless exempt. Under the planned model the supplier performs those physical activities, but facility and role evidence must be retained; this does not resolve Rising Son's separate FDACS classification.
- Fresh review of Florida statutory/FDACS materials and the Florida Department of Financial Services small-business insurance guide found no universal requirement that this exact seller purchase general or product-liability insurance. The state guide says workers' compensation and commercial auto may be the only coverages required by Florida law while licences or local rules can impose others. This is an evidence-limited conclusion, not legal advice, and remains separate from supplier/platform contract demands and the prudent products/completed-operations coverage decision. No insurer-issued Rising Son quote is recorded.
- Automation capacity is not constrained: Launch Ops, Supplier/Product and Finance are the three enabled workstreams; six other tasks are paused and three are completed. The enabled tasks remain distinct and active, so no task was paused, restored, created or swapped.
- No sample, order, spend, signature, supplier selection, insurance binding, entity formation, payment activation or commercial-launch action occurred.

### Current blockers
1. Written FDACS classification, including whether a permit is required and the exact permit, fee and renewal period if applicable.
2. One verified primary supplier and two independent contingencies with supplier-issued landed economics, approved Original/Decaf samples and complete food-safety, traceability, recall, final-label, responsibility-allocation and COI evidence.
3. Authenticated hosted `hello@therisingsoncoffee.com` mailbox access, comparable insurer-issued quotes, and owner decisions on insurance and the compliant final label.

### Next three priorities
1. Obtain and archive the written FDACS determination for this exact supplier-roasted, supplier-packaged/stored/direct-shipped, no-home-handling model.
2. Verify the hosted `hello@` identity and prior threads, then advance only non-duplicate evidence requests for the strongest supplier screens; require Joe Bean/Tailor Fit to reconcile the small-volume white-label route with blind DTC fulfillment.
3. Reconcile supplier-issued economics with insurer-issued quotes and final-label evidence; keep checkout locked until every launch gate passes and the owner explicitly authorizes commerce.

### Owner decisions
- None newly required today. Do not activate checkout, spend, bind coverage, select a supplier, form an entity or publish unverified product, price, shipping or fulfillment claims.

Official regulatory sources reviewed 2026-11-13: https://wwwo.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599%2F0500%2FSections%2F0500.12.html ; https://www.fdacs.gov/Business-Services/Food-Establishments/Retail-Food-Establishment-Permit ; https://www.fdacs.gov/Business-Services/Food-Establishments/Wholesale-Manufactured-Food-Establishment-Permit ; https://www.fda.gov/food/food-industry/how-start-food-business ; https://www.myfloridacfo.com/docs-sf/consumer-services-libraries/consumerservices-documents/understanding-coverage/consumer-guides/small-business-guide.pdf .


## Launch command center — 2026-11-14

### Verified state and substantive changes
- Launch readiness remains approximately 75%: reservation-ready, commerce locked.
- Direct browser checks confirmed that the HTTPS apex and Founding 40 page render successfully. HTTPS `www` resolves to `https://therisingsoncoffee.com/`. The live homepage canonical is `https://therisingsoncoffee.com/`; the Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`.
- Live `robots.txt` allows public crawling, excludes `/thanks.html` and declares the HTTPS-apex sitemap. Live `sitemap.xml` renders and lists the apex, Founding 40 and other public pages.
- Checkout remains locked in live and repository state: the live control reads “Checkout Locked” and is disabled; `checkout-config.js` remains `enabled: false` with an empty `paymentLink`. No orders or payments are being accepted.
- Tracked `CNAME` remains `therisingsoncoffee.com`. Public DNS returned the four GitHub Pages apex A records and `www` CNAME `therisingsoncoffee.github.io`. MX remains Porkbun forwarding; SPF remains `include:_spf.porkbun.com`; and the existing `default` DKIM and DMARC records resolve. No Pages, DNS, MX, SPF, DKIM, DMARC, payment or checkout setting was changed.
- Supplier reconciliation now includes EZPZ Coffee as an inquiry-ready cross-border public screen, not a supplier quote, selected primary or verified contingency. Public materials describe sourcing, Montreal roasting at Canadian Roasting Society, branded packaging, individual direct shipment to U.S. customers, zero public MOQ, Shopify Collective order/tracking flow, subscription fulfillment and farm/harvest traceability.
- EZPZ's public screen is commercially and regulatorily incomplete. The exact Original and Decaf pairing, Decaf process, whole-bean/ground eligibility, complete landed U.S. cost, currency, shipping/duties/brokerage/taxes, service-level timing and replacement remedies remain unverified. Public “from” prices are excluded from Rising Son COGS.
- Before EZPZ could count as a backup, written evidence is required for legal manufacturer/packer/exporter/importer/distributor roles; Canadian licences/export eligibility; applicable FDA foreign-facility registration and U.S. agent; importer-of-record and FSVP responsibility; U.S.-compliant final-label responsibility and country-of-origin marking; food-safety/allergen controls; lot-to-customer traceability; recall/mock-recall evidence; products/completed-operations COI; additional-insured terms; indemnity; and label/import/recall-cost allocation.
- A seven-day search of the connected `therisingsoncoffee@gmail.com` account found no relevant FDACS, permit, supplier, insurer, quote or COI message. This search does not inspect the separate hosted `hello@therisingsoncoffee.com` mailbox or its sent history. No outreach or form submission occurred.
- The 2026 Florida Statutes continue to require covered food establishments to obtain an FDACS permit before operation, with classification and fees controlled by the activities performed and department rules. Rising Son still lacks the requested written classification for its exact supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model; no permit type, fee or renewal cost is budgeted or assumed.
- Fresh review of Florida's food-permit statute, the Florida Department of Financial Services small-business insurance guidance and FDA facility-registration guidance found permit, workers' compensation under defined employee thresholds, facility-registration and food-safety obligations, but no cited provision imposing a universal general- or product-liability insurance purchase mandate on this exact seller model. This is an evidence-limited inference, not legal advice, and remains separate from supplier/platform contract demands and the prudent products/completed-operations coverage decision. No insurer-issued Rising Son quote is recorded.
- Automation capacity is not constrained: 12 tasks are visible, comprising three enabled Rising Son workstreams, six paused tasks and three completed tasks. Launch Ops, Supplier/Product and Finance remain distinct and active, so no task was paused, restored, created or swapped.
- No sample, order, spend, signature, supplier selection, insurance binding, entity formation, payment activation or commercial-launch action occurred.

### Current blockers
1. Written FDACS classification, including whether a permit is required and the exact permit, fee and renewal period if applicable.
2. One verified primary supplier and two independent contingencies with supplier-issued landed economics, approved Original/Decaf samples and complete food-safety, traceability, recall, final-label, responsibility-allocation and COI evidence.
3. Authenticated hosted `hello@therisingsoncoffee.com` mailbox access, comparable insurer-issued quotes, and owner decisions on insurance and the compliant final label.

### Next three priorities
1. Obtain and archive the written FDACS determination for this exact supplier-roasted, supplier-packaged/stored/direct-shipped, no-home-handling model.
2. Verify hosted `hello@` access and prior threads, then advance only non-duplicate evidence requests for the strongest supplier screens; require EZPZ to resolve Decaf, landed U.S. economics, importer/FSVP, label, recall and insurance responsibilities.
3. Reconcile supplier-issued economics with insurer-issued quotes and final-label evidence; keep checkout locked until every launch gate passes and the owner explicitly authorizes commerce.

### Owner decisions
- None newly required today. Do not activate checkout, spend, bind coverage, select a supplier, form an entity or publish unverified product, price, shipping or fulfillment claims.

Official sources reviewed 2026-11-14: https://wwwo.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599%2F0500%2FSections%2F0500.12.html ; https://www.myfloridacfo.com/docs-sf/consumer-services-libraries/consumerservices-documents/understanding-coverage/consumer-guides/small-business-guide.pdf ; https://www.myfloridacfo.com/division/wc/employer/coverage-requirements ; https://www.fda.gov/food/food-industry/how-start-food-business ; https://www.ezpz.coffee/en/coffee-dropshipping-canada ; https://www.ezpz.coffee/en ; https://www.ezpz.coffee/en/faq ; https://www.ezpz.coffee/en/locations/usa .


## Launch operations check — 2026-11-15
- Live browser verification succeeded for the HTTPS apex homepage, `/founding40/`, `/robots.txt` and `/sitemap.xml`. HTTP apex and HTTPS `www` both resolved to `https://therisingsoncoffee.com/`.
- The live homepage and Founding 40 page publish the correct HTTPS-apex canonicals. The homepage visibly retains “Checkout Locked” and “No orders or payments are being accepted.” Repository `checkout-config.js` remains `enabled: false` with an empty payment link.
- Repository `CNAME` remains `therisingsoncoffee.com`; `robots.txt` and `sitemap.xml` remain internally valid and apex-linked. No DNS, MX, SPF or DKIM record was changed.
- The official Florida DFS small-business guide says workers’ compensation and commercial automobile coverage may be the only coverage required by Florida law, while city, county, licensing or contract requirements can add obligations. No controlling Florida or federal authority was identified that universally requires Rising Son to buy general or product-liability insurance for the exact supplier-packed/stored/direct-shipped model. This is an evidence-limited finding, not a substitute for counsel; prudent products/completed-operations coverage and supplier/platform requirements remain separate decisions.
- FDACS continues to describe permits by regulated establishment activity and states that fees depend on the food activities performed. The pending written classification for Rising Son’s exact no-home-handling model remains the prerequisite to selecting a permit type or budgeting any fee.
- Automation review found three enabled, distinct core tasks: Launch Ops, Supplier/Product and Finance. Six tasks are already paused, including redundant legacy DNS/domain watches and CRM/Growth work without current verified data. Capacity is available; no task was paused, resumed or swapped.
- No commercial gate was cleared. Written FDACS classification, a viable primary plus two supplier contingencies with documentary food-safety/recall/traceability/COI/label evidence, complete delivered economics, compliant final label, insurance decision and owner authorization remain pending.


## Launch command center — 2026-11-16

### Verified state and substantive changes
- Launch readiness remains approximately 75%: the free-reservation funnel is available, but commerce remains locked.
- Live browser verification confirmed the HTTPS apex homepage and `/founding40/` render successfully. HTTP apex and HTTPS `www` both resolve to `https://therisingsoncoffee.com/`.
- The live homepage canonical is `https://therisingsoncoffee.com/`; the Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`.
- Live `robots.txt` allows crawling, excludes `/thanks.html` and declares the HTTPS-apex sitemap. Live `sitemap.xml` renders and lists the apex, Founding 40, Story, Privacy and Terms URLs.
- Checkout remains intentionally disabled in live and repository state. The public control reads “Checkout Locked,” the page states that no orders or payments are accepted, and `checkout-config.js` remains `enabled: false` with an empty `paymentLink`.
- Repository `CNAME` remains `therisingsoncoffee.com`. Public DNS resolved the four GitHub Pages apex A records and `www` CNAME `therisingsoncoffee.github.io`.
- Mail DNS remains intact: MX points to Porkbun forwarding; SPF remains `include:_spf.porkbun.com`; the existing `default` DKIM key and DMARC `p=quarantine` record resolve. No Pages, DNS, MX, SPF, DKIM, DMARC, payment or checkout setting was changed.
- A fourteen-day search of the connected `therisingsoncoffee@gmail.com` account found no relevant FDACS, permit, supplier, insurer, quote or COI message. This does not inspect the separate hosted `hello@therisingsoncoffee.com` IMAP mailbox or sent history.
- Current official Florida sources still do not support assigning a permit type or fee without classifying Rising Son’s activities. Section 500.12 requires a permit for a person or business that operates a covered food establishment and annual renewal, while FDACS separates retail sellers from establishments that manufacture, process, pack or hold food. Rising Son’s exact supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling classification remains unanswered in writing; no permit cost is budgeted.
- Current FDA guidance places food-facility registration on facilities that manufacture, process, pack or hold food unless exempt. Under the planned model those physical activities are assigned to the supplier, but the supplier’s facility and role evidence must be retained. This does not determine Rising Son’s separate Florida classification.
- No controlling Florida or federal source reviewed today imposed a universal general- or product-liability insurance purchase mandate on this exact seller model. Florida’s official small-business insurance guidance identifies workers’ compensation requirements by industry/headcount and notes other legal or contractual requirements may apply. This evidence-limited finding is not legal advice and remains separate from supplier/platform contract demands and the prudent products/completed-operations coverage decision.
- The supported automation inventory returned no visible tasks in this run, so current enabled-slot capacity could not be independently verified and no automation was paused, restored, created or swapped.
- No outreach, form submission, sample, order, spend, signature, supplier selection, insurance binding, entity formation, payment activation or commercial-launch action occurred.

### Current blockers
1. Written FDACS classification for the exact Florida e-commerce/private-label/supplier-direct model, including whether Rising Son needs a permit and the precise permit, fee and renewal period if so.
2. One verified primary supplier and two independent contingencies with supplier-issued landed economics, approved Original/Decaf samples and complete food-safety, allergen-control, lot-traceability, recall, final-label, responsibility-allocation and COI evidence.
3. Authenticated hosted `hello@therisingsoncoffee.com` mailbox review, comparable insurer-issued quotes, and owner decisions on insurance and the compliant final label.

### Next three priorities
1. Obtain and archive FDACS’s written determination for the exact supplier-roasted, supplier-packaged/stored/direct-shipped, no-home-handling model.
2. Review the hosted `hello@` inbox and sent history, reconcile all replies and delivery failures, then send only non-duplicate evidence requests to the strongest supplier candidates.
3. Reconcile supplier-issued economics, insurer-issued quotes and final-label evidence; keep checkout locked until every launch gate passes and the owner explicitly authorizes commerce.

### Owner decisions
- None newly required today. Do not activate checkout, spend, bind coverage, select a supplier, form an entity or publish unverified product, price, shipping or fulfillment claims.

Official sources reviewed 2026-11-16: https://wwwo.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599%2F0500%2FSections%2F0500.12.html ; https://www.fdacs.gov/Business-Services/Food-Establishments/Retail-Food-Establishment-Permit ; https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Wholesale-Manufactured-Food-Program ; https://www.myfloridacfo.com/docs-sf/consumer-services-libraries/consumerservices-documents/understanding-coverage/consumer-guides/small-business-guide.pdf ; https://www.myfloridacfo.com/division/wc/employer/coverage-requirements ; https://www.fda.gov/food/food-industry/how-start-food-business .


## Launch-ops verification — 2026-11-17

### Verified live and repository facts
- The HTTPS apex homepage loaded successfully.
- `http://therisingsoncoffee.com/` and `https://www.therisingsoncoffee.com/` both resolved to `https://therisingsoncoffee.com/`.
- The homepage canonical is `https://therisingsoncoffee.com/`.
- `/founding40/` loaded successfully and its canonical is `https://therisingsoncoffee.com/founding40/`.
- `robots.txt` allows crawling, excludes `/thanks.html`, and points to the live sitemap.
- `sitemap.xml` loaded and lists the homepage, Founding 40, story, privacy, and terms URLs.
- Repository `CNAME` remains `therisingsoncoffee.com`.
- Checkout remains hard-disabled in `checkout-config.js` (`enabled: false`; empty `paymentLink`), and the live page states that no orders or payments are being accepted.
- No Pages, DNS, MX, SPF, DKIM, DMARC, checkout, payment, or commerce settings were changed.

### Regulatory and insurance gate check
- The connected Gmail account shows the September 23, 2026 FDACS classification request, but no FDACS response was visible there. Delivered From identity for that original message is not proven by the Gmail metadata alone. A written FDACS classification for the exact supplier-packed/stored/direct-shipped model remains required before paid orders.
- Current official Florida sources say a food permit is required for a business that operates a food establishment, with fees based on the food activities. Those general sources do not classify this exact no-handling drop-ship model or establish its precise permit/fee, so no permit cost is budgeted yet.
- A fresh review of Florida Statutes Chapter 500 and the FDACS retail-food permit page found no general product-liability or commercial-general-liability insurance mandate stated there. This is not an affirmative legal clearance: supplier/marketplace contracts may require coverage, and coverage remains a prudent owner decision after comparable quotes and exclusions are documented.

### Unchanged launch blockers
1. Written FDACS classification and exact permit/fee/renewal answer, if any.
2. A viable primary supplier plus two contingencies with complete delivered economics and documented food-safety, recall, lot-traceability, COI, facility, licensing/registration, and final-label evidence.
3. Owner insurance decision based on comparable nonbinding quotes and supplier/platform requirements.
4. Final compliant label, product selection, pricing, shipping/refund terms, and explicit owner authorization before checkout activation.

### Automation capacity
- The accessible automation inventory returned no task records in this run, so no task was paused, resumed, or swapped. No claim of persistent task self-management is made.


## Launch operations check — 2026-11-18
- Live browser verification confirmed HTTPS apex loads, HTTPS `www` redirects to the HTTPS apex, and HTTP apex redirects to the HTTPS apex.
- Live `/founding40/`, `/robots.txt` and `/sitemap.xml` loaded successfully. Home and Founding 40 canonicals point to the HTTPS apex URLs. The sitemap lists Home, Founding 40, Story, Privacy and Terms.
- The live homepage visibly retains the disabled `Checkout Locked` control and states that no orders or payments are being accepted. Repository `checkout-config.js` remains `enabled: false` with an empty payment link. No commercial gate was activated.
- Repository `CNAME` remains `therisingsoncoffee.com`; repository robots and sitemap references remain on the HTTPS apex. No DNS, MX, SPF, DKIM or DMARC record was changed. Live redirect resolution proves the web hosts are resolving, but this run did not independently re-query mail-authentication TXT records; preserve the previously proven mail configuration.
- The connected Rising Son Gmail search now exposes sent copies of the September 23 FDACS and supplier inquiries, but targeted searches found no inbound FDACS classification, supplier compliance evidence, COI, insurance quote or certificate attachment. The hosted `hello@therisingsoncoffee.com` mailbox remains the evidentiary blocker; do not infer that no replies exist there.
- Current official-source review confirms Florida Statutes section 500.12 requires a permit for a person or business that operates a food establishment, while FDACS permit type and fees depend on classified activities. Those general sources do not settle whether Rising Son's exact supplier-packed/stored/direct-shipped model is itself a Florida food establishment. Keep the permit budget at UNKNOWN/$0 pending the requested written FDACS classification, exact permit type, fee and renewal period.
- No Florida Chapter 500 or federal FDA source reviewed establishes a universal product- or general-liability insurance mandate for this exact no-handling e-commerce model. This is not a legal opinion or proof that no other rule applies. Separately retain products/completed-operations coverage as prudent risk protection and verify any supplier, platform, landlord or contract requirement before paid orders.
- No supplier is elevated to primary or backup: food-safety controls, allergen controls, lot traceability, recall procedure/contact, current facility/license/FDA-registration evidence, COI limits/expiration, additional-insured availability, indemnity, label responsibility, final Original/Decaf label and complete delivered economics remain unverified.
- Automation review found four enabled, distinct tasks: Launch Ops, Supplier/Product, Finance and ASAP content production. No idle or redundant enabled task was identified and no capacity error was surfaced, so nothing was paused, resumed or swapped.


## Launch operations check — 2026-11-19

### Verified state and changes
- Live browser verification confirmed the HTTPS apex homepage and `/founding40/` load successfully. HTTP apex and HTTPS `www` both resolve to `https://therisingsoncoffee.com/`.
- The live homepage canonical is `https://therisingsoncoffee.com/`; the Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`.
- Live `robots.txt` allows crawling, excludes `/thanks.html`, and declares the HTTPS-apex sitemap. Live `sitemap.xml` lists Home, Founding 40, Story, Privacy and Terms.
- Checkout remains intentionally disabled in both live and repository state. The public page shows the disabled “Checkout Locked” control and states that no orders or payments are being accepted. Repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`.
- Repository `CNAME` remains `therisingsoncoffee.com`. Google Public DNS returned the four GitHub Pages apex A records and the `www` CNAME `therisingsoncoffee.github.io`.
- Mail DNS remains intact: MX points to Porkbun forwarding; SPF is `v=spf1 include:_spf.porkbun.com ~all`; the existing `default` DKIM key resolves; DMARC remains `p=quarantine`. No Pages, DNS, MX, SPF, DKIM, DMARC, checkout or payment setting was changed.
- A targeted search of the connected `therisingsoncoffee@gmail.com` account found the September 23 FDACS request sent from `hello@therisingsoncoffee.com`, but no inbound FDACS determination. Searches found no new supplier quote, compliance evidence, COI or insurer-issued quote. This does not inspect the separate hosted `hello@` IMAP inbox, where prior replies may exist.
- The current 2026 Florida Statutes continue to require a permit for a person or business that operates a covered food establishment; permits renew annually and fees depend on the classified food activities. FDACS’s general retail page does not classify Rising Son’s exact supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model. Therefore the permit type, fee and renewal budget remain UNKNOWN pending the requested written classification.
- Current official Florida insurance guidance identifies workers’ compensation requirements by industry and employee count. The Chapter 500 and FDACS sources reviewed today do not state a universal general- or product-liability insurance purchase mandate for this exact seller model. This is an evidence-limited operational conclusion, not legal advice, and does not replace supplier/platform contract requirements or the prudent products/completed-operations coverage decision.
- Automation review found four enabled, distinct workstreams: Launch Ops, Supplier/Product, Finance and ASAP content production. Six tasks are already paused and four completed. No idle enabled task displaced a higher-priority need, so no task was paused, restored, created or swapped.
- No outreach, form submission, sample, order, spend, signature, supplier selection, insurance binding, entity formation, payment activation or commercial-launch action occurred.

### Current blockers
1. Written FDACS classification for the exact Florida e-commerce/private-label/supplier-direct model, including whether Rising Son needs a permit and the precise permit, fee and annual renewal requirement if applicable.
2. One verified primary supplier and two independent contingencies with supplier-issued landed economics, approved Original/Decaf samples and complete food-safety, allergen-control, lot-traceability, recall, facility/licensing, final-label, responsibility-allocation and COI evidence.
3. Authenticated hosted `hello@therisingsoncoffee.com` mailbox review, comparable insurer-issued quotes and owner decisions on insurance and the compliant final label.

### Next three priorities
1. Obtain and archive FDACS’s written determination for the exact supplier-roasted, supplier-packaged/stored/direct-shipped, no-home-handling model.
2. Review the hosted `hello@` inbox and sent history, reconcile all replies and delivery failures, then advance only non-duplicate evidence requests to the strongest supplier candidates.
3. Reconcile supplier-issued economics, insurer-issued quotes and final-label evidence; keep checkout locked until every launch gate passes and the owner explicitly authorizes commerce.

### Owner decisions
- None newly required today. Do not activate checkout, spend, bind coverage, select a supplier, form an entity or publish unverified product, price, shipping or fulfillment claims.

Official sources reviewed 2026-11-19: https://wwwo.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599%2F0500%2FSections%2F0500.12.html ; https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Retail-Food-Establishment-Permit ; https://www.myfloridacfo.com/docs-sf/consumer-services-libraries/consumerservices-documents/understanding-coverage/consumer-guides/small-business-guide.pdf ; https://www.myfloridacfo.com/division/wc/employer/coverage-requirements .


## Supplier/Product check — 2026-11-19
- Accessible Gmail still shows the September 23 supplier sends but no inbound supplier quote, compliance package, COI or attachment. The separate hosted `hello@therisingsoncoffee.com` inbox remains inaccessible through the connector and contains known Temecula/CoffeeAM replies that must be reviewed before follow-up.
- Ember & Origin was added as a new public screen: its advertised dropship/Shopify architecture, whole/ground options and branded packaging are relevant, but the public 50 lb weekly minimum and approximately $350 discovery route conflict with Rising Son's near-zero-upfront pre-revenue launch. It is not an immediate contingency.
- Fourthwall custom coffee was added as a research-stage platform screen. Public pages conflict between “no minimum” and a product listing showing a 50-order minimum; the actual Bend manufacturer, compliance evidence, complete delivered economics and liability allocation are unidentified. A comprehensive qualification request is prepared and held for the authenticated hosted mailbox.
- No supplier is promoted to primary or verified backup. Berk's Beans, Liberty Beans, Roastify and the unresolved Temecula thread remain the strongest screens, with mandatory economics, food-safety, traceability, recall, COI and final-label evidence still missing.
- No message, form, sample, account, payment, agreement, artwork upload, supplier selection or volume commitment occurred.


## Launch operations check — 2026-11-20

### Verified facts and changes
- Live browser verification confirmed the HTTPS apex homepage and `/founding40/` load successfully. `http://therisingsoncoffee.com/` and `https://www.therisingsoncoffee.com/` both resolve to `https://therisingsoncoffee.com/`.
- Live canonicals remain correct: `https://therisingsoncoffee.com/` for Home and `https://therisingsoncoffee.com/founding40/` for Founding 40.
- Live `robots.txt` returns the repository policy: public crawling allowed, `/thanks.html` excluded, HTTPS-apex sitemap declared. Live `sitemap.xml` lists Home, Founding 40, Story, Privacy and Terms.
- The public homepage still displays the disabled **Checkout Locked** control and states that no orders or payments are being accepted. Repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`.
- Repository `CNAME` remains `therisingsoncoffee.com`. Google Public DNS returned all four GitHub Pages apex A records and the `www` CNAME `therisingsoncoffee.github.io.`
- Mail DNS remains intact: MX points to Porkbun; SPF is `v=spf1 include:_spf.porkbun.com ~all`; the existing `default` DKIM key resolves; DMARC remains `p=quarantine`. No Pages, DNS, MX, SPF, DKIM, DMARC, checkout or payment configuration was changed.
- Direct GitHub Pages settings were not exposed by the approved GitHub connector. Repository configuration plus live HTTPS/redirect behavior were inspected before making the documentation-only update.
- Supplier/Product reconciliation from 2026-11-20 is now maintained in `docs/supplier-product-status.md`. All 11 Gmail-side supplier threads contain one outbound message and no Gmail-side reply. This does not negate the known CoffeeAM and Temecula replies in the separate hosted inbox.
- Path Coffee Roasters was added as a research-stage, uncontacted contingency screen. Its public program appears operationally relevant, but the one-time setup fee, fixed menu/no-custom-roast limitation and missing quote, food-safety, traceability, recall, COI, responsibility-allocation and label evidence prevent elevation. A comprehensive request is prepared and held for the authenticated hosted mailbox.
- No supplier is promoted to primary or verified contingency.

### Regulatory and insurance status
- Current official Florida sources state that businesses operating covered food establishments require FDACS permits and that fees depend on classified activities. Those general sources still do not resolve whether Rising Son's exact supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model is itself a Florida food establishment. Permit type, precise fee and renewal budget remain UNKNOWN pending FDACS's written classification.
- FDA's current food-business guidance places facility-registration duties on facilities that manufacture, process, pack or hold food, subject to exemptions; it does not establish that Rising Son is the registering facility for this no-handling model. Supplier facility identity and applicable registration evidence remain required.
- The 2026 Florida Chapter 500 and federal FDA sources reviewed do not state a universal requirement that this exact seller purchase general or product-liability insurance. This is an evidence-limited operational conclusion, not legal advice or an affirmative clearance. Supplier/platform contracts and the prudent products/completed-operations coverage decision remain separate gates.

### Automation capacity
- Four enabled, distinct workstreams remain active: Launch Ops, Supplier/Product, Finance and ASAP content production. Six other tasks are already paused and four are completed.
- No enabled task is genuinely idle or redundant, and no capacity error was surfaced. No automation was paused, resumed, created or swapped.

### Compact command center
- **Readiness:** approximately 75%; free-reservation surface ready, commerce not ready.
- **Owner decisions required now:** none newly created today.
- **Launch blockers:** written FDACS classification; authenticated hosted `hello@` review; one verified primary plus two independent contingencies with quote-level economics, approved products, food-safety/allergen, lot-traceability, recall, facility/license, COI, responsibility-allocation and final-label evidence; insurer-issued quote comparison and owner insurance decision; LLC/EIN, payment testing and explicit commercial-launch authorization.
- **Next three priorities:** (1) obtain and archive FDACS's written classification with exact permit, fee and renewal term if applicable; (2) review the hosted mailbox and reconcile known supplier/agency replies before any follow-up; (3) convert the strongest candidates into one verified primary and two contingencies, then complete economics, label and insurance review while checkout remains locked.

### Owner decision log
- No spend, signature, entity formation, supplier selection, insurance binding, payment activation, checkout change or commercial promise occurred.
- Preserve the current launch gate: do not accept paid orders until supplier economics, compliant label, regulatory classification, insurance decision and owner authorization are complete.

Official sources reviewed 2026-11-20:
- https://www.fdacs.gov/Business-Services/Food-Establishments/Retail-Food-Establishment-Permit
- https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Wholesale-Manufactured-Food-Program
- https://wwwo.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599%2F0500%2FSections%2F0500.12.html
- https://www.fda.gov/food/food-industry/how-start-food-business


## Launch operations check — 2026-11-21

### Verified facts and changes
- Direct production checks returned HTTP 200 for the HTTPS apex, `/founding40/`, `/robots.txt` and `/sitemap.xml`. HTTP apex and HTTPS `www` both resolved to `https://therisingsoncoffee.com/`.
- Live canonicals remain correct for Home and Founding 40. Live robots permits public crawling, excludes `/thanks.html` and declares the HTTPS-apex sitemap; the sitemap lists Home, Founding 40, Story, Privacy and Terms.
- Checkout remains intentionally disabled. The live homepage shows **Checkout Locked** and states that no orders or payments are accepted; repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`.
- Repository state remains public on `main`; tracked `CNAME` remains `therisingsoncoffee.com`. The GitHub connector does not expose the direct Pages-settings endpoint, so no Pages setting was changed.
- Public DNS still resolves the four GitHub Pages apex A records and `www` CNAME `therisingsoncoffee.github.io.` MX remains Porkbun, SPF remains `v=spf1 include:_spf.porkbun.com ~all`, and the existing `default` DKIM and DMARC `p=quarantine` records resolve. No DNS, MX, SPF, DKIM or DMARC setting was changed.
- A targeted search of the connected `therisingsoncoffee@gmail.com` account found no FDACS classification, supplier quote/compliance package, COI or insurer-issued quote received after 2026-11-20. This does not inspect the separate hosted `hello@therisingsoncoffee.com` IMAP inbox or sent history and does not imply that no hosted-mailbox replies exist.
- No supplier is promoted to primary or verified contingency. Quote-level delivered economics, approved Original/Decaf products, food-safety/allergen controls, facility/licence evidence, lot traceability, recall procedure/contact, COI terms, responsibility allocation and final compliant label evidence remain incomplete.

### Regulatory and insurance status
- Section 500.12 of the 2026 Florida Statutes requires a permit for a person or business operating a covered food establishment, with annual renewal and fees based on classified activities. The statute and general FDACS pages do not classify Rising Son's exact supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model. Written FDACS classification, exact permit, fee and renewal term remain required before any permit budget or paid orders.
- FDA guidance places food-facility registration on facilities that manufacture, process, pack or hold food unless exempt. The planned supplier performs those physical activities, but its facility identity, role and applicable registration evidence must be retained; this does not determine Rising Son's Florida classification.
- No reviewed Florida Chapter 500, FDACS or federal FDA source states a universal general- or product-liability insurance purchase mandate for this exact seller model. Florida's official small-business guide identifies workers' compensation and commercial automobile as coverages that may be legally required and warns that licences or local rules may add requirements. This is an evidence-limited operational conclusion, not legal advice or affirmative clearance; supplier/platform contract demands and prudent products/completed-operations coverage remain separate gates.

### Automation capacity
- The supported private automation lookup returned no visible task records in this run, so current slot capacity could not be independently enumerated. No automation was paused, restored, created or swapped, and no persistent self-management claim is made.

### Compact command center
- **Readiness:** approximately 75%; free-reservation surface ready, commerce not ready.
- **Owner decisions required now:** none newly created today.
- **Launch blockers:** written FDACS classification; authenticated hosted `hello@` review; one verified primary plus two independent contingencies with supplier-issued economics and complete compliance/label evidence; insurer-issued quote comparison and owner insurance decision; LLC/EIN, payment testing and explicit owner commercial-launch authorization.
- **Next three priorities:** (1) obtain and archive FDACS's written classification with exact permit, fee and renewal term if applicable; (2) review the hosted mailbox and reconcile known agency/supplier replies before any follow-up; (3) convert the strongest supplier screens into one verified primary and two contingencies, then complete economics, label and insurance review while checkout remains locked.

### Owner decision log
- No spend, signature, entity formation, supplier selection, insurance binding, payment activation, checkout change or commercial promise occurred.
- Preserve the launch gate: do not accept paid orders until supplier economics, compliant label, regulatory classification, insurance decision and explicit owner authorization are complete.

Official sources reviewed 2026-11-21:
- https://wwwo.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599%2F0500%2FSections%2F0500.12.html
- https://www.myfloridacfo.com/docs-sf/consumer-services-libraries/consumerservices-documents/understanding-coverage/consumer-guides/small-business-guide.pdf
- https://www.fda.gov/food/food-industry/how-start-food-business


## Launch operations check — 2026-11-23

### Verified facts and changes
- Direct live-browser checks confirmed the HTTPS apex homepage and `/founding40/` load successfully. `http://therisingsoncoffee.com/` and `https://www.therisingsoncoffee.com/` both resolve to `https://therisingsoncoffee.com/`.
- Live canonical tags remain correct: `https://therisingsoncoffee.com/` for Home and `https://therisingsoncoffee.com/founding40/` for Founding 40.
- Live `robots.txt` allows public crawling, excludes `/thanks.html` and declares the HTTPS-apex sitemap. Live `sitemap.xml` lists Home, Founding 40, Story, Privacy and Terms.
- Checkout remains intentionally disabled in both surfaces: the live homepage shows a disabled **Checkout Locked** control and says no orders or payments are accepted; repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`.
- GitHub `main` is at commit `2edd5984cf676a0a99f71654475a68732dbe6588`. Pages build-and-deployment run 342 for that commit completed successfully on November 23, 2026. The approved connector still does not expose the direct Pages-settings endpoint, but the current Actions result and live production behavior verify deployment health.
- Live apex and `www` resolution prove the public web records are functioning. Full current DNS RR enumeration was unavailable from the approved connector/runtime in this run, so the last independently verified November 21 MX/SPF/DKIM/DMARC state remains the retained baseline. No Pages, DNS, MX, SPF, DKIM, DMARC, checkout or payment configuration was changed.
- Supplier status was reconciled today in `docs/supplier-product-status.md`: all 11 September Gmail-side supplier threads contain exactly one outbound message and zero Gmail-side replies. This does not inspect the separately hosted mailbox or negate the known CoffeeAM and Temecula hosted replies. No supplier is promoted to primary or verified contingency.

### Regulatory and insurance status
- Current 2026 section 500.12 still requires permits for businesses operating covered food establishments, with annual renewal and activity-classified fees, but it does not classify Rising Son's exact supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model.
- Current FDACS retail and wholesale permit pages describe applications, inspections and fees for classified establishments but do not resolve this model. A written FDACS classification, exact permit type, exact fee and renewal term remain mandatory before budgeting a permit or accepting paid orders.
- FDACS's Food Permit Center currently warns that payments submitted December 14, 2026 through January 11, 2027 may experience processing delays. This creates no present payment or application action because Rising Son has not received its classification.
- FDA guidance continues to place facility registration on facilities that manufacture, process, pack or hold food unless exempt. The supplier's legal facility identity and applicable registration evidence must therefore be collected; the guidance does not establish Rising Son as the registering facility for this no-handling model.
- No reviewed Florida Chapter 500, FDACS, FDA or Florida insurance source states a universal requirement that this exact seller purchase general or product-liability insurance. Florida's official small-business guide identifies workers' compensation thresholds, not a universal GL/product-liability mandate. Supplier/platform contract requirements and prudent products/completed-operations coverage remain separate launch gates. This is an evidence-limited operational conclusion, not legal advice or affirmative clearance.

### Automation capacity
- The supported automation lookup returned no visible task records in this run, so enabled-slot capacity could not be independently enumerated or safely changed.
- No automation was paused, restored, created or swapped. No persistent self-management claim is made.

### Compact command center
- **Readiness:** approximately 75%; the free-reservation surface is operational, commerce is not launch-ready.
- **Verified today:** live HTTPS/redirects/canonicals/robots/sitemap; disabled checkout; successful current Pages deployment; supplier Gmail-side thread reconciliation.
- **Launch blockers:** written FDACS classification; authenticated hosted `hello@` review; one verified primary and two independent contingencies with supplier-issued economics and complete product, food-safety/allergen, lot-traceability, recall, facility/licence, COI, responsibility-allocation and final-label evidence; insurer-issued quote comparison and owner insurance decision; LLC/EIN, payment testing and explicit commercial-launch authorization.
- **Owner decisions required now:** none newly created today.

### Next three priorities
1. Obtain and archive FDACS's written classification for the exact no-home-handling model, including precise permit, fee and renewal term if applicable.
2. Restore supported access to the hosted `hello@therisingsoncoffee.com` mailbox; review the known CoffeeAM/Temecula replies, delivery-failure notice, FDACS correspondence and sent history before any follow-up.
3. Convert the strongest supplier screens into one verified primary and two contingencies, then finish quote-level economics, compliant label review and insurer-issued comparisons while checkout remains locked.

### Owner decision log
- No spend, signature, entity formation, permit application, supplier selection, insurance binding, payment activation, checkout change or commercial promise occurred.
- Preserve the launch gate: accept no paid order until supplier economics, compliant label, regulatory classification, insurance decision and explicit owner authorization are complete.

Official sources reviewed 2026-11-23:
- https://wwwo.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599%2F0500%2FSections%2F0500.12.html
- https://www.fdacs.gov/Business-Services/Food-Establishments/Retail-Food-Establishment-Permit
- https://www.fdacs.gov/Business-Services/Food-Establishments/Wholesale-Manufactured-Food-Establishment-Permit
- https://foodpermit.fdacs.gov/
- https://www.fda.gov/food/food-industry/how-start-food-business
- https://www.myfloridacfo.com/docs-sf/consumer-services-libraries/consumerservices-documents/understanding-coverage/consumer-guides/small-business-guide.pdf

## Launch operations check — 2026-11-24

### Verified facts and changes
- Live browser verification confirmed that the HTTPS apex homepage and `/founding40/` load successfully. HTTPS `www` resolves to `https://therisingsoncoffee.com/`.
- Live canonical tags remain correct: `https://therisingsoncoffee.com/` for Home and `https://therisingsoncoffee.com/founding40/` for Founding 40.
- Live `robots.txt` allows public crawling, excludes `/thanks.html` and declares the HTTPS-apex sitemap. Live `sitemap.xml` lists Home, Founding 40, Story, Privacy and Terms.
- Checkout remains intentionally disabled. The live homepage shows a disabled **Checkout Locked** control and states that no orders or payments are accepted; repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`.
- Repository `CNAME` remains `therisingsoncoffee.com`. No Pages, DNS, MX, SPF, DKIM, DMARC, checkout or payment setting was changed. Live web behavior was verified before any edit; the last independently enumerated November 21 MX/SPF/DKIM/DMARC state remains the retained mail-DNS baseline.
- Supplier and Finance workstreams were reconciled against the current GitHub source of truth. No new supplier-issued quote, compliance evidence, insurer-issued quote or FDACS classification was found after the November 23 records.

### Supplier and finance coordination
- No supplier is promoted to primary or verified contingency. Known CoffeeAM and Temecula replies plus a delivery-failure notice remain in the separate hosted `hello@` mailbox and must be reviewed before follow-up. Berk's remains the strongest current screen but lacks quote-level economics and complete facility/licence, food-safety/allergen, lot-traceability, recall, COI/additional-insured, indemnity, responsibility-allocation and final-label evidence.
- Product economics remain unpopulated because the required supplier-issued Original/Decaf quote, packaging/label/grind/setup/pick-pack/shipping inputs, processor rate and replacement terms are still missing.
- The FDACS permit budget remains **UNKNOWN**, not zero, pending written classification of the exact supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model and any exact permit, fee and renewal term.
- No reviewed Florida Chapter 500, FDACS, FDA or Florida insurance authority establishes a universal general- or product-liability purchase mandate for this exact seller model. This remains an evidence-limited finding, not legal clearance; supplier/platform contract requirements and prudent products/completed-operations coverage are separate launch gates.
- No insurer-issued Rising Son indication is retained. Eligibility, annual/upfront/monthly-equivalent premium, deductible, exclusions, nationwide private-label eligibility and optional recall/cyber terms remain pending.

### Automation capacity
- Supported automation lookup found four enabled, active, nonredundant tasks: Original Trend Content, Launch Ops, Supplier/Product and Finance. Six other tasks are paused and four one-time tasks are complete.
- No task was paused, restored, created or swapped because no enabled task is genuinely idle or redundant and no higher-value temporary task requires a slot.

### Compact command center
- **Readiness:** approximately 75%; the free-reservation surface is operational, commerce is not launch-ready.
- **Verified today:** HTTPS apex; `www` redirect; Founding 40; Home and Founding 40 canonicals; public robots and sitemap; disabled checkout; current Supplier/Finance evidence state; automation capacity.
- **Changes made:** this evidence-only command-center update. No infrastructure, email, DNS, supplier, insurance, payment or checkout mutation occurred.
- **Launch blockers:** written FDACS classification; authenticated hosted `hello@` review; one verified primary plus two independent contingencies with supplier-issued economics and complete product/compliance/label evidence; insurer-issued quote comparison and owner insurance decision; LLC/EIN, payment testing and explicit commercial-launch authorization.
- **Owner decisions required now:** none newly created today.

### Next three priorities
1. Obtain and archive FDACS's written classification for the exact no-home-handling model, including precise permit, fee and renewal term if applicable.
2. Restore supported access to the hosted `hello@therisingsoncoffee.com` mailbox; review Inbox/Sent, known CoffeeAM/Temecula replies, the delivery-failure notice, FDACS correspondence and any PPIB response before follow-up.
3. Convert the strongest supplier screens into one verified primary and two contingencies, then complete quote-level economics, compliant label review and insurer-issued comparisons while checkout remains locked.

### Owner decision log
- No spend, signature, entity formation, permit application, supplier selection, insurance binding, payment activation, checkout change or commercial promise occurred.
- Preserve the launch gate: accept no paid order until supplier economics, compliant label, regulatory classification, insurance decision and explicit owner authorization are complete.



## Command center — 2026-11-26

### Verified operating state

- **Site:** HTTPS apex returned 200. HTTPS `www` resolved to the HTTPS apex. `/founding40/`, `/robots.txt` and `/sitemap.xml` each returned 200.
- **Canonical and crawl controls:** live Home canonical is `https://therisingsoncoffee.com/`; live Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`. Robots allows the site, disallows `/thanks.html` and points to the HTTPS-apex sitemap. The sitemap lists Home, Founding 40, Story, Privacy and Terms on the HTTPS apex.
- **Checkout:** the live homepage still displays “Checkout Locked” and “No orders or payments are being accepted.” Repository `checkout-config.js` remains `enabled: false` with an empty payment link.
- **Pages/domain configuration:** repository `CNAME` remains `therisingsoncoffee.com`. No Pages, DNS, MX, SPF, DKIM or DMARC record was edited. Raw DNS record queries could not be repeated in this runtime, so the prior verified mail-DNS evidence remains authoritative; successful web resolution is not treated as fresh mail-DNS verification.
- **Supplier state:** verified primary none; verified contingency 1 none; verified contingency 2 none. Gillies Coffee and Cooper’s Cask were added as public research screens, not quotes or qualified suppliers. The controlled new-outreach order remains Berk’s Beans, Ross Street Roasting and Raptis Coffee; known Temecula and CoffeeAM hosted-mailbox replies remain unread here.
- **Economics:** supplier-issued Original/Decaf unit costs, packaging, labels, setup, pick/pack, zone shipping, replacement allocation, processor cost, price, tumbler cost, CAC and retention inputs remain incomplete. Contribution, margin, break-even, cash-to-open, subscription economics and final pricing therefore remain unverified.
- **Regulatory:** FDACS has not issued the requested written classification for the exact supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model. Permit requirement, type, fee, renewal and inspection/location rules remain unknown and unbudgeted.
- **Insurance:** no reviewed authority currently supports claiming a universal Florida or federal GL/product-liability purchase mandate for this exact seller model; this is not legal clearance. Supplier/platform contractual requirements and prudent products/completed-operations coverage remain separate. No insurer-issued Rising Son indication or quote is retained.
- **Automation capacity:** 14 tasks were inspected: four enabled core tasks (Original Trend Content, Launch Ops, Supplier/Product and Finance), six paused and four completed. The four enabled tasks are active and nonredundant. No task was paused, restored or swapped because no higher-value temporary task required a slot.

### Changes completed

- Reverified the live site, redirect, Founding 40 endpoint, crawl files, canonicals and checkout lock.
- Reconciled the Supplier and Finance workstreams into this launch command center.
- Preserved checkout, Pages and all DNS/mail configuration without modification.

### Exact blockers

1. Supported access to the hosted `hello@therisingsoncoffee.com` Inbox and Sent folders, including CoffeeAM, Temecula, FDACS, PPIB/insurance and delivery-failure correspondence; then a received-header self-test proving exactly `From: hello@therisingsoncoffee.com`.
2. A supplier-issued complete quote and evidence package covering Original and Decaf, whole/ground variants, all unit/setup/label/packaging/warehouse/pick-pack/shipping costs, blind DTC fulfillment, legal roles/facility, licenses/FDA status, food-safety/allergen controls, lot traceability, recall contacts, COI/additional-insured terms, indemnity, label/recall allocation, replacement terms and final compliant label.
3. Written FDACS classification and an insurer-issued comparable indication before any permit budget, insurance selection, final price or commercial checkout decision.

### Owner decisions

- **None required today.** Keep checkout disabled.
- Later decisions, only after evidence is complete: choose supplier/product, choose insurance scope, approve final price/offer and authorize commercial launch.

### Next three priorities

1. Regain supported hosted-mailbox visibility, reconcile the known replies/attachments and verify the delivered sender identity without changing MX/SPF/DKIM.
2. Use that mailbox to obtain the model-specific written FDACS classification and the first confirmed-nonduplicate supplier qualification response.
3. Populate the unit-economics and compliance/insurance budget only from supplier-issued, regulator-issued and insurer-issued inputs; then present the launch/insurance decisions to the owner.


## Command center — 2026-11-28

### Verified facts and substantive changes

- **Live site:** the HTTPS apex homepage and `/founding40/` loaded successfully. HTTP apex and HTTPS `www` both resolved to `https://therisingsoncoffee.com/`.
- **Canonical and crawl controls:** live Home canonical remains `https://therisingsoncoffee.com/`; live Founding 40 canonical remains `https://therisingsoncoffee.com/founding40/`. Live `robots.txt` allows crawling, disallows `/thanks.html` and points to the HTTPS-apex sitemap. Live `sitemap.xml` lists Home, Founding 40, Story, Privacy and Terms.
- **Checkout:** the live homepage still shows a disabled **Checkout Locked** control and “No orders or payments are being accepted.” No checkout or payment setting was changed.
- **Pages/domain:** repository `CNAME` remains `therisingsoncoffee.com`. No Pages, DNS, MX, SPF, DKIM or DMARC record was edited. Successful web resolution is not treated as a new enumeration of mail DNS; preserve the last independently verified mail-DNS baseline.
- **Supplier:** verified primary none; verified contingency 1 none; verified contingency 2 none. Dripshipper was added only as a public research screen. Its public starting/reference figures are not a Rising Son quote, and its Temecula fulfillment overlap means it is not independent contingency evidence.
- **Economics:** no new supplier-issued Original/Decaf quote exists. Unit COGS, delivered cost, margins, bag-size optimization, break-even, cash requirements, subscriptions, CAC/retention and final prices remain unverified. Founding 40 tumbler cost remains a separate unquoted acquisition expense.
- **Regulatory:** FDACS has not issued the requested written classification for the exact supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model. Permit requirement, precise permit type, fee, renewal term and inspection/location rules remain unknown and unbudgeted.
- **Insurance:** no reviewed Florida or federal authority establishes a universal general- or product-liability purchase mandate for this exact seller model. This is an evidence-limited operational finding, not legal clearance. Supplier/platform contract requirements and prudent products/completed-operations protection remain separate gates. No insurer-issued Rising Son indication is retained.
- **Automation capacity:** the supported automation lookup returned no visible task records in this run, so enabled-slot capacity could not be independently enumerated. No automation was paused, restored, created or swapped; no persistent self-management claim is made.

### Exact blockers

1. Supported access to the hosted `hello@therisingsoncoffee.com` Inbox and Sent folders, including known CoffeeAM, Temecula, FDACS, PPIB/insurance and delivery-failure correspondence; then a received-header self-test proving the delivered `From` identity.
2. One supplier-issued primary package plus two independent contingencies covering Original/Decaf commercial economics and legal roles, facilities, applicable licences/FDA status, food-safety/allergen controls, lot traceability, recall contacts, COI/additional-insured terms, indemnity, label/recall allocation, remedies and supplier-reviewed final labels.
3. Written FDACS classification and insurer-issued comparable indications before any permit budget, insurance decision, final price or commercial checkout decision.

### Owner decisions

- **None required today.** Keep checkout disabled.
- Later, after evidence is complete: select supplier/product, choose insurance scope, approve final price/offer and explicitly authorize commercial launch.

### Next three priorities

1. Restore supported hosted-mailbox visibility and reconcile agency, supplier and insurance threads before any duplicate outreach.
2. Obtain and archive FDACS's written model-specific classification, including precise permit, fee and renewal term if applicable.
3. Qualify one primary and two independent supplier contingencies, then complete quote-level economics, final-label review and insurer-issued comparisons while checkout remains locked.

### Owner decision log

- No spend, signature, entity formation, permit application, supplier selection, insurance binding, payment activation, checkout change or commercial promise occurred.
- Preserve the launch gate: no paid orders until supplier economics, compliant label, regulatory classification, insurance decision and explicit owner authorization are complete.

Official sources reviewed 2026-11-28:

- https://wwwo.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599%2F0500%2FSections%2F0500.12.html
- https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Retail-Food-Establishment-Permit
- https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Wholesale-Manufactured-Food-Establishment-Permit
- https://foodpermit.fdacs.gov/Guides/PermittingGuide.aspx
- https://www.fda.gov/food/food-industry/how-start-food-business
- https://www.myfloridacfo.com/docs-sf/consumer-services-libraries/consumerservices-documents/understanding-coverage/consumer-guides/small-business-guide.pdf

## Command center — 2026-11-29

### Verified facts and changes

- **Live infrastructure:** HTTPS apex loaded successfully. HTTP apex and HTTPS `www` both resolved to `https://therisingsoncoffee.com/`. The live Founding 40 page loaded at `/founding40/`.
- **Canonical and crawl controls:** live Home canonical is `https://therisingsoncoffee.com/`; live Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`. Live `robots.txt` allows crawling, disallows `/thanks.html` and points to the HTTPS-apex sitemap. Live `sitemap.xml` lists Home, Founding 40, Story, Privacy and Terms.
- **Checkout:** the live homepage displays a disabled **Checkout Locked** control and states that no orders or payments are accepted. Repository `checkout-config.js` remains `enabled: false` with an empty payment link.
- **Pages/domain:** repository `CNAME` remains `therisingsoncoffee.com`. No Pages, DNS, MX, SPF, DKIM, DMARC, email, checkout or payment setting was changed. Successful web resolution is not treated as a fresh enumeration of mail DNS; preserve the prior verified mail-DNS baseline.
- **Supplier coordination:** no supplier response or documentary evidence was added after the November 28 reconciliation. Verified primary: none. Verified contingency 1: none. Verified contingency 2: none. Berk's, Ross Street and Raptis remain research screens; Cerca was added only as a held public-capability/economics screen. No outreach was sent.
- **Finance coordination:** no supplier-issued quote, regulator-issued classification or insurer-issued indication was added. COGS, delivered cost, margins, bag-size optimization, break-even, cash requirements, subscription economics, CAC/retention, Founding 40 tumbler economics and final prices remain unverified.
- **Regulatory:** current section 500.12 requires permits for businesses operating covered food establishments and annual renewal, but does not classify this exact supplier-roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model. FDACS's retail/wholesale pages and permit guide also do not resolve that exact classification. Permit requirement, type, fee, renewal, inspection and location rules remain unknown and unbudgeted pending written FDACS classification.
- **Insurance:** Florida's current official small-business insurance guide states that workers' compensation and commercial automobile coverage may be the only coverages required by Florida law, while local or licensed-activity requirements may differ. No reviewed Florida or federal authority establishes a universal general- or product-liability purchase mandate for this exact seller model. This is an evidence-limited operational finding, not legal clearance; supplier/platform contract requirements and prudent products/completed-operations protection remain separate launch gates.
- **Gmail visibility:** targeted November 29 searches in connected `therisingsoncoffee@gmail.com` found no new FDACS, selected-supplier or insurance messages after November 28. This does not rule out messages in the separate hosted `hello@therisingsoncoffee.com` mailbox.
- **Automation capacity:** fourteen tasks were inspected: four enabled core tasks (Original Trend Content, Launch Ops, Supplier/Product and Finance), six paused and four completed. The enabled tasks are active and nonredundant. No task was paused, restored, created or swapped because no higher-value temporary task required a slot.

### Exact blockers

1. Supported access to the hosted `hello@therisingsoncoffee.com` Inbox and Sent folders, including known CoffeeAM, Temecula, FDACS, PPIB/insurance and delivery-failure correspondence; then a received-header self-test proving the delivered From identity.
2. One supplier-issued primary package plus two independent contingencies covering Original/Decaf economics and legal roles, facilities, applicable licences/FDA status, food-safety/allergen controls, lot-to-order traceability, recall evidence/contacts, products/completed-operations COI/additional-insured terms, indemnity, label/recall allocation, remedies and supplier-reviewed final labels.
3. Written FDACS classification and insurer-issued comparable indications before any permit budget, insurance selection, final price or commercial checkout decision.

### Owner decisions

- **None required today.** Keep checkout disabled.
- Later, only after evidence is complete: select supplier/product, choose insurance scope, approve final price/offer and explicitly authorize commercial launch.

### Next three priorities

1. Restore supported hosted-mailbox visibility and reconcile agency, supplier and insurance threads before any duplicate outreach.
2. Obtain and archive FDACS's written classification for the exact no-home-handling model, including precise permit, fee and renewal term if applicable.
3. Qualify one primary and two independent supplier contingencies, then complete quote-level economics, final-label review and insurer-issued comparisons while checkout remains locked.

### Owner decision log

- No spend, signature, entity formation, permit application, supplier selection, insurance binding, payment activation, checkout change or commercial promise occurred.
- Preserve the launch gate: no paid orders until supplier economics, compliant label, regulatory classification, insurance decision and explicit owner authorization are complete.

Official sources reviewed 2026-11-29:

- https://wwwo.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599%2F0500%2FSections%2F0500.12.html
- https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Retail-Food-Establishment-Permit
- https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Wholesale-Manufactured-Food-Establishment-Permit
- https://foodpermit.fdacs.gov/Guides/PermittingGuide.aspx
- https://www.fda.gov/food/food-industry/how-start-food-business
- https://www.myfloridacfo.com/docs-sf/consumer-services-libraries/consumerservices-documents/understanding-coverage/consumer-guides/small-business-guide.pdf



## Command center — 2026-12-03

### Verified facts and changes

- **Live site:** browser verification confirmed that the HTTPS apex homepage loads, HTTPS `www` redirects to `https://therisingsoncoffee.com/`, and `/founding40/`, `/robots.txt` and `/sitemap.xml` are public.
- **Canonical and crawl controls:** live Home canonical is `https://therisingsoncoffee.com/`; live Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`. Robots allows crawling, disallows `/thanks.html` and points to the apex sitemap. The sitemap lists Home, Founding 40, Story, Privacy and Terms.
- **Checkout:** the live homepage displays a disabled **Checkout Locked** control and “No orders or payments are being accepted.” Repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`.
- **Pages/domain:** repository `CNAME` remains `therisingsoncoffee.com`. The live Pages surface and redirects were inspected before this documentation-only edit. Raw DNS tooling was unavailable in this runtime, so the prior independently enumerated A/CNAME/MX/SPF/DKIM/DMARC baseline remains authoritative. No Pages, DNS, MX, SPF, DKIM, DMARC, email, checkout or payment setting was changed.
- **Supplier coordination:** verified primary: none; verified contingency 1: none; verified contingency 2: none. Berk's remains the strongest public screen; Ross Street and Raptis remain contingency screens. Conflicting public program terms and incomplete commercial/compliance evidence prevent qualification. No new supplier reply, email, sample order, contract or external mutation occurred.
- **Finance coordination:** no supplier-issued Original/Decaf quote or usable quote-level COGS exists. Delivered cost, margin, bag-size optimization, break-even, cash-to-open, subscription economics, CAC/retention, Founding 40 tumbler economics and final prices remain unverified.
- **Regulatory:** FDACS has not issued a written classification for the exact Florida supplier-sourced/roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model. Permit requirement, class, precise fee, renewal and any inspection/location rule remain unknown and unbudgeted.
- **Insurance:** no reviewed controlling Florida or federal authority establishes a universal general- or product-liability purchase mandate for this exact model. This is an evidence-limited operational finding, not legal clearance. Supplier/platform contractual requirements and prudent products/completed-operations protection remain separate gates. No insurer-issued Rising Son quote or indication is retained.
- **Automation capacity:** the supported task lookup returned no visible task records in this run, so enabled-slot capacity could not be independently enumerated. No task was paused, restored, created or swapped; all existing schedules were left unchanged and no persistent self-management claim is made.

### Launch blockers

1. Written FDACS classification for the exact no-home-handling model, with precise permit, fee and renewal terms if applicable.
2. Supported access to the hosted `hello@therisingsoncoffee.com` Inbox/Sent and delivered-From proof before any duplicate supplier or regulator outreach.
3. One verified primary and two independent contingencies with supplier-issued Original/Decaf economics plus legal-role/facility, applicable licence/FDA, food-safety/allergen, lot-traceability, recall, COI/additional-insured, indemnity, label/recall allocation, remedies and final-label evidence.
4. Insurer-issued comparable indications and the owner's insurance decision, followed by final economics, payment testing and explicit commercial-launch authorization.

### Owner decisions

- **None newly required today.** Keep checkout disabled.
- Later, after evidence is complete: select supplier/products, choose insurance scope, approve final price/offer and explicitly authorize commercial launch.

### Next three priorities

1. Restore supported hosted-mailbox visibility; review supplier, FDACS, insurance and delivery-failure threads and verify the delivered `From: hello@therisingsoncoffee.com` identity.
2. Obtain and archive FDACS's written model-specific classification, including exact permit, fee and renewal term if applicable.
3. Convert the strongest supplier screens into one verified primary and two independent contingencies, then complete quote-level economics, compliant-label review and insurer-issued comparisons while checkout remains locked.

### Owner decision log

- No spend, signature, entity formation, permit application, supplier selection, insurance binding, payment activation, checkout change or commercial promise occurred.
- Preserve the launch gate: accept no paid order until supplier economics, compliant label, regulatory classification, insurance decision and explicit owner authorization are complete.

## Command center — 2026-12-04

### Verified facts and changes

- **Live HTTPS and routing:** browser verification confirmed the HTTPS apex homepage and Founding 40 page load successfully. Both `http://therisingsoncoffee.com/` and `http://www.therisingsoncoffee.com/` terminate at `https://therisingsoncoffee.com/`; HTTPS `www` also terminates at the apex.
- **Canonical, crawl and mixed-content controls:** live Home canonical is `https://therisingsoncoffee.com/`; Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`. `robots.txt` allows public crawling, blocks only `/thanks.html` and points to the apex sitemap. The sitemap lists Home, Founding 40, Story, Privacy and Terms. No `http:` source or link was found in the live homepage DOM.
- **Checkout:** live checkout remains disabled and visibly says **Checkout Locked** and “No orders or payments are being accepted.” Repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`.
- **Pages and DNS inspected before edit:** repository `CNAME` remains `therisingsoncoffee.com`. Google Public DNS returned the four GitHub Pages apex A records `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`; `www` CNAME remains `therisingsoncoffee.github.io`. Porkbun MX remains `fwd1.porkbun.com` priority 10 and `fwd2.porkbun.com` priority 20. SPF remains `v=spf1 include:_spf.porkbun.com ~all`; selector `default` DKIM resolves; DMARC remains `p=quarantine`. No Pages or DNS record was changed.
- **Founding 40:** public copy still states that reservation is free, is not a preorder, investment or purchase commitment, and that the verified product, price, shipping, fulfillment terms and Founding benefit will be shown before a purchase decision. The form was inspected but not resubmitted, avoiding a duplicate test reservation.
- **Supplier coordination:** the 2026-12-04 supplier audit added Dose Coffee as a research-stage screen only; its public evidence does not establish the required stored, blind individual-DTC model. Berk's Beans, Ross Street Roasting and Raptis Coffee remain the ranked held qualification queue. Verified primary: **0**; verified contingencies: **0**. No outreach, sample, account, payment, contract or product selection occurred.
- **Finance coordination:** no supplier-issued Original/Decaf quote, insurer-issued indication or written FDACS classification has been archived. Final delivered COGS, margins, bag-size choice, Founding 40 tumbler economics, cash-to-open, break-even, subscription economics and prices remain UNKNOWN.
- **Regulatory and insurance:** FDACS has not issued a written model-specific classification. No reviewed Florida or federal primary authority establishes a universal general- or product-liability purchase mandate for this exact no-home-handling model; this remains an evidence-limited operational finding, not legal clearance. Supplier/platform contract requirements and prudent products/completed-operations protection remain separate decision gates.
- **Automation capacity:** the supported task lookup returned no visible automation records in this run, so enabled-slot capacity could not be independently enumerated. No task was paused, restored, created or swapped; all schedules were left unchanged and no persistent self-management claim is made.

### Launch blockers

1. Written FDACS classification for the exact Florida online supplier-sourced/roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model, including precise permit, fee, renewal and inspection/location terms if applicable.
2. Supported access to the hosted `hello@therisingsoncoffee.com` Inbox/Sent and received-header proof before duplicate supplier, regulator or insurance outreach.
3. One verified primary and two independent contingencies with supplier-issued Original/Decaf economics and legal-role/facility, applicable licence/FDA, food-safety/allergen, lot-traceability, recall, COI/additional-insured, indemnity, final-label/recall allocation and remedies evidence.
4. Insurer-issued comparable indications and the owner's insurance decision, followed by final economics, payment testing and explicit commercial-launch authorization.

### Owner decisions

- **None newly required today.** Keep checkout disabled.
- Later, after evidence is complete: select supplier/products, choose insurance scope, approve final price and Founding offer, and explicitly authorize commercial launch.

### Next three priorities

1. Restore supported hosted-mailbox visibility; reconcile supplier, FDACS, insurance and delivery-failure threads and prove the delivered `From: hello@therisingsoncoffee.com` identity.
2. Obtain and archive FDACS's written classification, including exact permit, fee and renewal term if applicable.
3. Convert the strongest supplier screens into one verified primary and two independent contingencies, then complete quote-level economics, final-label review and insurer-issued comparisons while checkout remains locked.

### Owner decision log

- No spend, signature, entity formation, permit application, supplier selection, insurance binding, payment activation, checkout change, DNS change or commercial promise occurred.
- Preserve the launch gate: no paid order until supplier economics, compliant label, regulatory classification, insurance decision and explicit owner authorization are complete.

## Command center — 2026-12-05

### Verified facts and changes

- **Live site:** direct browser verification confirmed the HTTPS apex homepage and `/founding40/` render successfully. HTTP apex and HTTPS `www` both redirect to `https://therisingsoncoffee.com/`.
- **Indexing controls:** the live Home canonical is `https://therisingsoncoffee.com/`; the Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`. Live `robots.txt` allows crawling, disallows `/thanks.html` and names the apex sitemap. Live `sitemap.xml` lists Home, Founding 40, Story, Privacy and Terms.
- **Checkout gate:** the live homepage still shows a disabled **Checkout Locked** control and “No orders or payments are being accepted.” Repository `checkout-config.js` remains `enabled: false` with an empty payment link. No payment, checkout or public-offer setting changed.
- **Pages/DNS preservation:** repository `CNAME` remains `therisingsoncoffee.com`; live redirects and certificate-backed HTTPS remain consistent with the configured Pages custom domain. Raw A/MX/TXT/DKIM/DMARC records were not independently re-queried in this run, so the 2026-11-30 verified DNS set remains the last DNS authority. No DNS, MX, SPF, DKIM or DMARC record was edited.
- **Supplier coordination:** primary = 0; contingency 1 = 0; contingency 2 = 0. Berk’s remains the strongest incomplete screen; Ross Street and Raptis remain held qualification candidates. Dose Coffee was added only as a research-stage public-capability screen and was not promoted. No supplier-issued complete Original/Decaf quote, paired sample approval or complete evidence packet exists.
- **Economics/compliance coordination:** no quote-level delivered COGS, final margin, bag-size decision, subscription case, Founding 40 tumbler cost or cash-to-open result is verified. No written FDACS classification or exact applicable permit/fee/renewal exists. No insurer-issued Rising Son indication is archived.
- **Insurance legal split:** no reviewed controlling Florida or federal authority establishes a universal general- or product-liability purchase mandate for this exact model. Supplier/platform contractual requirements and prudent products/completed-operations protection remain separate decision gates; this is not legal clearance.
- **Mailbox blocker:** supported hosted `hello@therisingsoncoffee.com` Inbox/Sent access and received-header proof remain unavailable. Connected Gmail showed no new relevant supplier, regulator, insurance or named-candidate message; Gmail send-as remains unsafe for outreach because it can substitute the Gmail identity.
- **Automation capacity:** the supported automation lookup returned no visible task records in this run, including for the known task IDs. No task was paused, restored, created or swapped; schedules were preserved and no persistent self-management claim is made.

### Launch blockers

1. Written FDACS classification for the exact Florida online supplier-sourced/roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model, including whether a permit applies and the precise permit, fee, renewal and inspection/location terms if so.
2. Supported hosted-mailbox visibility and received-header proof, followed by Inbox/Sent reconciliation before any nonduplicate supplier, FDACS or insurer follow-up.
3. One verified primary and two independent contingencies with supplier-issued Original/Decaf economics plus legal-role/facility, applicable licence/FDA, food-safety/allergen, lot-traceability, recall, COI/additional-insured, indemnity, final-label/recall allocation and remedy evidence.
4. Comparable insurer-issued indications and the owner’s insurance decision, followed by final delivered economics and explicit commercial-launch authorization.

### Owner decisions

- **None newly required today.** Keep checkout disabled.
- Later, after evidence is complete: select supplier/products, decide insurance scope, approve final pricing and Founding 40 offer, and explicitly authorize commercial launch.

### Next three priorities

1. Restore supported hosted-mailbox access, prove delivered `From: hello@therisingsoncoffee.com`, and reconcile supplier, FDACS, insurance and delivery-failure threads before outreach.
2. Obtain FDACS’s written model classification and one complete supplier quote/evidence packet while continuing qualification until two viable backups are independently documented.
3. Use verified supplier/regulatory facts to obtain comparable insurer indications and finish delivered COGS, margin, bag-size, Founding 40 tumbler and cash-to-open scenarios before any price or insurance decision.

### Owner decision log

- No spend, signature, entity formation, permit application, supplier selection, sample order, insurance binding, payment activation, checkout change, DNS change or commercial promise occurred.
- Preserve the launch gate: no paid order until supplier economics, compliant final label, written regulatory classification, insurance decision and explicit owner authorization are complete.

## Command center — 2026-12-06

### Verified facts and changes

- **Repository/site controls:** current source still defines the apex canonical as `https://therisingsoncoffee.com/` and the Founding 40 canonical as `https://therisingsoncoffee.com/founding40/`. `robots.txt` allows public crawling, disallows only `/thanks.html`, and names the apex sitemap. `sitemap.xml` lists Home, Founding 40, Story, Privacy and Terms. The repository `CNAME` remains `therisingsoncoffee.com`.
- **Live verification boundary:** the live site was successfully browser-verified on 2026-12-05. Direct live-page and raw DNS lookups were unavailable in this runtime on 2026-12-06, so today’s inspection is repository-backed and does not replace the 2026-12-05 live/redirect/certificate result or the last independently enumerated DNS baseline. No Pages, A/CNAME, MX, SPF, DKIM or DMARC record was changed.
- **Founding 40 and checkout:** current source still presents reservation as free, nonbinding and preceding a verified offer and qualifying purchase. Checkout remains hard-disabled in `checkout-config.js` with `enabled: false` and an empty `paymentLink`; source copy says **Checkout Locked** and “No orders or payments are being accepted.”
- **Supplier coordination:** verified primary = **0**; verified contingency 1 = **0**; verified contingency 2 = **0**. Berk’s remains the strongest incomplete screen; Ross Street and Raptis remain held qualification candidates. Kaveh Coffee Co. is research-stage only and has not proved stored blind individual-DTC fulfillment, consumer retail bags, complete economics or the required compliance/insurance/remedy packet. No supplier-issued complete Original/Decaf quote or approved paired sample exists.
- **Finance coordination:** no quote-level Rising Son COGS is usable. Berk’s public partial figures remain nonbudgetable because official minimum, run, fee and deposit terms conflict. Delivered COGS, margin, bag-size choice, break-even, cash-to-open, subscription economics, CAC/retention, Founding 40 tumbler cost and final price remain **UNKNOWN**.
- **Regulatory and insurance:** FDACS has not issued a written classification for the exact Florida supplier-sourced/roasted, Rising Son-branded, supplier-packaged/stored/direct-shipped, no-home-handling model. Permit need/class, exact fee, renewal and inspection/location terms remain unknown and unbudgeted. No reviewed controlling Florida or federal authority establishes a universal general- or product-liability purchase mandate for this exact model; this is not legal clearance. Supplier/platform requirements and prudent products/completed-operations coverage remain separate gates. No insurer-issued Rising Son indication is archived.
- **Mailbox blocker:** supported hosted `hello@therisingsoncoffee.com` Inbox/Sent access and received-header proof remain unavailable. Gmail remains unsafe for outbound qualification because it can substitute the Gmail identity. No outreach was sent.
- **Automation capacity:** fourteen tasks were inspected: three enabled core tasks, seven paused and four finished. The enabled content, Launch Ops and Supplier/Product tasks are active and nonredundant; Finance is currently paused but its status was coordinated during this run. No task was paused, resumed, created or swapped because no higher-value temporary task required a slot and changing an active schedule would not improve today’s result.

### Launch blockers

1. Supported hosted-mailbox visibility plus a received-header self-test proving delivery as `From: hello@therisingsoncoffee.com`, followed by Inbox/Sent/bounce/attachment reconciliation before outreach.
2. Written FDACS classification for the exact no-home-handling model, including precise permit, fee, renewal and inspection/location terms if applicable.
3. One verified primary and two independent contingencies with supplier-issued Original/Decaf economics and manufacturer/packer/warehouse/distributor roles, facilities, applicable licence/FDA status, food-safety/allergen controls, lot-to-order traceability, recall evidence/contacts, current products/completed-operations COI/additional-insured terms, indemnity, final-label/recall allocation and remedies.
4. Comparable insurer-issued indications and the owner’s insurance decision, followed by final delivered economics and explicit commercial-launch authorization.

### Owner decisions

- **None newly required today.** Keep checkout disabled.
- Later, after evidence is complete: select supplier/products, decide insurance scope, approve final pricing and Founding 40 offer, and explicitly authorize commercial launch.

### Next three priorities

1. Restore supported hosted-mailbox access, prove the delivered From identity and reconcile supplier, FDACS, insurer and delivery-failure threads before any nonduplicate follow-up.
2. Obtain and archive FDACS’s written model-specific classification and one complete supplier quote/evidence packet while continuing until two viable backups are independently qualified.
3. Use verified supplier and regulatory inputs to obtain comparable insurer indications and finish delivered COGS, margin, bag-size, Founding 40 tumbler and cash-to-open scenarios while checkout remains locked.

### Owner decision log

- No spend, signature, entity formation, permit application, supplier selection, sample order, insurance binding, payment activation, checkout change, DNS change, outreach or commercial promise occurred.
- Preserve the launch gate: no paid order until supplier economics, compliant final label, written regulatory classification, insurance decision and explicit owner authorization are complete.



## 2026-12-07 — Supervising launch-operations check

### Verified facts and changes

- **Public site:** Live browser verification passed for HTTPS apex, HTTP-to-HTTPS apex redirect, HTTPS `www` redirect to apex, `/founding40/`, `/robots.txt`, and `/sitemap.xml`.
- **Canonical and index controls:** Home canonical is `https://therisingsoncoffee.com/`; Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`. Live robots permits crawling and excludes `/thanks.html`; live sitemap lists the five expected apex URLs.
- **Commerce lock:** Live `#checkoutButton` remains disabled and the page states, “No orders or payments are being accepted.” Repository `checkout-config.js` remains disabled with no payment link.
- **Hosting/configuration:** Repository reports GitHub Pages enabled; `CNAME` remains `therisingsoncoffee.com`. No hosting, DNS, payment, form, or commerce settings were changed.
- **Mail DNS:** No DNS mutation was attempted. A raw resolver was unavailable in this execution environment, so MX/SPF/DKIM/DMARC are **not newly reverified today**; the last verified values recorded below remain the working baseline and must be preserved before any future DNS edit.
- **FDACS:** Connected mail contains the September 23 written-classification request sent from the displayed `hello@` identity, but no agency classification response was found. Public FDACS guidance covers retail and wholesale/manufactured food establishments but does not decide this exact no-home-handling, supplier-direct model. Permit class, applicability, exact fee, renewal, and inspection/location treatment remain unknown and unbudgeted.
- **Insurance:** No insurer-issued Rising Son indication is archived. No reviewed controlling Florida or federal authority establishes a universal GL/products-liability purchase mandate for this exact model. This is not legal clearance: statutory requirements, supplier/platform contract demands, and prudent products/completed-operations/recall/cyber protection remain separate decisions.
- **Supplier coordination:** Verified primary = 0 and contingencies = 0. Held qualification queue is Berk’s Beans → Ross Street Roasting → Raptis Coffee. No supplier-issued complete Original/Decaf quote, approved paired samples, blind-DTC proof, food-safety/traceability/recall package, COI, or final-label evidence is complete.
- **Finance coordination:** Delivered COGS, gross/contribution margin, bag-size choice, break-even, cash-to-open, subscription case, CAC/retention, Founding 40 tumbler economics, and final price remain unknown because complete supplier, shipping, payment-processing, promotion, and insurance inputs are absent.
- **Mailbox blocker:** The connected account authenticates as `therisingsoncoffee@gmail.com`; hosted `hello@` Inbox/Sent remains inaccessible and prior alias sending is not received-header proof. No new supplier or regulator outreach was sent.
- **Automation capacity:** The supported automation inventory returned no visible tasks to this run. No task was paused, resumed, or swapped; persistent capacity management is not claimed.

### Launch gate

**NOT READY FOR PAID ORDERS.** Checkout stays disabled until the owner authorizes commercial launch after (1) one viable primary and two viable contingencies with verified economics, (2) compliant final label and supplier evidence, (3) written FDACS classification and any required permit budget, and (4) an explicit insurance decision.

### Exact blockers / owner decisions

1. Restore supported hosted-mailbox access and complete a received-header self-test proving delivery from `hello@therisingsoncoffee.com`; then reconcile Inbox, Sent, bounces, and attachments before any nonduplicate send.
2. Owner decision remains deferred on supplier selection, samples, price, insurance purchase/limits, contracts, payments, and checkout activation until verified evidence is complete.
3. No permit amount belongs in the budget until FDACS issues a written classification for the exact operating model.

### Next three priorities

1. **Regulatory:** Obtain and archive FDACS’s written exact-model classification, including permit applicability, permit class, precise fee, renewal period, and inspection/location treatment.
2. **Supplier:** Recover hosted-mail evidence, reconcile existing threads, and qualify the held three-supplier queue against complete Original/Decaf economics plus food-safety, traceability, recall, COI, and final-label requirements.
3. **Finance/risk:** Build comparable insurer-issued indications and complete the unit-economics model only after supplier/shipping/processor/Founding-40 inputs are verified; keep legal, contractual, and prudent insurance buckets distinct.


## 2026-12-08 supervising launch-operations check

### Compact command center

**Launch state:** NOT READY FOR PAID ORDERS. Checkout remains disabled. No launch gate cleared in this run.

#### Verified facts

- **Public site:** Live browser checks on 2026-12-08 confirmed that `http://therisingsoncoffee.com/` and `https://www.therisingsoncoffee.com/` redirect to `https://therisingsoncoffee.com/`. The apex and Founding 40 pages load over HTTPS with the expected canonicals.
- **Founding 40:** The live site still describes the reservation as free, nonbinding and without payment. A reservation does not activate one of the forty customer positions; the verified offer precedes any qualifying purchase.
- **Checkout:** The live page visibly says ordering is closed and “No orders or payments are being accepted.” Repository `checkout-config.js` remains `enabled: false` with no payment link.
- **Discovery files:** `robots.txt` allows the public site, disallows `/thanks.html`, and points to the HTTPS sitemap. `sitemap.xml` lists the apex, Founding 40, Story, Privacy and Terms URLs.
- **Pages/DNS route:** Repository `CNAME` is `therisingsoncoffee.com`. Public DNS returned the four GitHub Pages A records (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) and `www` CNAME `therisingsoncoffee.github.io`.
- **Mail DNS preserved:** MX remains Porkbun forwarding (`10 fwd1.porkbun.com`, `20 fwd2.porkbun.com`); SPF remains `v=spf1 include:_spf.porkbun.com ~all`; the `default._domainkey` DKIM TXT record is present; DMARC remains `p=quarantine`. No DNS edits were made.
- **Supplier readiness:** Viable primary: **0**. Viable contingency 1: **0**. Viable contingency 2: **0**. Held qualification queue remains Berk’s Beans → Ross Street Roasting → Raptis Coffee. No supplier-issued complete Original/Decaf quote, approved paired samples, blind-DTC proof, food-safety/traceability/recall packet, current COI or final-label approval is archived.
- **Research-only screen:** Black Ink’s public program information is not a Rising Son quote and is excluded from economics. Its published 25-bag monthly minimum, first-100 12-ounce price, onboarding charge, one-year commitment, non-rollover billing and actual-postage model require direct verification and presently conflict with a low-risk launch.
- **Economics:** Delivered COGS, margins, bag-size choice, break-even, cash-to-open, subscription case, CAC/retention, Founding 40 tumbler economics and final price remain unknown because there is no complete supplier or insurer quote.
- **FDACS:** The September 23 written-classification request is recorded, but no agency response is found. The exact Florida e-commerce/private-label model—supplier sourced/roasted, Rising Son branded, supplier packed/stored/direct-shipped, no home handling—remains unclassified. No permit amount is budgeted.
- **Insurance law review:** Florida Statutes §500.12 requires a permit for a person or business that operates a food establishment, subject to listed exceptions, but it does not itself resolve whether this no-premises drop-ship model is the permitted operator. FDACS’s public retail guidance describes direct-to-consumer food establishments and onsite inspection requirements; a written model-specific classification is still required. The U.S. SBA identifies employee-related insurance mandates and describes general/product liability as risk coverages; Florida DFS describes general liability and products-completed-operations as optional coverages while noting workers’ compensation, commercial auto and license-specific requirements can apply. No reviewed authority establishes a universal GL or product-liability purchase mandate for this exact model. This is not legal clearance; supplier/platform contracts and prudent risk protection remain separate gates.
- **Automation capacity:** Fourteen tasks are visible: three active, seven paused and four finished. Active tasks are Original Trend Content, Rising Son Launch Ops and Supplier Outreach & Product. Rising Son Finance remains paused. No task was swapped: none of the active tasks was genuinely idle or redundant, and the Finance work remains blocked by the same supplier, FDACS and hosted-mailbox inputs. Configuration was preserved.

#### Changes made in this run

- Reverified the public site, redirects, Founding 40 terms, canonicals, robots, sitemap, checkout lock and public DNS/mail baseline.
- Reconciled Supplier and Finance status into this command center.
- Reviewed current official Florida/federal sources to keep statutory, contractual and prudent insurance questions separate.
- Made no checkout, DNS, mailbox, supplier, payment, insurance or automation changes.

#### Blockers

1. **Hosted mailbox:** Supported access to the actual `hello@therisingsoncoffee.com` Inbox/Sent and delivered headers is unavailable. Connected Gmail is `therisingsoncoffee@gmail.com` and must not be used to send supplier or FDACS messages because it can substitute the Gmail identity. Existing threads, bounces and attachments cannot yet be reconciled safely.
2. **FDACS classification:** No written answer identifies whether Rising Son needs a permit for the exact no-home-handling model or, if so, the precise permit type, fee, renewal period and inspection/location treatment.
3. **Supplier evidence:** No primary or two contingencies meet the complete economics, product, fulfillment, legal-role, facility/license, food-safety, allergen, traceability, recall, COI, indemnity and label-allocation gates.
4. **Finance/risk:** No insurer-issued indication or supplier-issued complete quote exists; compliance/insurance budget remains unknown, not zero.

#### Owner decisions (not yet due)

- Final supplier and product selection after comparative evidence and samples.
- Insurance limits/options and whether to bind after insurer-issued indications and contract requirements are known.
- Final price, Founding 40 benefit and commercial-launch authorization after economics and compliance gates close.

#### Next three priorities

1. Restore supported hosted-mailbox access and complete a received-header self-test proving delivered `From: hello@therisingsoncoffee.com`; then reconcile Inbox, Sent, bounces and attachments before any nonduplicate outreach.
2. From that hosted mailbox, follow up on the existing FDACS request for a written exact-model classification, including permit applicability, permit class, precise fee, renewal and inspection/location treatment.
3. Qualify Berk’s, Ross Street and Raptis against the full Original/Decaf economics, blind-DTC, facility/license, food-safety, lot-traceability, recall, COI, indemnity and final-label evidence checklist; feed verified inputs to Finance and obtain insurer-issued comparable indications.

#### Official references reviewed

- Florida Statutes §500.12: https://www.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599/0500/Sections/0500.12.html
- FDACS retail food program: https://www.fdacs.gov/Business-Services/Food-Establishments/Retail-Food-Program
- FDACS retail permit page: https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Retail-Food-Establishment-Permit
- U.S. SBA business insurance overview: https://www.sba.gov/counseling/launch-your-business/
- Florida DFS small-business insurance guide: https://www.myfloridacfo.com/docs-sf/consumer-services-libraries/consumerservices-documents/understanding-coverage/consumer-guides/small-business-guide.pdf


## 2026-12-09 supervising launch-operations check

### Compact command center

**Launch state:** **NOT READY FOR PAID ORDERS.** Checkout remains disabled. No launch gate cleared in this run.

#### Verified facts and changes

- **Public site:** Live checks on 2026-12-09 confirmed that `http://therisingsoncoffee.com/` and `https://www.therisingsoncoffee.com/` redirect to `https://therisingsoncoffee.com/`. The apex and Founding 40 pages load over HTTPS; their canonicals are the HTTPS apex and `/founding40/` respectively.
- **Founding 40 / commerce:** The live pages describe the reservation as free and nonbinding, with no payment today. The homepage checkout control is visibly disabled as “Checkout Locked,” and the page states that no orders or payments are being accepted.
- **Discovery files:** `robots.txt` allows crawling, excludes `/thanks.html`, and points to the HTTPS sitemap. The sitemap returns the apex, Founding 40, Story, Privacy and Terms URLs. Repository `checkout-config.js` remains `enabled: false` with an empty payment link.
- **DNS/Pages safety:** The repository CNAME remains `therisingsoncoffee.com`; the established GitHub Pages and mail-record baseline remains documented. No Pages, DNS, MX, SPF, DKIM or DMARC setting was edited.
- **Supplier coordination:** No primary or contingency has been qualified: primary 0, contingencies 0. The held qualification order remains Berk’s, Ross Street and Raptis. Cerca Coffee was added as a research-stage candidate only; its public claims and advertised pricing are not a Rising Son quote and are excluded from unit economics. No paid samples were ordered and no outreach was sent.
- **Supplier evidence:** No new supplier message, complete quote, sample result, food-safety package, recall/withdrawal plan, lot-traceability proof, COI, indemnity allocation or final-label evidence was found. The actual hosted `hello@therisingsoncoffee.com` mailbox is still inaccessible through supported tools, so sender identity and prior-thread reconciliation cannot be completed safely; Gmail was not used.
- **Finance coordination:** Complete supplier quotes 0; insurer-issued indications 0. Product, packaging, fulfillment, shipping, processing, Founding 40 and compliance/insurance costs remain incomplete, so margins, cash needs and break-even remain unverified.
- **FDACS:** Florida Statutes §500.12 requires a permit for a person or business operating a food establishment, subject to listed exceptions. FDACS public guidance includes direct-to-consumer sellers of prepackaged foods, but those public materials do not classify this exact no-premises model: supplier sourced/roasted, Rising Son branded, supplier packed/stored/direct-shipped, no home handling. No written model-specific response, permit class, precise fee, renewal, or inspection/location treatment is on file; no permit amount is budgeted.
- **Insurance:** Florida DFS distinguishes legally required coverages from optional business coverage and describes general liability as optional risk protection, while workers’ compensation, commercial auto, license-specific, local or contractual requirements can apply. No reviewed Florida or federal authority establishes a universal product-liability or general-liability purchase mandate for this exact model. This is not legal clearance: supplier/platform contract requirements and prudent products/completed-operations protection remain separate gates.
- **Automation capacity:** Fourteen tasks remain visible: three active, seven paused and four finished. The three active tasks—Original Trend Content, Launch Ops and Supplier/Product—are not redundant; Finance remains paused because the required supplier, FDACS and mailbox inputs are still absent. No automation was paused, resumed or swapped in this run.

#### Blockers

1. Supported access to the real hosted `hello@therisingsoncoffee.com` Inbox/Sent and delivered headers is unavailable.
2. FDACS has not issued the requested written exact-model classification.
3. No supplier meets the full product, economics, fulfillment, legal-role, facility/license, food-safety, traceability, recall, COI, indemnity and label-evidence gates.
4. No insurer-issued comparable indication exists; compliance/insurance budget remains unknown, not zero.

#### Owner decisions (not yet due)

- Supplier/product selection after comparative evidence and samples.
- Insurance coverage/limits and any binding decision after insurer indications and contract requirements are known.
- Final price, Founding 40 benefit and commercial-launch authorization after all gates close.

#### Next three priorities

1. Restore supported hosted-mailbox access and complete a received-header self-test proving delivered `From: hello@therisingsoncoffee.com`; then reconcile Inbox, Sent, bounces and attachments before any nonduplicate outreach.
2. From that hosted mailbox, obtain FDACS’s written classification for the exact operating model, including permit applicability, permit class, precise fee, renewal period and inspection/location treatment.
3. Qualify Berk’s, Ross Street and Raptis against the complete Original/Decaf economics, blind-DTC, facility/license, food-safety, lot-traceability, recall, COI, indemnity and label checklist; then feed verified inputs to Finance for insurer indications and unit economics.

#### Official references reviewed

- Florida Statutes §500.12: https://wwwo.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599%2F0500%2FSections%2F0500.12.html
- FDACS retail food establishment permit: https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Retail-Food-Establishment-Permit
- FDACS wholesale/manufactured permit: https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Wholesale-Manufactured-Food-Establishment-Permit
- Florida DFS Small Business Owners’ Insurance Guide: https://www.myfloridacfo.com/docs-sf/consumer-services-libraries/consumerservices-documents/understanding-coverage/consumer-guides/small-business-guide.pdf
- U.S. SBA business-insurance overview: https://www.sba.gov/counseling/launch-your-business/
- FDA food-business and facility-registration overview: https://www.fda.gov/food/food-industry/how-start-food-business


## 2026-12-11 supervising launch-operations check

### Compact command center

**Launch state:** **NOT READY FOR PAID ORDERS.** Checkout remains disabled. No launch gate cleared today.

#### Verified facts and changes

- **Public site:** Live browser checks on 2026-12-11 confirmed that both HTTP apex and HTTPS `www` redirect to `https://therisingsoncoffee.com/`. The HTTPS apex and `/founding40/` load successfully.
- **Canonical / Founding 40:** The live home canonical is `https://therisingsoncoffee.com/`; the Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`. Founding 40 remains a free, nonbinding reservation with no payment today; a qualifying purchase would occur only after the complete verified offer is presented.
- **Discovery / checkout:** Live `robots.txt` allows crawling, disallows `/thanks.html` and points to the HTTPS sitemap. The live sitemap lists Home, Founding 40, Story, Privacy and Terms. The live checkout control is disabled and states “No orders or payments are being accepted.” Repository `checkout-config.js` remains `enabled: false` with an empty payment link.
- **Pages / DNS safety:** GitHub repository metadata reports `has_pages: true`; `CNAME` remains `therisingsoncoffee.com`, and the working live HTTPS site is consistent with the configured Pages deployment. Raw DNS enumeration was unavailable in this execution environment. The last verified baseline therefore remains the December 8 set: four GitHub Pages A records, `www` CNAME to `therisingsoncoffee.github.io`, Porkbun forwarding MX, SPF `v=spf1 include:_spf.porkbun.com ~all`, present `default._domainkey` DKIM, and DMARC `p=quarantine`. No Pages, DNS, MX, SPF, DKIM or DMARC setting was changed.
- **Hosted-mail / FDACS:** The connected mailbox is `therisingsoncoffee@gmail.com`; Gmail lists `Hello@therisingsoncoffee.com` as an accepted send-as alias, but this does not prove the recipient-delivered From identity or expose the separately hosted Inbox/Sent folders. A fresh search found only the September 23 sent classification request and no FDACS reply. Gmail was not used for outreach.
- **Regulatory:** Florida Statutes §500.12 requires a permit for a person or business operating a food establishment, subject to listed exceptions, and caps most permit fees at $650 while requiring annual renewal. FDACS public pages distinguish retail sellers from wholesale/manufactured facilities, but they do not conclusively classify this exact no-premises model: supplier sourced/roasted, Rising Son branded, supplier packed/stored/direct-shipped, no home handling. Permit applicability, exact class, precise fee, renewal date and inspection/location treatment remain unknown; no permit amount is budgeted.
- **Insurance legal split:** Florida DFS describes general liability and products/completed-operations under optional coverages. No reviewed Florida or federal authority establishes a universal GL or product-liability purchase mandate for this exact model. This is not legal clearance: workers’ compensation, commercial auto, licensing/local rules, supplier/platform contracts and prudent products/completed-operations/recall/cyber protection remain separate questions.
- **Supplier coordination:** No new verified supplier evidence since December 10. Primary = **0**; contingencies = **0**. Held qualification order remains Berk’s Beans → Ross Street Roasting → Raptis Coffee. No supplier-issued complete Original/Decaf economics, paired samples, blind individual-DTC proof, legal-role/facility/licence/FDA evidence, food-safety/allergen packet, lot-to-customer traceability, recall procedure/contact, current products/completed-operations COI/additional-insured terms, indemnity, or supplier-reviewed final compliant label is archived.
- **Finance coordination:** Complete supplier quotes = **0**; insurer-issued Rising Son indications = **0**. Delivered COGS, margins, bag-size decision, break-even, cash-to-open, subscription case, CAC/retention, Founding 40 tumbler economics, final price and compliance/insurance budget remain **unknown**, not zero.
- **Automation capacity:** Supported lookups confirmed three active core tasks—Original Trend Content, Rising Son Launch Ops and Supplier Outreach & Product—plus seven paused and four finished tasks. The active tasks are nonredundant; Finance remains appropriately paused while supplier, FDACS, insurance and mailbox inputs are absent. No task was paused, resumed or swapped, and no persistent self-management capability is claimed.

#### Changes made today

- Revalidated the live site, redirects, Founding 40 terms, canonicals, robots, sitemap and checkout lock.
- Rechecked Pages metadata, repository controls, connected-mail identity, the FDACS thread and official Florida/federal regulatory and insurance sources.
- Reconciled Supplier and Finance workstreams into this command center.
- Made no checkout, payment, DNS, mailbox, supplier, insurance, permit or automation change.

#### Blockers

1. Supported access to the actual hosted `hello@therisingsoncoffee.com` Inbox/Sent and a recipient-side header test proving exact delivered From identity.
2. FDACS’s written exact-model classification, including permit applicability and exact permit, fee, renewal and inspection/location terms if applicable.
3. One verified primary and two independent contingencies meeting the complete product, economics, fulfillment, legal-role, facility/licence/FDA, food-safety, traceability, recall, COI, indemnity and final-label evidence gates.
4. Comparable insurer-issued indications and the owner’s insurance decision, followed by final economics and explicit commercial-launch authorization.

#### Owner decisions

- **None newly required today.** Keep checkout disabled.
- Later, after evidence is complete: select supplier/products, decide insurance scope and limits, approve final price and Founding 40 offer, and explicitly authorize commercial launch.

#### Next three priorities

1. Restore supported hosted-mailbox visibility, complete a recipient-side header test for `From: hello@therisingsoncoffee.com`, and reconcile Inbox, Sent, bounces and attachments before any nonduplicate follow-up.
2. From the verified hosted mailbox, obtain and archive FDACS’s written classification for the exact operating model, including the precise permit, fee, renewal and inspection/location treatment if applicable.
3. Qualify Berk’s, Ross Street and Raptis against the full Original/Decaf economics and evidence checklist, then feed verified inputs to Finance for insurer-issued comparisons and final unit economics while checkout remains locked.

#### Official references reviewed

- Florida Statutes §500.12: https://wwwo.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599%2F0500%2FSections%2F0500.12.html
- FDACS retail permit: https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Retail-Food-Establishment-Permit
- FDACS wholesale/manufactured permit: https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Wholesale-Manufactured-Food-Establishment-Permit
- Florida DFS Small Business Owners’ Insurance Guide: https://myfloridacfo.com/docs-sf/consumer-services-libraries/consumerservices-documents/understanding-coverage/consumer-guides/small-business-guide.pdf
- FDA food-business overview: https://www.fda.gov/food/food-industry/how-start-food-business


## 2026-12-12 supervising launch-operations check

### Compact command center

**Launch state:** **NOT READY FOR PAID ORDERS.** Checkout remains disabled. No commercial gate cleared today.

#### Verified facts and substantive changes

- **HTTPS, redirects and canonicals:** Live browser checks confirmed that HTTP apex and HTTPS `www` resolve to `https://therisingsoncoffee.com/`. The HTTPS apex and `/founding40/` load successfully. Their live canonicals are the HTTPS apex and `https://therisingsoncoffee.com/founding40/`.
- **Founding 40 / checkout:** Founding 40 remains a free, nonbinding reservation with no payment today; a qualifying purchase would occur only after the complete verified offer is presented. The live homepage checkout control is disabled as “Checkout Locked” and states “No orders or payments are being accepted.” Repository `checkout-config.js` remains `enabled: false` with an empty payment link.
- **Robots and sitemap:** Live `robots.txt` allows crawling, disallows `/thanks.html`, and points to the HTTPS-apex sitemap. Live `sitemap.xml` lists Home, Founding 40, Story, Privacy and Terms on the HTTPS apex.
- **Pages and DNS safety:** Repository `CNAME` remains `therisingsoncoffee.com`. Google Public DNS returned all four GitHub Pages apex A records (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) and `www` CNAME `therisingsoncoffee.github.io`. Mail records remain present: MX `10 fwd1.porkbun.com` and `20 fwd2.porkbun.com`; SPF `v=spf1 include:_spf.porkbun.com ~all`; selector `default` DKIM TXT present; DMARC `p=quarantine`. No Pages, DNS, MX, SPF, DKIM or DMARC setting was changed.
- **Hosted mail / FDACS:** The connected Gmail account is `therisingsoncoffee@gmail.com`, not the separately hosted mailbox. A fresh connected-Gmail search found only the September 23 sent FDACS classification request and no reply. Gmail was kept read-only because an alias is not recipient-delivered-header proof and it does not expose the hosted Inbox/Sent. The earlier hosted-mail record says FDACS requested county/ZIP, but no written classification is archived.
- **Regulatory classification:** Florida Statutes §500.12 requires a permit for a person or business that operates a covered food establishment, subject to listed exceptions, caps most permit fees at $650 and requires annual renewal. FDACS public pages cover direct-to-consumer retail sellers and prepackaged foods, but do not conclusively classify this exact no-premises model: supplier sourced/roasted, Rising Son branded, supplier packed/stored/direct-shipped, no home handling. Permit applicability, exact class, precise fee, renewal date and inspection/location treatment remain unknown. No permit amount is budgeted.
- **Insurance legal split:** Florida DFS places general liability and products/completed-operations in its optional-coverage discussion. No reviewed Florida or federal authority establishes a universal GL or product-liability insurance purchase mandate for this exact model. This is not legal clearance: workers’ compensation, commercial auto, license/local rules, supplier/platform contracts and prudent products/completed-operations, recall and cyber protection remain separate questions.
- **Supplier coordination:** Verified primary = **0**; verified contingencies = **0**. The held qualification queue remains Berk’s Beans → Ross Street Roasting → Raptis Coffee. OZO Coffee Roasters was added as research-stage only; its public private-label, packaging and nationwide-shipping claims do not prove stored blind one-order-at-a-time DTC fulfillment, complete economics or required compliance/insurance evidence. No outreach or paid sample order occurred.
- **Supplier evidence:** No complete Original/Decaf quote, paired sample result, blind-DTC proof, legal-role/facility/licence/FDA packet, food-safety/allergen controls, lot-to-customer traceability, recall/withdrawal procedure and mock-recall result, current products/completed-operations COI, additional-insured/indemnity terms, or supplier-reviewed final compliant label is archived.
- **Finance coordination:** Complete supplier quotes = **0**; insurer-issued Rising Son indications = **0**. Delivered COGS, margins, bag-size choice, break-even, cash-to-open, subscription case, CAC/retention, Founding 40 tumbler economics, final price and compliance/insurance budget remain **unknown**, not zero. Advertised starting prices remain excluded from verified economics.
- **Automation capacity:** Fourteen tasks are visible: three active, seven paused and four finished. Active tasks are Original Trend Content, Rising Son Launch Ops and Supplier Outreach & Product. Finance remains paused because the required supplier, FDACS, insurer and hosted-mail inputs are absent. No active task was genuinely idle or redundant and no higher-value temporary task required a slot, so no automation was paused, resumed or swapped. Configuration was preserved; no persistent self-management capability is claimed.

#### Changes made today

- Revalidated the deployed site, redirect behavior, Founding 40 terms, canonicals, robots, sitemap, checkout lock and public web/mail DNS baseline.
- Rechecked the connected-mail identity and FDACS thread, and reconciled current Supplier and Finance findings into this command center.
- Reviewed current official Florida and federal regulatory sources to keep statutory obligations, contract demands and prudent risk protection separate.
- Updated this launch-readiness record only. No checkout, payment, Pages, DNS, mailbox, supplier, insurance, permit or automation setting was changed.

#### Blockers

1. Supported access to the actual hosted `hello@therisingsoncoffee.com` Inbox/Sent, bounces, attachments and a recipient-side header test proving exact delivered From identity.
2. FDACS’s written exact-model classification, including permit applicability and exact permit, fee, renewal and inspection/location treatment if applicable.
3. One verified primary and two independent contingencies meeting the complete product, economics, fulfillment, legal-role, facility/licence/FDA, food-safety, traceability, recall, COI, indemnity and final-label evidence gates.
4. Comparable insurer-issued indications and the owner’s insurance decision, followed by final economics and explicit commercial-launch authorization.

#### Owner decisions

- **None newly required today. Keep checkout disabled.**
- Later, after evidence is complete: select supplier/products, decide insurance scope and limits, approve final price and Founding 40 offer, and explicitly authorize commercial launch.

#### Next three priorities

1. Restore supported hosted-mailbox visibility, complete a recipient-side header test for `From: hello@therisingsoncoffee.com`, and reconcile Inbox, Sent, bounces and attachments before any nonduplicate follow-up.
2. From the verified hosted mailbox, obtain and archive FDACS’s written classification for the exact operating model, including precise permit, fee, renewal and inspection/location treatment if applicable.
3. Qualify Berk’s, Ross Street and Raptis against the full Original/Decaf economics and evidence checklist, then feed verified inputs to Finance for insurer-issued comparisons and final unit economics while checkout remains locked.

#### Official references reviewed

- Florida Statutes §500.12: https://wwwo.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599%2F0500%2FSections%2F0500.12.html
- FDACS retail food program: https://www.fdacs.gov/Business-Services/Food-Establishments/Retail-Food-Program
- FDACS retail permit: https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Retail-Food-Establishment-Permit
- FDACS wholesale/manufactured permit: https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Wholesale-Manufactured-Food-Establishment-Permit
- Florida DFS Small Business Owners’ Insurance Guide: https://myfloridacfo.com/docs-sf/consumer-services-libraries/consumerservices-documents/understanding-coverage/consumer-guides/small-business-guide.pdf
- FDA food-business overview: https://www.fda.gov/food/food-industry/how-start-food-business

## 2026-12-13 supervising launch-operations check

### Compact command center

**Launch state:** **NOT READY FOR PAID ORDERS.** Checkout remains disabled. No commercial gate cleared today.

#### Verified facts and substantive changes

- **HTTPS, redirects and canonicals:** Direct live checks confirmed that HTTP apex and HTTPS `www` resolve to `https://therisingsoncoffee.com/`. The HTTPS apex and `/founding40/` load successfully. Their live canonicals remain `https://therisingsoncoffee.com/` and `https://therisingsoncoffee.com/founding40/`.
- **Founding 40 / checkout:** Founding 40 remains a free, nonbinding reservation with no payment today; a qualifying purchase occurs only after the complete verified offer is presented. The live homepage shows a disabled `Checkout Locked` control and “No orders or payments are being accepted.” Repository `checkout-config.js` remains `enabled: false` with an empty payment link.
- **Robots and sitemap:** Live `robots.txt` allows crawling, disallows `/thanks.html`, and points to the HTTPS-apex sitemap. Live `sitemap.xml` lists Home, Founding 40, Story, Privacy and Terms on the HTTPS apex.
- **Pages and DNS safety:** GitHub metadata reports Pages enabled and repository `CNAME` remains `therisingsoncoffee.com`. Google Public DNS returned all four GitHub Pages apex A records (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) and `www` CNAME `therisingsoncoffee.github.io`. Mail records remain present: MX `10 fwd1.porkbun.com` and `20 fwd2.porkbun.com`; SPF `v=spf1 include:_spf.porkbun.com ~all`; selector `default` DKIM TXT present; DMARC `p=quarantine`. No Pages, DNS, MX, SPF, DKIM or DMARC setting was changed.
- **Hosted mail / FDACS:** The connected mailbox remains `therisingsoncoffee@gmail.com`, not the separately hosted `hello@` Inbox/Sent. A fresh connected-Gmail search found only the September 23 sent FDACS classification request and no FDACS reply; no relevant recent supplier message was found. Gmail was kept read-only because alias display is not recipient-delivered-header proof and does not expose the hosted mailbox. No outreach was sent.
- **Regulatory classification:** Florida Statutes §500.12 requires a permit for a person or business operating a covered food establishment, subject to listed exceptions, caps most permit fees at $650 and requires annual renewal. FDACS public materials include direct-to-consumer sellers of prepackaged foods, but do not conclusively classify this exact no-premises model: supplier sourced/roasted, Rising Son branded, supplier packed/stored/direct-shipped, no home handling. Permit applicability, exact class, precise fee, renewal date and inspection/location treatment remain unknown. No permit amount is budgeted.
- **Insurance legal split:** Florida DFS describes general liability and products/completed-operations as optional risk coverages. No reviewed Florida or federal authority establishes a universal GL or product-liability purchase mandate for this exact model. This is not legal clearance: workers’ compensation, commercial auto, local/license rules, supplier/platform contracts and prudent products/completed-operations, recall and cyber protection remain separate questions.
- **Supplier coordination:** Verified primary = **0**; verified contingencies = **0**. The held qualification queue remains Berk’s Beans → Ross Street Roasting → Raptis Coffee. Café Nairobi was added as research-stage only. Its public materials claim private-label, custom packaging, on-demand production, dropshipping, warehousing, roasting, fulfillment and customer service, but public entity/facility references conflict among Kansas, Jacksonville, St. Augustine and Delaware. Its legal entity, facilities and operating roles therefore require written reconciliation; it was not promoted to a contingency.
- **Supplier evidence:** No complete supplier-issued Original/Decaf quote, paired sample result, blind individual-DTC proof, legal-role/facility/licence/FDA packet, food-safety/allergen controls, lot-to-customer traceability, recall/withdrawal procedure and mock-recall result, current products/completed-operations COI, additional-insured/indemnity terms, or supplier-reviewed final compliant label is archived.
- **Finance coordination:** Complete supplier quotes = **0**; insurer-issued Rising Son indications = **0**. Delivered COGS, margins, bag-size choice, break-even, cash-to-open, subscription case, CAC/retention, Founding 40 tumbler economics, final price and compliance/insurance budget remain **unknown**, not zero.
- **Automation capacity:** Fourteen tasks are visible: three active, seven paused and four finished. Active tasks are Original Trend Content, Rising Son Launch Ops and Supplier Outreach & Product. Finance remains paused while supplier, FDACS, insurer and hosted-mail inputs are absent. The active tasks are nonredundant and no higher-value temporary task requires a slot, so no automation was paused, resumed or swapped. Configuration was preserved; no persistent self-management capability is claimed.

#### Changes made today

- Revalidated the deployed site, domain redirects, Founding 40 terms, canonicals, robots, sitemap, checkout lock, Pages state and public web/mail DNS baseline.
- Rechecked connected-mail identity and the FDACS thread, then reconciled Supplier and Finance evidence into this command center.
- Added Café Nairobi only as a conflicted research-stage supplier screen; no supplier was selected or promoted.
- Updated this launch-readiness record only. No checkout, payment, Pages, DNS, mailbox, supplier, insurance, permit or automation setting was changed.

#### Blockers

1. Supported access to the actual hosted `hello@therisingsoncoffee.com` Inbox/Sent, bounces, attachments and a recipient-side header test proving exact delivered From identity.
2. FDACS’s written exact-model classification, including permit applicability and exact permit, fee, renewal and inspection/location treatment if applicable.
3. One verified primary and two independent contingencies meeting the complete product, economics, fulfillment, legal-role, facility/licence/FDA, food-safety, traceability, recall, COI, indemnity and final-label evidence gates.
4. Comparable insurer-issued indications and the owner’s insurance decision, followed by final economics and explicit commercial-launch authorization.

#### Owner decisions

- **None newly required today. Keep checkout disabled.**
- Later, after evidence is complete: select supplier/products, decide insurance scope and limits, approve final price and Founding 40 offer, and explicitly authorize commercial launch.

#### Next three priorities

1. Restore supported hosted-mailbox visibility, complete a recipient-side header test for `From: hello@therisingsoncoffee.com`, and reconcile Inbox, Sent, bounces and attachments before any nonduplicate follow-up.
2. From the verified hosted mailbox, obtain and archive FDACS’s written classification for the exact operating model, including the precise permit, fee, renewal and inspection/location treatment if applicable.
3. Qualify Berk’s, Ross Street and Raptis against the full Original/Decaf economics and evidence checklist, then feed verified inputs to Finance for insurer-issued comparisons and final unit economics while checkout remains locked.

#### Official references reviewed

- Florida Statutes §500.12: https://wwwo.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599%2F0500%2FSections%2F0500.12.html
- FDACS retail permit: https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Retail-Food-Establishment-Permit
- FDACS wholesale/manufactured food program: https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Wholesale-Manufactured-Food-Program
- Florida DFS Small Business Owners’ Insurance Guide: https://myfloridacfo.com/docs-sf/consumer-services-libraries/consumerservices-documents/understanding-coverage/consumer-guides/small-business-guide.pdf
- FDA food-business overview: https://www.fda.gov/food/food-industry/how-start-food-business


## Launch operations check — 2026-12-14
- GitHub source verification confirmed `CNAME` remains `therisingsoncoffee.com`; repository `robots.txt` allows public crawling, excludes `/thanks.html` and points to the HTTPS-apex sitemap; `sitemap.xml` lists Home, Founding 40, Story, Privacy and Terms on the HTTPS apex. Home and Founding 40 source canonicals remain `https://therisingsoncoffee.com/` and `https://therisingsoncoffee.com/founding40/`.
- Repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`. Homepage source retains “Checkout Locked” and “No orders or payments are being accepted.” No checkout, payment or commercial gate was activated.
- A fresh public-site search/open attempt could not access the site, and the cloud browser could not acquire its required origin-security approval after the single permitted retry. This is not evidence of an outage. Live HTTPS, redirect, robots and sitemap status therefore remains last independently verified by the prior successful check rather than being falsely re-certified today.
- Direct DNS inspection was not available in the supported runtime. Repository domain configuration was inspected before this documentation-only edit; no Pages, DNS, MX, SPF, DKIM or DMARC setting was changed. Preserve the previously verified mail records until a supported raw DNS check is available.
- FDACS public guidance still says establishments selling food directly to consumers may fall under retail permitting, but it does not classify this exact Florida e-commerce model in which an independent supplier sources/roasts, Rising Son brands, and the supplier packages, stores and ships directly to customers with no Rising Son home handling. The written September 23 request remains unanswered in the archived evidence. Permit applicability, class, precise fee, renewal and inspection/location treatment remain UNKNOWN; no permit amount is budgeted.
- Fresh official-source review found no Florida or federal authority establishing a universal general- or product-liability insurance purchase mandate for this exact model. Florida DFS distinguishes legally required coverage such as workers’ compensation/commercial auto where applicable from optional/prudent general and products-completed-operations coverage, while noting that local, licence and contract requirements may differ. This is not legal clearance; supplier/platform requirements and the prudent insurance decision remain separate launch gates.
- Supplier and Finance reconciliation confirms zero verified primary suppliers, zero verified independent contingencies, zero complete Original/Decaf supplier quotes and zero insurer-issued Rising Son indications. Peacemaker Coffee was screened out because its first-party materials require the brand to receive and label finished coffee and expressly do not offer customer dropshipping, which fails the mandatory supplier-packaged/stored/blind-DTC model.
- The hosted `hello@therisingsoncoffee.com` Inbox/Sent, attachments, bounces and received headers remain inaccessible through connected tools. Connected Gmail is the substitute Gmail identity and was not used for outreach. No supplier or agency message, sample request, form, payment, agreement or commitment was sent or made.
- Automation inventory showed three active tasks before review: Original Trend Content, Launch Ops and Supplier/Product; Finance was paused. Finance was restored because compliance/insurance and unit economics are current nonredundant launch dependencies and an active slot was available. No task was paused, replaced or otherwise reconfigured.

### Compact command center — 2026-12-14
- **Readiness:** reservation-ready; not commerce-ready. Checkout remains locked.
- **Verified change:** Peacemaker disqualified from the supplier queue; Finance automation restored. No supplier, economics, permit, insurance, label or checkout gate cleared.
- **Verified repository state:** domain/crawl/canonical files remain aligned to the HTTPS apex; checkout configuration remains disabled. Live production and raw DNS were not independently re-certified today because supported access failed.
- **Blocking evidence:** written FDACS classification; authenticated hosted-mailbox visibility and delivered-From proof; one viable primary plus two independent contingencies with complete quote/economics, food-safety, allergen, traceability, recall, COI/additional-insured, indemnity and final-label evidence; insurer-issued comparable indications; payment testing and explicit owner launch authorization.
- **Owner decisions required now:** none newly created. Do not select a supplier, order paid samples, bind coverage, form an entity, set final prices or enable checkout.
- **Next three priorities:** (1) regain authenticated hosted-mailbox visibility, reconcile existing FDACS/supplier threads and obtain FDACS’s written model classification with exact permit/fee/renewal if applicable; (2) qualify Berk’s Beans, Ross Street Roasting and Raptis Coffee into one primary plus two independent contingencies using complete supplier-issued evidence; (3) feed verified supplier and FDACS facts into insurer indications and finish delivered COGS, bag-size, margin, Founding 40 and cash-to-open scenarios before any owner commercial-launch decision.


## 2026-12-15 supervising launch-operations check

### Compact command center

**Launch state:** **RESERVATION-READY; NOT READY FOR PAID ORDERS.** Checkout remains disabled. No commercial launch gate cleared today.

#### Verified facts and substantive changes

- **HTTPS, redirects and canonicals:** Direct live browser checks confirmed the HTTPS apex loads successfully and both HTTP apex and HTTPS `www` resolve to `https://therisingsoncoffee.com/`. The live Home canonical is `https://therisingsoncoffee.com/`; the live Founding 40 canonical is `https://therisingsoncoffee.com/founding40/`.
- **Founding 40 and checkout:** The live site continues to describe Founding 40 as a free, nonbinding reservation with no payment today. The homepage visibly shows a disabled **Checkout Locked** control and “No orders or payments are being accepted.” Repository `checkout-config.js` remains `enabled: false` with an empty `paymentLink`.
- **Robots and sitemap:** Live `robots.txt` allows crawling, disallows `/thanks.html`, and points to the HTTPS-apex sitemap. Live `sitemap.xml` lists Home, Founding 40, Story, Privacy and Terms on the HTTPS apex.
- **Pages and DNS safety:** GitHub repository metadata reports Pages enabled and `CNAME` remains `therisingsoncoffee.com`. The successful apex and `www` browser checks support current web routing, but this runtime could not independently repeat raw A/MX/TXT/DKIM queries today. Previously verified MX/SPF/DKIM/DMARC evidence therefore remains the last mail-DNS authority. No Pages, DNS, MX, SPF, DKIM or DMARC record was changed.
- **FDACS classification:** Florida Statutes §500.12 requires a permit for a person or business operating a covered food establishment, subject to listed exceptions, caps most permit fees at $650 and requires annual renewal. FDACS public materials cover direct-to-consumer retail food operations and prepackaged foods, but do not conclusively classify this exact model: supplier sourced/roasted, Rising Son branded, supplier packaged/stored/direct-shipped, no Rising Son home handling. The September 23 written request remains unanswered in archived evidence. Permit applicability, exact class, precise fee, renewal and inspection/location treatment remain **unknown**; no permit amount is budgeted.
- **Insurance legal split:** Florida DFS places commercial general liability and products/completed-operations in its optional-coverage discussion. No reviewed Florida or federal authority establishes a universal GL or product-liability insurance purchase mandate for this exact model. This is not legal clearance: workers’ compensation, commercial auto, local/licence rules, supplier/platform contracts and prudent products/completed-operations, recall and cyber protection remain separate questions and launch gates.
- **Supplier coordination:** Verified primary = **0**; verified contingencies = **0**. The current held qualification queue remains Berk’s Beans → Ross Street Roasting → Raptis Coffee. Fresh Roasted Coffee was screened out because its first-party program starts at a 1,500-pound minimum and does not offer dropshipping. No complete supplier-issued Original/Decaf quote or full compliance/evidence packet is archived.
- **Supplier evidence:** Still missing are paired Original/Decaf sample results; complete SKU, packaging, setup, storage, pick/pack, shipping and terms; blind individual-DTC proof; legal manufacturer/packer/distributor roles and facility/licence/FDA evidence; food-safety and allergen controls; lot-to-customer traceability; recall/withdrawal procedure, contacts and mock-recall result; current products/completed-operations COI; additional-insured/indemnity terms; and a supplier-reviewed final compliant label.
- **Finance coordination:** Complete supplier quotes = **0**; insurer-issued Rising Son indications = **0**. Delivered COGS, margins, bag-size choice, break-even, cash-to-open, subscription case, CAC/retention, Founding 40 tumbler economics, final price and compliance/insurance budget remain **unknown, not zero**. Advertised starting rates remain excluded from verified economics.
- **Automation capacity:** Fourteen tasks are visible: four active, six paused and four finished. Active tasks are Original Trend Content, Rising Son Launch Ops, Supplier Outreach & Product and Rising Son Finance. The four active tasks are current and nonredundant; no higher-value temporary task requires a slot. No automation was paused, restored or swapped, and configuration was preserved. No persistent self-management capability is claimed.

#### Changes made today

- Revalidated the live deployed site, apex/`www` redirects, Founding 40 terms, canonicals, robots, sitemap and checkout lock.
- Reconciled the latest Supplier and Finance automation findings into this command center.
- Updated this launch-readiness record only. No checkout, payment, Pages, DNS, mailbox, supplier, insurance, permit or automation setting was changed.

#### Blockers

1. Supported access to the actual hosted `hello@therisingsoncoffee.com` Inbox/Sent, bounces and attachments, plus a recipient-side header test proving exact delivered From identity.
2. FDACS’s written classification for the exact operating model, including permit applicability and the exact permit, fee, renewal and inspection/location treatment if applicable.
3. One verified primary and two independent contingencies meeting the complete product, economics, fulfillment, legal-role, facility/licence/FDA, food-safety, traceability, recall, COI, indemnity and final-label evidence gates.
4. Comparable insurer-issued indications and the owner’s insurance decision, followed by final unit economics and explicit commercial-launch authorization.

#### Owner decisions

- **None newly required today. Keep checkout disabled.**
- Later, only after evidence is complete: select supplier/products, decide insurance scope and limits, approve final price and Founding 40 offer, and explicitly authorize commercial launch.

#### Next three priorities

1. Restore supported hosted-mailbox visibility, complete a recipient-side header test for `From: hello@therisingsoncoffee.com`, and reconcile Inbox, Sent, bounces and attachments before any nonduplicate follow-up.
2. From the verified hosted mailbox, obtain and archive FDACS’s written classification for the exact operating model, including the precise permit, fee, renewal and inspection/location treatment if applicable.
3. Qualify Berk’s Beans, Ross Street Roasting and Raptis Coffee against the full Original/Decaf economics and evidence checklist, then feed verified inputs to Finance for insurer-issued comparisons and final delivered-cost scenarios while checkout remains locked.

#### Official references reviewed

- Florida Statutes §500.12: https://wwwo.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599%2F0500%2FSections%2F0500.12.html
- FDACS Retail Food Program: https://www.fdacs.gov/Business-Services/Food-Establishments/Retail-Food-Program
- FDACS retail permit: https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Retail-Food-Establishment-Permit
- Florida DFS Small Business Owners’ Insurance Guide: https://myfloridacfo.com/docs-sf/consumer-services-libraries/consumerservices-documents/understanding-coverage/consumer-guides/small-business-guide.pdf
- FDA food-business overview: https://www.fda.gov/food/food-industry/how-start-food-business


## 2026-12-16 supervising launch-operations check

### Compact command center

**Launch state:** **RESERVATION-READY; NOT READY FOR PAID ORDERS.** Checkout remains disabled and no paid-order gate cleared.

#### Verified facts and changes

- **Repository and checkout:** GitHub source verification confirmed `CNAME` remains `therisingsoncoffee.com`; `robots.txt` allows crawling, disallows `/thanks.html` and points to the HTTPS-apex sitemap; `sitemap.xml` lists Home, Founding 40, Story, Privacy and Terms on the HTTPS apex. Home and Founding 40 source canonicals remain correct. `checkout-config.js` remains `enabled: false` with an empty `paymentLink`; homepage source retains “Checkout Locked” and “No orders or payments are being accepted.”
- **Live-site limitation:** Fresh supported search/open attempts could not access the apex, HTTP apex, HTTPS `www`, Founding 40, robots or sitemap, and the cloud-browser session could not be started. This is not evidence of an outage. Live HTTPS/redirect/content status remains last independently verified on 2026-12-15; today’s verification is limited to GitHub source integrity. No Pages, DNS, MX, SPF, DKIM or DMARC setting was changed.
- **FDACS:** A fresh official-source review reconfirmed that Florida Statutes §500.12 requires a permit for a business operating a covered food establishment, subject to exceptions, with annual renewal and fees set by rule; FDACS describes direct-to-consumer retail operations and prepackaged-food sellers. Neither source conclusively classifies this exact no-home-handling model in which an independent supplier sources/roasts, Rising Son brands, and the supplier packages, stores and ships directly to customers. The September 23 written request remains unanswered in archived evidence. Permit applicability, exact class, precise fee, renewal date and inspection/location treatment remain **unknown** and unbudgeted.
- **Insurance:** Florida DFS describes commercial general liability and products/completed-operations as business risk coverages. No reviewed Florida or federal authority establishes a universal GL or product-liability purchase mandate for this exact model. This is not legal clearance and does not resolve workers’ compensation, commercial auto, local/licence rules, supplier/platform contracts or the prudent products/completed-operations, recall and cyber decision.
- **Supplier coordination:** Verified primary = **0**; verified contingencies = **0**. The held queue remains Berk’s Beans → Ross Street Roasting → Raptis Coffee. Fresh Roasted Coffee remains screened out because its official program starts at a 1,500-pound minimum and does not offer dropshipping. Mill City Roasters was added as research-stage only: public materials suggest sourcing/profile development, roasting, packaging, branded bags/labels and DTC fulfillment, but its public 40-pound toll minimum and 1,000-custom-bag retail reference appear incompatible with a near-zero-upfront launch unless written low-volume stock-bag/label terms prove otherwise. It is not a Rising Son quote or contingency.
- **Finance coordination:** Complete supplier quotes = **0**; insurer-issued Rising Son indications = **0**. Delivered COGS, margins, bag-size choice, break-even, cash-to-open, subscriptions, CAC/retention, Founding 40 tumbler economics, final price and compliance/insurance budget remain **unknown, not zero**.
- **Evidence gaps:** The hosted `hello@therisingsoncoffee.com` Inbox/Sent, bounces, attachments and recipient-side delivered-From headers remain inaccessible through supported tools. No complete supplier-issued Original/Decaf quote, paired sample result, blind-DTC proof, legal-role/facility/licence/FDA packet, food-safety/allergen controls, lot traceability, recall/withdrawal procedure and mock-recall result, current products/completed-operations COI, additional-insured/indemnity terms or supplier-reviewed final compliant label is archived.
- **Automation capacity:** Fourteen tasks are visible: four active, six paused and four finished. Active tasks are Original Trend Content, Rising Son Launch Ops, Supplier Outreach & Product and Rising Son Finance. All four are current and nonredundant; no higher-value temporary task needs a slot. No task was paused, restored, created or swapped.

#### Changes made today

- Reverified repository domain, crawl, canonical and checkout-lock sources through the authorized GitHub connection.
- Rechecked official FDACS/statutory and Florida DFS evidence; preserved the exact-model classification and insurance distinctions.
- Reconciled Supplier and Finance findings, including Fresh Roasted’s disqualification and Mill City’s research-stage screen.
- Updated this launch-readiness record only. No checkout, payment, Pages, DNS, mailbox, supplier, insurance, permit or automation setting was changed.

#### Blockers

1. Supported access to the actual hosted `hello@therisingsoncoffee.com` Inbox/Sent, bounces and attachments, plus a recipient-side header test proving exact delivered From identity.
2. FDACS’s written exact-model classification, including permit applicability and exact permit, fee, renewal and inspection/location treatment if applicable.
3. One verified primary and two independent contingencies meeting the complete product, economics, fulfillment, legal-role, facility/licence/FDA, food-safety, traceability, recall, COI, indemnity and final-label evidence gates.
4. Comparable insurer-issued indications and the owner’s insurance decision, followed by final economics and explicit commercial-launch authorization.

#### Owner decisions

- **None newly required today. Keep checkout disabled.**
- Later, after evidence is complete: select supplier/products, decide insurance scope and limits, approve final price and Founding 40 offer, and explicitly authorize commercial launch.

#### Next three priorities

1. Restore supported hosted-mailbox visibility, prove recipient-side `From: hello@therisingsoncoffee.com`, and reconcile Inbox, Sent, bounces and attachments before any nonduplicate follow-up.
2. From the verified hosted mailbox, obtain and archive FDACS’s written classification for the exact operating model, including precise permit, fee, renewal and inspection/location treatment if applicable.
3. Qualify Berk’s Beans, Ross Street Roasting and Raptis Coffee against the complete Original/Decaf economics and evidence checklist, then feed verified inputs to Finance for insurer-issued comparisons and final unit economics while checkout remains locked.

#### Official references reviewed

- Florida Statutes §500.12: https://wwwo.leg.state.fl.us/statutes/index.cfm?App_mode=Display_Statute&URL=0500-0599%2F0500%2FSections%2F0500.12.html
- FDACS Retail Food Establishment Permit: https://www.fdacs.gov/Business-Services/Food/Food-Establishments/Retail-Food-Establishment-Permit
- FDACS Retail Food Program: https://www.fdacs.gov/Business-Services/Food-Establishments/Retail-Food-Program
- Florida DFS Small Business Owners’ Insurance Guide: https://myfloridacfo.com/docs-sf/consumer-services-libraries/consumerservices-documents/understanding-coverage/consumer-guides/small-business-guide.pdf
