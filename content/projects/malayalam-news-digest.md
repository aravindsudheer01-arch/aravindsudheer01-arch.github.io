---
slug: malayalam-news-digest
title: Malayalam news, translated into a readable digest.
summary: RSS discovery, article extraction, Gemini translation and Groq summaries, assembled into a bilingual HTML email.
category: software
kind: Personal AI workflow project
period: Updated November 2026
reviewed: "2026-11-30"
role: News ingestion, language processing & email delivery
tools:
- Python
- Gemini
- Groq
- RSS
- SQLite
- Gmail API
order: 30
image: assets/images/malayalam-digest-example.jpg
image_alt: Entertainment section of the news digest with a Malayalam headline, English heading, detailed English summary and Mathrubhumi source link.
image_caption: Actual HTML digest preview from 30 November 2026. The English heading sits above the Malayalam headline; the original publisher is linked beneath the summary.
featured: false
draft: false
repository: https://github.com/aravindsudheer01-arch/malayalam-news-agent
sources:
- label: Code, setup and provider configuration
  url: https://github.com/aravindsudheer01-arch/malayalam-news-agent
- label: RSS sources and article extraction rules
  url: https://github.com/aravindsudheer01-arch/malayalam-news-agent/blob/main/RSS_SOURCES.md
---

## The problem
I wanted to follow Malayalam news through an English digest that retained the original headlines and source links. Short RSS descriptions alone did not provide enough detail, so the workflow now follows the selected links and extracts article text where available.

## My contribution
I connected RSS ingestion, article extraction, Malayalam-to-English translation, summarisation, HTML rendering and Gmail delivery in a Python application. Translation uses Gemini and summarisation uses Groq, with independent provider settings. I designed a black-and-white digest with clear topic banners, English headings and Malayalam subheadings.

## Technical approach
Python gathers recent stories from Mathrubhumi, News18 Malayalam and Oneindia Malayalam across Top stories, Kerala, Politics, Entertainment, and Business & Economy. It filters and deduplicates candidates, then fetches only the selected article pages. If extraction fails, the digest labels the RSS fallback instead of presenting it as a full-article summary.

Long Malayalam articles are translated in bounded chunks, then the English text is summarised. Prompts ask the models to preserve allegations, quotes and attribution. Python builds the email and tracks sent article IDs in SQLite. This is a fixed AI workflow: the models translate and summarise; they do not choose tools or decide when to send mail.

## Results & evidence
A live preview on 30 November 2026 produced ten stories, two per topic. All ten used extracted article bodies. The screenshot shows the Entertainment section, including the original Malayalam headline and publisher link; it is an HTML preview, not a screenshot of a private inbox.

Gmail accepted a subsequent test digest. The included stories were marked sent only after successful delivery. Offline tests cover ingestion, extraction, fallback behaviour, provider responses and delivery-state ordering. Dry runs do not send email or alter delivery history.

## Limitations
Source websites, feeds and model quotas can change. Translation quality has not been systematically benchmarked; names, idioms, quotations and political attribution still need human review. Model prompts reduce errors but do not guarantee accuracy.

A crash after Gmail accepts an email but before SQLite saves the sent flags can produce a later duplicate. This remains a local portfolio workflow, with no recurring production schedule. API keys, OAuth files, email addresses, raw article caches and delivery records are excluded from the published project.
