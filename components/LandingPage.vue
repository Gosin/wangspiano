<script setup>
const props = defineProps({
  locale: {
    type: String,
    default: 'en',
    validator: (value) => ['en', 'zh'].includes(value)
  }
})

const site = 'https://wangspiano.com'
const email = 'wang.pianoland@gmail.com'

const copy = {
  en: {
    title: "Wang's Piano 王的琴 · Piano Lessons in Champaign, IL",
    description:
      "Wang's Piano is Xuejiao Wang's home piano studio in Champaign, Illinois. Patient, playful lessons for young beginners — adult students welcome. Email wang.pianoland@gmail.com.",
    langSwitch: '中文',
    emailCta: 'Email Mrs. Wang',
    heroEyebrow: 'A home piano studio in Champaign, Illinois',
    heroTitle: 'Learn piano in a place that feels like home.',
    heroLede:
      "Wang's Piano is Xuejiao Wang's home studio. She teaches young children their first notes — and welcomes adults who've always wanted to learn.",
    pianoHint: 'Go ahead — play a note.',
    pianoHintSub: 'Every pianist starts with one.',
    play: 'Play',
    aboutEyebrow: 'Your teacher',
    aboutTitle: 'Meet Xuejiao Wang',
    aboutParagraphs: [
      "Xuejiao Wang (王雪姣) has been at the piano since she was four — the same age as many of her students when they begin. She earned her bachelor's degree at the National Academy of Chinese Theatre Arts in Beijing and her master's at New York University, and has performed on many occasions in China and abroad. She now teaches from her home in Champaign.",
      "She's happiest working with young beginners: small hands, short attention spans, and the moment a song clicks for the very first time. Adult students — starting fresh or returning after years away — are always welcome too."
    ],
    glanceTitle: 'At a glance',
    glance: [
      {
        label: "Bachelor's degree",
        value: 'National Academy of Chinese Theatre Arts, Beijing'
      },
      { label: "Master's degree", value: 'New York University' },
      { label: 'At the piano', value: 'Since the age of four' },
      { label: 'Performance', value: 'Has performed in China and abroad' },
      { label: 'Studio', value: 'Her home in Champaign, Illinois' }
    ],
    lessonsEyebrow: 'Lessons',
    lessonsTitle: 'Who she teaches',
    lessons: [
      {
        title: 'Young beginners',
        body: 'Playful, patient first lessons that build good habits early — posture, rhythm, reading, and the joy of playing a song you already know by heart.'
      },
      {
        title: 'Adult learners',
        body: 'Starting from zero, or coming back to the piano after years away? Lessons move at your pace and fit around your life.'
      }
    ],
    noteBefore: 'Lessons are one-on-one at the studio. ',
    noteLink: 'Email Mrs. Wang',
    noteAfter: ' to ask about availability, scheduling, and rates — she replies personally.',
    helloTitle: 'Say hello',
    helloLede:
      "Tell Mrs. Wang a little about yourself — or your child — and she'll get back to you.",
    footerPlace: 'Piano lessons at home in Champaign, Illinois'
  },
  zh: {
    title: "王的琴 Wang's Piano · 香槟家庭钢琴课",
    description:
      '王的琴是王雪姣老师位于伊利诺伊州香槟市的家庭钢琴工作室。耐心、有趣的钢琴启蒙课，也欢迎成人学生。咨询邮箱 wang.pianoland@gmail.com。',
    langSwitch: 'English',
    emailCta: '给王老师写邮件',
    heroEyebrow: '伊利诺伊州香槟市 · 家庭钢琴工作室',
    heroTitle: '在像家一样的地方学琴。',
    heroLede:
      '王的琴是王雪姣老师的家庭钢琴工作室。她带小朋友弹出人生的第一个音符，也欢迎一直想学琴的大人。',
    pianoHint: '来，弹一个音试试。',
    pianoHintSub: '每位钢琴家都从第一个音开始。',
    play: '弹奏',
    aboutEyebrow: '你的老师',
    aboutTitle: '认识王雪姣',
    aboutParagraphs: [
      '王老师四岁起就坐在钢琴前——和她许多学生开始学琴时差不多大。她本科毕业于中国戏曲学院，硕士毕业于纽约大学，曾多次在中国及海外登台演出，现在在香槟的家中教琴。',
      '她最喜欢带小小初学者：小小的手、不长的专注力，还有一首曲子第一次弹顺时的那个瞬间。零基础或想重拾钢琴的成年学生同样欢迎。'
    ],
    glanceTitle: '简介',
    glance: [
      { label: '本科', value: '中国戏曲学院（北京）' },
      { label: '硕士', value: '纽约大学' },
      { label: '琴龄', value: '四岁至今' },
      { label: '演出', value: '多次在中国及海外登台' },
      { label: '工作室', value: '伊利诺伊州香槟市家中' }
    ],
    lessonsEyebrow: '课程',
    lessonsTitle: '教哪些学生',
    lessons: [
      {
        title: '小小初学者',
        body: '有耐心、有趣味的启蒙课，从一开始就养成好习惯——坐姿、节奏、识谱，还有弹出一首熟悉旋律的快乐。'
      },
      {
        title: '成人学生',
        body: '从零开始，或多年后想重拾钢琴？课程按你的节奏进行，也配合你的生活安排。'
      }
    ],
    noteBefore: '课程为一对一，在工作室进行。欢迎',
    noteLink: '发邮件给王老师',
    noteAfter: '，咨询时间安排与费用——她会亲自回复。',
    helloTitle: '打个招呼',
    helloLede: '简单介绍一下你自己，或你的孩子，王老师会尽快回复你。',
    footerPlace: '伊利诺伊州香槟市 · 家庭钢琴课'
  }
}

