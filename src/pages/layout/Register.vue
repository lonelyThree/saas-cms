<template>
  <section class="login-page">
    <div class="login-ambient" aria-hidden="true"></div>

    <div class="login-shell">
      <section :class="['login-visual', { 'is-login': mode === 'login' }]" aria-hidden="true">
        <div class="login-visual-inner">
          <span class="login-visual-badge">药企数字化营销解决方案</span>
          <div class="login-visual-brand">
            <div class="login-visual-copy">
              <h2 class="login-visual-name">{{ mode === 'login' ? '欢迎回来' : '免费注册体验账号' }}</h2>
              <p class="login-visual-desc">
                {{ mode === 'login' ? '登陆后继续创建数字化动销活动' : '基于微信生态的数字化动销服务平台，产品培训动销一站式解决方案' }}
              </p>
            </div>
          </div>

          <div class="login-visual-stage">
            <div class="login-visual-stage-scale">
              <div class="login-floor">
                <span class="login-floor__ring"></span>
                <span class="login-floor__ring login-floor__ring--mid"></span>
                <span class="login-floor__glow"></span>
              </div>

              <svg class="float-links" viewBox="0 0 560 400" fill="none" aria-hidden="true">
                <path d="M200 140C255 165 305 210 340 255" stroke="rgba(16,179,90,0.28)" stroke-width="1.75" stroke-dasharray="5 7"/>
                <path d="M170 255C230 275 285 285 350 265" stroke="rgba(16,179,90,0.18)" stroke-width="1.75" stroke-dasharray="5 7"/>
                <path d="M340 120C360 170 355 210 330 250" stroke="rgba(91,141,239,0.22)" stroke-width="1.5" stroke-dasharray="4 6"/>
                <circle cx="200" cy="140" r="3.5" fill="#10B35A"/>
                <circle cx="340" cy="255" r="3.5" fill="#10B35A"/>
                <circle cx="170" cy="255" r="3.5" fill="#56CC82"/>
                <circle cx="350" cy="265" r="3.5" fill="#088C47"/>
                <circle cx="340" cy="120" r="3" fill="#5B8DEF"/>
              </svg>

              <article class="float-card float-card--sku">
                <header class="float-card__head">
                  <span class="float-card__dot"></span>
                  <span>60分钟快速接入</span>
                </header>
                <div class="float-card__rows">
                  <div class="float-row">
                    <span class="float-thumb"></span>
                    <div class="float-row__meta">
                      <strong>SAAS化部署</strong>
                      <small>一键扫码授权即可开通账号</small>
                    </div>
                  </div>
                </div>
              </article>

              <article class="float-card float-card--stock">
                <header class="float-card__head">
                  <span class="float-card__dot float-card__dot--teal"></span>
                  <span>重构药店动销</span>
                </header>
                <div class="float-metric">
                  <div>
                    <small>即刻连接店员</small>
                    <strong class="metric-count">{{ formattedConnectedCount }}</strong>
                  </div>
                  <div class="float-spark" aria-hidden="true">
                    <svg viewBox="0 0 88 36" preserveAspectRatio="none">
                      <path d="M0 28 L14 22 L28 26 L42 12 L56 16 L70 8 L88 14" fill="none" stroke="#10B35A" stroke-width="2"/>
                      <path d="M0 28 L14 22 L28 26 L42 12 L56 16 L70 8 L88 14 L88 36 L0 36 Z" fill="url(#stockFill)"/>
                      <defs>
                        <linearGradient id="stockFill" x1="0" y1="0" x2="0" y2="1">
                          <stop offset="0%" stop-color="#10B35A" stop-opacity="0.22"/>
                          <stop offset="100%" stop-color="#10B35A" stop-opacity="0"/>
                        </linearGradient>
                      </defs>
                    </svg>
                  </div>
                </div>
                <p class="float-note">一次活动沉淀企业私域</p>
              </article>

              <article class="float-card float-card--ops">
                <header class="float-card__head">
                  <span class="float-card__dot float-card__dot--amber"></span>
                  <span>覆盖营销全链路</span>
                </header>
                <ul class="float-list">
                  <li><i class="is-green"></i><span>产品培训</span></li>
                  <li><i class="is-green"></i><span>动销活动</span></li>
                  <li><i class="is-blue"></i><span>店员激励</span></li>
                  <li><i class="is-blue"></i><span>贴柜培训</span></li>
                </ul>
              </article>

              <article class="float-card float-card--config">
                <header class="float-card__head">
                  <span class="float-card__dot float-card__dot--blue"></span>
                  <span>店员培训新范式</span>
                </header>
                <div class="float-chips">
                  <span>AI模拟练</span>
                  <span>有奖学习</span>
                  <span>答题奖励</span>
                  <span>在线考试</span>
                  <span>效果追踪</span>
                </div>
              </article>
            </div>
          </div>
        </div>
      </section>

      <section class="login-panel-wrap" aria-label="登录">
        <div class="login-panel">
          <div class="auth-tabs">
            <button type="button" :class="['auth-tab', { active: mode === 'login' }]" @click="switchMode('login')">登录</button>
            <button type="button" :class="['auth-tab', { active: mode === 'register' }]" @click="switchMode('register')">注册</button>
          </div>

          <form class="login-form" novalidate @submit.prevent="onSubmit">
            <div v-if="mode === 'login'" class="field">
              <label class="field-label">账号</label>
              <div class="input-wrap">
                <svg class="field-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <circle cx="12" cy="8" r="5"/><path d="M20 21a8 8 0 0 0-16 0"/>
                </svg>
                <input v-model="account" class="input" placeholder="请输入账号" autocomplete="username" />
              </div>
              <p v-if="errors.account" class="error">{{ errors.account }}</p>
            </div>

            <div v-if="mode === 'login'" class="field">
              <label class="field-label">密码</label>
              <div class="input-wrap">
                <svg class="field-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <circle cx="12" cy="16" r="1"/><rect x="3" y="10" width="18" height="12" rx="2"/><path d="M7 10V7a5 5 0 0 1 10 0v3"/>
                </svg>
                <input v-model="password" class="input has-suffix" :type="showPassword ? 'text' : 'password'" placeholder="请输入密码" autocomplete="current-password" />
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

            <label v-if="mode === 'login'" class="remember-row">
              <input type="checkbox" v-model="rememberAccount" /> 记住账号
            </label>

            <div v-if="mode === 'register' && submitted" class="register-success">
              <span class="register-success__icon">
                <svg viewBox="0 0 24 24" width="26" height="26" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <circle cx="12" cy="12" r="10"/><path d="m9 12 2 2 4-4"/>
                </svg>
              </span>
              <p class="register-success__title">提交成功</p>
              <p class="register-success__desc">你的注册信息已提交，请等待工作人员审核！</p>
              <button type="button" class="btn-secondary" @click="$router.push({ name: 'Login' })">前往登录</button>
            </div>

            <div v-if="mode === 'register' && !submitted" class="register-body">
              <h2 v-if="step > 1" class="step-title">{{ stepTitles[step - 1] }}</h2>

              <div v-if="step === 1" class="register-fields">
                <div class="field">
                  <label class="field-label">手机号码</label>
                  <div class="input-wrap">
                    <svg class="field-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                      <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/>
                    </svg>
                    <input v-model="phone" class="input" :class="{ invalid: errors.phone }" type="tel" inputmode="numeric" maxlength="11" placeholder="请输入 11 位手机号" autocomplete="tel" @input="phone = phone.replace(/\D/g, ''); clearFieldError('phone')" />
                  </div>
                  <p v-if="errors.phone" class="error">{{ errors.phone }}</p>
                </div>

                <div class="field">
                  <label class="field-label">验证码</label>
                  <div class="input-wrap">
                    <svg class="field-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                      <path d="M20 13c0 5-3.5 7.5-7.66 8.95a1 1 0 0 1-.67-.01C7.5 20.5 4 18 4 13V6a1 1 0 0 1 1-1c2 0 4.5-1.2 6.24-2.72a1.17 1.17 0 0 1 1.52 0C14.51 3.81 17 5 19 5a1 1 0 0 1 1 1z"/><path d="m9 12 2 2 4-4"/>
                    </svg>
                    <input v-model="code" class="input has-suffix" :class="{ invalid: errors.code }" type="text" inputmode="numeric" maxlength="6" placeholder="请输入 6 位验证码" autocomplete="one-time-code" @input="code = code.replace(/\D/g, ''); clearFieldError('code')" />
                    <button type="button" :class="['send-btn', { disabled: countdown > 0 }]" :disabled="countdown > 0 || registering" @click="openCaptcha">
                      {{ countdown > 0 ? countdown + 's 后重发' : '获取验证码' }}
                    </button>
                  </div>
                  <p v-if="errors.code" class="error">{{ errors.code }}</p>
                  <p v-if="sendTip" class="tip">{{ sendTip }}</p>
                </div>
              </div>

              <div v-if="step === 2" class="register-fields">
                <div class="field">
                  <label class="field-label">联系人</label>
                  <div class="input-wrap">
                    <svg class="field-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                      <circle cx="12" cy="8" r="5"/><path d="M20 21a8 8 0 0 0-16 0"/>
                    </svg>
                    <input v-model="name" class="input" :class="{ invalid: errors.name }" type="text" placeholder="请输入联系人姓名" autocomplete="name" @input="clearFieldError('name')" />
                  </div>
                  <p v-if="errors.name" class="error">{{ errors.name }}</p>
                </div>

                <div class="field">
                  <label class="field-label">公司名称</label>
                  <div class="input-wrap">
                    <svg class="field-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                      <path d="M6 22V4a2 2 0 0 1 2-2h8a2 2 0 0 1 2 2v18Z"/><path d="M6 12H4a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2h2"/><path d="M18 9h2a2 2 0 0 1 2 2v9a2 2 0 0 1-2 2h-2"/><path d="M10 6h4"/><path d="M10 10h4"/><path d="M10 14h4"/><path d="M10 18h4"/>
                    </svg>
                    <input v-model="company" class="input" :class="{ invalid: errors.company }" type="text" placeholder="请输入公司名称" autocomplete="organization" @input="clearFieldError('company')" />
                  </div>
                  <p v-if="errors.company" class="error">{{ errors.company }}</p>
                </div>
              </div>

              <div v-if="step === 3" class="register-fields">
                <div class="field">
                  <label class="field-label">登陆密码</label>
                  <div class="input-wrap">
                    <svg class="field-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                      <circle cx="12" cy="16" r="1"/><rect x="3" y="10" width="18" height="12" rx="2"/><path d="M7 10V7a5 5 0 0 1 10 0v3"/>
                    </svg>
                    <input v-model="password" class="input has-suffix" :class="{ invalid: errors.password }" :type="showPassword ? 'text' : 'password'" placeholder="请设置登陆密码（至少 6 位）" autocomplete="new-password" @input="clearFieldError('password')" />
                    <button type="button" class="eye-btn" :aria-label="showPassword ? '隐藏密码' : '显示密码'" @click="showPassword = !showPassword">
                      <svg v-if="showPassword" viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                        <path d="M10.733 5.076a10.744 10.744 0 0 1 11.205 6.575 1 1 0 0 1 0 .696 10.747 10.747 0 0 1-1.444 2.49"/><path d="M14.084 14.158a3 3 0 0 1-4.242-4.242"/><path d="M17.479 17.499a10.75 10.75 0 0 1-15.417-5.151 1 1 0 0 1 0 .696 10.75 10.75 0 0 1 4.446 5.143"/><path d="m2 2 20 20"/>
                      </svg>
                      <svg v-else viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                        <path d="M2.062 12.348a1 1 0 0 1 0-.696 10.75 10.75 0 0 1 19.876 0 1 1 0 0 1 0 .696 10.75 10.75 0 0 1-19.876 0"/><circle cx="12" cy="12" r="3"/>
                      </svg>
                    </button>
                  </div>
                  <p v-if="errors.password" class="error">{{ errors.password }}</p>
                </div>

                <div class="field">
                  <label class="field-label">再次输入</label>
                  <div class="input-wrap">
                    <svg class="field-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                      <circle cx="12" cy="16" r="1"/><rect x="3" y="10" width="18" height="12" rx="2"/><path d="M7 10V7a5 5 0 0 1 10 0v3"/>
                    </svg>
                    <input v-model="confirmPassword" class="input" :class="{ invalid: errors.confirm }" :type="showPassword ? 'text' : 'password'" placeholder="请再次输入登陆密码" autocomplete="new-password" @input="clearFieldError('confirm')" />
                  </div>
                  <p v-if="errors.confirm" class="error">{{ errors.confirm }}</p>
                </div>
              </div>

              <div class="step-actions">
                <button v-if="step > 1" type="button" class="btn-secondary" :disabled="registering" @click="prevStep">上一步</button>
                <button type="button" class="submit" :disabled="registering" @click="step < 3 ? nextStep() : finishRegister()">
                  {{ step < 3 ? '下一步' : '完成注册' }}
                </button>
              </div>
            </div>

            <button v-if="mode === 'login'" type="submit" class="submit" :disabled="submitting">登 录</button>
          </form>

          <p class="switch-line">
            {{ mode === 'login' ? '还没有账号？' : '已有账号？' }}
            <button type="button" class="switch-btn" @click="switchMode(mode === 'login' ? 'register' : 'login')">
              {{ mode === 'login' ? '免费注册' : '直接登录' }}
            </button>
          </p>
        </div>
      </section>
    </div>

    <div v-if="captchaOpen" class="captcha-mask" role="dialog" aria-modal="true" aria-label="图形验证码安全验证" @click.self="captchaOpen = false">
      <div class="captcha-dialog">
        <div class="captcha-dialog__head">
          <strong>安全验证</strong>
          <button type="button" class="captcha-close" aria-label="关闭" @click="captchaOpen = false">×</button>
        </div>
        <p class="captcha-dialog__desc">请输入下图字符，完成验证后获取短信验证码</p>
        <div class="captcha-row">
          <div class="input-wrap">
            <input v-model="captchaInput" class="input" :class="{ invalid: errors.captcha }" type="text" maxlength="4" placeholder="输入右侧字符" @input="clearFieldError('captcha')" @keydown.enter="confirmCaptcha" />
          </div>
          <button type="button" class="captcha-canvas-btn" title="看不清？点击刷新" @click="refreshCaptcha">
            <img :src="captchaImage" alt="点击刷新验证码" />
          </button>
        </div>
        <p v-if="errors.captcha" class="error">{{ errors.captcha }}</p>
        <div class="captcha-actions">
          <button type="button" class="btn-secondary" @click="captchaOpen = false">取消</button>
          <button type="button" class="submit" @click="confirmCaptcha">确定</button>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
