---
type: Repository guide
title: dataweaver wiki instructions
description: Scope and priorities for this repository's code wiki, read by engineers and coding agents before they change the code.
tags: [documentation, repository, code-wiki]
---

A code wiki for the `dataweaver` repository. Write for an engineer or coding agent who has never seen it and is about to change it.

Prioritize:
- A quickstart that says what this repository is for, routes to the right page by task, and says how to run it.
- The main flow end to end. For a website: how content gets from the CMS to a rendered page. For a tool: what triggers it, what it reads and what it changes.
- For a website, the modules or blocks an editor can use, how one is built, and how to add another.
- Environments, builds and deploys, from the workflow and config files only.
- What is easy to break, and which checks or tests would catch it.

Rules:
- Ground every statement in source. Where the README and the code disagree, follow the code and say so.
- Say plainly when something is not in the repository. Do not guess at hosting, traffic or client plans.
- Name environment variables; never write their values. No credentials, licence keys, personal data, prices or contract terms.
- Plain, short sentences. As many pages as the work needs and no more. Do not pad. Check every fact in the source.