const t = copy[props.locale]
const path = props.locale === 'zh' ? '/zh' : '/'
const otherPath = props.locale === 'zh' ? '/' : '/zh'
const canonical = site + path

const structuredData = {
  '@context': 'https://schema.org',
  '@type': ['LocalBusiness', 'EducationalOrganization'],
  '@id': `${site}/#studio`,
  name: "Wang's Piano",
  alternateName: '王的琴',
  url: site,
  email,
  description: copy.en.description,
  image: `${site}/og-image.png`,
  address: {
    '@type': 'PostalAddress',
    addressLocality: 'Champaign',
    addressRegion: 'IL',
    addressCountry: 'US'
  },
  areaServed: 'Champaign–Urbana, Illinois',
  knowsLanguage: ['en', 'zh'],
  founder: {
    '@type': 'Person',
    name: 'Xuejiao Wang',
    alternateName: '王雪姣',
    jobTitle: 'Piano Teacher',
    alumniOf: [
      {
        '@type': 'CollegeOrUniversity',
        name: 'National Academy of Chinese Theatre Arts'
      },
      { '@type': 'CollegeOrUniversity', name: 'New York University' }
    ]
  }
}

useHead({
  htmlAttrs: { lang: props.locale === 'zh' ? 'zh-CN' : 'en' },
  title: t.title,
  link: [
    { rel: 'canonical', href: canonical },
    { rel: 'alternate', hreflang: 'en', href: `${site}/` },
    { rel: 'alternate', hreflang: 'zh', href: `${site}/zh` },
    { rel: 'alternate', hreflang: 'x-default', href: `${site}/` },
    { rel: 'icon', type: 'image/x-icon', href: '/favicon.ico' },
    { rel: 'icon', href: '/favicon-32x32.png' },
    { rel: 'icon', href: '/favicon-16x16.png' },
    { rel: 'apple-touch-icon', href: '/apple-touch-icon.png' },
    { rel: 'preconnect', href: 'https://fonts.googleapis.com' },
    { rel: 'preconnect', href: 'https://fonts.gstatic.com', crossorigin: '' },
    {
      rel: 'stylesheet',
      href: 'https://fonts.googleapis.com/css2?family=Young+Serif&family=Karla:wght@400;500;700&display=swap'
    },
    {
      rel: 'stylesheet',
      href: 'https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@600&text=%E7%8E%8B%E7%9A%84%E7%90%B4&display=swap'
    }
  ],
  script: [
    {
      type: 'application/ld+json',
      innerHTML: JSON.stringify(structuredData)
    }
  ]
})

