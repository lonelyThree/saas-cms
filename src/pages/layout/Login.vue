<template>
  <section class="login-page">
    <div class="bg-decor" aria-hidden="true">
      <div class="orb orb-a"></div>
      <div class="orb orb-b"></div>
      <div class="orb orb-c"></div>
    </div>
    <canvas ref="particles" class="particles" aria-hidden="true"></canvas>

    <div class="auth-container">
      <div class="intro">
        <span class="badge">药企数字化营销解决方案</span>
        <h1 class="intro-title">{{ mode === 'login' ? '欢迎回来' : '免费注册体验账号' }}</h1>
        <p class="intro-sub">
          {{ mode === 'login' ? '登录后体验数字化动销服务' : '填写右侧信息，快速创建账号，开启终端动销数字化之旅' }}
        </p>

        <ul class="features">
          <li v-for="f in features" :key="f.title" class="feature">
            <span class="feature-icon" v-html="f.icon"></span>
            <div>
              <p class="feature-title">{{ f.title }}</p>
              <p class="feature-desc">{{ f.desc }}</p>
            </div>
          </li>
        </ul>
      </div>

      <div class="card-wrap">
        <div class="card">
          <div class="seg">
            <button type="button" :class="['seg-btn', { active: mode === 'login' }]" @click="switchMode('login')">登录</button>
            <button type="button" :class="['seg-btn', { active: mode === 'register' }]" @click="switchMode('register')">注册</button>
          </div>

          <form class="form" novalidate @submit.prevent="onSubmit">
            <div v-if="mode === 'login'" class="field">
              <label class="label" for="auth-account">账号</label>
              <div class="input-wrap">
                <svg class="field-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <circle cx="12" cy="8" r="5"/><path d="M20 21a8 8 0 0 0-16 0"/>
                </svg>
                <input id="auth-account" v-model="account" class="input" placeholder="请输入账号" autocomplete="username" />
              </div>
              <p v-if="errors.account" class="error">{{ errors.account }}</p>
            </div>

            <div v-if="mode === 'login'" class="field">
              <label class="label" for="auth-password">密码</label>
              <div class="input-wrap">
                <svg class="field-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <circle cx="12" cy="16" r="1"/><rect x="3" y="10" width="18" height="12" rx="2"/><path d="M7 10V7a5 5 0 0 1 10 0v3"/>
                </svg>
                <input id="auth-password" v-model="password" class="input has-suffix" :type="showPassword ? 'text' : 'password'" placeholder="请输入密码" autocomplete="current-password" />
                <button type="button" class="eye-btn" :aria-label="showPassword ? '隐藏密码' : '显示密码'" @click="showPassword = !showPassword">
                  <svg v-if="showPassword" viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M10.733 5.076a10.744 10.744 0 0 1 11.205 6.575 1 1 0 0 1 0 .696 10.747 10.747 0 0 1-1.444 2.49"/>
                    <path d="M14.084 14.158a3 3 0 0 1-4.242-4.242"/>
                    <path d="M17.479 17.499a10.75 10.75 0 0 1-15.417-5.151 1 1 0 0 1 0-.696 10.75 10.75 0 0 1 4.446-5.143"/>
                    <path d="m2 2 20 20"/>
                  </svg>
                  <svg v-else viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M2.062 12.348a1 1 0 0 1 0-.696 10.75 10.75 0 0 1 19.876 0 1 1 0 0 1 0 .696 10.75 10.75 0 0 1-19.876 0"/>
                    <circle cx="12" cy="12" r="3"/>
                  </svg>
                </button>
              </div>
              <p v-if="errors.password" class="error">{{ errors.password }}</p>
            </div>

            <div v-if="mode === 'register'" class="field">
              <label class="label" for="auth-name">姓名</label>
              <div class="input-wrap">
                <svg class="field-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <circle cx="12" cy="8" r="5"/><path d="M20 21a8 8 0 0 0-16 0"/>
                </svg>
                <input id="auth-name" v-model="name" class="input" placeholder="请输入姓名" autocomplete="name" />
              </div>
              <p v-if="errors.name" class="error">{{ errors.name }}</p>
            </div>

            <div v-if="mode === 'register'" class="field">
              <label class="label" for="auth-phone">手机号</label>
              <div class="input-wrap">
                <svg class="field-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/>
                </svg>
                <input id="auth-phone" v-model="phone" class="input" type="tel" inputmode="numeric" maxlength="11" placeholder="请输入 11 位手机号" autocomplete="tel" @input="phone = phone.replace(/\D/g, '')" />
              </div>
              <p v-if="errors.phone" class="error">{{ errors.phone }}</p>
            </div>

            <div v-if="mode === 'register'" class="field">
              <label class="label" for="auth-captcha">图形验证码</label>
              <div class="captcha-row">
                <div class="input-wrap captcha-input">
                  <svg class="field-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M2.586 17.414A2 2 0 0 0 2 18.828V21a1 1 0 0 0 1 1h3a1 1 0 0 0 1-1v-1a1 1 0 0 1 1-1h1a1 1 0 0 0 1-1v-1a1 1 0 0 1 1-1h.172a2 2 0 0 0 1.414-.586l.814-.814a6.5 6.5 0 1 0-4-4z"/><circle cx="16.5" cy="7.5" r=".5" fill="currentColor"/>
                  </svg>
                  <input id="auth-captcha" v-model="captchaInput" class="input uppercase" type="text" maxlength="4" placeholder="输入右图字符" autocomplete="off" />
                </div>
                <button type="button" class="captcha-img" title="看不清？点击刷新" aria-label="刷新图形验证码" @click="refreshCaptcha">
                  <canvas ref="captchaCanvas" width="104" height="40"></canvas>
                </button>
              </div>
              <p v-if="errors.captcha" class="error">{{ errors.captcha }}</p>
            </div>

            <div v-if="mode === 'register'" class="field">
              <label class="label" for="auth-code">短信验证码</label>
              <div class="input-wrap">
                <svg class="field-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M20 13c0 5-3.5 7.5-7.66 8.95a1 1 0 0 1-.67-.01C7.5 20.5 4 18 4 13V6a1 1 0 0 1 1-1c2 0 4.5-1.2 6.24-2.72a1.17 1.17 0 0 1 1.52 0C14.51 3.81 17 5 19 5a1 1 0 0 1 1 1z"/><path d="m9 12 2 2 4-4"/>
                </svg>
                <input id="auth-code" v-model="code" class="input has-suffix" type="text" inputmode="numeric" maxlength="6" placeholder="请输入 6 位验证码" autocomplete="one-time-code" @input="code = code.replace(/\D/g, '')" />
                <button type="button" :class="['send-btn', { disabled: countdown > 0 }]" :disabled="countdown > 0" @click="handleSendCode">
                  {{ countdown > 0 ? countdown + 's 后重发' : '获取验证码' }}
                </button>
              </div>
              <p v-if="errors.code" class="error">{{ errors.code }}</p>
              <p v-if="sendTip" class="tip">{{ sendTip }}</p>
            </div>

            <div v-if="mode === 'register'" class="field">
              <label class="label" for="auth-company">公司名称</label>
              <div class="input-wrap">
                <svg class="field-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M6 22V4a2 2 0 0 1 2-2h8a2 2 0 0 1 2 2v18Z"/><path d="M6 12H4a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2h2"/><path d="M18 9h2a2 2 0 0 1 2 2v9a2 2 0 0 1-2 2h-2"/><path d="M10 6h4"/><path d="M10 10h4"/><path d="M10 14h4"/><path d="M10 18h4"/>
                </svg>
                <input id="auth-company" v-model="company" class="input" placeholder="请输入公司名称" autocomplete="organization" />
              </div>
              <p v-if="errors.company" class="error">{{ errors.company }}</p>
            </div>

            <div v-if="notice" class="notice">
              <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <circle cx="12" cy="12" r="10"/><path d="m9 12 2 2 4-4"/>
              </svg>
              <span>{{ notice }}</span>
            </div>

            <button type="submit" class="submit" :disabled="submitting">{{ mode === 'login' ? '登 录' : '注 册' }}</button>
          </form>

          <p class="switch-line">
            {{ mode === 'login' ? '还没有账号？' : '已有账号？' }}
            <button type="button" class="switch-btn" @click="switchMode(mode === 'login' ? 'register' : 'login')">
              {{ mode === 'login' ? '立即注册' : '直接登录' }}
            </button>
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
const ICONS = {
  zap: '<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg>',
  users: '<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M22 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>',
  trending: '<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="22 7 13.5 15.5 8.5 10.5 2 17"/><polyline points="16 7 22 7 22 13"/></svg>'
}

