<template >
 <div class="container-fluid overflow-x-hidden position-relative w-100 p-0 m-0" ><!-- @mousemove="cursorShadow($event)"-->
    <nav-bar />
    <router-view/>
    <the-footer />
   <loader v-if="isLoading"/>
 </div>

</template>

<script>
import NavBar from "@/components/TheNav.vue";
import TheFooter from "@/components/TheFooter.vue";
import Loader from "@/components/Loader";

export default{
  components:{
    TheFooter,
    NavBar,Loader
  },
  data() {
    return {
      isLoading: true,
    };
  },
  mounted() {
    this.isLoading = true;
    document.getElementById('body').classList.add('stop-scrolling');

    document.querySelector('.loader-wrapper')?.classList.add('opacity-1')
    document.onreadystatechange = () => {
      if (document.readyState === 'complete') {
        this.isLoading = false;
        document.getElementById('body').classList.remove('stop-scrolling');

      }
    };
  },
  unmounted() {
    document.querySelector('.loader-wrapper')?.classList.add('opacity-0')
  },
  setup(){
    const cursorShadow = (e) => {
      let shadow = document.querySelector('.cursor-shadow')

      if (!shadow) {
        shadow = document.createElement('div')
        shadow.className = 'cursor-shadow'
        document.getElementsByTagName('body')[0].appendChild(shadow)
      }

      const rect = e.currentTarget.getBoundingClientRect()

      shadow.style.left = `${e.clientX - rect.left}px`
      shadow.style.top = `${e.clientY - rect.top}px`
    }

    return{
      cursorShadow
    }
  }
}
</script>
<style>

</style>