useSeoMeta({
  description: t.description,
  ogTitle: t.title,
  ogDescription: t.description,
  ogUrl: canonical,
  ogSiteName: "Wang's Piano 王的琴",
  ogType: 'website',
  ogLocale: props.locale === 'zh' ? 'zh_CN' : 'en_US',
  ogLocaleAlternate: props.locale === 'zh' ? 'en_US' : 'zh_CN',
  ogImage: `${site}/og-image.png`,
  ogImageWidth: 1200,
  ogImageHeight: 630,
  twitterCard: 'summary_large_image',
  twitterTitle: t.title,
  twitterDescription: t.description,
  twitterImage: `${site}/og-image.png`
})

const whiteKeys = [
  { label: 'C', freq: 261.63 },
  { label: 'D', freq: 293.66 },
  { label: 'E', freq: 329.63 },
  { label: 'F', freq: 349.23 },
  { label: 'G', freq: 392.0 },
  { label: 'A', freq: 440.0 },
  { label: 'B', freq: 493.88 },
  { label: 'C', freq: 523.25 }
]

const blackKeys = [
  { label: 'C#', freq: 277.18, left: '9%' },
  { label: 'D#', freq: 311.13, left: '21.5%' },
  { label: 'F#', freq: 369.99, left: '46.5%' },
  { label: 'G#', freq: 415.3, left: '59%' },
  { label: 'A#', freq: 466.16, left: '71.5%' }
]

let audioCtx = null

function getCtx() {
  if (typeof window === 'undefined') return null
  if (!audioCtx) {
    const AC = window.AudioContext || window.webkitAudioContext
    if (!AC) return null
    audioCtx = new AC()
  }
  if (audioCtx.state === 'suspended') audioCtx.resume()
  return audioCtx
}

function playNote(freq) {
  const ctx = getCtx()
  if (!ctx) return
  const now = ctx.currentTime

  const master = ctx.createGain()
  master.gain.setValueAtTime(0.0001, now)
  master.gain.exponentialRampToValueAtTime(0.26, now + 0.012)
  master.gain.exponentialRampToValueAtTime(0.0001, now + 1.8)

  const filter = ctx.createBiquadFilter()
  filter.type = 'lowpass'
  filter.frequency.setValueAtTime(freq * 6, now)
  filter.frequency.exponentialRampToValueAtTime(freq * 1.5, now + 1.2)
  filter.Q.value = 0.4

  filter.connect(master)
  master.connect(ctx.destination)

  const partials = [
    [1, 1],
    [2, 0.3],
    [3, 0.1]
  ]
  for (const [harmonic, level] of partials) {
    const osc = ctx.createOscillator()
    const g = ctx.createGain()
    osc.type = 'sine'
    osc.frequency.setValueAtTime(freq * harmonic, now)
    g.gain.setValueAtTime(level, now)
    osc.connect(g)
    g.connect(filter)
    osc.start(now)
    osc.stop(now + 1.9)
  }
}

function onKeydown(event, freq) {
  if (event.repeat) return
  if (event.key === 'Enter' || event.key === ' ') {
    event.preventDefault()
    playNote(freq)
  }
}
</script>

