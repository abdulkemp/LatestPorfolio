<template>
  <div class="min-h-screen w-full bg-white text-slate-950">
    
    <main class="w-full h-fit flex flex-col justify-center items-center">
      <Navbar class="w-full h-fit flex flex-col justify-between items-center"/>
      <div id="home" class="w-full">
        <HomeView />
      </div>
      <AboutView />
      <ServicesView id="about" class="w-full h-fit flex flex-col justify-center items-center" />
      <WorkView id="projects" class="w-full h-fit flex flex-col justify-center items-center" />
      <ContactView class="w-full h-fit flex flex-col justify-center items-center" />
    </main>
    <Footer />
  </div>
</template>

<script setup>
import { nextTick, watch } from "vue";
import { useRoute } from "vue-router";
import Navbar from "./components/Navbar.vue";
import AboutView from "./views/AboutView.vue";
import ContactView from "./views/ContactView.vue";
import HomeView from "./views/HomeView.vue";
import ServicesView from "./views/ServicesView.vue";
import WorkView from "./views/WorkView.vue";
import Footer from "./components/Footer.vue";
const route = useRoute();

const sectionByPath = {
  "/": "home",
  "/about": "about",
  "/experience": "experience",
  "/projects": "projects",
  // "/process": "process",
  "/contact": "contact",
  // "/review": "review",
};


watch(
  () => route.path,
  async (path) => {
    await nextTick()

    const sectionId = sectionByPath[path]
    if (!sectionId) return

    const section = document.getElementById(sectionId)

    if (section) {
      const navbarHeight = document.querySelector('header')?.offsetHeight ?? 0

      const sectionPosition =
        section.getBoundingClientRect().top +
        window.scrollY -
        navbarHeight

      window.scrollTo({
        top: Math.max(0, sectionPosition),
        behavior: 'smooth',
      })
    }
  },
  { immediate: true }
)

</script>
