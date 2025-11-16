<template>
  <form @submit.prevent="handleSubmit" class="relative">
    <div class="relative inline-block">
      <input
        v-model="email"
        type="email"
        placeholder="Email Address"
        class="h-[50px] w-[280px] pl-4 pr-12 box-border  lg:w-[400px] border rounded-full outline-none"
        :class="error 
          ? 'border-red-800 bg-[#FFF5F5] border-[3px]' 
          : 'border-[#F19291]'
        "
      />
   
    
    </div>

    <button
      type="submit"
      class="h-[52px] w-[65px] lg:w-[90px] rounded-full 
             bg-linear-to-r from-[#F6B0B0] to-[#F29797]
             hover:bg-linear-to-r hover:from-[#FCDADB] hover:to-[#F7C9C9]
             text-white relative -ml-11
             transform hover:scale-105 hover:-translate-y-1
             transition-all duration-200 cursor-pointer"
    >
      <i class="fa-solid fa-greater-than"></i>
    </button>

    <p v-if="error" class="mt-2 text-[#F19291] text-sm font-medium">
      Please provide a valid email
    </p>

    <p v-if="success" class="mt-2 text-green-600 font-medium">
      ✅ Submitted successfully!
    </p>
  </form>
</template>

<script setup>
import { ref } from 'vue'

const email = ref('')
const error = ref(false)
const success = ref(false)

const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/

const handleSubmit = () => {
  error.value = false
  success.value = false

  const value = email.value.trim()

  if (!value || !emailRegex.test(value)) {
    error.value = true
    return
  }


  success.value = true

  
  setTimeout(() => {
    success.value = false
    email.value = ''
  }, 2000)
}
</script>