<template>
  <div class="page">
    <header class="site-header">
      <p v-if="locale === 'en'" class="wordmark">
        Wang's Piano <span class="wordmark-cn" lang="zh">王的琴</span>
      </p>
      <p v-else class="wordmark">
        <span class="wordmark-cn" lang="zh">王的琴</span> Wang's Piano
      </p>
      <div class="header-actions">
        <NuxtLink class="lang-switch" :to="otherPath">{{ t.langSwitch }}</NuxtLink>
        <a class="header-link" :href="`mailto:${email}`">{{ t.emailCta }}</a>
      </div>
    </header>

    <main>
      <section class="hero">
        <p class="eyebrow">{{ t.heroEyebrow }}</p>
        <h1 class="hero-title">{{ t.heroTitle }}</h1>
        <p class="hero-lede">{{ t.heroLede }}</p>
        <div class="hero-actions">
          <a class="btn btn-primary" :href="`mailto:${email}`">{{ t.emailCta }}</a>
          <a class="email-plain" :href="`mailto:${email}`">{{ email }}</a>
        </div>

        <div class="piano-wrap">
          <p class="piano-hint">
            {{ t.pianoHint }} <span class="piano-hint-sub">{{ t.pianoHintSub }}</span>
          </p>
          <div class="piano">
            <div class="piano-felt" aria-hidden="true"></div>
            <div class="piano-keys">
              <button
                v-for="key in whiteKeys"
                :key="key.freq"
                class="key key-white"
                type="button"
                :aria-label="`${t.play} ${key.label}`"
                @pointerdown="playNote(key.freq)"
                @keydown="onKeydown($event, key.freq)"
              ></button>
              <button
                v-for="key in blackKeys"
                :key="key.freq"
                class="key key-black"
                type="button"
                :style="{ left: key.left }"
                :aria-label="`${t.play} ${key.label}`"
                @pointerdown="playNote(key.freq)"
                @keydown="onKeydown($event, key.freq)"
              ></button>
            </div>
          </div>
        </div>
      </section>

      <section class="section about">
        <div class="about-grid">
          <div class="about-text">
            <p class="eyebrow">{{ t.aboutEyebrow }}</p>
            <h2 class="section-title">{{ t.aboutTitle }}</h2>
            <p v-for="(paragraph, i) in t.aboutParagraphs" :key="i">
              {{ paragraph }}
            </p>
          </div>
          <aside class="about-card">
            <h3 class="about-card-title">{{ t.glanceTitle }}</h3>
            <ul class="about-list">
              <li v-for="item in t.glance" :key="item.label">
                <span class="about-list-label">{{ item.label }}</span>
                {{ item.value }}
              </li>
            </ul>
          </aside>
        </div>
      </section>

      <section class="section lessons">
        <p class="eyebrow">{{ t.lessonsEyebrow }}</p>
        <h2 class="section-title">{{ t.lessonsTitle }}</h2>
        <div class="lesson-cards">
          <article v-for="lesson in t.lessons" :key="lesson.title" class="lesson-card">
            <h3 class="lesson-card-title">{{ lesson.title }}</h3>
            <p>{{ lesson.body }}</p>
          </article>
        </div>
        <p class="lessons-note">
          {{ t.noteBefore }}<a :href="`mailto:${email}`">{{ t.noteLink }}</a>{{ t.noteAfter }}
        </p>
      </section>
    </main>

    <footer class="fallboard">
      <h2 class="fallboard-title">{{ t.helloTitle }}</h2>
      <p class="fallboard-lede">{{ t.helloLede }}</p>
      <a class="btn btn-ivory" :href="`mailto:${email}`">{{ email }}</a>
      <div class="fallboard-brand">
        <p class="fallboard-wordmark">Wang's Piano</p>
        <p class="fallboard-cn" lang="zh">王的琴</p>
        <p class="fallboard-place">{{ t.footerPlace }}</p>
      </div>
    </footer>
  </div>
</template>

<style>
:root {
  --ivory: #fbf7ee;
  --ivory-shade: #f2ecdd;
  --key-white: #fffdf6;
  --ink: #23212b;
  --ink-soft: #55515f;
  --felt: #a93429;
  --felt-deep: #7e241d;
  --brass: #b3925a;
  --hairline: rgba(35, 33, 43, 0.14);
  --font-display: 'Young Serif', 'Songti SC', 'SimSun', 'Georgia', serif;
  --font-body: 'Karla', 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei',
    'Helvetica Neue', sans-serif;
  --font-cn: 'Noto Serif SC', 'Songti SC', 'SimSun', serif;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  scroll-behavior: smooth;
}

body {
  background: var(--ivory);
  color: var(--ink);
  font-family: var(--font-body);
  font-size: 1.05rem;
  line-height: 1.7;
  -webkit-font-smoothing: antialiased;
}

a {
  color: var(--felt);
}

:focus-visible {
  outline: 3px solid var(--felt);
  outline-offset: 2px;
}

/* ---------- header ---------- */

.site-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  padding: 1.4rem clamp(1.5rem, 5vw, 3rem);
}

.wordmark {
  font-family: var(--font-display);
  font-size: 1.15rem;
}

.wordmark-cn {
  font-family: var(--font-cn);
  font-weight: 600;
  color: var(--felt);
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 1.1rem;
}

