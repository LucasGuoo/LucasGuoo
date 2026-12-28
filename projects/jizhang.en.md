[← Lucas](../README.en.md)　 / 　[中文](jizhang.md) · **English**

# Jizhang · From a shopping list to a monthly ledger

This case study looks back at an early build. The descriptions of batch purchases, reporting, budget alerts and local storage refer to that version.

Suppose I spend ¥60 on groceries for a dinner with friends. I want to check the item off my shopping list and find the expense in my ledger. But I’ve planned this dinner separately, so I may want to leave my everyday food allowance alone.

That small requirement shaped the data model. **What I plan to buy, what I actually spend and what counts against a budget are three different questions.** I designed the interactions and data model, built the client and handled testing and the release workflow.

**React Native · Expo Router · TypeScript · Zustand · Drizzle ORM · SQLite**

## One ledger, two ways to enter an expense

For everyday spending I can record a transaction directly. For a move or a dinner, I can start with a list of estimates and fill in actual prices later. Both paths write to the same transaction table, so there’s no second ledger to reconcile at the end of the month.

![Direct entries and confirmed purchases share a SQLite ledger. Monthly spending counts every active expense. Category budgets use a narrower selection.](figures/jizhang.en.svg)

| Record | What it holds | Why it exists |
| --- | --- | --- |
| List and items | Spending plan, estimated prices, purchase state and budget choice | An editable estimate shouldn’t appear as money already spent. |
| Transaction | Actual amount, time, category and links to the list and item | The purchase date determines the month. An expense can be traced back to the plan. |
| Category budget | An allowance for one category and month | A list has its own plan. The budget page totals the monthly category allowances. |

Expo Router organizes the screens. A hook on the list detail screen parses input, calls the service and refreshes the view. Zustand remembers preferences such as the last category and tag. SQLite holds the money and relationships. Reports can be rebuilt from the same active transactions whenever the app opens.

## What happens when I confirm a purchase?

The awkward failure is an expense that gets saved while its item still looks unpurchased. Following the list and tapping again could add a second expense. I made **one purchase** the transaction boundary.

1. The list service opens a SQLite transaction and rereads the item. It rejects missing or previously purchased items, even if the screen still shows them as pending.
2. The same transaction service used for direct entry checks for a positive amount and a compatible category. Shopping list purchases can only create expenses.
3. The new expense points to the list and item. The item records the transaction ID and changes to purchased. Either side can be traced to the other.
4. The service checks for pending items and commits before telling the screen whether the list is complete. An exception rolls the changes back.

One implementation detail matters here. Drizzle performs the writes while the underlying SQLite API starts, commits and rolls back the transaction. **They share a connection.** Rolling back one connection would do little good if another had already committed the expense.

Undoing a purchase soft-deletes the expense and returns the item to pending in one transaction. Batch purchases commit one item at a time. If an item fails, purchases already committed remain valid.

## Why the totals can differ

Monthly spending and daily trends answer “How much did I spend?” Category rankings and budgets answer “How much of my everyday allowance did I use?” The first counts all active expenses. The second includes direct expenses and purchases explicitly included in the budget. Both exclude soft-deleted rows.

Here’s a fictional ledger with a ¥1,000 food budget and ¥760 already spent, all on food. The two purchase scenarios start from the same balance.

| Action | Monthly spend | Against food budget | Available |
| --- | ---: | ---: | ---: |
| Before purchase | ¥760 | ¥760 | ¥240 |
| Buy ¥60 of groceries, track separately | ¥820 | ¥760 | ¥240 |
| Buy ¥60 of groceries, count toward budget | ¥820 | ¥820 | ¥180 |
| Undo either purchase | ¥760 | ¥760 | ¥240 |

A reader comparing the ranking and monthly total could easily think an expense is missing. The interface needs to make the difference clear. There’s also an edge case to settle. When the balance reaches exactly zero, the entry and summary services currently disagree on whether to flag the category as over budget.

## How I checked the rollback

I ran the project’s table creation logic, Drizzle driver, repositories and services against an in-memory SQLite database. An adapter stood in for the native phone interface. Alongside the budget cases above, I checked three behaviors.

- **Repeat confirmation.** A second sequential confirmation was rejected. One active expense remained linked to the item.
- **Undo.** The item returned to pending, the expense dropped out of reports and both balances returned to their starting values.
- **Failure halfway through.** A SQLite trigger raised an error after the expense was inserted but before the item link was saved. The transaction table’s physical row count stayed unchanged, the item was pending and ¥240 remained available.

This lets me check whether any partial write survived, even when the screen reports an error. It doesn’t test a phone losing power, on-device persistence or simultaneous taps.

## Planning for a change of device

The ledger lives on the phone and needs no cloud account. At startup the app checks older databases for missing columns. Restore checks the backup format and version, then replaces seven tables in dependency order inside a transaction. A failure rolls the changes back. The app lock controls access to the interface and backup files have their own protection. This early build used ordinary SQLite without full-database encryption.
