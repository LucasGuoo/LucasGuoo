[← Lucas](../README.en.md)　 / 　[中文](clawer.md) · **English**

# Clawer 2.0 · Following a story when I can’t read everything

Sometimes I follow a writer just to hear what they’ll make of the next development in a story. I can subscribe to ten people like that in a few minutes. I can’t give myself ten times as many hours to read their articles and watch their videos.

The pieces of a story rarely turn up in one place. I might see an announcement first. A few days later someone runs a test. It takes longer for people who use the product every day to start talking about what went wrong.

If I have half an hour today, **which article should I finish? Which part of a long video is worth watching?** A month later, I have a different question. **Why were we so optimistic about this? What held up, and what would I reconsider?**

That’s why I started Clawer. I want a personal library I can keep coming back to. I choose the sources. Clawer follows them and prepares the articles and videos for reading. When a question takes shape, I can ask whichever AI assistant I’m using to help me trace the story through those materials.

## Would a daily pile of summaries solve it?

The earlier version of Clawer could already find updates across sources, extract articles, transcribe videos and archive the results. Working on 2.0, I ran into a harder problem. Even if I got every piece down to a few sentences, I’d still have a long list sorted by publication date. **I’d still be doing all the work of figuring out how the pieces fit together.**

Imagine I’m following the cost of coding with AI. Here’s a fictional stretch of my reading list.

| What turns up | What I want to keep |
| --- | --- |
| Monday. A model provider announces a 50% cut in input prices. | The original terms. Which price changed, and when does it take effect? |
| Tuesday. Three outlets cover the cut. | Three references, all pointing to Monday’s announcement. They add no independent confirmation. |
| Thursday. A developer posts a 40-minute test. The same task now costs more. | The task, the number of retries and the bill. I’d go back to the video to see exactly how they ran it. |
| The following week. A coding tool changes its default retry policy. | A separate development. It could affect future tests, and it gives me a reason to keep the tool version from the earlier one. |

**A lower input price and a higher bill per completed task can both be true.** Suppose the input size per attempt stays the same, but a task that used to take one try now takes three. Even at half the price, input alone costs 1.5 times as much. Next time someone says a model is cheaper, I’ll ask what they measured. The price per unit of input, or the cost of finishing a job?

That’s the kind of understanding I want to build over time. A news item tells me what changed. A long video lets me inspect the method. A comment might give me one good question to investigate. I’d keep different things from each of them.

## One publication, one event, one question worth following

I’ve split that goal into three stages. **The first is under validation. The next two describe where I want to take the product.**

1. **A publication.** Keep the source, dates and readable material for each article or video. Start with a brief summary, then open a detailed one, the original text or the transcript. A different model can work from that material later.
2. **An event.** Group the announcement and coverage of the same price cut. Distinguish the primary source, retellings and independent tests. The new retry policy deserves its own event. Both affect costs, but different things changed at different times.
3. **A continuing question.** Describe an interest in my own words, such as “What does it actually cost to finish a development task with AI?” A weekly review could follow progress, trends and disagreements across events, point to the tests behind a claim and flag sources it couldn’t check.

One rule runs through all three stages. **If a channel check failed last week, the review should show a gap in coverage.** Silence in my library tells me very little about what happened in the world.

## Why I started with a backend that can run on its own

I originally considered building my own reading app. I decided to give the material and the work in progress a home of their own first. Closing a chat should leave subscriptions running. Switching assistants should leave my reading history intact. For a quick look at recent items, I can use a Feishu table.

That decision also defines the division of work. An assistant can help me find a new source on the web. Once I choose it, Clawer handles the recurring work of checking for updates, keeping the originals and recording gaps. When I want to compare two claims, the assistant can search the library, look further afield and put together an answer.

![Subscriptions and individual links feed a shared library. Background jobs prepare articles and videos, while assistants and Feishu read the results.](figures/clawer.en.svg)

### Finding a video is only the first step

