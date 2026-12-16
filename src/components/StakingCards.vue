
<template>
  <div ref="wrapper" class="sections-wrapper">
    <div v-for="(item, index) in 5" :key="index" class="section-slot">
      <div class="section">
        CARD {{ index + 1 }}
      </div>
    </div>
  </div>
</template>

<script>
import { ref, onMounted, onBeforeUnmount, nextTick } from "vue";

export default {
  setup() {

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
          card.style.zIndex = `${index -10}`;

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
      wrapper
    };

  }
};
</script>

<style scoped>

.sections-wrapper {
  position: relative;
  padding: 70px 0 600px;
  min-height: 2000px;
}

.section-slot {
  height: 100vh;
  width: 100%;
  position: relative;
}

.section {
  width: 100%;
  height: 100vh;
  border: 1px solid #222;
  border-radius: 30px;

  display: flex;
  align-items: center;
  justify-content: center;

  font-size: 30px;
  font-weight: bold;
}

</style>
