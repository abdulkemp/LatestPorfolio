<template>
  <section class="flex w-full flex-col items-stretch bg-black lg:flex-row">
    <div class="flex w-full flex-col gap-5 bg-gray-100 p-5 sm:p-8 lg:w-[58%] lg:p-10">
      <div class="flex w-full flex-col gap-6">
        <div class="flex w-full flex-col items-start gap-5 sm:flex-row sm:items-center">
          <div class="flex w-full flex-col justify-center gap-3 sm:flex-1">
            <h2 class="text-blue-500 text-lg font-bold">About Me</h2>
            <h1 class="text-3xl font-bold sm:text-4xl">Building Solutions That Makes A Difference</h1>
            <p class="text-base text-slate-600 sm:text-lg">
              I'm an intermediate software developer with 1.5 years of professional experience,
              currently working with PHP, Vue, MySQL and modern web technologies. I enjoy solving
              real-world problems and continuously learning new tools and best practices.
            </p>
          </div>
          <div class="flex h-56 w-full items-center justify-center sm:h-60 sm:w-1/3 sm:shrink-0">
            <div
              class="h-full w-full rounded-2xl bg-cover bg-center"
              :style="{
                backgroundImage: `url(${aboutme})`,
                backgroundSize: 'cover',
                backgroundPosition: 'center',
              }"
            ></div>
          </div>
        </div>
        <div class="flex w-full flex-col items-start gap-3">
          <div
            class="grid w-full grid-cols-1 gap-3 sm:grid-cols-2 2xl:grid-cols-4"
          >
            <div
              v-for="about in me"
              :key="about.name"
              class="group flex w-full flex-col items-start justify-start gap-3 rounded-xl border border-black p-3 text-left text-sm font-medium text-black"
            >
              <div class="flex flex-row items-center justify-center gap-1 rounded-xl bg-black p-3">
                <component
                  :is="about.icon"
                  :size="20"
                  weight="duotone"
                  class="shrink-0 text-blue-500"
                />
              </div>
              <div class="flex flex-col gap-1 justify-start items-start">
                <h1 class="font-bolder text-[17px]">{{ about.title }}</h1>
                <p>{{ about.description }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
    <div class="flex w-full flex-col items-start gap-5 bg-black p-5 sm:p-8 lg:w-[42%] lg:p-10">
      <div class="flex w-full flex-col gap-4">
        <div class="flex w-full flex-col items-start gap-2">
          <h2 class="text-blue-500 text-lg font-bold">Skills</h2>
          <h1 class="text-2xl font-bold text-white sm:text-3xl">Technologies I Work With</h1>
        </div>
        <div class="flex w-full flex-col items-center justify-center gap-5">
          <div class="grid w-full grid-cols-2 gap-2 sm:grid-cols-3">
            <div
              v-for="skill in skills"
              :key="skill.name"
              class="group flex flex-col items-center gap-3 rounded-xl border border-white/10 bg-gray-900 p-3 text-center text-sm font-medium text-white"
            >
              <Icon :icon="skill.icon" class="size-10 shrink-0" />

              <span class="font-medium text-white">
                {{ skill.name }}
              </span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { BaseCard } from '@/components/UI'
import aboutme from '@/assets/about-me.png'
import { Icon } from '@iconify/vue'
// import { locate } from '@iconify/json'
import { PhCode, PhPuzzlePiece, PhRocketLaunch, PhUsersThree } from '@phosphor-icons/vue'

const skills = [
  { name: 'Vue.js', icon: 'logos:vue' },
  { name: 'JavaScript', icon: 'logos:javascript' },
  { name: 'HTML5', icon: 'logos:html-5' },
  { name: 'CSS3', icon: 'logos:css-3' },
  { name: 'PHP', icon: 'logos:php' },
  { name: 'Docker', icon: 'logos:docker-icon' },
  { name: 'Tailwind CSS', icon: 'logos:tailwindcss-icon' },
  { name: 'MySQL', icon: 'logos:mysql' },
]
const me = [
  { name: 'Code', icon: PhCode, title: 'Clean Code', description: 'Maintainable solutions' },
  {
    name: 'Puzzle',
    icon: PhPuzzlePiece,
    title: 'Problem Solving',
    description: 'Turning ideas into reality',
  },
  {
    name: 'Learning',
    icon: PhRocketLaunch,
    title: 'Continuous Learning',
    description: 'Always improving',
  },
  {
    name: 'Team',
    icon: PhUsersThree,
    title: 'Team Collaboration',
    description: 'Effective communication',
  },
]
</script>
