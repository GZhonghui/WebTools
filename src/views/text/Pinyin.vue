<script setup>
import { ref } from 'vue'
import { setTitle } from '../../common.js'

setTitle('汉字转拼音')

const text = ref('')
const separator = ref('-')
const result = ref('')
const loading = ref(false)
const errorMessage = ref('')
// 输入变化后，正在进行的转换作废，避免旧结果覆盖新输入。
let runId = 0

// 汉字与汉字、汉字与字母数字之间放分隔符；标点、空白和换行原样保留。
function joinPinyin(items, sep) {
  let output = ''
  let prevZh = false
  let prevWord = false
  for (const item of items) {
    const word = item.isZh || /^[\p{L}\p{N}]/u.test(item.origin)
    if (word && prevWord && (item.isZh || prevZh)) output += sep
    output += item.isZh ? item.pinyin : item.origin
    prevZh = item.isZh
    prevWord = word
  }
  return output
}

function reset() {
  runId++
  loading.value = false
  result.value = ''
  errorMessage.value = ''
}

async function convert() {
  reset()
  const id = runId
  loading.value = true
  try {
    // 拼音词典较大，进入转换时再加载。
    const { pinyin } = await import('pinyin-pro')
    if (id !== runId) return
    // 不带声调，ü 写作 v（如 nv、lve）。
    const items = pinyin(text.value, { type: 'all', toneType: 'none', v: true })
    result.value = joinPinyin(items, separator.value)
  } catch {
    if (id === runId) errorMessage.value = '拼音词典加载失败，请检查网络后重试。'
  } finally {
    if (id === runId) loading.value = false
  }
}
</script>

<template>
  <h2 class="tool_title">汉字转拼音</h2>
  <label for="pinyin-text">输入或粘贴文本</label>
  <textarea
    id="pinyin-text" v-model="text" class="stranded-textarea" rows="8" cols="72"
    spellcheck="false" @input="reset"
  ></textarea>
  <p>
    <label for="pinyin-separator">分隔符</label>
    <input id="pinyin-separator" v-model="separator" class="stranded-input" size="4" @input="reset">
  </p>
  <p>
    <button type="button" class="stranded-button" :disabled="!text || loading" @click="convert">转换</button>
    <span v-if="loading" role="status">正在加载拼音词典…</span>
    <span v-else-if="errorMessage" role="alert">{{ errorMessage }}</span>
  </p>
  <label for="pinyin-result">拼音</label>
  <textarea
    id="pinyin-result" :value="result" class="stranded-textarea" rows="8" cols="72"
    spellcheck="false" readonly
  ></textarea>
</template>

<style scoped>
textarea {
  display: block;
  box-sizing: border-box;
  max-width: 100%;
}
</style>
