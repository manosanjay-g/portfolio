<script setup>
import { ref, onMounted, onUnmounted } from "vue";
// import SkillComponent from "./components/SkillComponent.vue";
// import ProjectComponent from "./components/ProjectComponent.vue";

// Changed to true so Dark Mode is the default state
const darkMode = ref(true);
const visibility = ref(false);

const handleScroll = () => {
  visibility.value = window.scrollY < 200;
};

onMounted(() => {
  window.addEventListener("scroll", handleScroll);
});

onUnmounted(() => {
  window.removeEventListener("scroll", handleScroll);
});

const openLink = (url) => {
  window.open(url, "_blank");
};

const skills = ref([
  { name: "iOS Development", imageSrc: "https://developer.apple.com/assets/elements/icons/swift/swift-256x256_2x.png" },
  { name: "React Native", imageSrc: "https://cdn.worldvectorlogo.com/logos/expo-go-app.svg" },
  { name: "VueJS", imageSrc: "https://vuejs.org/images/logo.png" },
  { name: "Tailwind CSS", imageSrc: "https://upload.wikimedia.org/wikipedia/commons/thumb/d/d5/Tailwind_CSS_Logo.svg/2048px-Tailwind_CSS_Logo.svg.png" },
  { name: "NodeJS", imageSrc: "https://cdn.iconscout.com/icon/free/png-256/node-js-3550841-2970426.png" },
  { name: "Rust", imageSrc: "https://rust-lang.org/logos/rust-logo-512x512.png" },
]);

const projects = ref([
  {
    name: "Pensive",
    desc: "A calm, structured workspace where tasks and knowledge live side by side. Plan, execute, and document thinking without losing clarity.",
    githubLink: "https://github.com/manosanjay-g/hallbooking-app",
    techStack: ["VueJS", "NodeJS", "ExpressJS", "MongoDB"],
  },
  {
    name: "Hall Booking",
    desc: "Designed for making the process of booking halls easier, utilizing a recommendation algorithm for finding the perfect venue.",
    githubLink: "https://github.com/manosanjay-g/hallbooking-app",
    techStack: ["VueJS", "NodeJS", "ExpressJS", "MongoDB"],
  },
  {
    name: "NFC Smart Health Card",
    desc: "A secure platform for hospitals and patients to store and access medical records with ease via NFC technology.",
    githubLink: "https://github.com/manosanjay-g/nfc_smart_card",
    techStack: ["VueJS", "NodeJS", "ExpressJS", "MongoDB"],
  },
]);

const goToTop = () => {
  window.scrollTo({ top: 0, behavior: "smooth" });
};
</script>

