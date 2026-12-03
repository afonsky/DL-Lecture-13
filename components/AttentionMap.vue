<script setup lang="ts">
import { computed, ref } from 'vue'

const tokens = ['BOS', 'Cats', 'sleep', 'PAD']
const scores = [
  [1.4, 0.5, 0.2, 2.0],
  [0.2, 1.0, 2.3, 2.0],
  [0.3, 1.8, 0.7, 2.0],
]

const causal = ref(false)
const showPadding = ref(false)
const selected = ref(1)

const queries = tokens.slice(0, -1)
const keys = computed(() => showPadding.value ? tokens : queries)

function isAllowed(query: number, key: number) {
  return key < queries.length && (!causal.value || key <= query)
}

const weights = computed(() => scores.map((row, query) => {
  const masked = keys.value.map((_, key) => isAllowed(query, key) ? row[key] : -Infinity)
  const max = Math.max(...masked)
  const exponentials = masked.map(score => Math.exp(score - max))
  const total = exponentials.reduce((sum, value) => sum + value, 0)
  return exponentials.map(value => value / total)
}))

const availableKeys = computed(() =>
  keys.value.filter((_, key) => isAllowed(selected.value, key)))
</script>

<template>
  <figure class="attention-demo" @keydown.stop>
    <div class="controls">
      <div class="mode" role="group" aria-label="Attention pattern">
        <button type="button" :aria-pressed="!causal" @click.stop="causal = false">Bidirectional</button>
        <button type="button" :aria-pressed="causal" @click.stop="causal = true">Causal</button>
      </div>
      <button type="button" :aria-pressed="showPadding" @click.stop="showPadding = !showPadding">
        {{ showPadding ? 'Hide PAD key' : 'Show PAD key' }}
      </button>
    </div>

    <div class="demo-body">
      <table aria-label="Attention weights by query and key">
        <thead>
          <tr>
            <th scope="col">Query ↓ / Key →</th>
            <th v-for="key in keys" :key="key" scope="col">{{ key }}</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(query, row) in queries" :key="query" :class="{ selected: selected === row }">
            <th scope="row">
              <button type="button" :aria-pressed="selected === row" @click.stop="selected = row">
                {{ query }}
              </button>
            </th>
            <td
              v-for="(weight, col) in weights[row]"
              :key="keys[col]"
              :class="{ masked: !isAllowed(row, col) }"
              :style="{ '--weight': weight }"
              :aria-label="isAllowed(row, col) ? undefined : 'Masked, zero weight'"
            >
              {{ weight.toFixed(2) }}
            </td>
          </tr>
        </tbody>
      </table>

      <div class="reading" aria-live="polite">
        <strong>{{ queries[selected] }} can read</strong>
        <div class="key-list">{{ availableKeys.join(' · ') }}</div>
        <p>The mask blocks keys before softmax. The remaining weights in each row sum to 1.</p>
        <p v-if="showPadding" class="padding-note">PAD is excluded in both modes.</p>
      </div>
    </div>

    <figcaption style="color:#b3b3b3ff; font-size: 11px; position: relative; top: 10px">
      Image source: prepared for this lecture with toy scores, based on
      <a href="https://d2l.ai/chapter_attention/attention-scoring.html">d2l.ai, Masked Softmax</a>
    </figcaption>
  </figure>
</template>

<style scoped>
.attention-demo {
  margin-top: 1.4rem;
  margin-bottom: 1.4rem;
}

.controls,
.mode {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.controls {
  gap: 1.25rem;
  margin-bottom: 1.2rem;
}

.attention-demo button {
  padding: 0.25rem 0.65rem;
  border: 1px solid #9a9eaa;
  border-radius: 5px;
  font-size: 0.9rem;
}

.attention-demo button[aria-pressed='true'] {
  border-color: #3b5194;
  color: white;
  background: #3b5194;
}

.attention-demo button:focus-visible {
  outline: 2px solid #c67935;
  outline-offset: 2px;
}

.demo-body {
  display: grid;
  grid-template-columns: 1.65fr 1fr;
  gap: 2rem;
  align-items: start;
}

.attention-demo table {
  margin: 0;
  font-size: 1rem;
  font-variant-numeric: tabular-nums;
}

.attention-demo td {
  min-width: 68px;
  text-align: center;
  color: #171a27;
  background: rgba(78, 111, 206, calc(0.10 + 0.52 * var(--weight)));
}

:global(.dark) .attention-demo td {
  color: white;
}

.attention-demo th {
  padding: 0.42rem 0.55rem;
  white-space: nowrap;
}

.attention-demo td.masked {
  color: #555a67;
  background: repeating-linear-gradient(135deg, #f2f3f5 0 5px, #e5e7ec 5px 7px);
}

.selected > * {
  box-shadow: inset 0 -2px #435ea6;
}

.reading {
  border-left: 3px solid #7389c9;
  padding-left: 1rem;
  font-size: 1.05rem;
  min-height: 165px;
}

.key-list {
  margin-top: 0.3rem;
  font-weight: 600;
}

.reading p {
  margin: 0.65rem 0 0;
}

.padding-note {
  font-size: 0.9rem;
}
</style>
