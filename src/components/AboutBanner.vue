<template>
  <div ref="wrapper" class="sections-wrapper mb-5">
    <div v-for="(item, index) in texts" :key="index" class="section-slot">
      <div class="section">
        <div class="position-relative">
          <img src="/img/about-0.png" class="mx-auto" width="100%" alt="">
          <!--        <img src="/img/aboutbgM.png" class="d-md-none" width="100%" alt="">-->
          <div class="row position-absolute row h-100 d-grid " style="top: 0; right: 0">
            <div class="about row align-self-center col-6 mx-auto">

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
