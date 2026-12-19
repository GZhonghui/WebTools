<script setup>
import { computed, reactive, ref } from 'vue'
import { setTitle } from '../../common.js'

setTitle('时间计算')

// 时间戳一律以秒为单位，只支持公元 1 年到 9999 年（UTC），与日期输入框的范围一致。
const MIN_SECONDS = -62135596800
const MAX_SECONDS = 253402300799

const localZone = Intl.DateTimeFormat().resolvedOptions().timeZone || 'UTC'
// 本地时区放在最前面；部分浏览器的列表里没有 UTC，手动补上。
const zones = [...new Set([
  localZone, 'UTC',
  ...(Intl.supportedValuesOf?.('timeZone') ?? ['Asia/Shanghai', 'Asia/Tokyo', 'Europe/London', 'America/New_York']),
])]

const formatters = new Map()

// 某个时刻（毫秒）在指定时区的年月日时分秒
function wallClock(ms, timeZone) {
  let formatter = formatters.get(timeZone)
  if (!formatter) {
    formatter = new Intl.DateTimeFormat('en-US', {
      timeZone, hourCycle: 'h23', era: 'short',
      year: 'numeric', month: 'numeric', day: 'numeric',
      hour: 'numeric', minute: 'numeric', second: 'numeric',
    })
    formatters.set(timeZone, formatter)
  }
  const parts = {}
  for (const { type, value } of formatter.formatToParts(ms)) parts[type] = value
  const year = Number(parts.year)
  return {
    year: parts.era === 'BC' ? 1 - year : year,
    month: Number(parts.month), day: Number(parts.day),
    hour: Number(parts.hour), minute: Number(parts.minute), second: Number(parts.second),
  }
}

// 把年月日时分秒当作 UTC 时间换算成毫秒；setUTCFullYear 不会把 0～99 年当成 19xx 年。
function wallToUtc({ year, month, day, hour, minute, second }) {
  const date = new Date(0)
  date.setUTCFullYear(year, month - 1, day)
  date.setUTCHours(hour, minute, second)
  return date.getTime()
}

// 指定时区在某个时刻相对 UTC 的偏移（毫秒）
function offsetAt(ms, timeZone) {
  return wallToUtc(wallClock(ms, timeZone)) - Math.floor(ms / 1000) * 1000
}

// 时区里的年月日时分秒 → 毫秒。先按附近的偏移猜一次，再用猜到的时刻的偏移修正，以处理夏令时。
function zonedToMs(wall, timeZone) {
  const asUtc = wallToUtc(wall)
  const guess = asUtc - offsetAt(asUtc, timeZone)
  return asUtc - offsetAt(guess, timeZone)
}

const pad = (value, length = 2) => String(value).padStart(length, '0')

function formatOffset(ms) {
  const total = Math.abs(ms) / 1000
  const seconds = total % 60
  return `UTC${ms < 0 ? '-' : '+'}${pad(Math.floor(total / 3600))}:${pad(Math.floor(total % 3600 / 60))}`
    + (seconds ? `:${pad(seconds)}` : '')
}

function formatTime(seconds, timeZone) {
  const ms = seconds * 1000
  const w = wallClock(ms, timeZone)
  const weekday = '日一二三四五六'[new Date(wallToUtc(w)).getUTCDay()]
  return `${pad(w.year, 4)}-${pad(w.month)}-${pad(w.day)} ${pad(w.hour)}:${pad(w.minute)}:${pad(w.second)}`
    + ` 星期${weekday}（${formatOffset(offsetAt(ms, timeZone))}）`
}

function formatDuration(seconds) {
  // 换成整数毫秒再拆分，避免小数误差
  let ms = Math.round(Math.abs(seconds) * 1000)
  const days = Math.floor(ms / 86400000)
  ms %= 86400000
  const hours = Math.floor(ms / 3600000)
  ms %= 3600000
  const minutes = Math.floor(ms / 60000)
  ms %= 60000
  return `${seconds < 0 ? '负 ' : ''}${days} 天 ${hours} 小时 ${minutes} 分 ${ms / 1000} 秒`
}

