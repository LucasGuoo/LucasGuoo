[← Lucas](../README.en.md)　 / 　[中文](ops-console.md) · **English**

# Ops Console · The alerts stopped. Did the service recover?

An incident once showed up as resolved while the business check was still reporting a problem. I looked up what had closed it. A timer had gone half an hour without seeing another event.

A broken reporter could give me exactly the same half hour of silence.

I removed automatic closure on timeout. **Silence tells me when to investigate. Evidence of recovery tells me when I can close the incident.** That distinction shaped much of the design that followed.

Several tools I maintained needed schedules, failure notifications and retries. I wanted one place to see whether a job had started, what happened after it failed and why anyone believed it had recovered.

[Open the public replay](https://github.com/LucasGuoo/ops-console-lab/blob/main/README.en.md) · [Download the offline ZIP](https://github.com/LucasGuoo/ops-console-lab/archive/refs/heads/main.zip) · [Jump to the restart experiment](#what-i-verified)

## The morning report is missing. Where do I look first?

Suppose the 8 a.m. report never arrives. Rerunning the job takes seconds. If the first run already sent the report and lost its acknowledgement, the recipient may end up with two copies.

I built the following checks into the design.

| Check | Question | Next step |
| --- | --- | --- |
| Timer and workflow history | Was the job dispatched? | If the local receipt is missing, check the workflow runner. |
| Job events and action results | Did generation, delivery, notification or retry fail? | Find the last confirmed step and check for later side effects. |
| Incident history and heartbeat | Did the right recovery arrive? Is the reporter still alive? | Check the time and origin of the recovery. Investigate lost contact separately. |

One return value matters here. After dispatch succeeds, the script tries to report a `schedule.triggered` event. A failed receipt leaves the successful dispatch result intact. Otherwise a scheduler trying to repair a gap in its records could launch the job again.

## One codebase, one instance per host

I built Ops Console as a reusable operations template for individuals and small teams. I designed the event protocol, rule engine, retry handling and incident tracking, and put together the deployment and CI workflows. Each host keeps its own rules, credentials, approved actions and history across upgrades of the shared code.

<img src="figures/ops-console.en.svg" width="880" alt="An optional timer dispatches work. Dispatch receipts and job events reach the receiver independently. SQLite holds trigger records, events, retries and incident state.">

**Scheduling and event intake run separately.** On hosts using systemd timers, restarting the receiver leaves the dispatch schedule in place. A job that never starts has no opportunity to report failure. Health checks look for missing dispatch records, overdue reports and events stuck in processing. I still need the workflow history to account for each scheduled run.

**One Python application handles the response.** An aiohttp receiver verifies incoming requests and checks event IDs for duplicates. Rules match on source, event type and severity. The receiver stores even unmatched events. When a rule matches, it saves the event before running the actions in order. A failed notification can leave later actions free to run. When I see `processed`, I still check the individual outcomes to see which operation failed.

SQLite keeps the queue and history on the host, which saves me a separate database service to maintain. Recovery depends on that local state. A restart of one instance is the scope of this design. Failover across hosts would need additional coordination.

## The same message or the same incident?

A sender loses its acknowledgement and resends a failure. That delivery should count once. Two minutes later the job fails again. This time I need a second observation, even if it belongs to the same incident.

I use the **event ID** to identify duplicate deliveries and the **source system and fault group** to connect observations. Failure and recovery can match different notification rules. An explicit shared group ties the two together. State, counters and event links change in one SQLite transaction.

Try two runs with one change. A failure occurs at 08:01 and is delivered twice. A new failure occurs at 08:03. A recovery message arrives next, followed by another failure at 08:05.

| Recovery time at source | Decision on arrival | Failure at 08:05 |
| --- | --- | --- |
| 08:02 | Older than the latest failure. Keep A open. | Still A |
| 08:04 | Newer than the latest failure. Close A. | New incident B |

If the recovery and the failure both say 08:03, the failure takes precedence. This depends on trustworthy source timestamps with an explicit time zone. A late message cannot turn the clock back.

[Download the replay](https://github.com/LucasGuoo/ops-console-lab/archive/refs/heads/main.zip), unzip it and open `replay.html`. Switch to English, compare 08:02 with 08:04 and step forward. Watch the incident number on the 08:05 row.

## Who gets to retry?

Regenerating a temporary report has very different consequences from sending it to a customer again. A reporting tool can suggest an action and provide parameters. The receiver’s local action catalog determines how to run it. With catalog enforcement enabled, automatic retries require an enabled action exposed to webhooks, marked idempotent and cleared to run without approval.

Before starting an in-memory timer, the scheduler saves the parameters, attempt count and due time in SQLite. On restart, pending work waits for the remaining delay. Work interrupted during execution needs a separate decision based on the previous attempt and the retry allowance. Exhausted retries leave a failure record for review.

## What I verified

In a two-process test, process A scheduled a job four seconds ahead and exited normally. Process B opened the same temporary SQLite database and restored the pending work. I put a separate counter on the mock callback.

| Local run | Calls | Log rows | Pending |
| --- | ---: | ---: | ---: |
| Original main branch | 1 | 2 | 0 |
| Fix branch | 1 | 1 | 0 |

The logs made it look as if the restart had caused a second execution. Following the queue ID showed that the scheduler had logged the job at enqueue time and again during recovery. The fix checks for an existing row with that queue ID before filling in a missing entry.

This experiment counts calls. It can’t tell me how many copies reached a real recipient. If delivery takes effect just before a crash and the local success record never commits, I still need a receipt from the destination or a downstream system that deduplicates by business ID.

I also reran the incident grouping, recovery, health and retry tests on both branches. The [public lab](https://github.com/LucasGuoo/ops-console-lab/blob/main/ops_replay/demo.py) reproduces the key decisions with simulated actions. The browser uses precomputed snapshots. Python can rerun the scenarios against a temporary database. No messages were sent to actual recipients.

[Server Ops Framework](https://github.com/LucasGuoo/server-ops-framework/blob/main/README.en.md) records what is deployed on each host and how to verify and restore it. Ops Console handles events during operation and keeps the records behind each decision.
