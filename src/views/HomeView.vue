<template>
  <section
    class="relative isolate flex min-h-[80svh] w-full items-center overflow-hidden bg-cover bg-center py-24 text-black sm:min-h-[90svh] sm:py-20"
    :style="{ backgroundImage: `url(${heroBackground})` }"
  >
    <div class="mx-auto w-full max-w-7xl px-5 sm:px-8 lg:px-10">
      <div class="flex w-full flex-col gap-4 lg:w-1/2">
        <h2 class="text-2xl font-bold text-blue-500">Hello I'm,</h2>
        <h1 class="text-4xl font-bold text-white sm:text-5xl lg:text-6xl">
          Abdul Azeez <span class="text-blue-500 font-bold">Kemp</span>
        </h1>
        <h2 class="text-lg font-bold text-white sm:text-xl">
          Intermediate Software Developer
        </h2>
        <p class="w-full text-base text-gray-400 sm:w-3/4 sm:text-lg">
          I build modern, scalable web applications using PHP, Vue and modern web technologies. I enjoy turning ideas into clean, friendly and user-friendly solutions.
        </p>
        <div class="mt-6 flex flex-wrap items-center gap-3 sm:mt-10 sm:gap-x-6 view">
          <BaseButton
            variant="hero"
            class="cursor-pointer"
          >
            <RouterLink
              to="/projects"
              class="inline-flex w-fit items-center gap-2 rounded-md p-1 text-sm font-bold text-white"
            >
              View My Work <PhArrowRight :size="16" />
            </RouterLink>
          </BaseButton>

          <BaseButton
            variant="ghost"
            class="cursor-pointer border-0"
          >
            <RouterLink
              to="/contact"
              class="inline-flex w-fit items-center gap-2 rounded-md px-3 py-1 text-sm font-bold text-white"
            >
              Contact Me <PhArrowRight :size="16" class="text-white" />
            </RouterLink>
          </BaseButton>
        </div>
      </div>
    </div>
    <!-- <div class="p-4 w-1/2">
      <img
        src="/src/assets/dashboard1.png"
        alt=""
        class="w-full object-contain drop-shadow-[0_10px_10px_rgba(15,23,42,0.28)]"
      />
    </div> -->
  </section>
  <section>
    
  </section>
</template>

<script setup>
import { BaseButton } from "@/components/UI";
import { PhArrowRight } from "@phosphor-icons/vue";
import { RouterLink } from "vue-router";
import heroBackground from '@/assets/hero-background.png'
</script>


<style scoped>
.view {
  visibility: hidden;
}
</style>