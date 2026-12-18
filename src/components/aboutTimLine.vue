
<template>
  <div class=" justify-content-center wrapperr">
    <section ref="sectionRef" class=" timeline-sectionn">
      <div class="inner ">
      <div class="timeline-canvas ">

        <!-- SVG مسیر -->
        <svg
            class="timeline-svg"
            :viewBox="viewBox"
            preserveAspectRatio="none"
        >
          <path
              ref="pathRef"
              :d="pathD"
              class="timeline-line"
              fill="none"
          />

          <path
              :d="pathD"
              class="timeline-line-active"
              fill="none"
              :style="{
              strokeDasharray: pathLength,
              strokeDashoffset: pathLength * (1 - progress)
            }"
          />
        </svg>

        <!-- نقطه پایان -->
        <div class="end-block"></div>

        <!-- زنبور -->
        <div class="bee" :style="beeStyle">
<!--          🐝-->
          <img src="/img/bee.png" class="bee" alt="">
        </div>

        <!-- مراحل -->
        <div
            v-for="(item, index) in events"
            :key="index"
            class="event"
            :class="{
            active: activeEvents[index],
            'mobile-event': isMobile
          }"
            :style="eventStyle(item)"
        >

          <!-- چراغ -->
          <div class="node">
            <div class="node-center"></div>
          </div>

          <!-- سال -->
          <div
              class="event-year"
              :style="!isMobile ? {
              left: item.yearX + 'px',
              top: item.yearY + 'px'
            } : {}"
          >
            {{ item.year }}
          </div>

          <!-- محتوا -->
          <div
              class="event-content"
              :style="!isMobile ? {
              left: item.contentX + 'px',
              top: item.contentY + 'px',
              width: item.contentWidth + 'px',
              textAlign: item.align
            } : {}"
          >
            <h3>{{ item.title }}</h3>

            <ul>
              <li
                  v-for="(description, i) in item.description"
                  :key="i"
              >
                {{ description }}
              </li>
            </ul>
          </div>

        </div>

      </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import {
  ref,
  computed,
  onMounted,
  onBeforeUnmount,
  nextTick
} from 'vue'

const sectionRef = ref(null)
const pathRef = ref(null)

const progress = ref(0)
const pathLength = ref(0)

const activeEvents = ref([])

const beePosition = ref({
  x: 120,
  y: 106
})

const isMobile = ref(false)

let rafId = null
let resizeObserver = null
let eventThresholds = []

/*
|--------------------------------------------------------------------------
| مسیر دسکتاپ
|--------------------------------------------------------------------------
*/

const desktopPath = `
  M 120 106
  L 340 106
  L 489 364
  L 340 620
  L 489 875
  L 786 875
  L 935 1132
  L 786 1391
  L 539 1391
`

/*
|--------------------------------------------------------------------------
| مسیر موبایل
|--------------------------------------------------------------------------
*/

const mobilePath = `
  M 30 80
  L 30 2150
`

const pathD = computed(() => {
  return isMobile.value ? mobilePath : desktopPath
})

const viewBox = computed(() => {
  return isMobile.value
      ? '0 0 400 2300'
      : '0 0 1234 2034'
})

/*
|--------------------------------------------------------------------------
| اطلاعات مراحل
|--------------------------------------------------------------------------
*/

