[← Lucas](../README.en.md)　 / 　[中文](ops-console.md) · **English**

# Ops Console · The daily report is missing. Where do you look first?

The 8 a.m. report never arrived. The timer might have missed its run, or the job could have finished and lost its callback. Running it again risks producing two reports. Another alert won’t tell me how far the first attempt got.

I turned the retry and alert handling I kept rebuilding into a template for individuals and small teams. I designed the event protocol, implemented retries and notifications, and documented how to deploy and check an instance.

**Python · aiohttp · SQLite · systemd · GitHub Actions**

[Preview Ops Console Lab](https://github.com/LucasGuoo/ops-console-lab/blob/main/README.en.md) · [Download the offline replay ZIP](https://github.com/LucasGuoo/ops-console-lab/archive/refs/heads/main.zip)

Extract the ZIP, open `replay.html` and select **English**. Move a recovery signal from 08:02 to 08:04 and see whether the failure at 08:05 starts a new incident. The page uses recorded results you can reproduce with Python and a temporary SQLite database.

## The deployment model sets the boundaries

Servers have different jobs, credentials and notification targets, but they often handle failures in similar ways. I maintain one versioned core. Each instance owns its rules, permitted actions, secrets, database and logs. Rules drive the response even when no external AI assistant is connected. Replacing the core during an upgrade can leave local history intact.

![Dispatch receipts and job outcomes reach the receiver independently. SQLite holds triggers, events, retries and incidents.](figures/ops-console.en.svg)

The receiver is a modular monolith. aiohttp handles HTTP. Separate modules own rule matching, notifications, incident tracking and scheduling. SQLite removes the need to operate a separate database service on each host. The trade-off is that pending work and history depend on that host’s persistent storage. This is a single-instance design with no built-in cluster failover.

## Three kinds of evidence for one report

| Question | Evidence | What to check next |
| --- | --- | --- |
| Was it dispatched? | An optional systemd timer starts a workflow. After dispatch succeeds, the script tries to send a separate `schedule.triggered` event. | Check the workflow outcome separately. |
| Did the job succeed? | The tool reports completion or failure. The receiver records the event and the results of its actions. | The receiver may finish processing a failure report while the job is still broken. |
| Has the incident cleared? | For explicit incident groups, a recovery must match the system and group, with a suitable source timestamp. | Sending a notification or queuing a retry doesn’t establish recovery. |

There’s a deliberate asymmetry here. If dispatch succeeds but its receipt fails to arrive, the script preserves the successful dispatch result. Otherwise a scheduler might start the same workflow again simply to repair a missing receipt. The cost is that an operator may need to check the workflow history directly.

## How an event becomes an action

The native v2 endpoint validates the message structure and verifies the signature against the raw request body. The receiver normalizes the event, checks its ID and relies on a database insert constraint to catch concurrent duplicate deliveries. Rules use the source system, event type and severity, with a fallback by type. Unmatched events leave a record.

For a matched event, the engine records it first, then runs notifications, retries or callbacks in order. Each action has its own outcome. A failed notification can leave later actions free to run. A final status of `processed` describes the receiver’s progress. To diagnose the report, I still need the action results and the job’s own outcome.

I also separated a suggestion to retry from permission to do so. A sender supplies an action name and parameters. The receiver resolves the action locally. With catalog policy enabled, an unattended webhook retry requires an enabled action exposed to that channel, marked idempotent and free of approval requirements. Regenerating a report and emailing it to customers have very different costs if repeated.

## Why events and incidents have separate records

**A repeated delivery of one message should have one effect. Two separate failures of the same job are both useful evidence.** An event ID handles the first case. Grouping by system and fault domain handles the second, even when separate rules report failures and recoveries.

I replayed this sequence against a temporary database. The rows are in arrival order. Times come from the sender.

| Incoming observation | Incident state |
| --- | --- |
| Failure at 08:01, then the same event ID again | Open incident A and count the event once. |
| Another failure at 08:03 with a new ID | Add a second observation to A. |
| Recovery from 08:02 arrives late | Retain the event. A stays open. |
| Recovery also stamped 08:03 | Failure wins a tie. A stays open. |
| Recovery at 08:04, then a failure at 08:05 | Close A and open a new incident B. |

For explicit groups, SQLite commits the incident transition and event association together. Comparing source times prevents an old recovery from closing a newer failure. The design depends on credible timestamps from the sender.

## When a process restarts or a job goes quiet

**Restart.** The scheduler stores parameters, attempt count and due time before starting an in-memory timer. At startup it reloads pending jobs and schedules the remaining delay. Failed attempts can back off. Exhausted retries move to a dead-letter record for investigation.

**Silence.** Periodic checks inspect the latest trigger for each configured source, overdue callbacks and events stuck in processing. A separate heartbeat check can detect a quiet tool. The latest trigger is useful diagnostic evidence, but it can’t establish that every scheduled slot ran.

## What I verified

I reran 83 local tests covering rules, incident recovery, health checks and heartbeats. In a separate two-process experiment, process A scheduled a job four seconds ahead and exited normally. Process B restored it from the same temporary SQLite database. The mock ran once, yet two log rows showed up.

The scheduler had logged the job both at enqueue time and again on startup. I changed the recovery path to check for a record by queue ID first. Repeating the experiment gave one call, one completed row and an empty queue. The [open-source replay](https://github.com/LucasGuoo/ops-console-lab/blob/main/ops_replay/demo.py) simplifies the setup and counts calls independently of the stored attempts.

This covers a controlled restart. A crash after a remote action takes effect but before its success is recorded still calls for downstream idempotency or reconciliation.

Related tool · [Server Ops Framework](https://github.com/LucasGuoo/server-ops-framework/blob/main/README.en.md) documents what runs on each host and how to verify or restore it. Ops Console handles events as they happen.
