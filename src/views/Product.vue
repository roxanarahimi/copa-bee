<template>
  <div class="container-fluid p-0 m-0 color-blue">
    <div v-if="product" class="row justify-content-center p-5">
      <div class="col-md-4  h-i d-grid mb-5">
        <div class="product-img-box d-grid h100 p-5">
          <img :src="product.image" class="bg-white mx-auto align-self-center  img-fluid"  alt="">
        </div>
      </div>
      <div class="col-md-6 px-md-5 h-1 d-grid mb-5 ">
        <div class="align-self-center text-justify">
          <span class="bg-orange-30 rounded rounded-pill color-orange px-3"><small>{{ product.label }}</small></span>
          <p class="m-0 color-orange">کوپابی</p>
          <h3 class="fw-bolder">{{ product.title }}</h3>
          <p class="fw-bold ">{{ product.subTitle }}</p>
          <p class="fw-lighter ">{{ product.text }}</p>
          <hr>
          <div class="d-flex justify-content-around">
            <div>بافت: {{ product.texture }}</div>
            <div>وزن بسته: {{ product.weight }}گرم</div>
          </div>
          <hr>
          <div class="d-flex justify-content-between my-3">
            <div class="btn-orange w-100 text-center me-3">استعلام، مشاوره و خرید
              <i class="bi bi-telephone"></i>
            </div>
             <div class=" btn-gray w-100 text-center">تماس با فروش
              <i class="bi bi-telephone"></i>
            </div>
            <!--       <div class="btn-white"></div>-->
          </div>
          <small class="d-block align-self-end">برای اطلاع از قیمت و شرایط خرید، با واحد فروش در ارتباط باشید.</small>

        </div>
      </div>
    </div>


    <div class="row justify-content-between px-3 px-md-5 py-3 m-5 bg-ggray">
      <div class="col-md-3 mb-4 mb-md-0 ">
        <div class="d-flex">
          <div><img src="/img/ii1.png" class="me-3" alt=""></div>
          <div><p class="m-0 fw-bold">آماده مصرف</p><small class="m-0 fw-lighter">با بافت نیمه‌جامد</small></div>
        </div>
      </div>
      <div class="col-md-3 mb-4 mb-md-0 ">
        <div class="d-flex">
          <div><img src="/img/ii2.png" class="me-3" alt=""></div>
          <div><p class="m-0 fw-bold">بدون HMF</p><small class="m-0 fw-lighter">خوراک کمکی زنبورعسل</small></div>
        </div>
      </div>
      <div class="col-md-3 mb-4 mb-md-0 ">
        <div class="d-flex">
          <div><img src="/img/ii3.png" class="me-3" alt=""></div>
          <div><p class="m-0 fw-bold">ماندگاری بالا</p><small class="m-0 fw-lighter">حفظ کیفیت در شرایط مناسب</small>
          </div>
        </div>
      </div>
      <div class="col-md-3 mb-4 mb-md-0 ">
        <div class="d-flex">
          <div><img src="/img/ii4.png" class="me-3" alt=""></div>
          <div><p class="m-0 fw-bold">بدون افزودن آب</p><small class="m-0 fw-lighter">بدون نیاز به رقیق‌سازی</small>
          </div>
        </div>
      </div>
    </div>


    <div class="row r-28 overflow-hidden px-5 m-0 mb-md-5 ">
      <div class="col-md-4 bg-blue text-white py-2 px-4 text-justify p-md-5 r-28-r-b-0">
        <div class="text-end"><img src="/img/chat.png" alt=""></div>
        <h3 class="fw-bold">استعلام و مشاوره خرید</h3>
        <p class="m-0">
          برای اطلاع از قیمت و شرایط خرید محصول، فرم را تکمیل کنید یا مستقیم با واحد فروش تماس بگیرید.
        </p>
        <small>تماس با واحد فروش</small>
        <h3>09125802203</h3>
        <small>info@asallaziz.com</small>
      </div>
      <div class="col-md-8 border r-28 rounded-start-0 p-3">
        <div class="row">
          <div class="col-md-6 mb-3">
            <label for="name">نام و نام خانوادگی (ضروری)</label>
            <input id="name" type="text" class="form-control" placeholder="نام شما">
          </div>
          <div class="col-md-6 mb-3">
            <label for="mobile">شماره تماس (ضروری)</label>
            <input id="mobile" type="text" class="form-control" placeholder="شماره همراه شما">
          </div>
          <div class="col-md-6 mb-3">
            <label for="city">شهر / استان (اختیاری)</label>
            <input id="city" type="text" class="form-control" placeholder="محل زنبورستان">
          </div>
          <div class="col-md-6 mb-3">
            <label for="count">تعداد کندو (اختیاری)</label>
            <input id="count" type="text" class="form-control" placeholder="تعداد کندو های شما">
          </div>
          <div class="col-12 mb-3">
            <label for="message"></label>
            <textarea id="message" class="form-control" placeholder="درباره شرایط کندو یا مقدار موردنیاز بنویسید…"></textarea>
          </div>
         <div class="col-12 mb-3 d-md-flex justify-content-between">
         <small class="mt-1">این فرم برای استعلام است و به‌معنای ثبت سفارش نیست.</small>
         <div class="btn-orange p-2">ارسال درخواست
         <i class="bi bi-arrow-left"></i>
         </div>
         </div>
        </div>
      </div>

    </div>
  </div>
</template>
<script>

import {useRoute} from "vue-router";

export default {
  setup() {
    const route = useRoute();
    const products = [
      {
        id: 1,
        label: 'خوراک آماده زنبورعسل',
        image: '/img/1000g.png',
        title: 'محصـول 1000 گـرمی',
        weight: '1000',
        subTitle: 'مناسب برای کلنی‌های قوی و کندوهای بیشتر از ۵ قاب',
        text: 'خوراک کمکی نیمه‌جامد و آماده مصرف برای تغذیه زنبورعسل در دوره‌های کمبود شهد؛ بدون نیاز به افزودن آب یا رقیق‌سازی.',
        texture: 'نیمه جامد'
      },
      {
        id: 2,
        label: 'خوراک آماده زنبورعسل',
        image: '/img/590g.png',
        title: 'محصـول 490 گـرمی',
        weight: '490',
        subTitle: 'مناسب برای کندوهای ضعیف، برگرفته‌شـده و کمتر از ۵ قاب',
        text: 'خوراک کمکی نیمه‌جامد و آماده مصرف برای تغذیه زنبورعسل در دوره‌های کمبود شهد؛ بدون نیاز به افزودن آب یا رقیق‌سازی.',
        texture: 'نیمه جامد'
      },
    ];
    const id = route.params.id;
    const product = products.find((el) => {
      return el.id == id;
    });
    return {
      route, products, id, product,
    }
  }
}

</script>


<style scoped>

</style>