.lang-switch {
  font-family: var(--font-body);
  font-weight: 700;
  font-size: 0.88rem;
  color: var(--ink);
  background: transparent;
  border: 1px solid var(--hairline);
  border-radius: 999px;
  padding: 0.3rem 0.95rem;
  cursor: pointer;
  text-decoration: none;
  transition: border-color 0.15s ease;
}

.lang-switch:hover {
  border-color: var(--felt);
  color: var(--felt);
}

.header-link {
  font-weight: 700;
  font-size: 0.95rem;
  text-decoration: none;
  border-bottom: 2px solid var(--felt);
  padding-bottom: 1px;
}

/* ---------- shared ---------- */

.eyebrow {
  font-size: 0.82rem;
  font-weight: 700;
  letter-spacing: 0.09em;
  text-transform: uppercase;
  color: var(--felt);
  margin-bottom: 1rem;
}

.section-title {
  font-family: var(--font-display);
  font-weight: 400;
  font-size: clamp(1.7rem, 3.5vw, 2.3rem);
  line-height: 1.25;
  margin-bottom: 1.25rem;
}

.section {
  padding: clamp(4rem, 9vw, 6.5rem) clamp(1.5rem, 5vw, 3rem);
}

.btn {
  display: inline-block;
  font-family: var(--font-body);
  font-weight: 700;
  font-size: 1rem;
  text-decoration: none;
  padding: 0.85rem 1.7rem;
  border-radius: 999px;
  transition: transform 0.15s ease, background-color 0.15s ease;
}

.btn:hover {
  transform: translateY(-1px);
}

.btn-primary {
  background: var(--felt);
  color: var(--ivory);
}

.btn-primary:hover {
  background: var(--felt-deep);
}

.btn-ivory {
  background: var(--ivory);
  color: var(--ink);
}

/* ---------- hero ---------- */

.hero {
  text-align: center;
  padding: clamp(3rem, 7vw, 5.5rem) clamp(1.5rem, 5vw, 3rem) 0;
  max-width: 62rem;
  margin: 0 auto;
}

.hero-title {
  font-family: var(--font-display);
  font-weight: 400;
  font-size: clamp(2.3rem, 6vw, 3.9rem);
  line-height: 1.15;
  max-width: 18ch;
  margin: 0 auto 1.4rem;
}

.hero-lede {
  color: var(--ink-soft);
  max-width: 44ch;
  margin: 0 auto 2.2rem;
  font-size: 1.12rem;
}

.hero-actions {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.8rem;
}

.email-plain {
  font-size: 0.95rem;
  color: var(--ink-soft);
  text-decoration-color: var(--hairline);
}

.hero > .eyebrow,
.hero-title,
.hero-lede,
.hero-actions,
.piano-wrap {
  animation: rise 0.7s ease both;
}

.hero-title { animation-delay: 0.06s; }
.hero-lede { animation-delay: 0.12s; }
.hero-actions { animation-delay: 0.18s; }
.piano-wrap { animation-delay: 0.28s; }

