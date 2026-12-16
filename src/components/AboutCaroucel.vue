<template>
  <div ref="wrapper" class="sections-wrapper mb-5 p-3">
   <div v-for="(item, index) in slides" :key="index"  class="section-slot">
    <div class="section d-grid">
      <div class="position-relative align-self-center ">
        <img :src="item.image" class="d-none d-md-block mx-auto" width="80%" alt="">
        <img :src="item.imageM" class="d-md-none" width="100%" alt="">
        <div class="row position-absolute row h-100 d-grid " style="top: 0; right: 0; background: rgba(255,255,255,0.2)">
          <div class="about row align-self-center col-md-8 mx-auto">
            <div class="col-md-8 text-center " >
              <p class="text-justify fs--12 mt-3 p-2">
                {{ item.text }}
              </p>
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
    const slides = [
      {id:1,image:'/img/about-1.png',imageM:'/img/about-1M.png', title: 'از ایده تا آینده',text:''},
      {id:2,image:'/img/about-2.png',imageM:'/img/about-2M.png', title: 'طبیعت، نقطه آغاز',text:'وقتی به تغذیه اصولی زنبور عسل فکر می‌کنیم، نخستین چیزی که به ذهن می‌رسد، شهد گل‌ها و منابع طبیعی است. برای بسیاری از افراد نیز هر نوع خوراک مکمل یا تخصصی، به اشتباه معادل فاصله گرفتن از طبیعت و تولید عسلی «غیرطبیعی» یا «ناخالص» تلقی می‌شود. اما واقعیت صنعت زنبورداری امروز، تصویری پیچیده‌تر از این تصور رایج ارائه می‌دهد.\n' +
            'جهان امروز با تغییرات ا,قلیمی، کاهش منابع طبیعی و دگرگونی زیست‌بوم‌ها روبه‌رو است؛ شرایطی که سلامت و پایداری کلنی‌های زنبور عسل را بیش از هر زمان دیگری تحت تأثیر قرار داده است. در چنین شرایطی، گاهی نمی‌توان تنها به طبیعت تکیه کرد و امیدوار بود همه‌چیز به همان شکل پیش برود. راهکارهای علمی، استاندارد و آزموده‌شده نه در تقابل با طبیعت، بلکه در راستای حفظ، حمایت و پایداری آن معنا پیدا می‌کنند.'},
      {id:3,image:'/img/about-3.png',imageM:'/img/about-3M.png', title: 'تولد یک ایده علمی',text:'از همین نگاه، ایده تولید خوراک تخصصی زنبور عسل در سال ۱۴۰۰ و در جریان برنامه‌های شتابدهی نوآورانه اکتوتک، با حمایت پژوهشکده گیاهان و مواد اولیه دارویی دانشگاه شهید بهشتی شکل گرفت؛ محصولی که هدف آن پاسخ‌گویی به نیازهای واقعی کلنی‌ها، بر پایه دانش علمی و شناخت دقیق از زیست زنبور عسل بود.'},
      {id:4,image:'/img/about-4.png',imageM:'/img/about-4M.png', title: 'از دانش تا محصول',text:'در کوپابی، تولید خوراک زنبور عسل تنها نقطه آغاز مسیر است. ما در طراحی هر محصول، نیازهای تغذیه‌ای کلنی‌ها، رفتار طبیعی زنبورها و شرایط زیستی آن‌ها را در نظر می‌گیریم تا محصولی ایمن، قابل اعتماد و با کیفیتی پایدار در اختیار زنبورداران قرار گیرد؛ محصولی که علاوه بر سهولت مصرف، عملکردی مؤثر و متناسب با نیاز واقعی زنبور عسل ارائه دهد.'},
      {id:5,image:'/img/about-5.png',imageM:'/img/about-5M.png', title: 'علم، در کنار تجربه واقعی',text:'ما باور داریم هیچ محصولی تنها در آزمایشگاه و با اتکا به فرمول‌های علمی متولد نمی‌شود. به همین دلیل، زنبورستان علمی–تحقیقاتی کوپابی در دانشگاه شهید بهشتی، بخشی از تعهد ما به توسعه محصولاتی است که پیش از ورود به بازار، در شرایط واقعی مورد ارزیابی قرار گرفته‌اند. در این مرکز، پژوهشگران، متخصصان و زنبورداران باتجربه، به‌صورت مستمر اثر محصولات را بر سلامت، رفتار و عملکرد کلنی‌ها پایش می‌کنند تا هر محصول، پیش از عرضه، در محیط واقعی کندو آزموده و تأیید شود.'},
      {id:6,image:'/img/about-6.png',imageM:'/img/about-6M.png', title: 'نگاهی به آینده',text:'چنین مسیری بدون پشتوانه بیش از دو دهه تجربه گروه صنایع غذایی آماده لذیذ در تولید محصولات غذایی مطابق با استانداردهای روز جهان امکان‌پذیر نبود؛ مجموعه‌ای که همواره کیفیت، ایمنی و نوآوری را در قلب فعالیت‌های خود قرار داده است.\n' +
            'امروز، کوپابی تنها یک برند تولیدکننده خوراک زنبور عسل نیست؛ بلکه تلاشی است برای توسعه زنبورداری علمی، حمایت از سلامت کلنی‌ها و ارتقای استانداردهای صنعت زنبورداری ایران.\n' +
            '«با هم، برای پیشرفت صنعت زنبورداری» تنها شعار ما نیست؛ بلکه باوری است که مسیر حرکت کوپابی و همکاری ما با پژوهشگران، متخصصان و زنبورداران را شکل می‌دهد.'},
    ];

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
      wrapper, slides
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
