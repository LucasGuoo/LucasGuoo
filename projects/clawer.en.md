[← Lucas](../README.en.md)　 / 　[中文](clawer.md) · **English**

# Clawer 2.0 · What did I miss while I was away?

I’ll often follow a developer on the strength of a single, careful review. A few months and several releases later, I want to know whether they still stand by it. Did the problem they ran into ever get fixed?

By then I may have forgotten the title of the video, even which platform it was on. Sometimes it takes a second reviewer reaching the opposite conclusion for me to realize which sentence in the first review I should have paid attention to.

I built **Clawer** to keep a history of the writers, channels and sites I choose to follow. If I have half an hour today, I want help deciding what to read in full. If I come back a month later, I want to find the original passage and check the conditions under which a claim held.

**I designed and built this personal information service independently.** The backend collects material, prepares it for reading and makes it searchable. Connecting publications to events and writing weekly reviews around questions I follow are the next two stages.

[Architecture](#keeping-the-library-independent) · [Failure tests](#what-exactly-succeeded) · [Three offline experiments](https://github.com/LucasGuoo/clawer-evidence-lab/blob/main/README.en.md)

## Why a second version?

The first version could find updates, extract articles and transcribe videos. Even with a short summary of each piece, I still had to spend part of the weekend fitting the week’s reading together.

Take a fictional example. I’m trying to work out how much it costs to ship a feature with an AI coding tool.

| When | What turns up | What I’ll need later |
| --- | --- | --- |
| Monday | A model provider halves the price of input tokens. | Which part of the bill changed, and when? |
| Tuesday | Three publications report the cut. | All three cite Monday’s announcement. That gives me one independent source for the price. |
| Thursday | A developer runs the same task and pays more. | How much input went into each attempt? What failed? What counted as done? |
| The following week | The coding tool changes its default retry policy. | Which version did the developer test? Can I compare the next result directly? |

Suppose each attempt uses the same amount of input. The task used to take one attempt. Now it takes three in total. At half the unit price, **the input alone costs 1.5 times as much**. I’d still need output charges and other costs to work out the full bill.

Now I know which part of Thursday’s video I want to watch. What happened immediately after the first attempt failed? For the three news stories, I’m happy just to keep the sources handy.

That example explains the three stages of the product.

1. **Keep each publication.** If a feed delivers an article and I submit the link myself, Clawer can keep both paths to the same publication and reuse the text. Separate reports from different publishers keep their own records.
2. **Identify the event.** The announcement, coverage and a direct test could all shed light on the same price cut. The change to the retry policy deserves a separate event, even though it also affects cost. This part is still in design.
3. **Follow a question.** I’d like to follow “What does it cost to finish a development task?” A useful weekly review would tell me which tests are new, where different accounting methods explain a disagreement, and which sources went unchecked. Automated reviews of that kind are still on the roadmap.

## Keeping the library independent

I considered building a dedicated reading app. I decided to start 2.0 with a backend that could run on its own. Closing a chat window should leave my subscriptions running. Switching AI assistants should leave my articles and transcripts within reach.

An assistant can help me search the web for new sources. Once I choose one, Clawer handles scheduled checks, stores the material and records gaps. I can also save a single link without subscribing. A synced Feishu table gives me a way to browse updates. When I have a question, the assistant can go back to the library.

<img src="figures/clawer.en.svg" width="820" alt="Subscriptions and individual links feed the same backend. Article text, captions, transcripts and processing results live in PostgreSQL. Assistants and Feishu use the saved material.">

Three distinctions shape the design.

- **A source and a schedule.** I can check a channel for new releases and separately ask for the previous three months of videos. Finishing the historical run says nothing about whether tomorrow’s check is scheduled.
- **Finding a video and being able to read it.** A listing may arrive with only half the captions. Clawer can record the source and keep checking for updates. Transcription can follow if permission and budget allow.
- **The value of a source and the cost of processing it.** A two-paragraph announcement might be my best evidence. I can read it myself. I’d spend more of my processing budget on a detailed summary of a 40-minute test, especially the setup and the failures. If summarization fails, the complete text is still available.

### Which text can the model use?

Suppose all I remember is the word “retry.” Through MCP, an assistant can use `search_items` to find a matching passage, `get_item` to check its origin, material status and applicable summaries, then `read_text` to read the surrounding paragraphs. Those three queries use saved material without triggering a paid analysis.

A transcript might say **“Suppose it took three attempts.”** A summary could drop the first word and turn a hypothetical into a reported result. The system can check for gaps in a long text and verify that a quote occurs in the source. I still need to see the surrounding passage.

## What exactly succeeded?

Collection, text processing, model calls and queries live in separate Python modules in one application. They share PostgreSQL. That keeps the system manageable for one developer. It also lets me record where an article came from and schedule text extraction in the same transaction. If the process exits just after the commit, the next step is already on record.

Two failure cases show why I need to know more than whether a job finished.

### Two records recovered, one gap still open

In an isolated test, an earlier attempt to collect historical material had failed. The database held enough information to process two entries locally. A third gap had too little evidence to recover.

With authorization, Clawer opened a separate recovery batch. Both entries made it into the library. The original failure stayed on record, and the checkpoint did not advance past the gap. **Recovery succeeded. Historical coverage remained unverified.** The test made no fresh request to the source.

Imagine that the developer published a correction during that gap. A useful answer would be “I found no correction in the saved material. Coverage for that period is incomplete.” That gives me a reason to check the channel myself.

### Three interruptions, three different decisions

A database transaction can settle a local write. It can’t tell me whether a model provider charged for a request or whether Feishu received an update. These tests use simulated external services.

1. **The model replied, but the summary commit failed.** Clawer had already saved the response separately. Recovery used it to finish the local write. The model was called once in total.
2. **The request went out and the outcome was unknown.** Clawer kept the budget reservation open while the job waited for reconciliation. Submitting the link again and granting more budget caused no second call.
3. **Feishu accepted the write, but its acknowledgement was lost.** Clawer read the record back and compared its contents before marking the job complete. The simulated destination received one write, and its summary matched the local copy.

It’s easy to get the budget case wrong. Granting a job more money says I’m willing to spend more. It tells me nothing about whether I’ve already been charged for the last call.

## Where the project stands

As of December 28, 2026, the main branch includes subscriptions, individual submissions, article extraction, video captions and transcription, short and selective detailed summaries, assistant search and Feishu delivery. Historical migration, recovery and cutover have been rehearsed in isolation. Sustained source coverage, capacity on the target machine and the production switch still need verification.

The service and my personal library remain private. I’ve put [three standalone experiments](https://github.com/LucasGuoo/clawer-evidence-lab/blob/main/README.en.md) in a public repository. [Download the bilingual demo](https://github.com/LucasGuoo/clawer-evidence-lab/releases/latest/download/clawer-evidence.html) and open it in a browser. It uses fictional material and requires no account.

Try the last bus example first. The meeting notes really do say “23:30.” A summary says you can catch the bus at that time tonight. **Would you plan your trip around it?** Then try splitting a long document and reading back a delivery to see what two equal byte counts can hide.

The question I want Clawer to help me answer a month from now is a personal one. What changed my mind, and can I still find the material that did it?
