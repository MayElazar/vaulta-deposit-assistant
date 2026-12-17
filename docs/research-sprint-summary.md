# Vaulta U1 research sprint summary

Dec 14, 2026 · @רועי · May Elazar and Roi Nakmias

## The pain

When a recurring deposit pull fails, almost half of the customers it hits switch the habit off, and most do it within three days. Every failure in the data is `R01_insufficient_funds` with `bank_fee_likely = true`, so the customer also pays their bank a fee \[events.csv, week 2 drop\]. Vaulta tells them only after the fact: "Sent me a notification the next day saying 'your deposit didn't go through.' Thanks, I know, my bank told me." \[09-kevin\].

This is pain U1 from our decision memo. It sits on the mission "Make investing a habit" \[01-h2-2026-strategy\], and on recurring deposits, which Jess Park from growth calls Vaulta's best retention lever \[#product, 2026-10-12\].

## Journey map

U1 sits in the using stage, at the first failed recurring pull; the customer decides within two days, before support or product can reach them.

*Diagram: The habit breaks at one failed pull; our check comes the day before (Vaulta customer journey · U1 marked in red, our check dashed)*

Rates: about 1 in 10 pulls fails (533 of 5,361 in the week 2 drop); pause or cancel after a failure is 47.5% (week 1) and 45.3% (week 2); push and quit times are medians from our run on `events.csv`. The leaving stage (withdraw, close the account) is not where U1 ends: Kevin kept the account \[09-kevin\].

## Insights

The customer decides to quit in the first two days after one failed pull, and nothing Vaulta does today reaches them before the fee. Counts are tickets and reviews by exact message in the week 2 drop (`support_tickets.csv`, `app_store_reviews.csv`, data to 2026-11-01) and our own runs on `events.csv` (week 2 drop, events to 2026-10-30).

| # | Insight | Customer voice | Count | Analytics |
| --- | --- | --- | --- | --- |
| 1 | One failure is enough to end the habit, and it ends fast. | "Got charged an NSF fee by my bank because of your auto deposit. Turning it off." \[T-20052\] | 10 tickets with this message | 181 of 208 users who paused or cancelled after a failure did it after the first one; median 41 hours after the failure, 176 of 208 within 72 hours |
| 2 | Customers ask for a warning before the pull, not a notice after it. | "I'd keep the auto deposit if you warned me the day before." \[T-20159\] | 12 tickets (6 "warned me the day before", 6 "remind me before you take money") + 3 reviews | The failure push arrives a median 17.4 hours after the failure (527 pushes), after the bank has charged |
| 3 | The pull date, not the amount, is out of step with the customer's money. | "Can I move my auto-deposit to my payday? Friday doesn't work for me." \[T-20580\]; Kevin's paycheck came a day late because of a holiday \[09-kevin\] | 8 tickets + 1 interview | Failure rate per pull is 9.1% for $10 pulls and 11.2% for $25 pulls: a smaller amount barely lowers the risk |
| 4 | Vaulta cannot fix the cost once it happens, and support has no answer. | "Your app pulled $25 when I had no money and my bank charged me a $34 overdraft fee." \[T-20079\] | 6 tickets with this message | Support cannot refund the bank's NSF fee; macro M-31 only apologises \[#support-escalations, 2026-10-08\]. The 36 U1 tickets are spread over 3 agent tags (funding 17, ach 10, billing 9) |
| 5 | The new default-on entry paths fail three to four times as often on the first pull (U4). | "I don't remember turning on auto deposit. Now my bank charged me a $35 NSF fee." \[T-20568\] | 10 tickets + 2 reviews, all after 2026-10-30 | First-pull failure: 34.0% (17 of 50) for `onboarding_prompt`, 29.0% (40 of 138) for `push_campaign`, 8.8% (109 of 1,243) for set-ups before 3.10. One pull cycle only (2026-10-30) |

## Size

About 152 customers in the sample dropped the habit because of a failed pull, and the volume of failures almost doubled in one week. All figures are for the analytics sample (11,221 users in the week 2 drop), not the whole customer base \[DATA\_DICTIONARY\].

| Measure | Value | Source |
| --- | --- | --- |
| Users with a failed pull who paused or cancelled | 47.5% (164 of 345) vs 3.3% (34 of 1,016) without a failure, p < 0.001 | Decision memo, week 1 |
| Same rate, week 2 | 45.3% (196 of 433) | friction-watch-2026-11-02 |
| Habits lost (churn of the recurring deposit) | 345 × (47.5% − 3.3%) ≈ 152 users = 1.5% of sampled signups, 5.3% of funded users; week 2 range 95–182 (friction-watch-2026-11-02) | Decision memo |
| Failed pulls per week | 70 → 128 | friction-watch-2026-11-02 |
| Recurring set-ups per week | 171 → 323 | friction-watch-2026-11-02 |
| Scheduled deposits switched off | 208 users who quit after a failure had $7,304 a week scheduled (about $31,650 a month; median plan $25) | Our run on `events.csv`, week 2 drop |

