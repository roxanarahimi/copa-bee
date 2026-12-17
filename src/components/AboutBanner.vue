<template>
  <div >
    <div class="mb-md-4 pb-md-1">
      <div class="section">
        <div class="position-relative ">
          <img src="/img/about-0.png" class="mx-auto d-none d-md-block" width="100%" alt="">
          <img src="/img/about-0M.png" class="mx-auto d-md-none" width="100%" alt="">
          <div v-for="(item, index) in texts" :key="index" :id="'fade'+index"  class="row position-absolute row h-100 d-grid" :class="{'d-none':index==1}" style="top: 0; right: 0">
            <div class="about position-relative align-self-center col-12 p-3 ps-md-5 ms-md-5 mx-auto">
              <img src="/img/about-frame.png"  v-if="index==0" class="h-100 d-none d-md-block " style="opacity: 0.85;width: 90%" alt="">
              <img src="/img/about-frameM.png"  v-if="index==0" class="h-100 d-md-none h-100" style="opacity: 0.85;width: 90%" alt="">
              <img src="/img/about-frame2.png" v-if="index==1" class="w-100  d-none d-md-block h-100" style="opacity: 0.85" alt="">
              <img src="/img/about-frame2M.png" v-if="index==1" class="w-100 d-md-none " style="opacity: 0.85" alt="">
              <div class="position-absolute col-12 col-md-8 top-0-right-0 pt-4 p-4 pe-5 p-md-5 m-md-5">
               <div class="pe-5 ps-3">
                 <small class="color-orange" :class="{'pt-5  ps-4':index==0}">درباره کوپابی</small>
                 <h2 class="fw-bolder fs--16"  :class="{'px-4':index==0}">ایده‌ای برای حمایت از زنبورها</h2>
                 <h2 class="fw-bolder fs--16"  :class="{'px-4':index==0}">در دنیای امروز</h2>
                 <p class="fs--14 text-justify pe-5 ">{{ item }}</p>
                 <div class="d-flex justify-content-center"  v-if="index==0">
                   <div class="bg-orange text-white rounded rounded-2 py-2 px-5 cursor" @click="fadeOutIn">داستان کوپابی را بخوانید</div>
                 </div>
               </div>
              </div>

            </div>

          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<script>
import {ref} from "vue";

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

    const flag = ref(false);
    const fadeOutIn = ()=>{
      if (!flag.value){
        document.querySelector('#fade0').style.animation = 'fade-out 500ms linear'
        setTimeout(()=>{
          document.querySelector('#fade0').classList.add('d-none');

        },500)
        document.querySelector('#fade1').classList.remove('d-none')
        document.querySelector('#fade1').style.animation = 'fade-in 2s linear'
        setTimeout(()=>{
          document.querySelector('#fade0').style.opacity = 1;

        },2100)
        flag.value = true;
      }

    }
    return {
       texts,flag,fadeOutIn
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
