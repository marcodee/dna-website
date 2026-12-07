---
title: "Mapping how student support work really gets done"
summary: "Mapped 100+ processes across 15 non-teaching functions of a Melbourne higher education provider, and built an AI-assisted workflow that classified 1,365 workshop insights by root cause."
organisation: Melbourne higher education provider (consulting client)
role: Consultant, Dorey & Associates
years: 2025
services: [Process mapping, Workshop design, AI-assisted analysis]
order: 3
---

A Melbourne higher education provider asked me to map how its student support and administration work actually got done, across all 15 of its non-teaching functions. The aim was to find where processes were slow, duplicated or fragile, and which were worth improving or automating.

I designed the method and the script for 20 cross-functional workshops. The script had to draw out the right level of detail: enough to map each process properly, and enough of the frustrations around it to get at causes. Two internal staff facilitated, and I sat in to clarify and dig deeper wherever an answer stayed vague. We reviewed each session's material the next day, and one of the internal team drafted narratives of the themes. I led the mapping itself, more than 100 processes in Nintex Process Manager, and the synthesis of what people said in the room with the SOPs and other documentation.

Volume was the real obstacle. Twenty workshops produce a great deal of transcript and note material, and the internal team had been reading it all by hand. I built an AI-assisted workflow in Python that broke every input into individual process insights, 1,365 of them, and rolled them up into eight root-cause categories I adapted from Lean for education administration. The process maps were then tagged to match.

Getting the classification right took several attempts, refined workshop by workshop as the material came in. My first approach used keyword rules, and when I ran them over all 1,365 insights, 694 came back unclassified because they were written in the institution's own jargon. I built a glossary of that jargon, used an LLM to summarise the strategy and project documents that gave the workshops their context, and tested embedding-based and LLM approaches. The final run used GPT-4 and classified every insight in about 50 minutes.

The split was clear. Technology accounted for 35% of root causes, process for 29% and people for 15%, with policy, data, management, measurement and environment making up the rest. Three themes ran through the findings: shadow IT risk, knowledge held in silos, and low data maturity. I wrote the optimisation and knowledge management sections of the final report, including a MoSCoW-prioritised roadmap presented to the executive director, and the work identified candidates for robotic process automation.

<!-- MARC TO ADD: what you would do differently, or what you took into later work. -->
