[← Lucas](../README.en.md)　 / 　[中文](jizhang.md) · **English**

# Jizhang · One purchase, one entry

I wanted to tick an item off my shopping list and find it in my ledger later, without entering the price twice.

I designed the interactions and local data model, built the React Native client and handled testing and the release workflow. Confirming a purchase links the list item to an expense, which then counts toward the monthly total.

## What if I confirm the same item again?

I started with a fictional food budget of ¥1,000, spending of ¥760 and a ¥60 grocery item on the list.

| Action | Expenses for this item | Monthly spend | Remaining |
| --- | ---: | ---: | ---: |
| Item still on the list | 0 | ¥760 | ¥240 |
| Confirm and include it in the budget | 1 | ¥820 | ¥180 |
| Confirm the same item again | 1 | ¥820 | ¥180 |

The second confirmation was rejected. The link between the item and the expense lets me check the number of transactions as well as the balance.

Starting again from ¥760, a single ¥260 purchase takes spending ¥20 over budget. With no budget set, the app can still track the total.

This offline test exercised the shopping list, transaction and budget services with in-memory storage. Device persistence and simultaneous taps need separate tests.
