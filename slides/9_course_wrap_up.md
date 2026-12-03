---
hideInToc: true
zoom: 0.9
---

# Watch and Read

<div class="lecture-resources">

| Instructor | Resource | Use it for |
|---|---|---|
| Andrew Ng &amp; Isa Fulford | [Building Systems with the ChatGPT API](https://www.deeplearning.ai/courses/chatgpt-building-system) | LLM workflows and evaluation |
| Yaser Abu-Mostafa | [Learning From Data · Lecture 13](https://work.caltech.edu/lectures.html) | Validation and leakage |
| Yann LeCun | [A Path Towards Autonomous Machine Intelligence](https://openreview.net/pdf?id=BZ5a1r-kVsf) | Predictive world models |
| Yoshua Bengio et al. | [A Neural Probabilistic Language Model](https://www.jmlr.org/papers/v3/bengio03a.html) | Learned word representations |
| Andrej Karpathy | [Let’s Build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY) | Training a small decoder |
| Sebastian Raschka | [Build a Large Language Model (From Scratch)](https://github.com/rasbt/LLMs-from-scratch) | PyTorch code for pretraining and adaptation |
| Josh Starmer | [StatQuest · Decoder-Only Transformers](https://www.youtube.com/watch?v=bQ5BoolX9Ag) | A visual walkthrough of generation |

</div>

<span class="refs">d2l.ai first edition · [NLP Pretraining](https://www.d2l.ai/chapter_natural-language-processing-pretraining/index.html) · [NLP Applications](https://www.d2l.ai/chapter_natural-language-processing-applications/index.html) · [Language Models in the new edition (work in progress)](https://d2l.ai/chapter_language-models/index.html)</span>

<style>
.lecture-resources {
  font-size: 0.88em;
}
.lecture-resources th,
.lecture-resources td {
  padding: 0.4rem 0.55rem;
  line-height: 1.25;
}
</style>

<!--
Self-study. For a first implementation, start with Starmer and run Karpathy's small decoder. Raschka takes the same ideas through pretraining and task adaptation. Use Abu-Mostafa when designing a comparison of prompts or checkpoints.
-->

---
hideInToc: true
zoom: 0.92
---

# Course Recap: How Models Learn

<div class="grid grid-cols-2 gap-5 mt-5">
<div class="border rounded-lg p-4">

### Models, data, and generalization

Tensors, parameters, training and prediction.<br>
<small>See Lecture 1</small>

</div>
<div class="border rounded-lg p-4">

### Choose the target and loss

Linear regression, softmax classification, cross-entropy, regularization and distribution shift.<br>
<small>See Lecture 2</small>

</div>
<div class="border rounded-lg p-4">

### Compute gradients

MLPs, nonlinearities, backpropagation, initialization and dropout.<br>
<small>See Lecture 3</small>

</div>
<div class="border rounded-lg p-4">

### Update and validate

Minibatch SGD, momentum, Adam and learning-rate schedules.<br>
<small>See Lecture 8</small>

</div>
</div>

<!--
Connect token cross-entropy to classification: the vocabulary supplies the classes. The Transformer is still trained by the same forward pass, loss, backward pass and optimizer update. A held-out evaluation asks whether the learned rule transfers to new examples.
-->

---
hideInToc: true
zoom: 0.9
---

# Course Recap: How Architectures Use Structure

<div class="grid grid-cols-2 gap-5 mt-5">
<div class="border rounded-lg p-4">

### Images

Convolution and pooling → modern CNNs, normalization and residual blocks → detection, segmentation and transfer learning.<br>
<small>See Lecture 4 · See Lecture 5<br>See Lecture 9 · See Lecture 10</small>

</div>
<div class="border rounded-lg p-4">

### Sequences

Language models and RNNs → LSTM/GRU and encoder–decoder models → attention and Transformers.<br>
<small>See Lecture 6 · See Lecture 7 · See Lecture 12</small>

</div>
<div class="border rounded-lg p-4">

### Generation

GANs, VAEs, flows and diffusion learn to generate samples through different objectives.<br>
<small>See Lecture 11</small>

</div>
<div class="border rounded-lg p-4">

### Pretrained language models

BERT fills masks. GPT predicts the next token. Adapt the checkpoint or change its context, then evaluate the task.<br>
<small>See Lecture 13</small>

</div>
</div>

<!--
Close with the comparison between detection, diffusion and language modeling. In each case ask what the model sees, what it predicts, where the target comes from and what a good held-out result looks like. Give students a moment to connect one earlier technique to an LLM design choice before moving to the separate quiz.
-->
