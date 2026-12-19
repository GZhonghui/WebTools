<template>
  <div class="nav-container">
    <RouterLink class="router-link" to="/time/timezone">时区</RouterLink>
    <RouterLink class="router-link" to="/time/pomodoro">番茄</RouterLink>
    <RouterLink class="router-link" to="/time/age">年龄</RouterLink>
    <RouterLink class="router-link" to="/time/calc">计算</RouterLink>
  </div>
  <RouterView />
</template>
