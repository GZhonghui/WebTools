<script setup>
import { ref } from 'vue'
import { setTitle } from '../../common.js'

setTitle('Markdown 换行')

const text = ref('')
const message = ref('')

function convert() {
  const lines = text.value.split('\n')
  // 文本以换行结尾时，最后的空段不是一行，不补空格。
  const count = text.value.endsWith('\n') ? lines.length - 1 : lines.length
  for (let i = 0; i < count; i++) {
    // 去掉行尾原有的空格和制表符，再统一放两个空格；保留 CRLF 中的 \r。
    lines[i] = lines[i].replace(/[ \t]*(\r?)$/, '  $1')
  }
  text.value = lines.join('\n')
  message.value = `已将 ${count} 行的行尾改为两个空格。`
}
</script>

<template>
  <h2 class="tool_title">Markdown 换行</h2>
  <label for="line-break-text">输入或粘贴文本</label>
  <textarea
    id="line-break-text" v-model="text" class="stranded-textarea" rows="16" cols="80"
    spellcheck="false" @input="message = ''"
  ></textarea>
  <p>
    <button type="button" class="stranded-button" :disabled="!text" @click="convert">转换</button>
    <span role="status">{{ message }}</span>
  </p>
</template>

<style scoped>
textarea {
  display: block;
  box-sizing: border-box;
  max-width: 100%;
}
</style>