const events = [
  {
    year: '۱۴۰۰',
    title: 'آغاز یک ایده',
    x: 340,
    y: 106,
    mobileY: 200,

    yearX: -36,
    yearY: -82,

    contentX: 0,
    contentY: -20,
    contentWidth: 790,
    align: 'right',

    description: [
      'پذیرش طرح تحقیق و تولید خمیر شیرین در برنامه شتاب‌دهی الگوی',
      'آغاز همکاری علمی با پژوهشکده گیاهان دارویی دانشگاه شهید بهشتی',
      'شروع تحقیقات تخصصی در حوزه تغذیه زنبور عسل'
    ]
  },
  {
    year: '۱۴۰۱',
    title: 'تولد کوپابی',
    x: 489,
    y: 364,
    mobileY: 500,

    yearX: -112,
    yearY: -35,

    contentX: 0,
    contentY: -50,
    contentWidth: 660,
    align: 'right',

    description: [
      'تأسیس شرکت کشت و صنعت تجارت عسل لند (کوپابی)',
      'آغاز تولید نیمه‌صنعتی خوراک تخصصی زنبور عسل',
      'توسعه فرمولاسیون‌های اولیه بر پایه تحقیقات علمی'
    ]
  },
  {
    year: '۱۴۰۱',
    title: 'ارتباط با صنعت',
    x: 340,
    y: 620,
    mobileY: 800,

    yearX: 42,
    yearY: -30,

    contentX: -320,
    contentY: -90,
    contentWidth: 280,
    align: 'right',

    description: [
      'امضای تفاهم‌نامه همکاری با اتحادیه زنبورداران ایران زمین',
      'دریافت بازخورد مستقیم از زنبورداران',
      'تطبیق محصولات با نیازهای واقعی صنعت زنبورداری کشور'
    ]
  },
  {
    year: '۱۴۰۲',
    title: 'ایجاد زیرساخت علمی-تحقیقاتی',
    x: 489,
    y: 875,
    mobileY: 1100,

    yearX: 10,
    yearY: -85,

    contentX: -450,
    contentY: 0,
    contentWidth: 410,
    align: 'right',

    description: [
      'راه‌اندازی زیرساخت علمی-تحقیقاتی کوپابی در دانشگاه شهید بهشتی',
      'آغاز ارزیابی میدانی محصولات در شرایط واقعی',
      'همکاری مستمر میان پژوهشگران، متخصصان و زنبورداران'
    ]
  },
  {
    year: '۱۴۰۲',
    title: 'توسعه دانش و محصولات',
    x: 786,
    y: 875,
    mobileY: 1400,

    yearX: -25,
    yearY: -85,

    contentX: 0,
    contentY: 0,
    contentWidth: 520,
    align: 'right',

    description: [
      'تکمیل مطالعات تخصصی و بهبود مستمر فرمولاسیون‌ها',
      'گسترش فعالیت‌های تحقیق و توسعه',
      'توسعه سبد محصولات تخصصی تغذیه زنبور عسل'
    ]
  },
  {
    year: 'امروز',
    title: 'حرکت به سوی آینده',
    x: 935,
    y: 1132,
    mobileY: 1700,

    yearX: -125,
    yearY: -35,

    contentX: -530,
    contentY: -20,
    contentWidth: 360,
    align: 'right',

    description: [
      'توسعه راهکارهای نوآورانه برای صنعت زنبورداری',
      'ارتقای استانداردهای تولید تغذیه زنبور عسل در ایران',
      'تقویت همکاری میان علم، صنعت و جامعه زنبورداری'
    ]
  },
  {
    year: 'فردا',
    title: 'چشم‌انداز کوپابی',
    x: 786,
    y: 1391,
    mobileY: 2000,

    yearX: -20,
    yearY: 10,

    contentX: 0,
    contentY: 0,
    contentWidth: 520,
    align: 'right',

    description: [
      'برگزاری کارگاه‌ها و رویدادهای تخصصی',
      'گسترش همکاری‌های علمی داخلی و بین‌المللی',
      'توسعه نسل جدید محصولات دانش‌بنیان برای زنبورداری پایدار'
    ]
  }
]

/*
|--------------------------------------------------------------------------
| موقعیت نقاط
|--------------------------------------------------------------------------
*/

const eventStyle = (item) => {
  if (isMobile.value) {
    return {
      '--x': '7.5%',
      '--y': `${item.mobileY / 2300 * 100}%`
    }
  }

  return {
    '--x': `${item.x / 1234 * 100}%`,
    '--y': `${item.y / 2034 * 100}%`
  }
}

/*
|--------------------------------------------------------------------------
| موقعیت زنبور
|--------------------------------------------------------------------------
*/

const beeStyle = computed(() => {
  if (isMobile.value) {
    return {
      left: `${beePosition.value.x / 400 * 100}%`,
      top: `${beePosition.value.y / 2300 * 100}%`
    }
  }

  return {
    left: `${beePosition.value.x / 1234 * 100}%`,
    top: `${beePosition.value.y / 2034 * 100}%`
  }
})

const clamp = (value, min, max) => {
  return Math.min(Math.max(value, min), max)
}

/*
|--------------------------------------------------------------------------
| محاسبه موقعیت واقعی زنبور روی SVG
|--------------------------------------------------------------------------
*/

const updateBee = () => {
  if (!pathRef.value || !pathLength.value) return

  const point = pathRef.value.getPointAtLength(
      pathLength.value * progress.value
  )

  beePosition.value = {
    x: point.x,
    y: point.y
  }
}

/*
|--------------------------------------------------------------------------
| محاسبه درصد اسکرول
|--------------------------------------------------------------------------
*/