const REMEMBER_KEY = 'cms_login_remember_account'
const CONNECTED_COUNT_TARGET = 100

export default {
  name: 'Register',
  data() {
    return {
      mode: 'register',
      step: 1,
      stepTitles: ['', '请填写联系人信息', '请设置你的登陆密码'],
      registerId: '',
      verifyTicket: '',
      verifiedMobile: '',
      registering: false,
      account: '',
      password: '',
      phone: '',
      code: '',
      name: '',
      company: '',
      confirmPassword: '',
      showPassword: false,
      rememberAccount: false,
      countdown: 0,
      sendTip: '',
      submitting: false,
      submitted: false,
      captchaOpen: false,
      captchaImage: '',
      captchaId: '',
      captchaInput: '',
      errors: {
        account: '',
        password: '',
        phone: '',
        code: '',
        name: '',
        company: '',
        confirm: '',
        captcha: ''
      },
      timer: null,
      connectedCount: 0,
      countFrame: null
    }
  },
  computed: {
    formattedConnectedCount() {
      return this.connectedCount + 'w+'
    }
  },
  mounted() {
    this.restoreRemember()
    this.startConnectedCountAnimation()
    if (this.$route.query.mode === 'register') {
      this.mode = 'register'
    }
    if (this.mode === 'register') {
      this.beginRegister()
    }
  },
  beforeDestroy() {
    if (this.timer) clearInterval(this.timer)
    if (this.countFrame) cancelAnimationFrame(this.countFrame)
  },
  methods: {
    startConnectedCountAnimation() {
      if (window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
        this.connectedCount = CONNECTED_COUNT_TARGET
        return
      }
      const duration = 1600
      const startTime = performance.now()
      const step = now => {
        const progress = Math.min((now - startTime) / duration, 1)
        const eased = 1 - Math.pow(1 - progress, 3)
        this.connectedCount = Math.floor(CONNECTED_COUNT_TARGET * eased)
        if (progress < 1) {
          this.countFrame = requestAnimationFrame(step)
        } else {
          this.connectedCount = CONNECTED_COUNT_TARGET
          this.countFrame = null
        }
      }
      this.countFrame = requestAnimationFrame(step)
    },
    restoreRemember() {
      try {
        const saved = localStorage.getItem(REMEMBER_KEY)
        if (!saved) return
        this.account = saved
        this.rememberAccount = true
      } catch (e) {
        // ignore
      }
    },
    persistRemember() {
      try {
        if (this.rememberAccount) {
          localStorage.setItem(REMEMBER_KEY, this.account)
        } else {
          localStorage.removeItem(REMEMBER_KEY)
        }
      } catch (e) {
        // ignore
      }
    },
    switchMode(next) {
      if (next === this.mode) return
      this.mode = next
      this.clearErrors()
      this.sendTip = ''
      this.countdown = 0
      this.captchaOpen = false
      if (next === 'register') {
        this.step = 1
        this.submitted = false
        this.phone = ''
        this.code = ''
        this.name = ''
        this.company = ''
        this.password = ''
        this.confirmPassword = ''
        this.beginRegister()
      }
      if (this.timer) {
        clearInterval(this.timer)
        this.timer = null
      }
    },
    clearErrors() {
      this.errors = {
        account: '',
        password: '',
        phone: '',
        code: '',
        name: '',
        company: '',
        confirm: '',
        captcha: ''
      }
    },
    clearFieldError(key) {
      this.errors[key] = ''
    },
    beginRegister(done) {
      this.registerId = ''
      this.verifiedMobile = ''
      this.verifyTicket = ''
      this.$http
        .post(API.registerBegin, {}, true)
        .then(res => {
          if (res && res.code == 200 && res.data && res.data.registerId) {
            this.registerId = res.data.registerId
            if (typeof done === 'function') done()
          } else {
            this.$message.error((res && res.msg) || '注册初始化失败，请刷新页面重试')
          }
        })
        .catch(() => {
          this.$message.error('注册初始化失败，请稍后重试')
        })
    },
    fetchCaptcha() {
      if (!this.registerId) {
        this.beginRegister(() => this.fetchCaptcha())
        return
      }
      this.$http
        .get(API.registerCaptcha, { registerId: this.registerId }, true)
        .then(res => {
          if (res && res.code == 200 && res.data && res.data.image) {
            this.captchaId = res.data.captchaId
            this.captchaImage = res.data.image
          } else {
            this.$message.error((res && res.msg) || '图形验证码获取失败')
          }
        })
        .catch(() => {
          this.$message.error('图形验证码获取失败，请稍后重试')
        })
    },
    refreshCaptcha() {
      this.captchaInput = ''
      this.errors.captcha = ''
      this.fetchCaptcha()
    },
    openCaptcha() {
      if (this.countdown > 0 || this.registering) return
      this.sendTip = ''
      this.errors.phone = ''
      if (!/^1[3-9]\d{9}$/.test(this.phone.trim())) {
        this.errors.phone = '请先输入正确的 11 位手机号'
        return
      }
      this.captchaOpen = true
      this.refreshCaptcha()
    },
    confirmCaptcha() {
      const captcha = this.captchaInput.trim()
      if (!captcha) {
        this.errors.captcha = '请输入图形验证码'
        return
      }
      if (!this.registerId) {
        this.beginRegister(() => this.doSendSms(captcha))
        return
      }
      this.doSendSms(captcha)
    },
    doSendSms(captcha) {
      this.$http
        .post(API.registerSendSmsCode, {
          registerId: this.registerId,
          mobile: this.phone.trim(),
          captchaId: this.captchaId,
          captcha: captcha
        }, true)
        .then(res => {
          if (res && res.code == 200) {
            this.captchaOpen = false
            this.errors.captcha = ''
            this.startCountdown()
          } else {
            this.errors.captcha = (res && res.msg) || '验证码不正确，请重新输入'
            this.captchaInput = ''
            this.fetchCaptcha()
          }
        })
        .catch(() => {
          this.errors.captcha = '短信发送失败，请稍后重试'
          this.captchaInput = ''
          this.fetchCaptcha()
        })
    },
    startCountdown() {
      this.sendTip = '验证码已发送，请查收短信'
      if (this.timer) clearInterval(this.timer)
      this.countdown = 60
      this.timer = setInterval(() => {
        if (this.countdown <= 1) {
          clearInterval(this.timer)
          this.timer = null
          this.countdown = 0
        } else {
          this.countdown -= 1
        }
      }, 1000)
    },
    validateStep(step) {
      this.clearErrors()
      if (step === 1) {
        if (!/^1[3-9]\d{9}$/.test(this.phone.trim())) {
          this.errors.phone = '请输入正确的 11 位手机号'
        }
        if (!/^\d{6}$/.test(this.code.trim())) {
          this.errors.code = '请输入 6 位数字短信验证码'
        }
      }
      if (step === 2) {
        if (this.name.trim().length < 2) {
          this.errors.name = '请输入联系人姓名（至少 2 个字）'
        }
        if (this.company.trim().length < 2) {
          this.errors.company = '请输入公司名称'
        }
      }
      if (step === 3) {
        if (this.password.length < 6) {
          this.errors.password = '请设置至少 6 位登陆密码'
        }
        if (!this.confirmPassword || this.confirmPassword !== this.password) {
          this.errors.confirm = '两次输入的密码不一致'
        }
      }
      const self = this
      return !Object.keys(this.errors).some(key => Boolean(self.errors[key]))
    },
    nextStep() {
      if (!this.validateStep(this.step) || this.registering) return
      if (this.step === 1 && this.verifiedMobile === this.phone.trim()) {
        this.step = 2
        return
      }
      this.registering = true
      if (this.step === 1) {
        this.$http
          .post(API.registerStep1, {
            registerId: this.registerId,
            mobile: this.phone.trim(),
            code: this.code.trim()
          }, true)
          .then(res => {
            this.registering = false
            if (res && res.code == 200) {
              if (res.data && res.data.ticket) this.verifyTicket = res.data.ticket
              this.verifiedMobile = this.phone.trim()
              this.clearErrors()
              this.step = 2
            } else {
              this.errors.code = (res && res.msg) || '短信验证码校验失败'
            }
          })
          .catch(() => {
            this.registering = false
            this.$message.error('验证失败，请稍后重试')
          })
      } else if (this.step === 2) {
        this.$http
          .post(API.registerStep2, {
            registerId: this.registerId,
            name: this.name.trim(),
            company: this.company.trim()
          }, true)
          .then(res => {
            this.registering = false
            if (res && res.code == 200) {
              this.clearErrors()
              this.step = 3
            } else {
              this.$message.error((res && res.msg) || '信息保存失败')
            }
          })
          .catch(() => {
            this.registering = false
            this.$message.error('信息保存失败，请稍后重试')
          })
      } else {
        this.registering = false
      }
    },
    prevStep() {
      this.clearErrors()
      this.step = Math.max(this.step - 1, 1)
    },
    finishRegister() {
      if (!this.validateStep(3) || this.registering) return
      this.registering = true
      this.$http
        .post(API.registerSubmit, {
          registerId: this.registerId,
          password: this.password,
          confirmPassword: this.confirmPassword
        }, true)
        .then(res => {
          this.registering = false
          if (res && res.code == 200) {
            this.submitted = true
          } else {
            this.$message.error((res && res.msg) || '注册提交失败')
          }
        })
        .catch(() => {
          this.registering = false
          this.$message.error('注册提交失败，请稍后重试')
        })
    },
    onSubmit() {
      if (this.mode === 'login') {
        this.login()
      }
    },
    login() {
      this.clearErrors()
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
          name: this.account.trim(),
          password: this.password
        })
        .then(res => {
          if (res.code == 200) {
            this.persistRemember()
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
    }
  }
}
</script>

<style scoped lang="scss">
.login-page {
  --ink: #1a2332;
  --muted: #6b7785;
  --line: #e6ebf0;
  --panel: #ffffff;
  --green: #10b35a;
  --green-light: #56cc82;
  --green-dark: #088c47;
  --green-soft: #e9fbf1;
  --login-panel-h: 420px;

  * {
    box-sizing: border-box;
  }

  position: relative;
  width: 100%;
  height: 100%;
  min-height: 100vh;
  overflow: auto;
  color: var(--ink);
  font-family: 'PingFang SC', 'Hiragino Sans GB', 'Segoe UI', 'Microsoft YaHei', sans-serif;
  background: linear-gradient(180deg, #eaf1f8 0%, #f5f8fb 46%, #eef4f8 100%);
}

.login-ambient {
  position: absolute;
  inset: 0;
  pointer-events: none;
  background:
    radial-gradient(ellipse 58% 48% at 24% 46%, rgba(120, 168, 220, 0.16), transparent 70%),
    radial-gradient(ellipse 42% 36% at 78% 28%, rgba(16, 179, 90, 0.07), transparent 66%),
    radial-gradient(ellipse 55% 42% at 68% 88%, rgba(255, 255, 255, 0.95), transparent 72%);
}

.login-shell {
  position: relative;
  z-index: 1;
  min-height: 100vh;
  display: grid;
  grid-template-columns: minmax(0, 55fr) minmax(380px, 45fr);
  align-items: center;
}

.login-visual {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 48px 12px 48px 48px;
}

.login-visual-inner {
  width: 100%;
  max-width: 560px;
}

.login-visual-badge {
  display: inline-flex;
  align-items: center;
  margin-top: 18px;
  padding: 5px 14px;
  border: 1px solid rgba(16, 179, 90, 0.22);
  border-radius: 999px;
  background: rgba(255, 255, 255, 0.72);
  color: var(--green-dark);
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.04em;
}

.login-visual-brand {
  margin-top: 14px;
  margin-bottom: 16px;
  max-width: 520px;
}

.login-visual-name {
  margin: 2px 0 0;
  font-size: 30px;
  line-height: 1.25;
  font-weight: 700;
  letter-spacing: -0.02em;
  color: var(--ink);
}

.login-visual-desc {
  margin: 10px 0 0;
  max-width: 430px;
  font-size: 14px;
  line-height: 1.7;
  font-weight: 400;
  color: var(--muted);
  white-space: normal;
}

.login-visual-stage {
  position: relative;
  width: 100%;
  height: var(--login-panel-h);
  display: flex;
  align-items: center;
}

.feature-panel {
  width: 100%;
  max-width: 520px;
  padding: 26px 28px;
  border: 1px solid rgba(226, 232, 240, 0.9);
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.86);
  box-shadow: 0 12px 32px rgba(26, 35, 50, 0.06);
  backdrop-filter: blur(8px);
}

.feature-item {
  display: flex;
  align-items: flex-start;
  gap: 16px;
}

.feature-item + .feature-item {
  margin-top: 22px;
  padding-top: 22px;
  border-top: 1px solid #edf1f5;
}

.feature-icon {
  width: 44px;
  height: 44px;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 12px;
  background: linear-gradient(135deg, var(--green), var(--green-dark));
  color: #fff;
  box-shadow: 0 8px 18px rgba(16, 179, 90, 0.2);

  svg {
    width: 20px;
    height: 20px;
  }
}

.feature-copy h3 {
  margin: 0;
  color: var(--ink);
  font-size: 15px;
  font-weight: 600;
  line-height: 1.5;
}

.feature-copy p {
  margin: 6px 0 0;
  color: var(--muted);
  font-size: 13px;
  line-height: 1.7;
}

.login-visual-stage-scale {
  position: relative;
  width: 560px;
  height: 400px;
  transform: scale(0.8);
  transform-origin: left center;
  flex-shrink: 0;
}

.login-floor {
  position: absolute;
  left: 6%;
  right: 6%;
  bottom: 10px;
  height: 90px;
  pointer-events: none;
}

.login-floor__ring {
  position: absolute;
  left: 50%;
  top: 50%;
  width: 78%;
  height: 34px;
  transform: translate(-50%, -50%);
  border: 1px solid rgba(120, 160, 200, 0.28);
  border-radius: 50%;
}

.login-floor__ring--mid {
  width: 54%;
  height: 22px;
  border-color: rgba(16, 179, 90, 0.18);
}

.login-floor__glow {
  position: absolute;
  left: 18%;
  right: 18%;
  bottom: 18px;
  height: 36px;
  border-radius: 50%;
  background: radial-gradient(ellipse at center, rgba(16, 179, 90, 0.14), transparent 72%);
  filter: blur(10px);
}

.float-card {
  position: absolute;
  background: #fff;
  border: 1px solid #e8eef4;
  border-radius: 16px;
  box-shadow: 0 8px 24px rgba(26, 35, 50, 0.06), 0 2px 6px rgba(26, 35, 50, 0.04);
  overflow: hidden;
}

.float-card--sku {
  left: 6%;
  top: 36px;
  width: 318px;
  padding: 14px;
  animation: float-y 6.8s ease-in-out infinite;
  z-index: 3;
}

.float-card--stock {
  right: 6%;
  top: 64px;
  width: 196px;
  padding: 12px 14px;
  animation: float-y 7.4s ease-in-out infinite;
  animation-delay: -1.2s;
  z-index: 4;
}

.float-card--ops {
  left: 12%;
  bottom: 48px;
  width: 228px;
  padding: 12px 14px 10px;
  animation: float-y 7s ease-in-out infinite;
  animation-delay: -2.4s;
  z-index: 2;
}

.float-card--config {
  right: 10%;
  bottom: 84px;
  width: 188px;
  padding: 12px 14px;
  animation: float-y 7.4s ease-in-out infinite;
  animation-delay: -0.6s;
  z-index: 5;
}

.float-card__head {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 12px;
  font-size: 13px;
  font-weight: 600;
  color: var(--ink);
}

.float-card__head em {
  margin-left: auto;
  font-style: normal;
  font-size: 11px;
  font-weight: 400;
  color: var(--muted);
  letter-spacing: 0.04em;
}

.float-desc {
  margin: 0;
  font-size: 13px;
  line-height: 1.7;
  color: var(--muted);
}

.float-card__dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--green);
  box-shadow: 0 0 0 3px rgba(16, 179, 90, 0.15);
  flex-shrink: 0;
}

