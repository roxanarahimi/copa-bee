<template>
  <div ref="wrapper" class="sections-wrapper mb-5">
    <div v-for="(item, index) in texts" :key="index" class="section-slot">
      <div class="section">
        <div class="position-relative ">
          <img src="/img/about-0.png" class="mx-auto d-none d-md-block" width="100%" alt="">
          <img src="/img/about-0M.png" class="mx-auto d-md-none" width="100%" alt="">
          <div class="row position-absolute row h-100 d-grid " style="top: 0; right: 0">
            <div class="about position-relative align-self-center col-12 p-3 ps-md-5 ms-md-5 mx-auto">
              <img src="/img/about-frame.png"  v-if="index==0" class="h-100" style="opacity: 0.85;width: 90%" alt="">
              <img src="/img/about-frame2.png" v-if="index==1" class="w-100  d-none d-md-block h-100" style="opacity: 0.85" alt="">
              <img src="/img/about-frame2M.png" v-if="index==1" class="w-100 d-md-none h-100" style="opacity: 0.85" alt="">
              <div class="position-absolute col-12 col-md-8 top-0-right-0 pt-4 p-4 pe-5 p-md-5 m-md-5">
                <small class="color-orange">درباره کوپابی</small>
                <h2 class="fw-bolder fs--16" >ایده‌ای برای حمایت از زنبورها</h2>
                <h2 class="fw-bolder fs--16" >در دنیای امروز</h2>
                <p class="pe-5 fs--14 text-justify">{{ item }}</p>
              </div>
            </div>

          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<script>
import {ref, onMounted, onBeforeUnmount, nextTick} from "vue";

export default {
  setup() {
    const texts = [
        'کوپابی با هدف تولید تغذیه‌ای کامل، استاندارد و ایمن\n' +
        'برای زنبور عسل شکل گرفت؛\n' +
        'محصولی که به‌عنوان جایگزینی علمی برای روش‌های سنتی\n' +
        'و نمونه‌های وارداتی توسعه یافته است.\n'
      ,
        'ما با تکیه بر دانش فنی گروه صنایع غذایی آماده لذیذ و پشتوانه علمی پژوهشکده گیاهان دارویی و مواد اولیه دانشگاه شهید بهشتی، تولید خود را از سال ۱۴۰۱ به‌صورت نیمه‌صنعتی و تحت کنترل دقیق آغاز کردیم.\n' +
        'در کوپابی، تمام عوامل مؤثر بر کیفیت محصول -از ترکیب مواد اولیه تا دما، رطوبت و فرمولاسیون- به‌صورت دقیق تولید می‌شود تا محصولی پایدار، یکنواخت و ایمن برای زنبورها در بازار عرضه شود.\n' +
        'این مسیر با همکاری مجموعه‌ای از نهادهای علمی و صنعتی معتبر ادامه پیدا کرده است؛\n' +
        ' همکاری‌هایی که پشتوانه‌ای برای توسعه مستمر، کیفیت پایدار و اعتماد در تولید کوپابی ایجاد کرده‌اند.'
     ]
    const wrapper = ref(null);

    let slots = [];
    let cards = [];

    const stackTop = 10;
    const stackGap = 14;

    const scrollsections = () => {

      if (!wrapper.value) return;

      const scrollY = window.scrollY;

      const sectionBottom =
          wrapper.value.getBoundingClientRect().bottom + scrollY;

      // خروج کل پشته از محدوده سکشن
      const isFinished = scrollY >= sectionBottom - 200;

      slots.forEach((slot, index) => {

        const card = cards[index];

        const rect = slot.getBoundingClientRect();

        const originalTop = rect.top + scrollY;

        // زمان ورود هر کارت، به ترتیب
        const trigger =
            originalTop - stackTop - (index * stackGap);

        if (scrollY >= trigger && !isFinished) {

          card.style.position = "fixed";
          card.style.top = `${stackTop + index * stackGap}px`;
          card.style.left = `${rect.left}px`;
          card.style.width = `${rect.width}px`;
          card.style.margin = "0";
          card.style.zIndex = `${index - 10}`;

        } else {

          card.style.position = "";
          card.style.top = "";
          card.style.left = "";
          card.style.width = "";
          card.style.margin = "";
          card.style.zIndex = "";

        }

      });

    };

    onMounted(async () => {

      await nextTick();

      slots = [...wrapper.value.querySelectorAll(".section-slot")];

      cards = slots.map(slot =>
          slot.querySelector(".section")
      );

      window.addEventListener("scroll", scrollsections, {
        passive: true
      });

      window.addEventListener("resize", scrollsections);

      scrollsections();

    });

    onBeforeUnmount(() => {

      window.removeEventListener("scroll", scrollsections);
      window.removeEventListener("resize", scrollsections);

    });

    return {
      wrapper, texts
    };

  }
};
</script>

<style scoped>

.sections-wrapper {
  position: relative;
  padding: 0;
  min-height: 80vh;
}

.section-slot {
  height: 100vh;
  width: 100%;
  position: relative;
}

.section {
  width: 100%;
  height: 100vh;
}

</style>