@keyframes rise {
  from {
    opacity: 0;
    transform: translateY(14px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* ---------- piano ---------- */

.piano-wrap {
  margin-top: clamp(3rem, 6vw, 4.5rem);
}

.piano-hint {
  font-size: 0.95rem;
  font-weight: 700;
  margin-bottom: 1.1rem;
}

.piano-hint-sub {
  font-weight: 400;
  color: var(--ink-soft);
}

.piano {
  max-width: 40rem;
  margin: 0 auto;
  border-radius: 10px 10px 0 0;
  box-shadow: 0 -1px 0 var(--hairline), 0 18px 40px -18px rgba(35, 33, 43, 0.35);
}

.piano-felt {
  height: 7px;
  border-radius: 10px 10px 0 0;
  background: linear-gradient(to bottom, var(--felt), var(--felt-deep));
}

.piano-keys {
  position: relative;
  display: flex;
  height: clamp(120px, 22vw, 170px);
}

.key {
  border: none;
  cursor: pointer;
  padding: 0;
  transition: transform 0.06s ease;
  touch-action: manipulation;
}

.key-white {
  flex: 1 1 0;
  background: linear-gradient(to bottom, var(--key-white), #f4efe0);
  border-left: 1px solid var(--hairline);
  border-bottom: 1px solid var(--hairline);
  border-radius: 0 0 6px 6px;
}

.key-white:first-child {
  border-left: none;
  border-bottom-left-radius: 8px;
}

.key-white:nth-child(8) {
  border-bottom-right-radius: 8px;
}

.key-black {
  position: absolute;
  top: 0;
  width: 7%;
  height: 62%;
  background: linear-gradient(to bottom, #35323f, var(--ink) 70%);
  border-radius: 0 0 5px 5px;
  box-shadow: 0 3px 4px rgba(35, 33, 43, 0.4);
  z-index: 1;
}

.key:active {
  transform: translateY(3px);
}

.key-white:active {
  background: #efe9d7;
}

/* ---------- about ---------- */

.about-grid {
  max-width: 62rem;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 1.5fr 1fr;
  gap: clamp(2rem, 5vw, 4rem);
  align-items: start;
}

.about-text p + p {
  margin-top: 1rem;
}

.about-card {
  border: 1px solid var(--hairline);
  border-top: 4px solid var(--felt);
  border-radius: 10px;
  padding: 1.6rem 1.7rem;
  background: var(--key-white);
}

.about-card-title {
  font-family: var(--font-display);
  font-weight: 400;
  font-size: 1.15rem;
  margin-bottom: 1rem;
}

.about-list {
  list-style: none;
  font-size: 0.97rem;
}

.about-list li + li {
  margin-top: 0.9rem;
  padding-top: 0.9rem;
  border-top: 1px solid var(--hairline);
}

.about-list-label {
  display: block;
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 0.07em;
  text-transform: uppercase;
  color: var(--felt);
}

/* ---------- lessons ---------- */

.lessons {
  background: var(--ivory-shade);
  text-align: center;
}

.lesson-cards {
  max-width: 52rem;
  margin: 2rem auto 0;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.5rem;
  text-align: left;
}

.lesson-card {
  background: var(--key-white);
  border: 1px solid var(--hairline);
  border-radius: 10px;
  padding: 1.8rem 1.9rem;
}

.lesson-card p {
  color: var(--ink-soft);
  font-size: 0.99rem;
}

.lesson-card-title {
  font-family: var(--font-display);
  font-weight: 400;
  font-size: 1.25rem;
  margin-bottom: 0.7rem;
}

.lessons-note {
  max-width: 46ch;
  margin: 2.2rem auto 0;
  color: var(--ink-soft);
  font-size: 0.99rem;
}

/* ---------- fallboard footer ---------- */

.fallboard {
  background: var(--ink);
  color: var(--ivory);
  text-align: center;
  padding: clamp(4.5rem, 10vw, 7rem) clamp(1.5rem, 5vw, 3rem) 3rem;
}

.fallboard-title {
  font-family: var(--font-display);
  font-weight: 400;
  font-size: clamp(1.8rem, 4vw, 2.5rem);
  margin-bottom: 0.9rem;
}

.fallboard-lede {
  color: rgba(251, 247, 238, 0.75);
  max-width: 40ch;
  margin: 0 auto 2rem;
}

.fallboard-brand {
  margin-top: clamp(4rem, 8vw, 6rem);
  padding-top: 2.5rem;
  border-top: 1px solid rgba(251, 247, 238, 0.15);
}

.fallboard-wordmark {
  font-family: var(--font-display);
  font-size: 1.3rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--brass);
}

.fallboard-cn {
  font-family: var(--font-cn);
  font-weight: 600;
  color: var(--brass);
  margin-top: 0.2rem;
}

.fallboard-place {
  margin-top: 0.9rem;
  font-size: 0.88rem;
  color: rgba(251, 247, 238, 0.55);
}

/* ---------- responsive & motion ---------- */

@media (max-width: 720px) {
  .about-grid,
  .lesson-cards {
    grid-template-columns: 1fr;
  }

  .header-link {
    font-size: 0.88rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }

  .hero > .eyebrow,
  .hero-title,
  .hero-lede,
  .hero-actions,
  .piano-wrap {
    animation: none;
  }

  .btn,
  .key,
  .lang-switch {
    transition: none;
  }
}
</style>
