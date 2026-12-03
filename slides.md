---
theme: seriph
addons:
  - "@twitwi/slidev-addon-ultracharger"
addonsConfig:
  ultracharger:
    inlineSvg:
      markersWorkaround: false
    disable:
      - metaFooter
      - tocFooter
background: /logo/mountain.jpg
highlighter: shiki
routerMode: hash
lineNumbers: false
duration: 80min

css: unocss
title: Deep Learning
subtitle: From BERT to Large Language Models
date: 07/12/2026
venue: HSE
author: Alexey Boldyrev
---

# <span style="font-size:28.0pt" v-html="$slidev.configs.title?.replaceAll(' ', '<br/>')"></span>
# <span style="font-size:32.0pt" v-html="$slidev.configs.subtitle?.replaceAll(' ', '<br/>')"></span>
# <span style="font-size:18.0pt" v-html="$slidev.configs.author?.replaceAll(' ', '<br/>')"></span>

<span style="font-size:18.0pt" v-html="$slidev.configs.date?.replaceAll(' ', '<br/>')"></span>

<div class="abs-tl mx-5 my-10">
  <img src="/logo/FCS_logo_full_L.svg" class="h-18">
</div>

<div class="abs-tr mx-5 my-5">
  <img src="/logo/DSBA_logo.png" class="h-28">
</div>

<style>
  :deep(footer) { padding-bottom: 3em !important; }
</style>

<!--
Cover image credits. The original mountain background is the supplied course asset, public/logo/mountain.jpg. Its original artist and publication source are unrecorded.

Institutional marks: [HSE Faculty of Computer Science](https://cs.hse.ru/en/) and [Data Science and Business Analytics](https://www.hse.ru/en/ba/data/).
-->

---
src: ./slides/0_introduction.md
---

---
src: ./slides/1_representation_problem.md
---

---
src: ./slides/2_BERT.md
---

---
src: ./slides/2b_bert_in_practice.md
---

---
src: ./slides/3_GPT.md
---

---
src: ./slides/3b_decoder_inference.md
---

---
src: ./slides/4_scaling_laws.md
---

---
src: ./slides/5_alignment_RLHF.md
---

---
src: ./slides/6_LoRA_MoE.md
---

---
src: ./slides/6b_adaptation_choices.md
---

---
src: ./slides/7_LLMs_in_practice.md
---

---
src: ./slides/7b_rag_diagnosis.md
---

---
src: ./slides/8_LLM_challenges.md
---

---
src: ./slides/0_end.md
---

---
src: ./slides/9_course_wrap_up.md
---