function genCaptcha() {
  const pool = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789'
  let s = ''
  for (let i = 0; i < 4; i += 1) {
    s += pool.charAt(Math.floor(Math.random() * pool.length))
  }
  return s
}

export default {
  name: 'Login',
  data() {
    return {
      mode: 'login',
      account: '',
      password: '',
      name: '',
      phone: '',
      captchaInput: '',
      captchaCode: '',
      code: '',
      company: '',
      showPassword: false,
      countdown: 0,
      sendTip: '',
      notice: '',
      submitting: false,
      errors: {
        account: '',
        password: '',
        name: '',
        phone: '',
        captcha: '',
        code: '',
        company: ''
      },
      features: [
        { icon: ICONS.zap, title: '60分钟快速接入', desc: 'SAAS 化部署，落地执行简单，扫码即可参加活动' },
        { icon: ICONS.users, title: '连接百万终端店员', desc: '一次活动即可沉淀私域，触达数万店员' },
        { icon: ICONS.trending, title: '全场景动销赋能', desc: '投票、案例征集、AI 晒单、贴柜培训，数据驱动增长' }
      ],
      timer: null,
      particleCleanup: null
    }
  },
  mounted() {
    this.captchaCode = genCaptcha()
    this.drawCaptcha()
    this.initParticles()
  },
  beforeDestroy() {
    if (this.timer) clearInterval(this.timer)
    if (this.particleCleanup) this.particleCleanup()
  },
  methods: {
    switchMode(next) {
      if (next === this.mode) return
      this.mode = next
      this.clearErrors()
      this.notice = ''
      this.sendTip = ''
      this.countdown = 0
      if (this.timer) {
        clearInterval(this.timer)
        this.timer = null
      }
      if (next === 'register') {
        this.captchaCode = genCaptcha()
        this.$nextTick(() => this.drawCaptcha())
      }
    },
    clearErrors() {
      this.errors = {
        account: '',
        password: '',
        name: '',
        phone: '',
        captcha: '',
        code: '',
        company: ''
      }
    },
    refreshCaptcha() {
      this.captchaCode = genCaptcha()
      this.captchaInput = ''
      this.drawCaptcha()
    },
    drawCaptcha() {
      const canvas = this.$refs.captchaCanvas
      if (!canvas) return
      const ctx = canvas.getContext('2d')
      const w = canvas.width
      const h = canvas.height
      ctx.clearRect(0, 0, w, h)
      ctx.fillStyle = '#f2faf7'
      ctx.fillRect(0, 0, w, h)
      let i
      for (i = 0; i < 4; i += 1) {
        ctx.strokeStyle = 'rgba(22,131,108,' + (0.15 + Math.random() * 0.2).toFixed(3) + ')'
        ctx.lineWidth = 1
        ctx.beginPath()
        ctx.moveTo(Math.random() * w, Math.random() * h)
        ctx.lineTo(Math.random() * w, Math.random() * h)
        ctx.stroke()
      }
      for (i = 0; i < 20; i += 1) {
        ctx.fillStyle = 'rgba(71,85,105,' + (Math.random() * 0.3).toFixed(3) + ')'
        ctx.beginPath()
        ctx.arc(Math.random() * w, Math.random() * h, 1, 0, Math.PI * 2)
        ctx.fill()
      }
      const colors = ['#16836c', '#116957', '#0f453b', '#bc8420']
      const chars = this.captchaCode.split('')
      for (i = 0; i < chars.length; i += 1) {
        ctx.save()
        ctx.font = 'bold ' + (22 + Math.random() * 6) + 'px sans-serif'
        ctx.fillStyle = colors[i % colors.length]
        ctx.translate(16 + i * 24, h / 2 + 8)
        ctx.rotate((Math.random() - 0.5) * 0.5)
        ctx.fillText(chars[i], 0, 0)
        ctx.restore()
      }
    },
    handleSendCode() {
      if (this.countdown > 0) return
      this.errors.phone = ''
      this.errors.captcha = ''
      this.sendTip = ''
      if (!/^1[3-9]\d{9}$/.test(this.phone.trim())) {
        this.errors.phone = '请先输入正确的 11 位手机号'
        return
      }
      if (this.captchaInput.trim().toUpperCase() !== this.captchaCode) {
        this.errors.captcha = '请先输入正确的图形验证码'
        return
      }
      this.countdown = 60
      this.sendTip = '静态演示环境，短信验证码未实际发送。'
      this.refreshCaptcha()
      if (this.timer) clearInterval(this.timer)
      this.timer = setInterval(() => {
        this.countdown -= 1
        if (this.countdown <= 0) {
          clearInterval(this.timer)
          this.timer = null
        }
      }, 1000)
    },
    onSubmit() {
      if (this.mode === 'login') {
        this.login()
      } else {
        this.submitRegister()
      }
    },
    submitRegister() {
      this.clearErrors()
      this.notice = ''
      let valid = true
      if (this.name.trim().length < 2) {
        this.errors.name = '请输入姓名（至少 2 个字）'
        valid = false
      }
      if (!/^1[3-9]\d{9}$/.test(this.phone.trim())) {
        this.errors.phone = '请输入正确的 11 位手机号'
        valid = false
      }
      if (this.captchaInput.trim().toUpperCase() !== this.captchaCode) {
        this.errors.captcha = '请输入正确的图形验证码'
        valid = false
      }
      if (!/^\d{6}$/.test(this.code.trim())) {
        this.errors.code = '请输入 6 位数字验证码'
        valid = false
      }
      if (this.company.trim().length < 2) {
        this.errors.company = '请输入公司名称'
        valid = false
      }
      if (!valid) return
      this.notice = '注册信息校验通过。当前为静态演示页面，信息未提交服务器。'
    },
    login() {
      this.clearErrors()
      this.notice = ''
      if (this.account.trim() === '') {
        this.errors.account = '请填写账号'
        return
      }
      if (this.password === '') {
        this.errors.password = '请填写密码'
        return
      }
      this.submitting = true
      this.$http
        .post(API.login, {
          name: this.account,
          password: this.password
        })
        .then(res => {
          if (res.code == 200) {
            this.$storage.set('PE_USER_INFO', res.data)
            this.GetMenuList()
          } else {
            this.submitting = false
            this.$message.error(res.msg || res.message || '登录失败')
          }
        })
        .catch(() => {
          this.submitting = false
          this.$message.error('登录请求失败，请稍后重试')
        })
    },
    GetMenuList() {
      this.$http
        .get(API.getMenuList)
        .then(res => {
          this.submitting = false
          if (res.code == 200) {
            this.$storage.concat('PE_USER_INFO', { menuList: res.data })
            this.$store.dispatch('setMenuList')
            this.$router.push({ name: 'Index' })
          } else {
            this.$message.error(res.message || res.msg || '获取菜单失败')
          }
        })
        .catch(() => {
          this.submitting = false
          this.$message.error('获取菜单失败，请稍后重试')
        })
    },
    initParticles() {
      const canvas = this.$refs.particles
      if (!canvas) return
      const ctx = canvas.getContext('2d')
      const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches
      const dpr = Math.min(window.devicePixelRatio || 1, 2)
      const LINK_DIST = 130
      const MOUSE_DIST = 180
      let particles = []
      let raf = 0
      let w = 0
      let h = 0
      let isDown = false
      let linkRadius = MOUSE_DIST
      const mouse = { x: -9999, y: -9999 }

      function resize() {
        const rect = canvas.getBoundingClientRect()
        w = rect.width
        h = rect.height
        canvas.width = Math.floor(w * dpr)
        canvas.height = Math.floor(h * dpr)
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0)
        const count = Math.min(90, Math.floor((w * h) / 16000))
        particles = []
        for (let i = 0; i < count; i += 1) {
          particles.push({
            x: Math.random() * w,
            y: Math.random() * h,
            vx: (Math.random() - 0.5) * 0.5,
            vy: (Math.random() - 0.5) * 0.5,
            r: 1.4 + Math.random() * 1.4,
            gold: Math.random() < 0.14
          })
        }
        if (reduced) draw()
      }

      function draw() {
        ctx.clearRect(0, 0, w, h)
        const linkDist = Math.min(400, LINK_DIST + Math.max(0, linkRadius - MOUSE_DIST) * 0.4)
        let i
        let j
        for (i = 0; i < particles.length; i += 1) {
          const p = particles[i]
          for (j = i + 1; j < particles.length; j += 1) {
            const q = particles[j]
            const dist = Math.hypot(p.x - q.x, p.y - q.y)
            if (dist < linkDist) {
              const alpha = (1 - dist / linkDist) * (isDown ? 0.38 : 0.28)
              ctx.strokeStyle = 'rgba(22,131,108,' + alpha.toFixed(3) + ')'
              ctx.lineWidth = isDown ? 1.2 : 1
              ctx.beginPath()
              ctx.moveTo(p.x, p.y)
              ctx.lineTo(q.x, q.y)
              ctx.stroke()
            }
          }
          const md = Math.hypot(p.x - mouse.x, p.y - mouse.y)
          if (md < linkRadius) {
            const ma = (1 - md / linkRadius) * (isDown ? 0.8 : 0.55)
            ctx.strokeStyle = p.gold
              ? 'rgba(223,166,51,' + ma.toFixed(3) + ')'
              : 'rgba(22,131,108,' + ma.toFixed(3) + ')'
            ctx.lineWidth = isDown ? 1.5 : 1.2
            ctx.beginPath()
            ctx.moveTo(p.x, p.y)
            ctx.lineTo(mouse.x, mouse.y)
            ctx.stroke()
          }
        }
        for (i = 0; i < particles.length; i += 1) {
          const n = particles[i]
          ctx.fillStyle = n.gold ? 'rgba(223,166,51,0.55)' : 'rgba(22,131,108,0.45)'
          ctx.beginPath()
          ctx.arc(n.x, n.y, n.r, 0, Math.PI * 2)
          ctx.fill()
        }
      }

      function tick() {
        const target = isDown ? Math.hypot(w, h) : MOUSE_DIST
        linkRadius += (target - linkRadius) * 0.04
        for (let i = 0; i < particles.length; i += 1) {
          const p = particles[i]
          p.x += p.vx
          p.y += p.vy
          if (isDown) {
            const md = Math.hypot(p.x - mouse.x, p.y - mouse.y)
            if (md < linkRadius && md > 24) {
              p.x += (mouse.x - p.x) * 0.006
              p.y += (mouse.y - p.y) * 0.006
            }
          }
          if (p.x < -10) p.x = w + 10
          else if (p.x > w + 10) p.x = -10
          if (p.y < -10) p.y = h + 10
          else if (p.y > h + 10) p.y = -10
        }
        draw()
        raf = requestAnimationFrame(tick)
      }

      function setMouse(clientX, clientY) {
        const rect = canvas.getBoundingClientRect()
        mouse.x = clientX - rect.left
        mouse.y = clientY - rect.top
      }
      function onMouseMove(e) { setMouse(e.clientX, e.clientY) }
      function onMouseDown(e) { isDown = true; setMouse(e.clientX, e.clientY) }
      function onMouseUp() { isDown = false }
      function onMouseLeave() { isDown = false; mouse.x = -9999; mouse.y = -9999 }
      function onTouchStart(e) {
        const t = e.touches[0]
        if (!t) return
        isDown = true
        setMouse(t.clientX, t.clientY)
      }
      function onTouchMove(e) {
        const t = e.touches[0]
        if (!t) return
        setMouse(t.clientX, t.clientY)
      }

      resize()
      window.addEventListener('resize', resize)
      window.addEventListener('mousemove', onMouseMove, { passive: true })
      window.addEventListener('mousedown', onMouseDown)
      window.addEventListener('mouseup', onMouseUp)
      document.addEventListener('mouseleave', onMouseLeave)
      window.addEventListener('touchstart', onTouchStart, { passive: true })
      window.addEventListener('touchmove', onTouchMove, { passive: true })
      window.addEventListener('touchend', onMouseUp)

      if (!reduced) {
        raf = requestAnimationFrame(tick)
      }

      this.particleCleanup = () => {
        cancelAnimationFrame(raf)
        window.removeEventListener('resize', resize)
        window.removeEventListener('mousemove', onMouseMove)
        window.removeEventListener('mousedown', onMouseDown)
        window.removeEventListener('mouseup', onMouseUp)
        document.removeEventListener('mouseleave', onMouseLeave)
        window.removeEventListener('touchstart', onTouchStart)
        window.removeEventListener('touchmove', onTouchMove)
        window.removeEventListener('touchend', onMouseUp)
      }
    }
  }
}
</script>

