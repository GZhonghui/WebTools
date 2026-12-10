<template>
  <div class="nav-container">
    <RouterLink class="router-link" to="/text/word-count">字数</RouterLink>
    <RouterLink class="router-link" to="/text/json-check">检查</RouterLink>
    <RouterLink class="router-link" to="/text/line-break">换行</RouterLink>
    <RouterLink class="router-link" to="/text/pinyin">拼音</RouterLink>
  </div>
  <RouterView />
</template>
