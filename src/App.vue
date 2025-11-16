<template>
  <section class=" h-full lg:h-screen w-screen flex justify-center items-center lg:justify-between">
    <div class="h-full w-full lg:h-full lg:w-[830PX]">
        <div class="h-[115px] flex items-center lg:items-end">
            <img src="/images/logo.svg" alt="" class="ml-9 lg:ml-[120px]">
        </div>


        <div class="h-[260px] w-full lg:h-0 lg:w-0 lg:invisible overflow-hidden">
            <img src="/images/hero-mobile.jpg" alt="" class="h-full w-full object-cover">
        </div>

        <div class="w-full h-full mt-[70px] lg:mt-[140px] lg:h-[300px] lg:mx-[140px] flex justify-center lg:justify-start ">
            <h1 class="w-[230px] lg:w-[360px]  text-6xl lg:text-8xl text-center lg:text-start  lg:h-[300px]"><span class="text-[#F19291] font-light">WE'RE</span> <span class="font-bold">COMING SOON</span></h1>
        </div>

        <div class="w-full h-full mt-[25px] lg:mt-10 lg:mx-[140px] lg:h-[90px] flex justify-center lg:justify-start ">
            <p class="w-[300px] lg:w-[430px]  text-[#F19291] text-center lg:text-start ">Hello fellow shoppers! We're currently building our new fashion store. 
  Add your email below to stay up-to-date with announcements and our launch deals.
</p>
        </div>

        <div class="w-full h-full mt-[25px] lg:mt-10 lg:mx-[140px] lg:h-[90px] flex justify-center lg:justify-start ">
            <EmailForm/>
        </div>
        
        
    </div>



    <div class="h-0 w-0 lg:h-full lg:w-[620px] invisible lg:visible overflow-hidden">
        <img src="/images/hero-desktop.jpg" alt="" class="h-full w-full object-cover">
    </div>
  </section>
</template>

<script setup>
import EmailForm from './components/EmailForm.vue'
</script>