<template>
  <div :class="{ dark: darkMode }">
    <div class="min-h-screen bg-[#f5f5f7] dark:bg-black text-[#1d1d1f] dark:text-[#f5f5f7] font-sans selection:bg-blue-500 selection:text-white transition-colors duration-500">
      
      <nav class="fixed top-0 w-full z-50 backdrop-blur-xl bg-white/70 dark:bg-black/70 border-b border-gray-200/50 dark:border-gray-800/50 transition-colors duration-500">
        <div class="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">
          <h1 class="text-xl font-semibold tracking-tight cursor-pointer" @click="goToTop">
            <font-awesome-icon icon="fa-solid fa-laptop-code" class="mr-2 text-blue-500" />
            manosanjay
          </h1>
          <button @click="darkMode = !darkMode" class="p-2 rounded-full hover:bg-gray-200 dark:hover:bg-gray-800 transition">
            <font-awesome-icon :icon="darkMode ? 'fa-solid fa-sun' : 'fa-solid fa-moon'" />
          </button>
        </div>
      </nav>

      <main class="pt-32 pb-20 px-6 max-w-7xl mx-auto space-y-32">
        
        <section class="text-center space-y-6 animate-fade-in-up">
          <div class="mx-auto w-32 h-32 md:w-40 md:h-40 mb-8 overflow-hidden rounded-full shadow-[0_8px_30px_rgb(0,0,0,0.12)] border-4 border-white dark:border-[#1d1d1f]">
            <img src="./assets/main_image.jpg" alt="Mano Sanjay" class="w-full h-full object-cover" />
          </div>
          <h1 class="text-5xl md:text-7xl font-bold tracking-tighter">
            Mano Sanjay.
          </h1>
          <h2 class="text-2xl md:text-4xl font-semibold text-gray-500 dark:text-gray-400 tracking-tight">
            Mobile Development Engineer.
          </h2>
          <p class="max-w-2xl mx-auto text-lg md:text-xl text-gray-600 dark:text-gray-300 leading-relaxed mt-4">
            Crafting seamless, high-performance mobile experiences. <br class="hidden md:block"/> Turning complex problems into elegant code.
          </p>

          <div class="flex justify-center gap-6 pt-8">
            <button @click="openLink('https://www.linkedin.com/in/manosanjay/')" class="text-2xl text-[#1d1d1f] dark:text-white hover:text-blue-600 dark:hover:text-blue-400 transition-colors transform hover:scale-110 duration-300">
              <font-awesome-icon icon="fa-brands fa-linkedin" />
            </button>
            <button @click="openLink('https://github.com/manosanjay-g')" class="text-2xl text-[#1d1d1f] dark:text-white hover:text-gray-500 transition-colors transform hover:scale-110 duration-300">
              <font-awesome-icon icon="fa-brands fa-github" />
            </button>
          </div>
        </section>

        <section>
          <h3 class="text-3xl md:text-4xl font-bold tracking-tight mb-10 text-center">Core Technologies.</h3>
          <div class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-4">
            <div v-for="skill in skills" :key="skill.name" class="group bg-white dark:bg-[#1d1d1f] p-6 rounded-[2rem] shadow-sm hover:shadow-lg hover:scale-105 transition-all duration-300 flex flex-col items-center justify-center gap-4 border border-transparent dark:border-gray-800 cursor-default">
              <img :src="skill.imageSrc" :alt="skill.name" class="h-12 w-12 object-contain transition-transform duration-300 group-hover:-translate-y-1" />
              <span class="font-medium text-sm text-center">{{ skill.name }}</span>
            </div>
          </div>
        </section>

        <section>
          <h3 class="text-3xl md:text-4xl font-bold tracking-tight mb-10 text-center">Selected Works.</h3>
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="project in projects" :key="project.name" class="group bg-white dark:bg-[#1d1d1f] rounded-[2.5rem] p-8 shadow-sm hover:shadow-xl hover:-translate-y-1 transition-all duration-300 border border-transparent dark:border-gray-800 flex flex-col h-full cursor-pointer" @click="openLink(project.githubLink)">
              <div class="flex-grow">
                <h4 class="text-2xl font-bold tracking-tight mb-3 group-hover:text-blue-500 transition-colors">{{ project.name }}</h4>
                <p class="text-gray-600 dark:text-gray-400 text-sm leading-relaxed mb-6">
                  {{ project.desc }}
                </p>
              </div>
              <div class="flex flex-wrap gap-2 mt-auto">
                <span v-for="tech in project.techStack" :key="tech" class="text-xs font-medium bg-[#f5f5f7] dark:bg-black text-gray-700 dark:text-gray-300 px-3 py-1.5 rounded-full">
                  {{ tech }}
                </span>
              </div>
            </div>
          </div>
        </section>

        <section class="grid lg:grid-cols-2 gap-8">
          
          <div>
            <h3 class="text-3xl md:text-4xl font-bold tracking-tight mb-8">Experience.</h3>
            <div class="bg-white dark:bg-[#1d1d1f] rounded-[2.5rem] p-8 md:p-10 shadow-sm border border-transparent dark:border-gray-800 h-full hover:shadow-lg transition-shadow duration-300">
              
              <div class="flex items-center justify-between mb-6">
                <div>
                  <h4 class="text-xl font-bold tracking-tight">Rocket India</h4>
                  <p class="text-gray-500 dark:text-gray-400 text-sm font-medium">Formerly Mr. Cooper</p>
                </div>
                <span class="bg-gray-100 dark:bg-gray-800 text-xs font-semibold px-3 py-1 rounded-full">July 2024 – Present</span>
              </div>

              <div class="space-y-8">
                <div>
                  <h5 class="font-semibold text-lg mb-3">Mr.Cooper iOS App</h5>
                  <ul class="space-y-3 text-gray-600 dark:text-gray-300 text-sm md:text-base">
                    <li class="flex gap-3"><span class="text-blue-500">✦</span> Building and improving a production-scale iOS app focused on performance.</li>
                    <li class="flex gap-3"><span class="text-blue-500">✦</span> Delivered biometric login, push notifications, and white-label solutions.</li>
                    <li class="flex gap-3"><span class="text-blue-500">✦</span> Refactored legacy modules using Swift Concurrency.</li>
                  </ul>
                </div>

                <hr class="border-gray-100 dark:border-gray-800" />

                <div>
                  <h5 class="font-semibold text-lg mb-3">Redfin – Agent Tools App</h5>
                  <ul class="space-y-3 text-gray-600 dark:text-gray-300 text-sm md:text-base">
                    <li class="flex gap-3"><span class="text-blue-500">✦</span> Migrated app from bare React Native to Expo, improving workflow.</li>
                    <li class="flex gap-3"><span class="text-blue-500">✦</span> Upgraded to React Native New Architecture (Fabric & TurboModules).</li>
                    <li class="flex gap-3"><span class="text-blue-500">✦</span> Built speech-to-text feature for hands-free note-taking.</li>
                  </ul>
                </div>
              </div>

            </div>
          </div>

          <div>
            <h3 class="text-3xl md:text-4xl font-bold tracking-tight mb-8">Education.</h3>
            <div class="space-y-6">
              <div class="bg-white dark:bg-[#1d1d1f] rounded-[2.5rem] p-8 md:p-10 shadow-sm border border-transparent dark:border-gray-800 transition hover:shadow-lg duration-300">
                <span class="text-blue-500 font-semibold text-sm tracking-wide uppercase mb-2 block">2020 - 2024</span>
                <h4 class="text-2xl font-bold tracking-tight mb-2">B.E Computer Science</h4>
                <p class="text-gray-600 dark:text-gray-400">Rajalakshmi Engineering College</p>
              </div>

              <div class="bg-white dark:bg-[#1d1d1f] rounded-[2.5rem] p-8 md:p-10 shadow-sm border border-transparent dark:border-gray-800 transition hover:shadow-lg duration-300">
                <span class="text-blue-500 font-semibold text-sm tracking-wide uppercase mb-2 block">Class of 2020</span>
                <h4 class="text-2xl font-bold tracking-tight mb-2">HSC and SSLC</h4>
                <p class="text-gray-600 dark:text-gray-400">Kendriya Vidyalaya Ashok Nagar</p>
              </div>
            </div>
          </div>

        </section>

      </main>

      <button 
        :class="['fixed bottom-8 right-8 p-4 rounded-full bg-black/80 dark:bg-white/90 text-white dark:text-black shadow-lg backdrop-blur-md transition-all duration-300 z-50 hover:scale-110', visibility ? 'opacity-0 pointer-events-none translate-y-4' : 'opacity-100 translate-y-0']"
        @click="goToTop"
        aria-label="Scroll to top"
      >
        <font-awesome-icon icon="fa-solid fa-arrow-up" />
      </button>

    </div>
  </div>
</template>

<style scoped>
@keyframes fadeInUp {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}
.animate-fade-in-up {
  animation: fadeInUp 0.8s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}
</style>