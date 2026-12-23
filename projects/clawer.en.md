[← Lucas](../README.en.md)　 / 　[中文](clawer.md) · **English**

# Clawer 2.0 · Finding an article again

I often remember what an article said long after I’ve forgotten where I read it. I wanted to ask an assistant for the original, even when all I could recall was the topic.

## From a feed to a source

```mermaid
flowchart TD
    A[Scheduled feed check] --> B[Save text and source]
    B --> C[Summarize and tag]
    B --> D[(Personal library)]
    C --> D
    D --> E[Retrieve originals via MCP]
    D --> F[Optional Feishu sync]
```

I planned, designed, built and tested Clawer. A background worker handles collection. A separate MCP service can search yesterday’s articles while today’s feeds are still being processed. I care most about being able to follow a summary back to its source.

## A change that a length check misses

When an article goes to an external table, how do I know it arrived intact? I used a fictional book club notice to try three cases.

| Sent | Read back | Result |
| --- | --- | --- |
| 读书会定在周三 | 读书会定在周三 | Match |
| 读书会定在周三 | 读书会定在周五 | Title changed |
| 读书会定在周三 | Title field absent | Cannot verify |

The meeting moved from Wednesday to Friday. Both titles still have seven characters and occupy 21 bytes in UTF-8. Comparing individual fields catches the change. The report can flag the field without repeating the original text.

This offline test used the project’s comparison logic and simulated table data. It didn’t contact Feishu or assess the quality of AI summaries.
