# Gold-standard example

The user's request: Jira ticket PVD-2570, standup notes about a News Break integration, and the text of a Google Doc ("pCTR Model: Why It Matters for Paved"). Their words: "please define terms and jargon and then explain to me the big picture of why I am working on this and what is occurring and what the ticket is asking. eli10". Sources read: the ticket with its comments, the pasted doc and notes, and the bidder's `docs/domain/glossary.md`, `docs/domain/bid-lifecycle.md`, and ADR-0030.

The response below is the one the user called perfect. Match its structure, depth, and tone. The content is specific to that ticket.

---

# PVD-2570, explained simply (ELI10)

I read the ticket in Jira. It's a **spike**: a research task. You won't build the feature yet. You'll dig in, run some numbers and write a short report that recommends what to do.

---

## Part 1: Words you need to know

| Word | What it means |
|---|---|
| **Impression** | One time an ad is shown to one person. If 1 reader sees 1 ad in 1 email, that's 1 impression. |
| **Click** | The reader actually taps the ad. |
| **CTR** (click-through rate) | Out of every 100 ads shown, how many got clicked? 1,000 shown and 5 clicked = 0.5% CTR. (In our code, CTR is stored as a percent, so `0.5` means 0.5%.) |
| **pCTR** (predicted CTR) | Our **guess** of the CTR *before* we show the ad. The "p" means predicted. |
| **Realized CTR** | What *actually* happened afterward. It's the answer key you check the guess against. |
| **CPC** (cost per click) | What the advertiser pays us each time someone clicks. Paved mostly gets paid this way. |
| **CPM** | The price for 1,000 impressions. Other companies sell ad space this way. |
| **eCPM** (effective CPM) | "If I show this ad 1,000 times, how much do I expect to earn?" Formula: **pCTR × CPC × 1000**. It turns a per-click price into a per-impression value, so ads can be compared fairly. |
| **Auction** | Every time there's an empty ad spot, all eligible campaigns compete for it. The one with the best score wins. |
| **Direct** | Our own supply: Paved's newsletter publishers. We pick which campaign goes in the spot. Nobody is charged up front, so a bad pick just means a click (and money) we didn't get. |
| **oRTB / RTB** (open real-time bidding) | Someone *else's* ad spots, sold by an exchange like Jeeng. We **pay a CPM to buy** the spot and hope to earn it back through clicks. |
| **Arbitrage** | Buy cheap and sell for more. On oRTB we buy impressions (CPM) and sell clicks (CPC). News Break would work this way too. |
| **Margin** | The safety cushion we keep between what we pay and what we expect to earn. |
| **Pair** | One campaign on one site (newsletter). "Campaign 12 on Newsletter X" is a pair. |
| **Thin pair / unproven pair** | A pair that hasn't run long enough to have its own reliable CTR. |
| **Cold start** | The "brand-new kid at school" problem: a new campaign has no history, so we have to guess. |
| **Calibration** | Do the guesses match reality *on average*? If we predict 1% and get 1%, we're calibrated. oRTB needs this most, because it's about money paid out. |
| **Ranking** | Do the guesses put campaigns in the *right order*? Direct needs this most, because it's about picking the winner. |
| **Boosts / facets** | Hand-made multipliers stacked on the score. Examples: "×2 if this reader has clicked ads before", "×1.5 if the ad matches the newsletter's topic", "×1.3 for a brand-new ad". They live in `direct.Multiplier`. |
| **Frequency** | How many times the same reader has already seen the same campaign. |
| **Apple MPP** (Mail Privacy Protection) | Apple Mail pre-loads emails automatically, so it can look like someone "saw" an ad when no human did. That makes the data noisy. |
| **Model / feature** | A model is a math machine trained on past data that makes the guess. A feature is one clue it uses (site, campaign, how many times the reader has seen this ad, ...). |
| **Replay** | Rerun last week's auctions on a computer with the new rules and see who *would* have won. |

---

## Part 2: The big picture

### The lemonade-stand version

Imagine you run a hallway at school with poster spots. Companies give you posters. **You only get paid when a kid stops and actually reads one.**

So before you hang a poster, you have to guess: "How likely is a kid to stop for *this* poster, in *this* hallway, for *this* kid?"

- Guess well, and you hang the posters kids actually read. You make more money.
- Guess badly, and you waste good wall space on posters nobody reads.

**That guess is pCTR.** The Google doc's main point is that almost every money decision Paved makes runs on this one number.

### What's wrong today

Our guess is a pile of rules people tuned by hand, added one at a time:

- "Use the site's CTR, then fall back to the campaign's, then fall back to a default."
- "Multiply by 2 if the reader clicks a lot."
- "Multiply by 1.5 if the topic matches."
- ...and so on.