const updateProgress = () => {
  if (!sectionRef.value) return

  const rect = sectionRef.value.getBoundingClientRect()

  const scrollDistance = rect.height - window.innerHeight

  progress.value = clamp(
      -rect.top / Math.max(scrollDistance, 1),
      0,
      1
  )

  updateBee()
}

/*
|--------------------------------------------------------------------------
| محاسبه فاصله چراغ‌ها روی مسیر
|--------------------------------------------------------------------------
*/

const calculateEventThresholds = () => {
  if (!pathRef.value || !pathLength.value) return

  eventThresholds = events.map((event) => {

    const targetX = isMobile.value ? 30 : event.x
    const targetY = isMobile.value ? event.mobileY : event.y

    let closestDistance = 0
    let minDistance = Infinity

    const samples = 2000

    for (let i = 0; i <= samples; i++) {

      const distance = pathLength.value * i / samples

      const point = pathRef.value.getPointAtLength(distance)

      const dx = point.x - targetX
      const dy = point.y - targetY

      const currentDistance = dx * dx + dy * dy

      if (currentDistance < minDistance) {
        minDistance = currentDistance
        closestDistance = distance
      }
    }

    return closestDistance / pathLength.value
  })

  updateEvents()
}

/*
|--------------------------------------------------------------------------
| فعال شدن چراغ‌ها و متن‌ها
|--------------------------------------------------------------------------
*/

const updateEvents = () => {
  activeEvents.value = eventThresholds.map((threshold) => {
    return progress.value >= threshold
  })
}

/*
|--------------------------------------------------------------------------
| اسکرول
|--------------------------------------------------------------------------
*/

const handleScroll = () => {
  if (rafId !== null) return

  rafId = requestAnimationFrame(() => {
    updateProgress()
    updateEvents()
    rafId = null
  })
}

/*
|--------------------------------------------------------------------------
| تشخیص موبایل و تغییر مسیر
|--------------------------------------------------------------------------
*/

const checkDevice = async () => {
  const previous = isMobile.value

  isMobile.value = window.innerWidth <= 768

  if (previous !== isMobile.value) {
    await nextTick()
    initialize()
  }
}

/*
|--------------------------------------------------------------------------
| راه‌اندازی
|--------------------------------------------------------------------------
*/

const initialize = () => {
  if (!pathRef.value || !sectionRef.value) return

  pathLength.value = pathRef.value.getTotalLength()

  updateProgress()

  calculateEventThresholds()
}

onMounted(async () => {
  isMobile.value = window.innerWidth <= 768

  await nextTick()

  initialize()

  window.addEventListener('scroll', handleScroll, {
    passive: true
  })

  window.addEventListener('resize', checkDevice)

  resizeObserver = new ResizeObserver(() => {
    initialize()
  })

  resizeObserver.observe(sectionRef.value)
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', handleScroll)
  window.removeEventListener('resize', checkDevice)

  if (resizeObserver) {
    resizeObserver.disconnect()
  }

  if (rafId !== null) {
    cancelAnimationFrame(rafId)
  }
})
</script>

<style scoped>
/* =========================================
   GENERAL
========================================= */
.bee{
  width: 40px;
  transform: rotate(-45deg) !important;
  margin-top:-10px;
  margin-left:-25px;
}
.wrapperr{
  background: url("../../public/img/faqbg.png") center top;
  background-size: contain;

}
.timeline-sectionn {
  background-color: rgba(255, 255, 255, 0.7);

  width: 100%;
  position: relative;
  direction: rtl;
  overflow: clip;
}
.timeline-canvas {
  position: relative;

  width: 100%;
  /*max-width: 1234px;*/
  min-height:800px;
  aspect-ratio: 1234 / 2034;
  margin: 0 auto;
  container-type: inline-size;

}

/* =========================================
   SVG
========================================= */

.timeline-svg {
  position: absolute;

  inset: 0;
  width: 100%;
  height: 100%;
  overflow: visible;
  pointer-events: none;
}

.timeline-line,
.timeline-line-active {
  stroke-width: 12;
  stroke-linecap: round;
  stroke-linejoin: round;
}


.timeline-line-active {
  stroke: #f28a00;
  transition: stroke-dashoffset .05s linear;
}

/* =========================================
   START / END
========================================= */

.start-block {
  position: absolute;
  left: 1.1%;
  top: 4.03%;
  width: 8.9%;
  height: 2.16%;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  padding-right: 1%;
  box-sizing: border-box;
}

.start-block span {
  font-size: 2.5cqw;
}