<style scoped lang="scss">
.login-page {
  --brand-50: #f2faf7;
  --brand-200: #bde7d8;
  --brand-300: #8dd4bd;
  --brand-400: #55ba9d;
  --brand-500: #2fa184;
  --brand-600: #16836c;
  --brand-700: #116957;
  --ink: #0a1d1a;
  --gold-300: #f3d07c;
  --slate-400: #94a3b8;
  --slate-500: #64748b;
  --slate-600: #475569;
  --slate-700: #334155;
  --slate-100: #f1f5f9;
  --slate-200: #e2e8f0;
  --red-600: #dc2626;

  * {
    box-sizing: border-box;
  }

  position: relative;
  width: 100%;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  padding: 60px 20px;
  background: linear-gradient(135deg, var(--brand-50) 0%, #ffffff 45%, rgba(243, 208, 124, 0.2) 100%);
  color: var(--ink);
  font-family: -apple-system, BlinkMacSystemFont, 'PingFang SC', 'HarmonyOS Sans SC',
    'Microsoft YaHei', 'Segoe UI', sans-serif;
  -webkit-font-smoothing: antialiased;

  button,
  input {
    font-family: inherit;
  }

  button {
    cursor: pointer;
  }

  .bg-decor {
    position: absolute;
    inset: 0;
    pointer-events: none;
  }

  .orb {
    position: absolute;
    border-radius: 50%;
  }

  .orb-a {
    width: 448px;
    height: 448px;
    right: -128px;
    top: -96px;
    background: rgba(141, 212, 189, 0.3);
    filter: blur(120px);
    animation: floatSlow 9s ease-in-out infinite;
  }

  .orb-b {
    width: 384px;
    height: 384px;
    left: -96px;
    bottom: 0;
    background: rgba(189, 231, 216, 0.5);
    filter: blur(120px);
    animation: floatSlower 12s ease-in-out infinite;
  }

  .orb-c {
    width: 288px;
    height: 288px;
    left: 50%;
    top: 33%;
    transform: translateX(-50%);
    background: rgba(243, 208, 124, 0.25);
    filter: blur(100px);
  }

  .particles {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    pointer-events: none;
  }

  .auth-container {
    position: relative;
    width: 100%;
    max-width: 1152px;
    display: grid;
    grid-template-columns: 1fr;
    gap: 40px;
    align-items: center;
  }

  .intro {
    text-align: center;
  }

  .badge {
    display: inline-flex;
    align-items: center;
    border: 1px solid var(--brand-200);
    background: rgba(255, 255, 255, 0.8);
    color: var(--brand-700);
    font-size: 12px;
    font-weight: 600;
    letter-spacing: 0.04em;
    padding: 4px 14px;
    border-radius: 999px;
  }

  .intro-title {
    margin: 20px 0 0;
    font-size: 30px;
    font-weight: 800;
    line-height: 1.25;
    letter-spacing: -0.01em;
  }

  .intro-sub {
    margin: 16px 0 0;
    font-size: 16px;
    line-height: 1.7;
    color: var(--slate-500);
  }

  .features {
    list-style: none;
    margin: 40px 0 0;
    padding: 0;
    display: none;
  }

  .feature {
    display: flex;
    align-items: flex-start;
    gap: 16px;
    text-align: left;
  }

  .feature + .feature {
    margin-top: 24px;
  }

  .feature-icon {
    flex-shrink: 0;
    width: 44px;
    height: 44px;
    border-radius: 12px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(135deg, var(--brand-600), var(--brand-400));
    color: #fff;
    box-shadow: 0 10px 15px -3px rgba(22, 131, 108, 0.2);

    svg {
      width: 20px;
      height: 20px;
    }
  }

  .feature-title {
    margin: 0;
    font-size: 14px;
    font-weight: 600;
  }

  .feature-desc {
    margin: 4px 0 0;
    font-size: 14px;
    line-height: 1.7;
    color: var(--slate-500);
  }

  .card-wrap {
    width: 100%;
    max-width: 448px;
    margin: 0 auto;
  }

  .card {
    background: #fff;
    border: 1px solid var(--slate-200);
    border-radius: 24px;
    padding: 24px;
    box-shadow: 0 20px 25px -5px rgba(22, 131, 108, 0.05), 0 8px 10px -6px rgba(22, 131, 108, 0.05);
  }

  .seg {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0;
    background: var(--slate-100);
    border-radius: 12px;
    padding: 4px;
    font-size: 14px;
    font-weight: 500;
  }

  .seg-btn {
    border: 0;
    background: transparent;
    border-radius: 8px;
    padding: 10px 0;
    color: var(--slate-500);
    font-size: 14px;
    transition: all 0.2s;

    &:hover {
      color: var(--slate-700);
    }

    &.active {
      background: #fff;
      color: var(--brand-700);
      box-shadow: 0 1px 3px rgba(15, 23, 42, 0.1);
    }
  }

  .form {
    margin-top: 24px;
  }

  .field + .field {
    margin-top: 18px;
  }

  .label {
    display: block;
    font-size: 14px;
    font-weight: 500;
    color: var(--slate-700);
  }

  .input-wrap {
    position: relative;
    margin-top: 6px;
  }

  .field-icon {
    position: absolute;
    left: 12px;
    top: 50%;
    transform: translateY(-50%);
    width: 16px;
    height: 16px;
    color: var(--slate-400);
    pointer-events: none;
  }

  .input {
    width: 100%;
    height: 44px;
    border: 1px solid var(--slate-200);
    border-radius: 12px;
    padding: 0 12px 0 36px;
    font-size: 14px;
    color: var(--ink);
    background: #fff;
    outline: none;
    transition: border-color 0.2s, box-shadow 0.2s;

    &::placeholder {
      color: var(--slate-400);
    }

    &:focus {
      border-color: var(--brand-500);
      box-shadow: 0 0 0 3px rgba(22, 131, 108, 0.12);
    }

    &.has-suffix {
      padding-right: 104px;
    }

    &.uppercase {
      text-transform: uppercase;
    }
  }

  .error {
    margin: 6px 0 0;
    font-size: 12px;
    color: var(--red-600);
  }

  .tip {
    margin: 6px 0 0;
    font-size: 12px;
    color: var(--brand-600);
  }

  .captcha-row {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-top: 6px;

    .input-wrap {
      margin-top: 0;
    }
  }

  .captcha-input {
    flex: 1;
  }

  .captcha-img {
    flex-shrink: 0;
    border: 1px solid var(--slate-200);
    border-radius: 8px;
    overflow: hidden;
    padding: 0;
    background: #fff;
    line-height: 0;
    transition: border-color 0.2s;

    &:hover {
      border-color: var(--brand-300);
    }

    canvas {
      display: block;
      width: 104px;
      height: 40px;
    }
  }

  .send-btn {
    position: absolute;
    right: 8px;
    top: 50%;
    transform: translateY(-50%);
    border: 0;
    background: transparent;
    border-radius: 8px;
    padding: 6px 10px;
    font-size: 12px;
    font-weight: 500;
    color: var(--brand-600);
    transition: all 0.2s;

    &:hover {
      background: var(--brand-50);
      color: var(--brand-700);
    }

    &.disabled {
      color: var(--slate-400);
      cursor: not-allowed;
      background: transparent;
    }
  }

  .eye-btn {
    position: absolute;
    right: 12px;
    top: 50%;
    transform: translateY(-50%);
    border: 0;
    background: transparent;
    padding: 0;
    color: var(--slate-400);
    display: flex;
    align-items: center;
    transition: color 0.2s;

    &:hover {
      color: var(--brand-600);
    }
  }

  .notice {
    margin-top: 18px;
    display: flex;
    align-items: flex-start;
    gap: 8px;
    border: 1px solid var(--brand-200);
    background: var(--brand-50);
    color: var(--brand-700);
    border-radius: 12px;
    padding: 12px 16px;
    font-size: 12px;
    line-height: 1.7;

    svg {
      flex-shrink: 0;
      margin-top: 2px;
    }
  }

  .submit {
    margin-top: 20px;
    width: 100%;
    height: 44px;
    border: 0;
    border-radius: 12px;
    background: linear-gradient(90deg, var(--brand-600), var(--brand-500));
    color: #fff;
    font-size: 14px;
    font-weight: 600;
    box-shadow: 0 10px 15px -3px rgba(22, 131, 108, 0.25);
    transition: transform 0.2s;

    &:hover {
      transform: scale(1.02);
    }

    &:disabled {
      opacity: 0.7;
      transform: none;
      cursor: not-allowed;
    }
  }

  .switch-line {
    margin: 20px 0 0;
    text-align: center;
    font-size: 12px;
    color: var(--slate-400);
  }

  .switch-btn {
    border: 0;
    background: transparent;
    padding: 0;
    margin-left: 4px;
    font-size: 12px;
    font-weight: 500;
    color: var(--brand-600);
    transition: color 0.2s;

    &:hover {
      color: var(--brand-700);
    }
  }

  @keyframes floatSlow {
    0%, 100% { transform: translate(0, 0); }
    50% { transform: translate(-24px, 20px); }
  }

  @keyframes floatSlower {
    0%, 100% { transform: translate(0, 0); }
    50% { transform: translate(20px, -24px); }
  }

  @media (prefers-reduced-motion: reduce) {
    .orb-a,
    .orb-b,
    .submit:hover {
      animation: none;
      transform: none;
    }
  }

  @media (min-width: 640px) {
    .intro-title {
      font-size: 36px;
    }

    .card {
      padding: 32px;
    }
  }

  @media (min-width: 1024px) {
    .auth-container {
      grid-template-columns: 1fr 1fr;
      gap: 64px;
    }

    .intro {
      text-align: left;
    }

    .features {
      display: block;
    }

    .card-wrap {
      justify-self: end;
      margin: 0;
    }
  }
}
</style>
