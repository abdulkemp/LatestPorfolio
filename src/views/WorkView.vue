<template>
  <section
    class="flex h-fit w-full flex-col gap-5 scroll-mt-20 px-4 py-10 sm:px-6 lg:px-10"
  >
    <div v-show="hasProjects">
      <div class="flex w-full flex-col items-start justify-between gap-4 sm:flex-row sm:items-end">
        <div>
          <h2 class="text-lg font-bold text-blue-500">
            Projects
          </h2>
          <h1 class="text-3xl font-bold sm:text-4xl">
            Some of my recent projects
          </h1>
          <p>A few projects of I've worked on.</p>
        </div>
        <div v-if="projects.length >= 3">
          <RouterLink
            to="/"
            class="rounded-md px-3 py-1 text-sm font-bold text-black lg:inline-flex w-fit items-center gap-2"
            style="font-weight: 500"
          >
            Show More <PhArrowRight :size="18" />
          </RouterLink>
        </div>
      </div>

      <div class="mt-5 grid w-full auto-rows-fr grid-cols-1 gap-5 md:grid-cols-2 xl:grid-cols-3">
        <a
          v-for="project in projects"
          :key="project.title"
          :href="project.url"
          target="_blank"
          rel="noopener noreferrer"
          class="block"
        >
          <BaseCard
            variant="elevated"
            hoverable
            class="flex h-full min-h-85 flex-col overflow-hidden"
          >
            <template #header>
              <div
                class="aspect-16/10 w-full overflow-hidden rounded-xl bg-slate-100"
              >
                <img
                  :src="project.image"
                  :alt="`${project.title} project preview`"
                  class="h-full w-full object-cover"
                />
              </div>
            </template>
            <div class="flex h-full w-full flex-1 flex-col p-5">
              <h3 class="text-xl font-black text-slate-950" style="font-weight: 600;">
                {{ project.title }}
              </h3>
              <!-- <p class="mt-3 leading-7 text-slate-600 w-full flex items-center justify-between">
                {{ project.copy }} <PhArrowRight :size="18" />
              </p> -->
            </div>
          </BaseCard>
        </a>

        <div
          v-if="projects.length < 3"
          class="flex min-h-85 items-center justify-center rounded-xl border-2 border-dashed border-slate-300 bg-slate-50 p-8 text-center"
        >
          <div>
            <p class="text-2xl font-bold text-slate-950">More to come</p>
            <p class="mt-2 text-sm leading-6 text-slate-600">
              I'm currently working on new projects. Check back soon!
            </p>
          </div>
        </div>
      </div>
    </div>

    <div
      v-if="!hasProjects"
      class="w-full rounded-2xl border border-slate-200 bg-slate-50 px-5 py-12 text-center sm:px-8 sm:py-16"
    >
      <p class="text-2xl font-bold tracking-tight text-slate-950 sm:text-3xl">
        Projects are currently in the making!
      </p>
      <p class="mx-auto mt-3 max-w-2xl text-sm leading-6 text-slate-600 sm:text-base sm:leading-7">
        I'm currently working on building and refining projects. Check back soon to see what I've been working on.
      </p>
    </div>
  </section>
</template>

<script setup>
import { BaseCard } from "@/components/UI";
import { PhArrowRight } from "@phosphor-icons/vue";
import project1 from "@/assets/project1.png";
// import project2 from "@/assets/project2.png";
// import project3 from "@/assets/project3.png";

const projects = [
  {
    image: project1,
    title: "Moegsien Projects",
    // copy: "Web Development",
    url: "https://moegsien-projects.web.app",
  }
];

const hasProjects = projects.length > 0;
</script>