A video link may turn up immediately. Its captions may be incomplete, and transcription takes time. Tracking discovery separately from readiness lets the next check run while keeping the unfinished work visible.

- **Sources and schedules.** I can check a channel for new releases and request an older date range separately. Saving one link carries no subscription commitment.
- **Publications and paths to them.** A feed and a link I submit can lead to the same article. Once its identity is clear, I keep both paths and one copy of the material. Three outlets writing their own stories still produce three distinct publications.
- **Material and analysis.** The system extracts article text and prefers usable captions for video. When necessary, it can schedule authorized transcription. A failed summary leaves the text available for another attempt. A page that yields only an introduction stays flagged as incomplete.

This distinction drives a concrete decision in RSS collection. Suppose a feed lists ten articles and the last one won’t load. If all ten publications are recorded and there’s enough saved input to retry the last one, discovery can advance its checkpoint. If even the link to the tenth article was lost, it has to stop. The next time we check, the feed might have dropped that entry.

### Which text can the model use?

A short summary helps me decide what to read next. The system checks material for completeness first. For long documents it tracks the span of every segment to detect omissions. After summarization it checks that quotes occur in the source. I still need the surrounding passage to tell whether a sentence was a conclusion, an assumption or an exception.

A detailed summary costs more time and money. Think of the price cut. A two-paragraph announcement might be my strongest source, and I can read it in full. I’d spend more of my processing budget on the 40-minute test to draw out the setup, procedure and failure cases. **The weight I give a source and what I’d spend to process it are separate decisions.**

Suppose all I remember about the test is the word “retry.” Through MCP, an assistant can use `search_items` to find a matching excerpt, `get_item` to inspect its origin, material status and applicable summaries, and `read_text` to read the surrounding text. Those queries work on saved material without triggering a paid model call.

### Where does the system pick up after an interruption?

I keep collection, material processing, model calls and queries in separate Python modules within one application. They share PostgreSQL. That keeps the system manageable for one developer and lets me save the origin of an article and schedule text extraction in a single transaction. Even if the process stops immediately after commit, the next step is on record.

A local transaction can’t tell me what happened to a request already sent to an external model. Retrying after a lost receipt could mean paying twice. I’d rather leave that work pending until I can reconcile it. **Some jobs can resume straight away. Others need an answer about the previous attempt first.**

## Current status and a hands-on example

As of December 28, 2026, the system I designed and built includes subscriptions, individual submissions, article extraction, video captions and transcription, short and selective detailed summaries, assistant search and Feishu delivery. I’ve rehearsed historical migration and recovery in isolation. Coverage over time, sustained operation and the production switch still need verification. Processing one URL says little about coverage of an entire platform.

One test illustrates why these distinctions matter. After a stored summary was altered, search could still find the source text. The invalid summary had to disappear from results and could no longer trigger a paid detailed summary. A completed job tells me very little about whether its output is usable today.

<details>
<summary>Three earlier offline experiments</summary>

- Repeating “中文句子。” 1,300 times produced 6,500 characters. The four spans of 2,000, 2,000, 2,000 and 500 characters reassembled to match the input exactly.
- With the same fixture, 3,200 sentences fit into eight segments. At 3,201 the policy in that test blocked processing and kept the full text.
- A simulated edit changed a Chinese book club notice from Wednesday to Friday. Both titles were 21 UTF-8 bytes long. Comparing the fields on readback caught the change.

These local tests used no paid model calls or live Feishu writes.

</details>

[Explore the standalone lab](https://github.com/LucasGuoo/clawer-evidence-lab/blob/main/README.en.md) · [Download the bilingual offline demo](https://github.com/LucasGuoo/clawer-evidence-lab/releases/latest/download/clawer-evidence.html)

The lab uses fictional data. Check a quote in context, look for gaps in a segmented document and see whether the text you read back is what you sent. The full service and my personal library remain private.

The question I want to judge Clawer by is simple. **When I come back a month later, can I explain why I changed my mind and point to the material that changed it?**