Each rule made sense on its own, but nobody checks how they all add up together. It's like five friends each adding "a little" salt to the soup.

That causes three problems:

1. **Direct picks the wrong winners sometimes.** We lose clicks we could have had.
2. **On oRTB we overpay.** For unproven pairs we guess CTR about **3× too high**. To protect ourselves we keep big margins and bid caps. Those cushions mean we win fewer spots.
3. **New campaigns start badly** (the cold-start problem).

### Why it matters right now: News Break

News Break is a new partner signing a contract, and it uses the **arbitrage** model: we **pay** for impressions and earn per click. With that kind of deal, a bad guess isn't just a missed chance. **It's real money lost.** So Alexis wants our CTR guessing improved *before* News Break traffic arrives. Your spike is the first step.

---

## Part 3: What the ticket actually asks

**Title:** *Spike: Evaluate measured CTR as a ranking input for the direct auction*

In plain words:

> "oRTB already has a smarter way to guess CTR. Could direct use it too? And what would happen if it did?"

### What each side does today

- **oRTB:** uses a ladder. Use the **pair's own CTR**. If the pair doesn't have 10+ clicks yet, blend in a smarter guess based on site and campaign scores. It also leaves Apple's fake opens out of the math.
- **Direct:** uses plain clicks ÷ impressions. Site CTR, then campaign CTR, then a fixed default. No warm-up, no smart blending.

### The data says it's worth a look

- **About 97% of direct traffic** already runs on pairs with 10+ clicks. So real measured numbers exist for almost everything.
- A pair's CTR is often **about 71% different** from that campaign's overall average. The same ad does very differently on different newsletters, and averages hide that.

### Your four questions

1. **Feasibility.** Can direct reuse oRTB's CTR code as a shared piece, or does it need its own? What would break?
2. **Existing boosts.** If we feed in a better CTR, which hand-made boosts (clicked, acted_on, content, fresh_creative, ...) are still useful? Which double-count something the CTR already captures? Which fight each other?
   - *Example:* if the pair CTR already reflects "this ad fits this newsletter", the content-match boost might be counting the same thing twice.
3. **Cold start.** Write down how new campaigns and unproven pairs are handled **today**. Cezar is working on the fixes, so you mostly describe the current state.
4. **Allocation impact.** Replay about a week of direct auctions with the new CTR and estimate what changes: revenue, fill (how many spots get an ad) and advertiser share (who wins more or less).

### Out of scope

The oRTB-only pricing knobs: the Jeeng adjustment, margin tiers, bid caps and bid shading.

### Deliverable

**A short write-up** with answers, a recommendation, risks and blockers.

---

## Part 4: Alexis's comment (an extra ask)

Alexis found something important.

**The guess doesn't shrink enough when the same reader keeps seeing the same ad.**

Think of a joke. The first time you hear it, it's funny. By the 20th time, nobody laughs. Our system acts like the joke gets only a *little* less funny each time.

| Times the reader has seen it | Our guess | What really happened |
|---|---|---|
| 1st | 0.048% | 0.054% ✅ about right |
| 4–6 | 0.040% | 0.020% (2× too high) |
| 16–21 | 0.031% | 0.009% (3.3× too high) |

So a "20th viewing" ad shows up to the auction looking about **3× more valuable** than it really is. It beats ads that would actually earn more. And it's common: **24 of 42 active campaigns** show up to about 20 impressions per reader per day. One heavy reader saw **55** of one advertiser's ads in a single day, across 13 campaigns.

**Her extra ask:** in the spike, look at adding **frequency clues** to the CTR guess:

- how many times this reader saw **this campaign** in the last 24 hours and 7 days
- how many times this reader saw **this advertiser** in the last 24 hours and 7 days

**Her caveats:**

- Part of the drop might be because heavy readers are different people (often Apple's auto-loading). Any fix should be proven with an A/B test on revenue per send.
- Frequency cap settings aren't in the data warehouse (`dim_campaigns`) yet. Can we add them?

---

## Part 5: The whole thing in one breath

> Paved earns money when people click. To earn the most, we have to guess well which ad each person will click. Right now that guess is a messy stack of hand-tuned rules. It's especially bad at noticing when someone has seen the same ad too many times. News Break is coming, and with them we pay for every ad shown, so bad guesses cost real money. **Your job is to investigate, not build.** Can direct use the smarter CTR guess oRTB already has? Which boosts become pointless? How are new campaigns handled today? What would last week have looked like with the new guess? And should "how many times have they seen it" become part of the guess? Then write it up with a recommendation.

---

If it helps, I can next map out **where all of this lives in the code**: direct's CTR lookup, oRTB's `ThinPairCTR`, the facets in `direct.Multiplier`, and where frequency is already tracked in Valkey. That's the natural starting point for question 1.