The lost-habit figure assumes the gap is caused by the failure and that users without a failure are a fair baseline. The switched-off dollars are the plans' amounts, not a forecast of what those users would have deposited.

## How might we

We chose HMW 1: it acts before the fee, inside the two-day window in which customers decide, and it can keep the habit alive instead of only explaining a loss.

1. **How might we let a customer change this week's deposit before a pull that is likely to fail?** (chosen)
2. How might we keep a customer on the habit in the hours after a failed pull?
3. How might we line up the pull date with the day the customer's money arrives?
4. How might we make sure every customer chose auto-deposit and knows when it runs (U4)?
5. How might we route fee complaints to the right answer without a support agent guessing the tag?

Why HMW 1:

- It answers what customers ask for in their own words: a warning the day before (12 tickets, 3 reviews, insight 2).
- It acts before the bank charges, which Vaulta cannot undo afterwards (insight 4).
- It is in the post-onboarding backlog as "day-before reminder + 'skip this week'", about 1 week of work \[03-q4-roadmap\].
- HMW 2, 3 and 5 become parts of the same flow: recovery after a failure, a payday date offered inside the warning, and a hand-off to support. HMW 4 stays out of scope: no event records whether the customer chose auto-deposit \[decision memo\].

## Sketch and vote

We compared three sketches for HMW 1, all on Kevin's case ($25 pull on Friday, $8 balance, paid on Saturday). The sketches were drawn with Claude. **We chose sketch 2: warning + deposit assistant.**

| Sketch | Bet | For | Against | Decision |
| --- | --- | --- | --- | --- |
| 1. One-tap notification | People won't open the app, so the decision goes on the lock screen | About 5 seconds, no AI needed | No room to explain or ask; useless if notifications are off; easy to mis-tap | Not chosen |
| **2. Warning + deposit assistant** | People want to say what is going on in their own words | Handles messy situations and hands off to a person; it is the AI feature | More steps; depends on Claude understanding correctly | **Chosen** |
| 3. Drag it to payday | The problem is the date (insight 3) | Fixes the root cause; no typing | Assumes we know the payday; doesn't help someone who is just short this month; dragging is hard for accessibility | Not chosen |

![Sketch 1: one-tap notification](sketches/sketch-1-notification.png)

![Sketch 2: warning and deposit assistant](sketches/sketch-2-assistant.png)

![Sketch 3: drag it to payday](sketches/sketch-3-drag-to-payday.png)

The chosen direction in full:

1. The day before a pull, Vaulta checks whether the balance covers it.
2. If it does not, the customer gets a warning with three choices: deposit part of the amount, skip this pull, or talk to the deposit assistant.
3. The deposit assistant (Claude) answers questions about the choices and turns the customer's own words ("my paycheck comes on the 10th") into one allowed action: skip, move this pull, lower the amount, change the regular date, or hand off to support. The customer confirms before anything is saved.
4. After a failed pull, the same assistant explains what happened in plain words, offers the next step and shows how much will not be deposited during a pause.
5. A request it must not answer (refund the bank fee, "I never turned this on", a loan or overdraft) becomes a support case with a U1 or U4 tag and a draft reply that an agent approves.

## Limits

- The data has one failure reason only (insufficient funds). It does not say why the balance was short, so we claim no cause.
- Vaulta's data holds no bank balance. The day-before check assumes a balance read the customer allows; the prototype uses made-up balances per persona.
- Per pull, Friday and 1st/15th pulls fail at similar rates (10.0% vs 9.3%). Weekly users fail more often as people (32.3% vs 14.1% have at least one failure) because they have twice as many pulls. The payday case rests on tickets and one interview, not on the pull day.
- Insight 5 covers one pull cycle (2026-10-30) and small groups (50 and 138 first pulls).
- Ticket counts are exact repeated messages; agents' tags are not used to count.
- The interview evidence for U1 is one person (09-kevin).

## Sources

- Week 2 drop, `data-drops/2026-11-02/`: `analytics/events.csv`, `analytics/users.csv`, `analytics/DATA_DICTIONARY.md`, `support/support_tickets.csv`, `support/app_store_reviews.csv`, `slack/support-escalations.md`, `slack/product.md`, `strategy/01-h2-2026-strategy.md`, `strategy/03-q4-roadmap.md`
- `data/interviews/09-kevin.md`
- `reports/friction-watch-2026-11-02.md`
- `submit/4_decision-memo/decision-memo.md`
