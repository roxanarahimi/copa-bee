<template>
  <div class="justify-content-center position-relative height--max overflow-y-hidden mb-5" @scroll="scrollArticles">
    <div v-for="(item,index) in elements" :key="index" class="w-100 article">

      <div class="position-relative">
        <div class="w-100   justify-content-center" style="top: 0;">


            <img src="/img/aboutbg.png" class="d-none d-md-block" width="100%" alt="">
            <img src="/img/aboutbgM.png" class="d-md-none" width="100%" alt="">

            <div class="row position-absolute row h-100 d-grid " style="top: 0; right: 0">
              <div class="about row align-self-center col-8 mx-auto">
                <div class="col-md-4 text-center mt-md-0">
                  <h1 class="">کوپابی</h1>
                  <h2 class="fs--22">باهـم برای پیشـرفت صنعـت زنبـورداری</h2>
                </div>
                <div class="col-md-8">
                  <p class="text-justify fs--20">{{ item.text }}</p>
                  <div class="w-50 mx-auto" v-if="index=== 1"> <a href="/about" class="bg-blue text-white rounded text-center d-block mx-auto p-3 px-5">ادامه</a></div>
                </div>
              </div>
            </div>

        </div>

      </div>

    </div>
  </div>
</template>
<script>
import {onMounted, ref} from "vue";

export default {

  setup() {
    const elements = [
      {
        text: 'در کوپابی، تمام عوامل مـؤثـر بر کیفیت محصول -از ترکیب مواد اولیه تا دما، رطوبت و فرمولاسیون بـه‌صـورت دقیق تولید می‌شود تا محصولی پایـدار، یکنواخت و ایمن برای زنبورها در بازار عرضه شود.\n' +
            'ایـن مسـیـر با همـکاری مجمـوعـه‌ای از نهـادهـای عـلـمـی و صـنـعـتـی معتـبـر ادامـه پیـدا کـرده است؛'
      },
      {
        text: 'در کوپابی، تمام عوامل مـؤثـر بر کیفیت محصول -از ترکیب مواد اولیه تا دما، رطوبت و فرمولاسیون بـه‌صـورت دقیق تولید می‌شود تا محصولی پایـدار، یکنواخت و ایمن برای زنبورها در بازار عرضه شود.\n' +
            'ایـن مسـیـر با همـکاری مجمـوعـه‌ای از نهـادهـای عـلـمـی و صـنـعـتـی معتـبـر ادامـه پیـدا کـرده است؛'
      },
    ];
    const scrollArticles = () => {
      let cards = document.querySelectorAll('.article');
        let top = cards[0].getBoundingClientRect().top
        if (top <= 100) {
          cards[1].classList.add('position-absolute');
          cards[1].style.top = '0';
          cards[1].style.opacity = '1';
        }else{
          cards[1].classList.remove('position-absolute');
          cards[1].style.top = '100px';
          cards[1].style.opacity = '0';
        }
        console.log('Top=',top)

    }
    onMounted(() => {
      window.addEventListener('scroll', scrollArticles)
    })

    return {
      elements, scrollArticles
    }
  }
}
</script>

<style scoped>
.articles {
  /**margin-top: 100px**/
}

.mt-300 {
  margin-top: 0px;
}

.mt-100 {
  position: absolute;
  top:0;
}

.article-text h1 {
  font-size: 10px;
}

.article-text p {
  font-size: 8px;
}

.article-more-btn {
  width: 100px;
}
.topp-0{
  top:0;
}

.height--max{
  height: max-content;
}

</style>