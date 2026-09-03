# Lenses: the full question sets

Use these when an idea needs a deeper pass than the SKILL.md
outline. Each lens is a set of questions, not a template to fill.
Answer only the ones that bite.

---

## Product pass

### 1. The problem, in numbers

- What is the sourced figure that proves this costs someone
  something? Money, time, risk, or reputation.
- Who measured it, when, and were they selling something?
- What has changed since the measurement that would move the
  number up or down?
- Is the pain acute (a moment) or chronic (a condition)? Acute
  pain gets bought, chronic pain gets tolerated.
- Does anyone currently pay to solve it in a worse way, with
  people, spreadsheets, or an agency? Existing spend on an ugly
  workaround is the strongest demand signal there is.

### 2. Who pays

- Name the budget line. Not the department, the line.
- Does the benefit land on the same person as the cost? If not,
  map the distance between them.
- Whose cooperation does the product require, and what do they
  get out of cooperating? If the answer is nothing, the product
  will be half-filled and abandoned. Design the return.
- When does value appear, and is the buyer still in the room at
  that moment? Value that shows up six months later, to someone
  not yet hired, cannot justify a renewal.
- What is the price ceiling implied by the closest existing
  product? A market where comparables sell at consumable prices
  will not support a platform price, whatever the value created.

### 3. Who owns the field

Three tiers, listed separately.

- **Direct**: same job, same user. For each, the URL, what it
  actually does, and the price if public. No public price is
  itself a finding: it means enterprise sales and a long cycle.
- **Adjacent**: solves a neighbouring job and could extend into
  yours in one release.
- **Native**: what the platforms your users already pay for ship
  by default. Read the official documentation, not the press
  coverage. This is the tier that silently kills products, and
  it is the one most audits skip.

Then two questions:
- What is the marginal price to beat? If the incumbent bundles
  the feature for a couple of currency units per user per month,
  a standalone product needs a different object entirely.
- Is adoption of the native feature actually happening? Shipped
  is not adopted. Low adoption of an incumbent feature is a
  genuine opening, but it is a narrow one and it should be
  stated as a bet, not a fact.

### 4. What is genuinely free

- Apply the negative test: what is the artifact of absence here
  (what is missing, unverified, unused, undecided, unblocked),
  and does anyone deliver it?
- Which user segment does everyone ignore, and why? Segments are
  usually ignored for a reason. Find the reason before
  celebrating.
- Is the gap empty because it is hard, or because it is
  worthless? A gap that is merely hard is an opportunity. A gap
  that nobody wants is a trap that looks identical from
  outside.
- What does every competitor apologise for in their own
  documentation? Their stated limitations are a map of the
  unserved.

### 5. Commodity versus moat

- Which capabilities are now purchasable per thousand requests?
  List them, and accept that none of them are the product.
- Where does defensibility sit? Realistically one of: a closed
  and trusted corpus, an artifact that can be handed to a third
  party as proof, hand-maintained data that exists in no public
  source, a workflow position inside a system of record, or
  distribution.
- If the data is the moat, who maintains it, at what recurring
  cost, and what happens the day it goes stale? Stale data in a
  product that people trust is worse than no product.
- Can users be made to improve the asset by using it? A product
  that gets better each time someone hits a gap turns the
  maintenance liability into the moat.

### 6. The v1 boundary

- What is the data model in five entities or fewer?
- What are the two or three screens?
- What is explicitly out of scope, written down before the
  build starts?
- What is the single hardest technical unknown, and can it be
  tested in a day rather than discovered in week two?
- If demo data must be hand-made, say so up front and design
  the demonstration so the hand-made part is not the part being
  judged.

### 7. What kills this

Structural failure modes, in rough order of frequency:

- No budget owner. The value is real, the buyer does not exist.
- Negative incentive on a required contributor.
- The incumbent ships it free and by default.
- Error rate incompatible with the buyer's ability to verify.
  Dangerous specifically when targeting users who lack the
  expertise to catch mistakes, which is often the same
  population the product claims to serve.
- Maintenance decay: the underlying truth changes faster than
  the product can track it.
- Regulatory exposure that caps what can be said or sold, which
  is why serious players in some domains sell human expertise
  rather than software.
- The moment of purchase is exactly the moment nobody has an
  interest in paying.

State the strongest form. Then, separately, state the one
credible answer to it, or admit there is none.

---

## Creative pass

### Flip the object

- What is the by-product of this product that is worth more than
  the product? Often the exception list, the audit trail, the
  gap map, or the decision record.
- If the output had to be handed to a regulator, an auditor, a
  buyer, or a court, what would it need to be? That version is
  usually more valuable and more expensive than the convenience
  version.
- Would the user pay more for the alarm than for the archive?

### Flip the user

- Who is irritated by this problem repeatedly, rather than
  suffering it once?
- Who has authority and a budget adjacent to this pain?
- Can the product be sold to the person handing over rather than
  the person receiving?
- Can it be turned outward, so users apply it to other people's
  work rather than their own? Self-audit fights ego. Auditing a
  supplier, a candidate, or a contractor is enjoyable, and the
  incentives are aligned.

### Flip the payer

- Employer rather than individual, or the reverse.
- The tier underneath the enterprise gate: organisations with
  the same pain and none of the budget, unreachable by a sales
  cycle and therefore unserved.
- Third parties with a stake in the outcome: insurers, schools,
  platforms, professional bodies, public agencies.
- Success-based pricing when the product recovers measurable
  money. It solves the price barrier and the trust barrier in
  one move, because nothing is charged until a human confirms
  the result.
- Intermediation/affiliate revenue: if the product's own
  architecture already routes the user to third-party tools or
  services (an aggregator, a wrapper, a router, an MCP hub), that
  routing position is itself monetisable, independent of what the
  user pays for the core product. Check this explicitly whenever
  the idea's own mechanism touches third-party tools, don't rely
  on the reference examples above alone to surface it. Re-run this
  lens against facts already established earlier in the same
  engagement (an architecture doc, a technical scope catalogue),
  not only against this file's example list — the idea's own
  already-documented shape is often where the missed angle is
  sitting.

### Flip the trigger

- Move from a rare, suffered event to a frequent, scheduled one.
- Scheduled triggers can be planned, they recur, and the person
  whose cooperation you need is still there afterwards, which
  inverts their incentive.
- What calendar moment already exists in the user's year that
  this could attach to? Renewal dates, closing periods, reviews,
  returns from leave, onboarding waves.

### The 10x version

- From event to continuous measurement: what would this look
  like as a permanent indicator rather than a one-off run?
- From private to public: what if the output were a signal
  visible to the other side of the transaction?
- From disposable to queryable: what if every run accumulated
  into a memory that answers questions months later?
- What would make this a system of record rather than a tool?

### Lateral pivots

- Same engine, different corpus: list three, with one sentence
  each on why it is credible.
- One emotionally loaded domain, where the pain is universal and
  nobody wants to read a forum at that moment. Handle with care,
  but do not skip it: these are the ideas that move a room.
- One domain where the business model itself changes.
- The consumer version of a business product, and the business
  version of a consumer product.
- The moment of use: when exactly does someone open this? A
  product tied to a recurring moment beats a better product with
  no moment.
