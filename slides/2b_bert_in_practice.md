---
hideInToc: true
zoom: 0.96
---

# BERT in Practice: Classify a Sentence Pair

<div class="grid grid-cols-[3fr_2fr] gap-8 mt-6">
<div>

**Premise** · The library is closed on Sundays.

**Hypothesis** · The library is open on Sundays.

**Which label fits?** Entailment · Neutral · Contradiction

<div v-click class="border rounded-lg p-4 mt-4">

**Contradiction.** Feed both sentences into BERT. A classification head reads the final `[CLS]` representation and predicts one label.

</div>
</div>
<figure class="mt-1 text-center">
  <img src="/bert-two-seqs.svg" alt="BERT encodes two sequences together. The output at the classification token feeds a small MLP." class="mx-auto max-h-60">
  <figcaption style="color:#b3b3b3ff; font-size: 11px; position: relative; top: 10px">Image source: <a href="https://www.d2l.ai/chapter_natural-language-processing-applications/finetuning-bert.html#text-pair-classification-or-regression">d2l.ai Fig. 16.6.2 · Fine-tuning BERT for text pairs</a></figcaption>
</figure>
</div>

<span class="refs">Transfer learning · **See Lecture 10**</span>

<!--
Ask for the label before revealing it. Entailment follows from the premise, a contradiction conflicts with it, and neutral means the premise leaves the hypothesis unresolved. Assume we mean the same library and Sunday schedule. Point to [SEP] between the two sequences and [CLS] at the start. In the textbook's fine-tuning recipe, train the new head and update the pretrained encoder on labeled pairs, then measure accuracy on held-out pairs. This is a hand-labeled example.
-->
