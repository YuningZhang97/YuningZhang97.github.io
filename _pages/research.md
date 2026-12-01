---
permalink: /research/
title: "Research"
author_profile: true
---

AI companies publish guides that teach users how to write prompts, and they revise these guides as their models change. Advice recommended one year can be withdrawn the next. In 2024, for example, Anthropic's guide told users to write the opening words of Claude's answer themselves. By 2026 the same guide said this was no longer supported.

My current study traces how OpenAI, Anthropic and Google revised their guides from 2022 to 2026. I collected archived versions of each guide and followed 797 recommendations across these versions. I sorted each recommendation into one of two kinds. General communication is information that any capable partner would need, such as the purpose of a task. Machine-specific accommodation is advice that a human colleague would not need, such as telling the model to "think step-by-step."

Machine-specific accommodation was always a minority of the advice, and its share fell at all three companies (Figure 1). At OpenAI, for example, it fell from 24% in late 2024 to 3% in late 2026. More than half of the withdrawn machine-specific advice was explicitly retracted. Overall, the guides moved toward the kind of clear instructions one would give a capable colleague, but every guide still contains some advice written only for machines.

<figure class="research-fig">
  <img src="/images/research-fig1.png" alt="Line chart of the share of machine-specific accommodation in the general prompting guides of OpenAI, Anthropic and Google, 2022 to 2026">
  <figcaption><em>Figure 1.</em> Share of machine-specific accommodation in each company's general prompting guide, by half-year, 2022H2–2026H2.</figcaption>
</figure>

These changes raise questions about the people who rely on the guides. Do users notice when advice is withdrawn, and who keeps using advice that no longer applies? Next, I plan to follow users across model updates to answer these questions.

[Code and data](https://github.com/YuningZhang97/prompting-guides-accommodation)