// type="number" 的输入框为空或内容无效时，v-model 得到的是空字符串
function timestampError(value) {
  if (value === '') return '请输入时间戳'
  if (!Number.isInteger(value)) return '时间戳需为整数秒'
  if (value < MIN_SECONDS || value > MAX_SECONDS) {
    return '时间戳超出范围（公元 1 年至 9999 年）；如果是毫秒时间戳，请先除以 1000'
  }
  return ''
}

const nowSeconds = Math.floor(Date.now() / 1000)
const now = wallClock(nowSeconds * 1000, localZone)

// 时间 → 时间戳
const toZone = ref(localZone)
const toTime = ref(
  `${pad(now.year, 4)}-${pad(now.month)}-${pad(now.day)}T${pad(now.hour)}:${pad(now.minute)}:${pad(now.second)}`
)
const toResult = computed(() => {
  const match = /^(\d{4})-(\d{2})-(\d{2})T(\d{2}):(\d{2})(?::(\d{2}))?/.exec(toTime.value)
  if (!match) return { error: '请输入完整的日期和时间' }
  const wall = {
    year: Number(match[1]), month: Number(match[2]), day: Number(match[3]),
    hour: Number(match[4]), minute: Number(match[5]), second: Number(match[6] ?? 0),
  }
  const ms = zonedToMs(wall, toZone.value)
  const seconds = ms / 1000
  return {
    seconds,
    offset: formatOffset(offsetAt(ms, toZone.value)),
    // 夏令时开始时会跳过一段时间，这段时间里的时刻在该时区并不存在
    skipped: wallToUtc(wallClock(ms, toZone.value)) !== wallToUtc(wall) ? formatTime(seconds, toZone.value) : '',
  }
})

// 时间戳 → 时间
const fromTimestamp = ref(nowSeconds)
const fromZone = ref(localZone)
const fromResult = computed(() => {
  const error = timestampError(fromTimestamp.value)
  return error ? { error } : { time: formatTime(fromTimestamp.value, fromZone.value) }
})

// 时长 → 秒数
const units = [
  { key: 'days', label: '天', factor: 86400 },
  { key: 'hours', label: '小时', factor: 3600 },
  { key: 'minutes', label: '分钟', factor: 60 },
  { key: 'seconds', label: '秒', factor: 1 },
]
const duration = reactive({ days: '', hours: '', minutes: '', seconds: '' })
const durationSeconds = computed(() => {
  const total = units.reduce((sum, unit) => sum + (Number(duration[unit.key]) || 0) * unit.factor, 0)
  return Math.round(total * 1000) / 1000
})
const secondsToSplit = ref('')

// 两个时间戳之差
const diffA = ref(nowSeconds)
const diffB = ref(nowSeconds)
const diffResult = computed(() => {
  const error = timestampError(diffA.value) || timestampError(diffB.value)
  if (error) return { error }
  const seconds = diffB.value - diffA.value
  if (seconds === 0) return { seconds, text: '两个时间相同' }
  return { seconds, text: `B 比 A ${seconds > 0 ? '晚' : '早'} ${formatDuration(Math.abs(seconds))}` }
})

// 时间戳加减秒数
const addBase = ref(nowSeconds)
const addSeconds = ref(86400)
const addZone = ref(localZone)
const addResult = computed(() => {
  const error = timestampError(addBase.value)
  if (error) return { error }
  if (addSeconds.value === '') return { error: '请输入秒数' }
  if (!Number.isInteger(addSeconds.value)) return { error: '秒数需为整数' }
  const seconds = addBase.value + addSeconds.value
  if (seconds < MIN_SECONDS || seconds > MAX_SECONDS) return { error: '结果超出范围（公元 1 年至 9999 年）' }
  return { seconds, time: formatTime(seconds, addZone.value) }
})
</script>

