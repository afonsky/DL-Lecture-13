---
hideInToc: true
zoom: 0.94
---

# Debug a Wrong RAG Answer

**Question** · When does the library close on Friday?

<div class="grid grid-cols-2 gap-6 mt-5">
<div class="border rounded-lg p-4">

### Case A

**Passage shown to the model**<br>
“Saturday closing time is 18:00.”

**Generated answer** · 18:00

<p v-click="1" class="mt-3"><strong>Inspect retrieval.</strong> The Friday evidence never reached the prompt.</p>

</div>
<div class="border rounded-lg p-4">

### Case B

**Passage shown to the model**<br>
“Friday closing time is 20:00.”

**Generated answer** · 18:00

<p v-click="1" class="mt-3"><strong>Inspect generation.</strong> The answer conflicts with the supplied evidence.</p>

</div>
</div>

<p v-click="1" class="mt-5">Check <strong>evidence in the prompt</strong> and <strong>answer support</strong> separately.</p>

<span class="refs">[d2l.ai new edition · Failures and Fixes in Retrieval-Augmented Generation](https://d2l.ai/chapter_lm-encoders/rag-failures.html)</span>

<!--
Ask students which stage they would inspect first in each case, then reveal both diagnoses. Assume the current Friday hours are in the corpus. If the evidence is missing from the prompt, inspect chunking, search, ranking and context truncation. If it is present, inspect whether the generator follows it. On a labeled validation set, track whether the final prompt contains a supporting passage and score answer correctness and support. Add unanswerable examples and test whether the system abstains when evidence is missing. Both cases are constructed, with no model call or accuracy measurement.
-->