.end-block {
  position: absolute;
  left: 30.1%;
  top: 68%;
  width: 33.6%;
  height: 15px;
  display: none;
  background: linear-gradient(
      to right,
      #fff 0%,
      #fff4e9 65%,
      #f5a64f 100%
  );
}

/* =========================================
   BEE
========================================= */

.bee {
  position: absolute;
  z-index: 20;
  transform: translate(-50%, -50%);
  font-size: 3cqw;
  line-height: 1;
  pointer-events: none;
  filter: drop-shadow(0 2px 3px rgba(0,0,0,.2));
  transition: left .05s linear, top .05s linear;
}

/* =========================================
   EVENTS
========================================= */

.event {
  position: absolute;
  left: var(--x);
  top: var(--y);
  z-index: 3;
}

/* =========================================
   NODES
========================================= */

.node {
  position: absolute;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: #fff;
  transform: translate(calc(-50% + 40px), -50%);
  display: flex;
  align-items: center;
  justify-content: center;
  transition: box-shadow .4s ease;
}

.node-center {
  width: 25px;
  height: 25px;
  /*background: #d5d5d5;*/
  border-radius: 50%;
  transition:
      background .4s ease,
      box-shadow .4s ease;
}

.event.active .node {
  box-shadow: 0 0 18px rgba(255, 145, 30, .35);
}

.event.active .node-center {
  background: #ff981f;
  box-shadow: 0 0 10px rgba(255, 152, 31, .4);
}

/* =========================================
   YEAR
========================================= */

.event-year {
  position: absolute;
  white-space: nowrap;
  color: #075264;
  font-size: 38px;
  font-weight: 800;
  opacity: 0;
  transform: translateY(12px);
  transition:
      opacity .5s ease,
      transform .5s ease;
}

.event.active .event-year {
  opacity: 1;
  transform: translateY(0);
}

/* =========================================
   CONTENT
========================================= */

.event-content {
  position: absolute;
  color: #075264;
  opacity: 0;
  visibility: hidden;
  transform: translateY(25px);
  transition:
      opacity .6s ease,
      transform .6s ease,
      visibility .6s ease;
}

.event.active .event-content {
  opacity: 1;
  visibility: visible;
  transform: translateY(0);
}

.event-content h3 {
  color: #ff8800;
  font-size: 28px;
  line-height: 1.5;
  font-weight: 800;
  margin: 0 0 12px;
  white-space: nowrap;
}

.event-content ul {
  padding: 0 18px;
  margin: 0;
  list-style: disc;
}

.event-content li {
  font-size: 15px;
  font-weight: 700;
  line-height: 2;
  white-space: nowrap;
}

/* =========================================
   DESKTOP / TABLET
========================================= */

@media (max-width: 900px) and (min-width: 769px) {

  .node {
    width: 3.89cqw;
    height: 3.89cqw;
  }

  .node-center {
    width: 2.03cqw;
    height: 2.03cqw;
  }

  .event-year {
    font-size: 3.08cqw;
  }

  .event-content h3 {
    font-size: 2.27cqw;
    margin-bottom: .9cqw;
  }

  .event-content li {
    font-size: 1.22cqw;
  }

}

/* =========================================
   MOBILE
========================================= */

@media (max-width: 768px) {

  .timeline-sectionn {
    overflow: hidden;
  }

  .timeline-canvas {
    width: 100%;
    max-width: none;
    height: 2300px;
    aspect-ratio: auto;
  }

  .timeline-svg {
    width: 100%;
    height: 100%;
  }

  .start-block,
  .end-block {
    display: none;
  }

  /* زنبور */

  .bee {
    font-size: 24px;
  }

  /* نودها: بازگشت به موقعیت قبلی */

  .node {
    width: 38px;
    height: 38px;
    transform: translate(18px, -50%);
  }

  .node-center {
    width: 20px;
    height: 20px;
  }

  /* سال در سمت راست نود */

  .event-year {
    left: 45px !important;
    top: -25px !important;
    font-size: 23px;
  }

  /* نوشته‌ها در سمت راست نود و داخل صفحه */

  .event-content {
    left: 45px !important;
    top: 10px !important;
    width: calc(100vw - 100px) !important;
    max-width: 340px;
    text-align: right !important;
    direction: rtl;
  }

  .event-content h3 {
    font-size: 19px;
    line-height: 1.6;
    margin-bottom: 8px;
    white-space: normal;
  }

  .event-content ul {
    padding-right: 16px;
    padding-left: 0;
  }

  .event-content li {
    font-size: 12px;
    line-height: 2;
    white-space: normal;
  }

}
</style>
