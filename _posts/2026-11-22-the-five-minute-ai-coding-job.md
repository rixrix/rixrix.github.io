---
title: 'The Five-Minute AI Coding Job'
date: 2026-11-22 13:25:41 +1300
show_time: true
category: Field notes
tags: ['ai', 'ibm', 'afx', 'opensource', 'technical-debt']
description: ''
source_issue: 9
---

I came across [IBM Technology’s video on AI technical debt](https://www.youtube.com/watch?v=DgXV8QSlI4U). It had around 100,000 views when I checked. For something I’m seeing more of as teams lean into AI-assisted coding, it gets a lot less attention than the latest model release.

I tried GPT-6.2 Astra on a website redesign. I wrote a short plan with what I wanted, what to keep, and a few references. I skipped AgenticFlowX because I thought it’d be a five-minute job. It took several rounds to get what I’d asked for.

On a small site, I could spot what was off. In a large codebase, it’s easier to miss a change that looks fine in the diff but quietly breaks an assumption elsewhere. That’s the kind of debt I’m worried about. The model moves on. Your team still has to maintain the code.

I put this same video on the [AgenticFlowX site](https://agenticflowx.github.io/) because it helps explain why I built AFX. AI-assisted coding can save time, but the technical debt it leaves behind is real. I’ve seen it firsthand.

<img width="829" height="537" alt="image" src="https://github.com/user-attachments/assets/bc595c7a-a45c-4e4e-b5bb-579b288b1047" />
