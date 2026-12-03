---
hideInToc: true
zoom: 0.94
---

# From a GPT Prompt to a Stream of Tokens

<figure class="text-center mt-4">
  <img src="/tools-prefill-decode.svg" alt="The decoder processes all prompt positions in parallel, then advances one generated token per step with the key–value cache." class="mx-auto max-h-62">
  <figcaption style="color:#b3b3b3ff; font-size: 11px; position: relative; top: 10px">Image source: <a href="https://d2l.ai/chapter_appendix-tools-for-deep-learning/model-serving.html">d2l.ai Fig. 39.7.1 · Prefill and autoregressive decode</a></figcaption>
</figure>

<div class="grid grid-cols-2 gap-6 mt-7">
<div class="border rounded-lg px-4 py-2">

**Prefill** processes the prompt and fills the key–value cache. Measure **time to first token**.

</div>
<div class="border rounded-lg px-4 py-2">

**Decode** reuses cached keys and values. Measure **time per output token** after the first.

</div>
</div>

<span class="refs">[d2l.ai new edition · A Fast Decoder on One GPU](https://d2l.ai/chapter_lm-inference/fast-decoder.html) · Causal attention and the cache · **See Lecture 12**</span>

<!--
Use a long pasted document versus a long requested answer to motivate measuring both delays. Prefill still respects the causal mask and yields the first next-token distribution. Each ordinary autoregressive step consumes the latest selected token, appends its keys and values at each layer and predicts the following token. The cache grows with context and dense attention still reads the available prefix. Queueing and network overhead can contribute to the first-token delay observed by the user. No hardware timings are assumed.
-->
