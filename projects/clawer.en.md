[← Lucas](../README.en.md)　 / 　[中文](clawer.md) · **English**

# Clawer 2.0 · From an AI summary back to its source

I often remember a conclusion long after I’ve forgotten who wrote it or when. Saving every article helps, but when I ask an assistant “Which sources mentioned this last month?” I also want to know what it searched, how much of each article it saw and which version it quoted.

I planned, designed, built and tested Clawer 2.0, including its standalone MCP service for AI assistants. Here’s how an article becomes a record I can check later.

**Python · PostgreSQL · RSS · MCP · Feishu Base**

[Download the offline demo](https://github.com/LucasGuoo/clawer-evidence-lab/releases/latest/download/clawer-evidence.html) · [Explore the Clawer Evidence Lab source](https://github.com/LucasGuoo/clawer-evidence-lab/blob/main/README.en.md)

Can you still catch the last bus at 23:30 tonight? The summary says yes, and its quote appears in the original. Open the demo, choose English and read the lines around the highlight. The later departure is still awaiting approval.

## Why the library sits at the center

Feeds should keep updating when I close the assistant. If today’s collection stalls, I still want to search yesterday’s articles. A scheduler and background worker handle intake. A separate MCP service handles queries. They share the same application modules and PostgreSQL database. Feishu is an optional reading view.

![Feeds and individual URLs enter PostgreSQL. Processing reads verified text and returns results. MCP and Feishu consume the library independently.](figures/clawer.en.svg)

For a personal system, a modular monolith gives me a useful transaction boundary. When I save an article’s origin, I can also record the work needed to fetch its text. If the process exits immediately after commit, the next step is still on record. The trade-off is that modules share a database, so each stage needs a clear owner for state changes.

## Three decisions at intake

| Question | Design | Why it matters |
| --- | --- | --- |
| What should run, and when? | A source identifies a feed. A plan defines scope, cadence and pause state. A single URL can enter the queue independently. | Saving one article shouldn’t start a permanent subscription. |
| Have I seen this publication before? | Store the publication separately from its discovery paths. Prefer a verified platform ID or an exact locator within its scope. | Multiple paths can lead to one item. Matching titles alone can’t establish identity. Conflicts remain visible. |
| Where can the next run safely start? | Save a snapshot of the feed, a manifest and a receipt for each observation. | After an interruption the feed may have changed. The saved input makes recovery possible. |

**When is it safe to advance a checkpoint?** Suppose nine of ten observed items are already saved. The tenth still needs its article text. Discovery can finish if the manifest is complete, every observation has a receipt and the last input is durable and replayable. If that input is missing, the nine completed items stay saved and the checkpoint waits. This accounts for the observed response, with no guarantee about articles that had already dropped out of the feed.

## Which text can the model use?

A successful HTTP response might contain only a teaser. The material stage checks the address, page structure, extraction evidence and known gaps. It distinguishes complete, incomplete and uncertain material. The latter two retain diagnostic evidence without displacing verified text or qualifying for a formal summary.

Clawer tracks a fingerprint of the material and the processing rules. Short articles take one step. For longer ones, the planner favors headings, blocks and sentence boundaries, keeping start and end offsets. It combines the segment results in order. Each key point must include a quote found in the source. That proves the passage exists. Readers still need the surrounding text to judge the interpretation.

Paid requests have their own failure mode. The system records a call and reserves budget before sending it, then leaves the database transaction before making the network request. If the outcome is uncertain, it blocks a second submission of that step. This trades some waiting time for protection against duplicate charges.

Automated topic classification has a separate authorization and expiry. Enabling summaries doesn’t automatically allocate spending to classification. A query can narrow results by source, topic and time while checking that the classification still applies.

## How an assistant follows the evidence

Suppose I remember only the phrase “night bus.” Three read-only tools form the default path.

1. **`search_items`** looks in titles, article text and applicable summaries. It returns matched fields and snippets, using literal fragments for Chinese and word-based search with stemming for English.
2. **`get_item`** shows origins, material completeness and which summary still applies. A change to the selected material or processing rules can invalidate an old result.
3. **`read_text`** pages through the source by character offset. Reading the article doesn’t launch collection or incur a new model call.

Feishu introduces a separate consistency problem. A remote edit can conflict with a pending update. The writer checks the last confirmed version before overwriting a row, then reads the fields back. An uncertain delivery stays unresolved until a read-only check finds one exact match.

## What I checked locally

I built a separate [bilingual demo](https://github.com/LucasGuoo/clawer-evidence-lab/blob/main/README.en.md) for three checks. Under Coverage, two documents each occupy 48,000 bytes. Only one fits in eight parts because a three-byte character cannot fit into the two bytes left at a cut. A third example shows how moving a sentence boundary can preserve a document that would otherwise be rejected. The demo runs locally in the browser on fictional data.

I ran the following experiments in Clawer itself.

| Experiment | Observed result |
| --- | --- |
| Repeat “中文句子。” 1,300 times | The 6,500 characters split into 2,000, 2,000, 2,000 and 500. Reassembling the spans reproduced the input exactly. |
| Increase the same fixture from 3,200 sentences to 3,201 | The first fit eight segments. The second was explicitly blocked by the current segmentation policy, with no silent truncation. |
| Change a fictional book club notice from Wednesday to Friday in Chinese | Both titles took 21 UTF-8 bytes. A field comparison detected the edit. |

I reran 14 local tests covering search, segmentation, delivery size and readback. The segment limit applies to this fixture and policy. These tests didn’t call a paid model or write to a live Feishu table. Cross-source event linking and periodic analysis remain future work.
