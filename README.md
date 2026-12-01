# Six feature requests, nine engineers, one week

A product management case exercise: write a one-page decision note for a founder who sends six feature requests in one morning.

> **This is a practice case.** The company, the six requests and every figure (such as 31% and 34%) are made up for the exercise, because the brief gave no data. The method is real; the numbers are placeholders.

**Read the note:** [Decision_Note_Mireille.pdf](Decision_Note_Mireille.pdf)

## The situation

I join a Hyderabad food start-up as an associate product manager. The founder, Mireille, sends six feature requests. The team has nine engineers and one week. I must pick what to build, explain why, and say no to the rest in a way that is clear and useful.

## How I approached it

1. **List every request** with the problem it solves and who feels it.
2. **Mark each as proof or hunch.** Proof comes from our own orders or tickets. A hunch is an opinion or a copied idea with no data behind it.
3. **Test the top two** against three questions: do users want it, does the business gain, can the team build it in the time.
4. **Decide**, then write a short message to the founder with a clear no, a reason and an option for each request I decline.

## The six requests

| # | Request | Problem and who feels it | Proof or hunch |
|---|---------|--------------------------|----------------|
| A | Live rider map | Customers wait without news and call support. Customers and support team. | Proof: top support ticket type |
| B | Hide sold-out dishes, alert restaurant | Orders cancelled after the customer has paid attention. Customers, restaurants, revenue. | Proof: top cancellation reason |
| C | Loyalty points | Fewer repeat orders. Marketing. | Hunch |
| D | Telugu language | Some users may find English hard. | Hunch |
| E | Group ordering and bill split | Office colleagues order and pay separately. | Hunch |
| F | Short dish videos | Dishes look alike in photos. New customers. | Hunch |

## The decision

- **Build first: B, sold-out dish handling.** It passes all three tests and fits in a week with about three engineers.
- **Build a smaller version next: A.** The full map is a guess of 3 to 4 weeks, so I build SMS or WhatsApp order updates with an estimated time instead.
- **Say no for now to C, D, E and F.** Each gets a reason and a cheap test that creates data.

## The nos, with an option for each

| Request | Reason | Option offered |
|---------|--------|----------------|
| C: Loyalty points | No proof that missing points make people leave | Check repeat-order data; run a hand-made "5th order free" test |
| D: Telugu | We do not know how many users need it | Add one language question at sign-up; review in two weeks |
| E: Group ordering | Big build for a few anecdotes | Count likely group orders from existing data (several accounts, one office address, same 30 minutes); interview 5 to 10 repeat office customers |
| F: Dish videos | Costly and untested | Test 6 dishes, 3 best-sellers and 3 slow sellers; add clips to half and compare |

## What I would check or change

These came from reviewing my own note:

- **The group-order count is approximate.** The address-and-time match will miss some groups and flag a few that are not. It gives a first count, not an exact one.
- **Interviews show the pain, not how common it is.** Five to ten interviews tell us what the problem is. The data count tells us how many people have it.
- **Video test design.** Testing only best-sellers would understate the benefit, because they already sell well. Mixing in slow sellers is fairer. Six dishes still shows a direction, not a proven result.
- **Estimates are guesses.** The 3 to 4 week estimate for the map should be checked with engineers on day 1. If they say it fits in a week, I reopen the choice between the map and the SMS updates.

## What I would measure after launch

- Cancellations for "item unavailable", one week after B ships, against the previous 30 days.
- "Where is my order" tickets, before and after the order updates.

## Assumptions and limits

- All requests and figures are illustrative. Replace them with real data before using this as more than an exercise.
- No real customer, company or partner data is used.

## Files

- `Decision_Note_Mireille.pdf`: the one-page decision note
- `README.md`: this page
