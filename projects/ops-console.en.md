[← Lucas](../README.en.md)　 / 　[中文](ops-console.md) · **English**

# Ops Console · What happens to a retry during a restart?

A daily report fails. The scheduler will try again in a few seconds, but the service restarts in the meantime. Once its in-memory timer is gone, what remembers the report?

I designed a shared event protocol and pulled retry and alert handling into a reusable core. Each server keeps its own rules. SQLite stores the pending work and its due time so the scheduler can rebuild timers at startup.

## One job, two processes

Two processes opened the same temporary database in sequence. The first scheduled a job four seconds ahead and shut down normally. The second restored the job and waited for it to run.

| Observation | Pending | Mock calls so far |
| --- | ---: | ---: |
| Process A exits after saving the job | 1 | 0 |
| Process B restores the same job | 1 | 0 |
| The timer fires and the job completes | 0 | 1 |

I counted calls directly. A single execution can produce several log entries, so counting lines can give a misleading answer.

This was a controlled restart using a local mock. No notification was sent. A sudden power loss or concurrent workers would require separate tests.

My other operations tool, [Server Ops Framework](https://github.com/LucasGuoo/server-ops-framework/blob/main/README.en.md), documents what runs on a host and how to verify and restore it.
