<template>
<div>
  <about-tim-line />


</div>
</template>
<script>

import {defineComponent} from "vue";
import About from "@/components/About.vue";
import AboutTimLine from "@/components/aboutTimLine.vue";

export default defineComponent({
  components: {AboutTimLine, About}
})
</script>

<style scoped>

</style>