.float-card__dot--teal {
  background: #2bb3a3;
  box-shadow: 0 0 0 3px rgba(43, 179, 163, 0.15);
}

.float-card__dot--amber {
  background: #f0a020;
  box-shadow: 0 0 0 3px rgba(240, 160, 32, 0.15);
}

.float-card__dot--blue {
  background: #5b8def;
  box-shadow: 0 0 0 3px rgba(91, 141, 239, 0.15);
}

.float-card__rows {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.float-row {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px;
  border-radius: 10px;
  background: #f5f8fb;
}

.float-thumb {
  width: 36px;
  height: 36px;
  border-radius: 8px;
  flex-shrink: 0;
  background: linear-gradient(145deg, #b7e8c8, #6ecf91);
}

.float-thumb--alt {
  background: linear-gradient(145deg, #ffd0c4, #f08a6e);
}

.float-row__meta {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.float-row__meta strong {
  font-size: 13px;
  font-weight: 600;
  color: var(--ink);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.float-row__meta small {
  font-size: 11px;
  color: var(--muted);
}

.float-tag {
  flex-shrink: 0;
  padding: 2px 8px;
  border-radius: 6px;
  font-size: 11px;
  font-weight: 500;
}

.float-tag--ok {
  color: var(--green-dark);
  background: var(--green-soft);
}

.float-tag--warn {
  color: #b7791f;
  background: #fff6e5;
}

.float-metric {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 10px;
}

.float-metric small {
  display: block;
  font-size: 11px;
  color: var(--muted);
  margin-bottom: 4px;
}

.float-metric strong {
  font-size: 22px;
  font-weight: 700;
  letter-spacing: -0.02em;
  color: var(--ink);
  line-height: 1.1;
}

.float-note {
  margin: 10px 0 0;
  color: var(--muted);
  font-size: 11px;
  line-height: 1.5;
}

.float-spark {
  width: 88px;
  height: 36px;
  flex-shrink: 0;
}

.float-spark svg {
  width: 100%;
  height: 100%;
  display: block;
}

.float-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.float-list li {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 12px;
  color: #445064;
}

.float-list i {
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #94a3b8;
  flex-shrink: 0;
}

.float-list i.is-green {
  background: var(--green);
}

.float-list i.is-blue {
  background: #5b8def;
}

.float-list span {
  flex: 1;
}

.float-list b {
  font-weight: 600;
  color: var(--ink);
}

.float-chips {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

.float-chips span {
  padding: 4px 8px;
  border-radius: 6px;
  background: #f3f6fa;
  border: 1px solid #e7edf3;
  font-size: 11px;
  font-weight: 400;
  color: #445064;
}

.float-links {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 1;
}

@keyframes float-y {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-8px); }
}

.login-panel-wrap {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 40px 56px 40px 24px;
}

.login-panel {
  width: 100%;
  max-width: 420px;
  min-height: var(--login-panel-h);
  padding: 36px 36px 28px;
  background: var(--panel);
  border: 1px solid rgba(226, 232, 240, 0.95);
  border-radius: 16px;
  box-shadow: 0 1px 2px rgba(15, 23, 42, 0.04), 0 18px 44px rgba(15, 23, 42, 0.07);
  transform: translateX(-110px);
}

.auth-tabs {
  display: flex;
  border-bottom: 1px solid var(--line);
  margin-bottom: 18px;
}

.auth-tab {
  position: relative;
  height: 40px;
  padding: 0 14px;
  border: 0;
  background: transparent;
  color: var(--muted);
  font-size: 14px;
  font-weight: 400;
  transition: color 0.2s ease;

  &:hover {
    color: var(--green);
  }

  &.active {
    color: var(--green);

    &::after {
      content: '';
      position: absolute;
      left: 0;
      right: 0;
      bottom: -1px;
      height: 2px;
      border-radius: 1px;
      background: var(--green);
    }
  }
}

.login-form .field + .field {
  margin-top: 16px;
}

.field-label {
  display: block;
  margin-bottom: 6px;
  color: #475569;
  font-size: 14px;
  font-weight: 500;
}

.input-wrap {
  position: relative;
}

.field-icon {
  position: absolute;
  left: 14px;
  top: 50%;
  transform: translateY(-50%);
  width: 16px;
  height: 16px;
  color: #94a3b8;
  pointer-events: none;
}

.input {
  width: 100%;
  height: 46px;
  border: 1px solid #d8dee6;
  border-radius: 2px;
  padding: 0 14px 0 38px;
  font-size: 14px;
  color: var(--ink);
  background: #fff;
  outline: none;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;

  &::placeholder {
    color: #9aa7b4;
  }

  &:hover {
    border-color: #c1cbd6;
  }

  &:focus {
    border-color: var(--green);
    box-shadow: 0 0 0 1px var(--green);
  }

  &.has-suffix {
    padding-right: 86px;
  }
}

.error {
  margin: 6px 0 0;
  font-size: 12px;
  color: #dc2626;
}

.tip {
  margin: 6px 0 0;
  font-size: 12px;
  color: var(--green-dark);
}

.remember-row {
  margin: -2px 0 4px;

  /deep/ .el-checkbox__label {
    color: #445064;
    font-size: 13px;
    font-weight: 400;
  }

  /deep/ .el-checkbox__input.is-checked .el-checkbox__inner {
    background-color: var(--green);
    border-color: var(--green);
  }

  /deep/ .el-checkbox__input.is-checked + .el-checkbox__label {
    color: var(--green);
  }
}

.send-btn {
  position: absolute;
  right: 8px;
  top: 50%;
  transform: translateY(-50%);
  height: 30px;
  border: 0;
  border-radius: 2px;
  padding: 0 10px;
  background: var(--green-soft);
  color: var(--green-dark);
  font-size: 12px;
  font-weight: 400;

  &:hover {
    background: #d9f5e5;
  }

  &.disabled {
    background: #f1f5f9;
    color: #94a3b8;
    cursor: not-allowed;
  }
}

.eye-btn {
  position: absolute;
  right: 14px;
  top: 50%;
  transform: translateY(-50%);
  border: 0;
  padding: 0;
  background: transparent;
  color: #94a3b8;
  display: flex;
  align-items: center;

  &:hover {
    color: var(--green);
  }
}

.input.invalid {
  border-color: #dc2626;
}

.register-body {
  margin-top: 18px;
}

.step-title {
  margin: 18px 0 0;
  font-size: 16px;
  font-weight: 600;
  color: var(--ink);
}

.step-actions {
  display: flex;
  gap: 12px;
  margin-top: 20px;

  .submit {
    flex: 2;
    margin-top: 0;
  }
}

.btn-secondary {
  flex: 1;
  height: 46px;
  border: 1px solid var(--line);
  border-radius: 2px;
  background: #fff;
  color: var(--muted);
  font-size: 14px;

  &:hover {
    border-color: var(--green);
    color: var(--green);
  }
}

.register-success {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 32px 0;
  text-align: center;
}

.register-success__icon {
  width: 56px;
  height: 56px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  background: var(--green-soft);
  color: var(--green);
}

.register-success__title {
  margin: 18px 0 0;
  font-size: 18px;
  font-weight: 700;
  color: var(--ink);
}

.register-success__desc {
  margin: 8px 0 20px;
  color: var(--muted);
  font-size: 13px;
  line-height: 1.6;
}

.captcha-mask {
  position: fixed;
  inset: 0;
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
  background: rgba(10, 29, 26, 0.45);
}

.captcha-dialog {
  width: 100%;
  max-width: 360px;
  padding: 22px;
  border-radius: 12px;
  background: #fff;
  box-shadow: 0 24px 60px rgba(10, 29, 26, 0.25);
}

.captcha-dialog__head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  color: var(--ink);
  font-size: 16px;
}

.captcha-close {
  border: 0;
  background: transparent;
  color: var(--muted);
  font-size: 22px;
  line-height: 1;
}

.captcha-dialog__desc {
  margin: 12px 0 16px;
  color: var(--muted);
  font-size: 13px;
  line-height: 1.6;
}

.captcha-row {
  display: flex;
  gap: 10px;

  .input-wrap {
    flex: 1;
  }
}

.captcha-canvas-btn {
  flex-shrink: 0;
  height: 46px;
  padding: 0;
  border: 1px solid var(--line);
  border-radius: 2px;
  background: #fff;
  line-height: 0;

  img {
    display: block;
    width: 120px;
    height: 44px;
    object-fit: cover;
  }
}

.captcha-actions {
  display: flex;
  gap: 12px;
  margin-top: 18px;

  .submit {
    flex: 2;
    margin-top: 0;
  }
}

.submit {
  width: 100%;
  height: 46px;
  margin-top: 16px;
  border: 0;
  border-radius: 2px;
  background: var(--green);
  color: #fff;
  font-size: 15px;
  font-weight: 400;
  letter-spacing: 0.04em;
  box-shadow: none;
  transition: background 0.2s ease;

  &:hover,
  &:focus {
    background: var(--green-light);
  }

  &:active {
    background: var(--green-dark);
  }

  &:disabled {
    background: #d9e2ec;
    color: #8b98a5;
    cursor: not-allowed;
  }
}

.switch-line {
  margin: 18px 0 0;
  text-align: center;
  color: #94a3b8;
  font-size: 12px;
}

.switch-btn {
  margin-left: 4px;
  padding: 0;
  border: 0;
  background: transparent;
  color: var(--green);
  font-size: 12px;
  font-weight: 500;

  &:hover {
    color: var(--green-dark);
  }
}

@media (max-width: 1080px) {
  .login-shell {
    grid-template-columns: 1fr;
  }

  .login-visual {
    display: none;
  }

  .login-panel-wrap {
    min-height: 100vh;
    padding: 48px 20px 40px;
    justify-content: center;
  }

  .login-panel {
    padding: 28px 24px 22px;
    min-height: 0;
    transform: none;
  }
}

.login-visual-brand {
  margin-top: 8px;
  margin-bottom: 8px;
}

.login-visual-stage {
  margin-top: -18px;
}

.login-visual.is-login .login-visual-stage {
  margin-top: -24px;
}

.login-visual-stage-scale {
  transform: scale(1);
}

.float-card--sku {
  left: 4%;
  right: auto;
  top: 28px;
  bottom: auto;
  width: 330px;
}

.float-card--stock {
  left: auto;
  right: 4%;
  top: 68px;
  bottom: auto;
  width: 240px;
}

.float-card--ops {
  left: 8%;
  right: auto;
  top: auto;
  bottom: 28px;
  width: 230px;
}

.float-card--config {
  left: auto;
  right: 4%;
  top: auto;
  bottom: 20px;
  width: 250px;
}

.float-card__head {
  font-size: 15px;
}

.float-row__meta strong {
  font-size: 15px;
}

.float-row__meta small {
  font-size: 12px;
}

.float-note {
  font-size: 12px;
}

.float-metric strong {
  font-size: 24px;
  letter-spacing: -0.04em;
  white-space: nowrap;
}

.metric-count {
  display: inline-block;
  animation: count-pop 1.6s ease-out;
}

.float-spark {
  width: 72px;
}

@keyframes count-pop {
  0% { opacity: 0.4; transform: translateY(4px) scale(0.96); }
  100% { opacity: 1; transform: translateY(0) scale(1); }
}

.float-list li {
  font-size: 14px;
}

.float-chips span {
  font-size: 12px;
}

@media (prefers-reduced-motion: reduce) {
  .float-card--sku,
  .float-card--stock,
  .float-card--ops,
  .float-card--config,
  .metric-count {
    animation: none;
  }
}
</style>
