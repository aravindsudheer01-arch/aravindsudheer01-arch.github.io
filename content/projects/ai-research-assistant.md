---
slug: ai-research-assistant
title: Research Desk — a simple tool-calling agent.
summary: A LangChain agent that chooses web searches, follows up when needed and writes a downloadable research report.
category: software
kind: Personal AI agent project
period: Updated November 2026
reviewed: "2026-11-30"
role: Agent workflow, provider integration & Streamlit interface
tools:
- Python
- LangChain
- Groq
- Streamlit
- DDGS
order: 20
image: assets/images/research-desk-interface.jpg
image_alt: Research Desk in Streamlit with a question about predictive maintenance for industrial robots and a generated report below.
image_caption: Actual application screenshot from a live Groq and web-search run on 30 November 2026.
featured: true
draft: false
repository: https://github.com/aravindsudheer01-arch/ai-research-agent
gallery:
- src: assets/images/research-desk-report.jpg
  alt: Generated report heading and overview explaining predictive maintenance for industrial robots.
  caption: Example AI-generated report in the app. It uses search snippets; factual claims still need checking against the linked sources.
sources:
- label: Code, setup instructions and limitations
  url: https://github.com/aravindsudheer01-arch/ai-research-agent
- label: Core LangChain agent loop
  url: https://github.com/aravindsudheer01-arch/ai-research-agent/blob/main/main.py
---

## The problem
I wanted a small research assistant that could search for evidence, decide whether a follow-up search was useful, and produce a document I could download. Keeping the agent easy to understand and explain was a priority.

## My contribution
I built a Python research agent around LangChain's model-and-tool loop and added a Streamlit interface with Markdown and PDF downloads. The original OpenAI integration now uses Groq by default, with a separate configuration module for switching to OpenAI or another compatible tool-calling provider.

## Technical approach
The user submits a question. The model chooses a query for the web-search tool, sees the returned snippets and can request another search before writing its report. LangChain coordinates these steps; Python supplies the search function, provider configuration, usage limits and document exports.

Each run allows at most four model calls and two search calls. Each search returns up to three snippets. The source list is collected from the actual tool results, rather than being accepted only from the model's final prose. The interface also applies a shared local request allowance to limit demo usage.

## Results & evidence
The screenshots show a real run asking how predictive maintenance can help industrial robots and what its limitations are. The app produced a report with an overview, findings, limitations and a conclusion, plus retrieved-source links and download buttons.

Offline tests cover follow-up tool calls, stopping limits, source collection, provider configuration, exports and Streamlit interactions. The repository includes setup instructions and placeholder configuration. These screenshots demonstrate a local run; this portfolio page does not host the Python backend.

## Limitations
The agent reads search snippets, not full webpages. It can retrieve weak sources or sponsored links and generate unsupported conclusions, so the report needs human review. A source URL appearing in the tool output does not prove every claim is supported.

Free-tier quotas and search availability can interrupt a run. PDF output supports basic text and headings, rather than every Markdown layout. This project demonstrates a small tool-calling agent, not a production research service or a trained model.
