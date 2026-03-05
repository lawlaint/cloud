<script setup>
import { computed, ref } from 'vue'

const username = ref('')
const password = ref('')
const keepSignedIn = ref(true)
const isSubmitting = ref(false)
const message = ref('')
const messageType = ref('info')
const touched = ref({
  username: false,
  password: false,
})

const usernameError = computed(() => {
  if (!touched.value.username) return ''
  if (!username.value.trim()) return '请输入用户名或邮箱'
  if (username.value.trim().length < 4) return '用户名至少 4 个字符'
  return ''
})

const passwordError = computed(() => {
  if (!touched.value.password) return ''
  if (!password.value) return '请输入密码'
  if (password.value.length < 6) return '密码至少 6 位'
  return ''
})

const canSubmit = computed(() => {
  return (
    username.value.trim().length >= 4 &&
    password.value.length >= 6 &&
    !isSubmitting.value
  )
})

const setMessage = (type, text) => {
  messageType.value = type
  message.value = text
}

const handleSubmit = async () => {
  touched.value.username = true
  touched.value.password = true

  if (usernameError.value || passwordError.value) {
    setMessage('error', '请先修正输入项后再登录')
    return
  }

  isSubmitting.value = true
  setMessage('info', '正在验证账号...')

  await new Promise((resolve) => setTimeout(resolve, 800))

  setMessage('error', '用户名或密码错误')

  isSubmitting.value = false
}
</script>

<template>
  <div class="page">
    <div class="ambient ambient-left"></div>
    <div class="ambient ambient-right"></div>
    <div class="ambient ambient-grid"></div>

    <main class="layout">
      <section class="brand-panel">
        <div class="brand-top">
          <div class="brand-mark">C</div>
          <p class="brand-pill">SELF-HOSTED</p>
        </div>
        <p class="product-kicker">HOME LAB CLOUD</p>
        <h1 class="product-name">CloudNest</h1>
        <p class="product-desc">
          你的照片、文档和备份都留在自己的机器上。登录后继续访问个人云盘。
        </p>

        <ul class="highlights">
          <li><span>01</span> 家庭相册自动备份</li>
          <li><span>02</span> WebDAV 与移动端同步</li>
          <li><span>03</span> 分享链接可设置密码与有效期</li>
        </ul>
      </section>

      <section class="login-panel">
        <header class="login-header">
          <p class="panel-chip">My Private Node</p>
          <h2>登录云盘</h2>
          <p>连接你的自托管服务</p>
        </header>

        <form class="form" @submit.prevent="handleSubmit" novalidate>
          <label class="field">
            <span>用户名 / 邮箱</span>
            <input
              v-model="username"
              type="text"
              autocomplete="username"
              @blur="touched.username = true"
            />
            <small v-if="usernameError" class="field-error">{{ usernameError }}</small>
          </label>

          <label class="field">
            <span>密码</span>
            <input
              v-model="password"
              type="password"
              placeholder="至少 6 位字符"
              autocomplete="current-password"
              @blur="touched.password = true"
            />
            <small v-if="passwordError" class="field-error">{{ passwordError }}</small>
          </label>

          <div class="form-row">
            <label class="checkbox">
              <input v-model="keepSignedIn" type="checkbox" />
              <span>保持登录</span>
            </label>
            <a href="#" class="link">忘记密码？</a>
          </div>

          <button class="submit-btn" type="submit" :disabled="!canSubmit">
            {{ isSubmitting ? '登录中...' : '登录' }}
          </button>

          <p v-if="message" class="message" :class="`is-${messageType}`">{{ message }}</p>
        </form>
      </section>
    </main>
  </div>
</template>
