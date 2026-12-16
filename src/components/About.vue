<template>
  <div ref="wrapper" class="sections-wrapper mb-5">
   <div v-for="(item, index) in texts" :key="index"  class="section-slot">
    <div class="section">
      <div class="position-relative">
        <img src="/img/aboutbg.png" class="d-none d-md-block mx-auto" width="80%" alt="">
        <img src="/img/aboutbgM.png" class="d-md-none" width="100%" alt="">
        <div class="row position-absolute row h-100 d-grid " style="top: 0; right: 0">
          <div class="about row align-self-center col-8 mx-auto">
            <div class="col-md-4 text-center mt-md-0">
              <h1 class="">کوپابی</h1>
              <h2 class="fs--22">باهـم برای پیشـرفت صنعـت زنبـورداری</h2>
            </div>
            <div class="col-md-8 text-center">
              <p class="text-justify fs--20">
                {{ item }}
              </p>
              <a href="/about" v-if="index === 1" class="bg-blue text-white  py-2 px-5 mx-auto rounded" style ="z-index:500000">ادامه</a>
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
      'کوپابی با هدف تولید تغذیه‌ای کامل، استاندارد و ایمن برای زنبور عسل شکل\n' +
      '            گرفت؛محصولی\n' +
      '            که به‌عنوان جایگزینی\n' +
      '            علمی برای روش‌های سنتی و نمونه‌های وارداتی توسعه یافته است.\n' +
      '            ما با تکیه بر دانش فنی گروه صنایع غذایی آماده لذیذ و پشتوانه علمی پژوهشکده گیاهان دارویی و مواد اولیه\n' +
      '            دانشگاه شهید بهشتی، تولید خود را از سال ۱۴۰۱ به‌صورت نیمه‌صنعتی و تحت کنترل دقیق آغاز کردیم.',
      'در کوپابی، تمام عوامل مـؤثـر بر کیفیت محصول -از ترکیب مواد اولیه تا دما، رطوبت و فرمولاسیون بـه‌صـورت دقیق تولید می‌شود تا محصولی پایـدار، یکنواخت و ایمن برای زنبورها در بازار عرضه شود.\n' +
      'ایـن مسـیـر با همـکاری مجمـوعـه‌ای از نهـادهـای عـلـمـی و صـنـعـتـی معتـبـر ادامـه پیـدا کـرده است؛'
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
  padding:0;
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
