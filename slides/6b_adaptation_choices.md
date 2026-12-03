---
hideInToc: true
zoom: 0.97
---

# Prompt, Retrieve, or Fine-Tune?

| What the application needs | First experiment | What changes |
|---|---|---|
| Output in a specific format | Put the format and one example in the prompt | Input tokens |
| Answers from a handbook that changes | Retrieve relevant sections at inference time | Evidence in the prompt |
| A style the model misses despite good examples | Train a LoRA adapter on curated examples | Adapter weights |

<div class="mt-8">

**Choose on validation questions.** Use the same questions and scoring rule for each candidate. Keep a test set for the final estimate.

</div>

<span class="refs">[Ng &amp; Fulford · Building Systems with the ChatGPT API](https://www.deeplearning.ai/courses/chatgpt-building-system) · [d2l.ai new edition · Low-Rank Adaptation](https://d2l.ai/chapter_lm-finetuning/lora.html)</span>

<!--
Ask what has to change to incorporate a corrected sentence from the handbook. Update the source and index, then check whether the question brings that sentence into context. LoRA learns a parameter update, so evaluate its behavior on held-out examples. Techniques can be combined. If comparing two candidates, hold the questions, scoring and any unrelated settings fixed, and choose on the validation set. See Lecture 2 and See Lecture 10 for splitting data and selecting models.
-->
