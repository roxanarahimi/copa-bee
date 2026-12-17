<template>
  <div  class="px-md-5 ">
    <div v-if="slide" class="slide position-relative px-md-5"  >
      <img :src="slide.image" class="w-100 fadee0 d-none d-md-block" alt="">
      <img :src="slide.imageM" class="w-100 fadee1 d-md-none" alt="">

      <div class="row p-0 m-0  position-absolute top-0-right-0 w-100 h-100 px-md-5">
        <div class="col-12 col-md-6 h-100 d-grid white-gradient">
         <div class="align-self-center p-4  fadee2">
           <h1 class="fw-bolder text-center color-orange ">{{ slide.title }}</h1>
           <p class="">{{ slide.text }}</p>
         </div>
        </div>
      </div>

      <div class="d-flex flex-row-reverse justify-content-center position-absolute bottom-0-right-0 w-100">
        <div v-for="(pic,index) in slides.length" class="position-relative cursor" @click = "findSlide(index)">
          <img src="/img/Polygono.png" v-if="index == slide.indexx"  alt="">
          <img src="/img/Polygonw.png" v-else alt="">
          <h4 class="position-absolute top-0 right-0 text-center w-100 p-3">{{index+1}}</h4>
        </div>
      </div>
    </div>
  </div>
</template>

<script>

import {onBeforeMount, onMounted, ref} from "vue";

export default {
  setup() {
    const slides = [
      {indexx:0,image:'/img/about-1.png',imageM:'/img/about-1M.png', title: 'از ایده تا آینده',text:''},
      {indexx:1,image:'/img/about-2.png',imageM:'/img/about-2M.png', title: 'طبیعت، نقطه آغاز',text:'وقتی به تغذیه اصولی زنبور عسل فکر می‌کنیم، نخستین چیزی که به ذهن می‌رسد، شهد گل‌ها و منابع طبیعی است. برای بسیاری از افراد نیز هر نوع خوراک مکمل یا تخصصی، به اشتباه معادل فاصله گرفتن از طبیعت و تولید عسلی «غیرطبیعی» یا «ناخالص» تلقی می‌شود. اما واقعیت صنعت زنبورداری امروز، تصویری پیچیده‌تر از این تصور رایج ارائه می‌دهد.\n' +
        'جهان امروز با تغییرات ا,قلیمی، کاهش منابع طبیعی و دگرگونی زیست‌بوم‌ها روبه‌رو است؛ شرایطی که سلامت و پایداری کلنی‌های زنبور عسل را بیش از هر زمان دیگری تحت تأثیر قرار داده است. در چنین شرایطی، گاهی نمی‌توان تنها به طبیعت تکیه کرد و امیدوار بود همه‌چیز به همان شکل پیش برود. راهکارهای علمی، استاندارد و آزموده‌شده نه در تقابل با طبیعت، بلکه در راستای حفظ، حمایت و پایداری آن معنا پیدا می‌کنند.'},
      {indexx:2,image:'/img/about-3.png',imageM:'/img/about-3M.png', title: 'تولد یک ایده علمی',text:'از همین نگاه، ایده تولید خوراک تخصصی زنبور عسل در سال ۱۴۰۰ و در جریان برنامه‌های شتابدهی نوآورانه اکتوتک، با حمایت پژوهشکده گیاهان و مواد اولیه دارویی دانشگاه شهید بهشتی شکل گرفت؛ محصولی که هدف آن پاسخ‌گویی به نیازهای واقعی کلنی‌ها، بر پایه دانش علمی و شناخت دقیق از زیست زنبور عسل بود.'},
      {indexx:3,image:'/img/about-4.png',imageM:'/img/about-4M.png', title: 'از دانش تا محصول',text:'در کوپابی، تولید خوراک زنبور عسل تنها نقطه آغاز مسیر است. ما در طراحی هر محصول، نیازهای تغذیه‌ای کلنی‌ها، رفتار طبیعی زنبورها و شرایط زیستی آن‌ها را در نظر می‌گیریم تا محصولی ایمن، قابل اعتماد و با کیفیتی پایدار در اختیار زنبورداران قرار گیرد؛ محصولی که علاوه بر سهولت مصرف، عملکردی مؤثر و متناسب با نیاز واقعی زنبور عسل ارائه دهد.'},
      {indexx:4,image:'/img/about-5.png',imageM:'/img/about-5M.png', title: 'علم، در کنار تجربه واقعی',text:'ما باور داریم هیچ محصولی تنها در آزمایشگاه و با اتکا به فرمول‌های علمی متولد نمی‌شود. به همین دلیل، زنبورستان علمی–تحقیقاتی کوپابی در دانشگاه شهید بهشتی، بخشی از تعهد ما به توسعه محصولاتی است که پیش از ورود به بازار، در شرایط واقعی مورد ارزیابی قرار گرفته‌اند. در این مرکز، پژوهشگران، متخصصان و زنبورداران باتجربه، به‌صورت مستمر اثر محصولات را بر سلامت، رفتار و عملکرد کلنی‌ها پایش می‌کنند تا هر محصول، پیش از عرضه، در محیط واقعی کندو آزموده و تأیید شود.'},
      {indexx:5,image:'/img/about-6.png',imageM:'/img/about-6M.png', title: 'نگاهی به آینده',text:'چنین مسیری بدون پشتوانه بیش از دو دهه تجربه گروه صنایع غذایی آماده لذیذ در تولید محصولات غذایی مطابق با استانداردهای روز جهان امکان‌پذیر نبود؛ مجموعه‌ای که همواره کیفیت، ایمنی و نوآوری را در قلب فعالیت‌های خود قرار داده است.\n' +
            'امروز، کوپابی تنها یک برند تولیدکننده خوراک زنبور عسل نیست؛ بلکه تلاشی است برای توسعه زنبورداری علمی، حمایت از سلامت کلنی‌ها و ارتقای استانداردهای صنعت زنبورداری ایران.\n' +
            '«با هم، برای پیشرفت صنعت زنبورداری» تنها شعار ما نیست؛ بلکه باوری است که مسیر حرکت کوپابی و همکاری ما با پژوهشگران، متخصصان و زنبورداران را شکل می‌دهد.'},
    ];
    const slide = ref()
    const findSlide = (index) => {
      document.querySelector('.fadee2').style.opacity = 0
      document.querySelector('.fadee0').style.opacity = 0
      document.querySelector('.fadee1').style.opacity = 0
     setTimeout(()=>{
       slide.value = slides.find((element) => {
         return element.indexx === index
       });
       document.querySelector('.fadee0').style.opacity = 1
       document.querySelector('.fadee1').style.opacity = 1
       document.querySelector('.fadee2').style.opacity = 1
     },1000)
    }
    onMounted(() => {
      slide.value = slides.find((element) => {
        return element.indexx === 0
      });
    })

    return { slides,slide,findSlide};

  }
};
</script>

<style scoped>

</style>