<template>
  <h2 class="tool_title">时间计算</h2>
  <p>这里的时间戳都是以秒为单位的 Unix 时间戳。北京时间对应时区 Asia/Shanghai。</p>

  <section aria-labelledby="to-ts-title">
    <h3 id="to-ts-title">时间转时间戳</h3>
    <label for="to-ts-zone">时区</label>
    <select id="to-ts-zone" v-model="toZone" class="stranded-input">
      <option v-for="zone in zones" :key="zone" :value="zone">{{ zone }}</option>
    </select>
    <label for="to-ts-time">时间</label>
    <input
      id="to-ts-time" v-model="toTime" class="stranded-input" type="datetime-local" step="1"
      min="0001-01-01T00:00" max="9999-12-31T23:59:59"
    >
    <p v-if="toResult.error" role="alert">{{ toResult.error }}</p>
    <template v-else>
      <p>时间戳：<output>{{ toResult.seconds }}</output>（该时区当时为 {{ toResult.offset }}）</p>
      <p v-if="toResult.skipped">该时刻因夏令时调整在此时区不存在，已按 {{ toResult.skipped }} 计算。</p>
    </template>
  </section>

  <section aria-labelledby="from-ts-title">
    <h3 id="from-ts-title">时间戳转时间</h3>
    <label for="from-ts-value">时间戳</label>
    <input id="from-ts-value" v-model="fromTimestamp" class="stranded-input" type="number" step="1">
    <label for="from-ts-zone">时区</label>
    <select id="from-ts-zone" v-model="fromZone" class="stranded-input">
      <option v-for="zone in zones" :key="zone" :value="zone">{{ zone }}</option>
    </select>
    <p v-if="fromResult.error" role="alert">{{ fromResult.error }}</p>
    <p v-else>时间：<output>{{ fromResult.time }}</output></p>
  </section>

  <section aria-labelledby="duration-title">
    <h3 id="duration-title">时长转秒数</h3>
    <template v-for="unit in units" :key="unit.key">
      <input
        :id="`duration-${unit.key}`" v-model="duration[unit.key]" class="stranded-input duration-input"
        type="number" step="any"
      >
      <label :for="`duration-${unit.key}`">{{ unit.label }}</label>
    </template>
    <p>共 <output>{{ durationSeconds }}</output> 秒</p>
    <label for="split-seconds">秒数</label>
    <input id="split-seconds" v-model="secondsToSplit" class="stranded-input" type="number" step="any">
    <p v-if="secondsToSplit !== ''">即 <output>{{ formatDuration(secondsToSplit) }}</output></p>
  </section>

  <section aria-labelledby="diff-title">
    <h3 id="diff-title">两个时间戳之差</h3>
    <label for="diff-a">时间戳 A</label>
    <input id="diff-a" v-model="diffA" class="stranded-input" type="number" step="1">
    <label for="diff-b">时间戳 B</label>
    <input id="diff-b" v-model="diffB" class="stranded-input" type="number" step="1">
    <p v-if="diffResult.error" role="alert">{{ diffResult.error }}</p>
    <template v-else>
      <p>B − A = <output>{{ diffResult.seconds }}</output> 秒</p>
      <p>{{ diffResult.text }}</p>
    </template>
  </section>

  <section aria-labelledby="add-title">
    <h3 id="add-title">时间戳加减秒数</h3>
    <label for="add-base">时间戳</label>
    <input id="add-base" v-model="addBase" class="stranded-input" type="number" step="1">
    <label for="add-seconds">加上秒数（负数为减）</label>
    <input id="add-seconds" v-model="addSeconds" class="stranded-input" type="number" step="1">
    <label for="add-zone">时区</label>
    <select id="add-zone" v-model="addZone" class="stranded-input">
      <option v-for="zone in zones" :key="zone" :value="zone">{{ zone }}</option>
    </select>
    <p v-if="addResult.error" role="alert">{{ addResult.error }}</p>
    <template v-else>
      <p>结果时间戳：<output>{{ addResult.seconds }}</output></p>
      <p>对应时间：<output>{{ addResult.time }}</output></p>
    </template>
  </section>
</template>

<style scoped>
output {
  font-family: monospace;
}

.duration-input {
  width: 6em;
}
</style>
