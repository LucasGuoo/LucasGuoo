[← Lucas](../README.en.md)　 / 　[中文](README.md) · **English**

# Engineering notes

Three projects keep bringing me back to the same question. When a system says “done,” how much of the story can I trust?

## Two log entries, one call

[Ops Console · Restart experiment](../projects/ops-console.en.md#what-i-verified)　/　[Replay it](https://github.com/LucasGuoo/ops-console-lab/blob/main/README.en.md)

One process queued a task and a second process picked it up. I found two log entries. It would have been easy to tell someone that restarting the service had sent their report twice.

I had also put a counter on the mock callback. It read **1**. Enqueuing the job had written one entry. Recovering the same pending job had written another.

There are three things to count here. How many attempts did the queue hold? How often did the code call the handler? How many copies reached the recipient? The experiment measured the first two. For the last one, I’d need evidence from the receiving end.

## An exact quote can still leave you waiting for the bus

[Clawer · Source text and quotes](../projects/clawer.en.md#which-text-can-the-model-use)　/　[Check the passage](https://github.com/LucasGuoo/clawer-evidence-lab/blob/main/README.en.md)

Imagine a proposal in the minutes of a meeting to move the last bus to 23:30. The assistant quotes the time perfectly. Would you go to the stop at that hour tonight?

Ask a slightly different question. What departure time did the committee discuss? Suddenly the same passage is enough. What changed was the claim we wanted the evidence to support.

That’s why I want a quote to lead back to the surrounding text. I need to see whether the proposal passed and when the change takes effect. **An exact match establishes that the words appear in the source.** That’s as far as it goes.

## Where do you look for an expense that failed to post?

[Jizhang · Rollback in an early build](../projects/jizhang.en.md#how-i-checked-the-rollback)

Buying an item from a list writes an expense and marks the item as purchased. If the second step fails, a message saying “Purchase failed” leaves me with a practical question. Can I safely tap again?

I forced an error between the two writes in an in-memory database. Afterwards, the transaction table had the same number of rows, the item was still pending and the budget still had ¥240 left.

The first check is easy to skip. Both the screen and the balance query could filter out an incomplete entry. **Counting the rows helps distinguish a rollback from a record that happens to be invisible.** What happens if a phone loses power is a separate experiment.
