<template>
  <div class="container-fluid px-0 home">
    <div class="position-relative banner mb-5">
      <img src="/img/hero.png" width="100%" alt="">
      <div class="row position-absolute h-100 d-grid text-light row justify-content-center" style="top: 0; left: 0;">
        <div class="align-self-center text-center d-none d-md-block  pe-5">
          <h1 style="font-size: 150px" class="w-100 text-center">کوپابی</h1>
<!--          <b style="font-size: 38px">باهم برای پیشرفت صنعت زنبور داری</b>-->
        </div>
        <div class="align-self-center text-end d-md-none pe-5">
          <h1 style="font-size: 80px">کوپابی</h1>
          <b style="font-size: 20px">باهم برای پیشرفت صنعت زنبور داری</b>
        </div>
      </div>
    </div>


    <about />

    <faq/>
    <articles/>
    <div class="w-100 d-flex justify-content-center my-5 px-5 logos">
      <div class="h-100"><img src="/img/beheshti.png" class="mx-2 mx-md-5 logoss" height="100%"></div>
      <div class="h-100"><img src="/img/Amadehlaziz.png" class="mx-2 mx-md-5 logoss" height="100%"></div>
      <div class="h-100"><img src="/img/etehadieh.png" class="mx-2 mx-md-5 logoss" height="100%"></div>
    </div>
  </div>
</template>

<script>

import Faq from '@/components/Faq.vue'
import Articles from '@/components/Articles.vue'
import About from '@/components/About.vue'

export default {
  name: 'HomeView',
  components: {Faq, Articles,About},
  setup() {
  }


}
</script>
<style>

</style>