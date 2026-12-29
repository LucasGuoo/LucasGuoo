[← Lucas](../README.en.md)　 / 　[中文](jizhang.md) · **English**

# Jizhang · When does a shopping list become an expense?

On Friday I put ¥80 on a shopping list for a weekend dinner. On Saturday the groceries cost ¥60. At the end of the month I want two numbers. How much did I actually spend? How much is left for everyday meals?

If I’d already set money aside for the dinner, I’d want the ¥60 to show up in monthly spending without using up my usual food allowance. I’d also want to get from the expense back to the dinner plan and see how good my estimate was.

**Jizhang (极简记账) is a local-first personal ledger.** I designed the interactions and data model, built the mobile app and wrote the tests. My goal for the shopping list was simple. Enter the price once at checkout, cross the item off the list and leave both month-end figures easy to explain.

## Three numbers for one purchase

The ¥80 estimate belongs to the plan. Confirming the purchase records ¥60 in the month when I bought the groceries. Whether that expense counts against my everyday budget is a separate choice.

Here’s a fictional ledger with a ¥1,000 food budget and ¥760 already spent, all on food. The two purchase scenarios start from the same balance. All amounts are in yuan.

| Action | Spent | Budget used | Left |
| --- | ---: | ---: | ---: |
| Before shopping | 760 | 760 | 240 |
| Dinner has its own allowance | 820 | 760 | 240 |
| Dinner counts toward everyday meals | 820 | 820 | 180 |
| Undo either purchase | 760 | 760 | 240 |

The category ranking is where this gets confusing. In the early build, monthly totals and daily trends include all active expenses. The ranking and category budgets count direct expenses and list purchases marked for inclusion. Even with food as the only category, the home screen can show ¥820 while the category page shows ¥760.

**What a number includes is part of the interface.** A label like “Food spending, ¥760” leaves me wondering where the other ¥60 went. I’d like to try “Everyday meals ¥760, dinner party ¥60 extra” and let the reader tap through to the shopping list. That’s a proposed UI change.

## One ledger, two ways to enter an expense

A coffee can go straight into the ledger. A dinner or a move can start as a list. Both paths use the same transaction service.

<img src="figures/jizhang.en.svg" width="880" alt="Direct entries and shopping list purchases share one SQLite ledger. Monthly totals include all active expenses. Category budgets count a narrower selection.">

I built the client with React Native and TypeScript. Expo Router organizes screens. Zustand remembers preferences such as recent categories and tags. SQLite holds amounts, dates, categories and links to list items. Drizzle ORM handles reads and writes. After the app restarts, monthly totals can be calculated again from the ledger.

A screen can still show a Buy button after an item has been purchased. The service checks the item again inside a database transaction, then validates the amount and expense category. It saves the list and item IDs on the expense, links the item back to the expense and marks it as purchased. A final check for pending items tells the screen whether to suggest archiving the list.

Undo marks the linked expense as deleted and returns the item to the shopping list. Both changes commit together. The expense drops out of the totals and the original plan stays intact.

## How I checked the rollback

I used an in-memory SQLite database with the app’s schema setup, Drizzle driver, repositories and services. An adapter stood in for the mobile runtime. After checking both budget choices, I forced a failure at a precise point.

**The expense had been inserted. SQLite was about to mark the item as purchased.** A test trigger stopped the update. Just checking the monthly total would miss an unwanted row if the app had inserted it and then marked it as deleted.

So I counted every transaction row, including deleted ones. In the early build, the row count stayed the same, the item was still pending, spending was ¥760 and the budget had ¥240 left. In a separate test I confirmed one item twice in succession. The second attempt was rejected, leaving one active expense.

This also checked a detail of the implementation. The early build started a transaction through SQLite and wrote the expense through Drizzle. Both had to use the same connection for rollback to cover that insert.

### What if the second item in a batch fails?

I added a ¥40 item to the list and confirmed both purchases together. This time I forced the failure as SQLite was about to mark the second item as purchased. Spending started at ¥760.

| After the same failure | Early main branch | Later development branch |
| --- | ---: | ---: |
| New expenses | 1 | 0 |
| Items still pending | 1 | 2 |
| Monthly spending | ¥820 | ¥760 |

The early implementation committed one transaction per item. The first purchase was already final when the second failed. The later implementation wraps the whole batch in one outer transaction and passes its context to each purchase.

That changes what the person holding the phone can do next. With individual commits, the screen needs to show which items succeeded so the user can retry only the rest. With a batch rollback, they can try the whole selection again.

### Is a zero balance over budget?

In the early build, entering an expense triggered a warning only when spending exceeded the limit. The budget summary treated a zero balance as over budget. A separate fix compares amounts in fen, the hundredths of a yuan, and flags only a negative balance.

I set the budget to ¥761 with ¥760 already spent. Spending ¥0.99 left one fen. One more fen used up the budget. The next fen triggered the warning. The entry result, individual category and overall budget view all agreed. A ¥0.30 budget also handled separate entries of ¥0.10 and ¥0.20 without a false warning.

## Scope of verification

All amounts are fictional. I tested single-item rollback, batch behavior and the budget boundary against their respective code revisions. The later batch implementation and the budget fix are on separate branches. I haven’t verified them together in a single installable build.

Everyday use requires no cloud account. The early build used standard SQLite, with an app lock for access to the interface and separate format and version checks for backup restoration. The in-memory database let me test business rules and transaction behavior. On-device encryption, power loss, upgrades and on-screen alerts require separate device tests.
