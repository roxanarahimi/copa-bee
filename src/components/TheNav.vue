<template>
  <nav class="navbar bg-dark border-bottom border-body navbar-expand-lg" data-bs-theme="dark">
    <div class="container-fluid px-5 w-100 d-lg-flex justify-content-lg-between">
      <div class="text-light d-none d-md-flex " >
        <p class="m-0">تماس باما</p>
       <img src="/img/phone.svg" alt="">
      </div>
      <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarSupportedContent"
              aria-controls="navbarSupportedContent" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>
      <div class="collapse navbar-collapse" id="navbarSupportedContent">
        <ul class="navbar-nav mx-auto mb-2 mb-lg-0">
          <li class="nav-item">
            <a class="nav-link" :class="{'active':$route.path == '/'}" aria-current="page" href="/">خانه</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" :class="{'active':$route.path == '/products'}" href="/products">محصولات</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" :class="{'active':$route.path == '/about'}" href="/about">درباره ما</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" :class="{'active':$route.path == '/articles'}" href="/articles">مقالات</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" :class="{'active':$route.path == '/new'}" href="/new">تازه‌های زنبورداری</a>
          </li>
          <li class="nav-item">
            <a class="nav-link" :class="{'active':$route.path == '/faq'}" href="/faq">سوالات متداول</a>
          </li>
          <li class="nav-item dropdown">
            <a class="nav-link dropdown-toggle" href="#" role="button" data-bs-toggle="dropdown" aria-expanded="false">
              همکاری‌ها
            </a>
            <ul class="dropdown-menu bg-transparent border-0 p-0">
              <li><a class="dropdown-item bg-orange rounded rounded-pill mb-1  fs-13 text-center" style="width: 100px" href="/colabs">شرکای ما</a></li>
              <li><a class="dropdown-item bg-orange rounded rounded-pill  fs-13 text-center" style="width: 100px" href="/contact">ارتباط با ما</a></li>
<!--              <li><hr class="dropdown-divider"></li>-->
            </ul>
          </li>

        </ul>
      </div>
      <div class="d-flex text-light d-md-none">
        <p class="m-0">تماس باما</p>
        <img src="/img/phone.svg" alt="">
      </div>
      <div>
        <img src="/img/CopaB.png" width="50px" alt="">
      </div>
    </div>
  </nav>
</template>
<script setup>

</script>

<style scoped>

</style>