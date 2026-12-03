<script setup>
import { ref, nextTick, onMounted, onUnmounted } from "vue";

const darkMode = ref(true);
const commandInput = ref("");
const commandHistory = ref([]);
const typedCommands = ref([]);
const historyIndex = ref(-1);
const inputRef = ref(null);
const selectedStack = ref(null);
const typedWhoami = ref("");
const whoamiCommand = "whoami";
const bootReady = ref(false);

const stack = [
  { name: "Swift", category: "mobile / apple", note: "Production iOS apps, Swift Concurrency, biometric auth & SDKs." },
  { name: "SwiftUI", category: "ui / declarative", note: "Modern declarative interfaces across Apple platforms." },
  { name: "Vue.js", category: "web / frontend", note: "Fast, reactive web apps and product interfaces." },
  { name: "Express.js", category: "api / backend", note: "REST APIs, auth flows, and lightweight Node services." },
  { name: "Rust", category: "systems / p2p", note: "Memory-safe systems programming — powering Inai (P2P storage)." },
  { name: "Go", category: "services / cli", note: "Concurrent backend services, networking, and CLI tooling." },
];

const projects = [
  {
    name: "hangouts",
    url: "https://hangouts.pensive.cloud",
    displayUrl: "hangouts.pensive.cloud",
    desc: "Built by my company — a space to connect and hang out.",
  },
];

const experience = [
  {
    company: "ACV Auctions",
    note: "SDE2",
    period: "Jan 2027",
    roles: [
      {
        title: "iOS - Marketplace",
        bullets: [
          "Updating description in a couple of months.",
        ],
      },
    ],
  },
  {
    company: "Rocket India",
    note: "Formerly Mr. Cooper",
    period: "July 2024 - Dec 2026",
    roles: [
      {
        title: "Mr.Cooper iOS App",
        bullets: [
          "Building and improving a production-scale iOS app focused on performance.",
          "Delivered biometric login, push notifications, and white-label solutions.",
          "Refactored legacy modules using Swift Concurrency.",
        ],
      },
      {
        title: "Redfin - Agent Tools App",
        bullets: [
          "Migrated app from bare React Native to Expo, improving workflow.",
          "Upgraded to React Native New Architecture (Fabric & TurboModules).",
          "Built speech-to-text feature for hands-free note-taking.",
        ],
      },
    ],
  },
];

const education = [
  {
    period: "2020 - 2024",
    degree: "B.E Computer Science",
    school: "Rajalakshmi Engineering College",
  },
  {
    period: "Class of 2020",
    degree: "HSC and SSLC",
    school: "Kendriya Vidyalaya Ashok Nagar",
  },
];

const quickCommands = ["help", "neofetch", "ls", "cat inai.txt", "open hangouts", "theme", "clear"];

const availableCommands = [
  "help",
  "whoami",
  "neofetch",
  "ls",
  "cat about.txt",
  "cat stack.txt",
  "cat inai.txt",
  "cat experience.log",
  "cat education.log",
  "stack",
  "projects",
  "experience",
  "education",
  "open hangouts",
  "open github",
  "open linkedin",
  "ping inai",
  "theme",
  "clear",
];

const scrollTo = (id) => {
  const el = document.getElementById(id);
  if (el) {
    el.scrollIntoView({ behavior: "smooth", block: "start" });
  }
};

const selectStack = (item) => {
  selectedStack.value = selectedStack.value?.name === item.name ? null : item;
};

const executeCommand = async (rawInput) => {
  const raw = rawInput.trim();
  if (!raw) return;

  typedCommands.value.unshift(raw);
  historyIndex.value = -1;

  const cmd = raw.toLowerCase();
  let output = [];

  if (cmd === "clear") {
    commandHistory.value = [];
    commandInput.value = "";
    return;
  }

  if (cmd === "help") {
    output = [
      "Available commands:",
      "  whoami / about       - jump to bio & company",
      "  neofetch             - system & developer summary",
      "  ls                   - list portfolio files",
      "  cat <file>           - read stack.txt, inai.txt, about.txt",
      "  open <target>        - open hangouts, github, or linkedin",
      "  ping inai            - check Inai P2P storage status",
      "  theme                - toggle dark/light terminal",
      "  clear                - clear command output",
      "Tips: Press Tab to autocomplete, Up/Down for history, '/' to focus.",
    ];
  } else if (cmd === "neofetch") {
    output = [
      "manosanjay@portfolio",
      "--------------------",
      "Role:     Mobile Development Engineer & Founder",
      "Company:  Creator of Hangouts (hangouts.pensive.cloud)",
      "Building: Inai — Peer-to-Peer Storage [WIP]",
      "Stack:    Swift, SwiftUI, Vue.js, Express.js, Rust, Go",
      "Shell:    zsh (interactive web tty)",
      `Theme:    ${darkMode.value ? "dark" : "light"}`,
    ];
  } else if (cmd === "ls" || cmd === "ls -la") {
    output = [
      "drwxr-xr-x  projects/      (hangouts)",
      "-rw-r--r--  about.txt",
      "-rw-r--r--  stack.txt",
      "-rw-r--r--  inai.txt       [WIP]",
      "-rw-r--r--  experience.log",
      "-rw-r--r--  education.log",
    ];
  } else if (cmd === "cat about.txt") {
    output = [
      "Mano Sanjay — Mobile Development Engineer & Founder.",
      "Running a company that created Hangouts (hangouts.pensive.cloud).",
      "Working on Inai, a peer-to-peer storage solution [WIP].",
    ];
  } else if (cmd === "cat stack.txt") {
    output = stack.map((s) => `${s.name.padEnd(12, " ")} # ${s.category}`);
  } else if (cmd === "cat inai.txt" || cmd === "inai" || cmd === "ping inai") {
    output = [
      "inai [status: WIP]",
      "-> Peer-to-peer storage solution currently under active development.",
    ];
  } else if (cmd === "cat experience.log") {
    scrollTo("experience");
    output = [
      "ACV Auctions (SDE2, iOS - Marketplace) | Jan 2027",
      "Rocket India (Formerly Mr. Cooper)    | July 2024 - Dec 2026",
    ];
  } else if (cmd === "cat education.log") {
    scrollTo("education");
    output = [
      "2020 - 2024   | B.E Computer Science — Rajalakshmi Engineering College",
      "Class of 2020 | HSC and SSLC — Kendriya Vidyalaya Ashok Nagar",
    ];
  } else if (cmd === "theme") {
    darkMode.value = !darkMode.value;
    output = [`Switched terminal theme to ${darkMode.value ? "dark" : "light"}.`];
  } else if (["whoami", "about", "stack", "projects", "experience", "education"].includes(cmd)) {
    const target = cmd === "about" ? "whoami" : cmd;
    scrollTo(target);
    output = [`-> scrolled to #${target}`];
  } else if (cmd === "open hangouts" || cmd === "hangouts") {
    window.open("https://hangouts.pensive.cloud", "_blank", "noopener,noreferrer");
    output = ["-> opening https://hangouts.pensive.cloud"];
  } else if (cmd === "open github" || cmd === "github") {
    window.open("https://github.com/manosanjay-g", "_blank", "noopener,noreferrer");
    output = ["-> opening https://github.com/manosanjay-g"];
  } else if (cmd === "open linkedin" || cmd === "linkedin") {
    window.open("https://www.linkedin.com/in/manosanjay/", "_blank", "noopener,noreferrer");
    output = ["-> opening https://www.linkedin.com/in/manosanjay/"];
  } else if (cmd.startsWith("echo ")) {
    output = [raw.slice(5)];
  } else {
    output = [`zsh: command not found: ${raw}. Type 'help' for commands.`];
  }

  commandHistory.value.push({ cmd: raw, output });
  commandInput.value = "";
  await nextTick();
  inputRef.value?.focus();
};

const runCommand = () => executeCommand(commandInput.value);

const handleInputKeydown = (e) => {
  if (e.key === "ArrowUp") {
    e.preventDefault();
    if (historyIndex.value < typedCommands.value.length - 1) {
      historyIndex.value += 1;
      commandInput.value = typedCommands.value[historyIndex.value];
    }
  } else if (e.key === "ArrowDown") {
    e.preventDefault();
    if (historyIndex.value > 0) {
      historyIndex.value -= 1;
      commandInput.value = typedCommands.value[historyIndex.value];
    } else {
      historyIndex.value = -1;
      commandInput.value = "";
    }
  } else if (e.key === "Tab") {
    e.preventDefault();
    const partial = commandInput.value.trim().toLowerCase();
    if (!partial) return;
    const match = availableCommands.find((c) => c.startsWith(partial));
    if (match) {
      commandInput.value = match;
    }
  }
};

const handleGlobalKeydown = (e) => {
  if (e.key === "/" && document.activeElement !== inputRef.value && !["INPUT", "TEXTAREA"].includes(document.activeElement?.tagName)) {
    e.preventDefault();
    inputRef.value?.focus();
    inputRef.value?.scrollIntoView({ behavior: "smooth", block: "center" });
  }
};

let typeTimer = null;

onMounted(() => {
  window.addEventListener("keydown", handleGlobalKeydown);

  let idx = 0;
  typeTimer = setInterval(() => {
    idx += 1;
    typedWhoami.value = whoamiCommand.slice(0, idx);
    if (idx >= whoamiCommand.length) {
      clearInterval(typeTimer);
      setTimeout(() => {
        bootReady.value = true;
      }, 120);
    }
  }, 65);
});

onUnmounted(() => {
  window.removeEventListener("keydown", handleGlobalKeydown);
  if (typeTimer) clearInterval(typeTimer);
});
</script>

<template>
  <div :class="{ dark: darkMode }">
    <div
      class="relative min-h-screen font-mono text-sm md:text-[15px] leading-relaxed bg-[#f4f4f0] text-[#1a1a1a] dark:bg-[#0b0d0c] dark:text-[#d4d4d8] selection:bg-emerald-500 selection:text-black transition-colors duration-200"
    >
      <!-- Subtle CRT Scanline Overlay (dark mode only) -->
      <div class="pointer-events-none fixed inset-0 z-40 terminal-scanlines" aria-hidden="true"></div>
      <!-- Top Terminal Status Bar -->
      <header
        class="sticky top-0 z-50 border-b border-neutral-300 dark:border-neutral-800 bg-[#f4f4f0]/95 dark:bg-[#0b0d0c]/95 backdrop-blur-sm"
      >
        <div class="max-w-4xl mx-auto px-4 sm:px-6 py-3 flex flex-wrap items-center justify-between gap-3">
          <button
            @click="scrollTo('top')"
            class="font-semibold text-emerald-700 dark:text-emerald-400 hover:underline text-left"
          >
            manosanjay@portfolio:~$
          </button>

          <nav class="flex flex-wrap items-center gap-x-4 gap-y-1 text-xs sm:text-sm">
            <button @click="scrollTo('whoami')" class="hover:text-emerald-700 dark:hover:text-emerald-400 transition-colors">
              [about]
            </button>
            <button @click="scrollTo('stack')" class="hover:text-emerald-700 dark:hover:text-emerald-400 transition-colors">
              [stack]
            </button>
            <button @click="scrollTo('projects')" class="hover:text-emerald-700 dark:hover:text-emerald-400 transition-colors">
              [projects]
            </button>
            <button @click="scrollTo('experience')" class="hover:text-emerald-700 dark:hover:text-emerald-400 transition-colors">
              [exp]
            </button>
            <button @click="scrollTo('education')" class="hover:text-emerald-700 dark:hover:text-emerald-400 transition-colors">
              [edu]
            </button>
            <button
              @click="darkMode = !darkMode"
              class="text-neutral-500 dark:text-neutral-400 hover:text-emerald-700 dark:hover:text-emerald-400 transition-colors"
              aria-label="Toggle color theme"
            >
              [theme:{{ darkMode ? "dark" : "light" }}]
            </button>
          </nav>
        </div>
      </header>

      <!-- Main Terminal Buffer -->
      <main id="top" class="max-w-4xl mx-auto px-4 sm:px-6 py-10 sm:py-14 space-y-12">
        <!-- Session Banner -->
        <section class="border border-neutral-300 dark:border-neutral-800 bg-white/60 dark:bg-[#111413] p-5 sm:p-7">
          <div class="text-xs text-neutral-500 dark:text-neutral-500 mb-4 flex items-center justify-between border-b border-neutral-200 dark:border-neutral-800 pb-3">
            <span>tty01 — zsh — 80x24</span>
            <span>status: <span class="text-emerald-700 dark:text-emerald-400">online</span></span>
          </div>

          <div id="whoami" class="scroll-mt-20 space-y-4">
            <div class="flex items-center gap-2">
              <span class="text-emerald-700 dark:text-emerald-400 phosphor-glow">$</span>
              <span class="font-semibold">{{ typedWhoami }}</span>
              <span v-if="!bootReady" class="cursor-blink text-emerald-600 dark:text-emerald-400">█</span>
            </div>

            <div
              v-show="bootReady"
              class="pl-4 border-l-2 border-neutral-300 dark:border-neutral-800 space-y-3 terminal-reveal"
            >
              <div>
                <h1 class="text-2xl sm:text-3xl font-bold tracking-tight text-neutral-900 dark:text-white">
                  Mano Sanjay<span class="cursor-blink text-emerald-600 dark:text-emerald-400 phosphor-glow">_</span>
                </h1>
                <p class="text-emerald-700 dark:text-emerald-400 phosphor-glow mt-1">
                  Mobile Development Engineer &amp; Founder
                </p>
              </div>

              <p class="text-neutral-700 dark:text-neutral-300 max-w-2xl">
                Crafting native mobile experiences, web apps, and distributed systems.
                I run a company that created <a href="https://hangouts.pensive.cloud" target="_blank" rel="noopener noreferrer" class="underline decoration-emerald-600/60 dark:decoration-emerald-400/60 hover:text-emerald-700 dark:hover:text-emerald-400">Hangouts</a>,
                and I'm currently building <span class="font-semibold text-neutral-900 dark:text-white">Inai</span> — a peer-to-peer storage solution
                <span class="text-amber-700 dark:text-amber-400">[WIP]</span>.
              </p>

              <div class="flex flex-wrap gap-x-6 gap-y-2 pt-1 text-xs sm:text-sm">
                <a
                  href="https://github.com/manosanjay-g"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-neutral-600 dark:text-neutral-400 hover:text-emerald-700 dark:hover:text-emerald-400 transition-colors"
                >
                  -> github.com/manosanjay-g
                </a>
                <a
                  href="https://www.linkedin.com/in/manosanjay/"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="text-neutral-600 dark:text-neutral-400 hover:text-emerald-700 dark:hover:text-emerald-400 transition-colors"
                >
                  -> linkedin.com/in/manosanjay
                </a>
              </div>
            </div>
          </div>
        </section>

        <!-- Stack -->
        <section id="stack" class="scroll-mt-20 space-y-4">
          <div class="flex items-center justify-between gap-2">
            <div class="flex items-center gap-2">
              <span class="text-emerald-700 dark:text-emerald-400">$</span>
              <span class="font-semibold">cat stack.txt</span>
            </div>
            <span class="text-xs text-neutral-500 dark:text-neutral-500">[click item to inspect]</span>
          </div>

          <div class="border border-neutral-300 dark:border-neutral-800 bg-white/60 dark:bg-[#111413] p-5 sm:p-6 space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-y-3 gap-x-6">
              <button
                v-for="item in stack"
                :key="item.name"
                type="button"
                @click="selectStack(item)"
                :class="[
                  'flex items-baseline justify-between border-b border-dashed pb-1.5 text-left transition-colors',
                  selectedStack?.name === item.name
                    ? 'border-emerald-600 dark:border-emerald-400 text-emerald-700 dark:text-emerald-400'
                    : 'border-neutral-300 dark:border-neutral-800 hover:border-emerald-600/60 dark:hover:border-emerald-500/60'
                ]"
              >
                <span class="font-semibold" :class="selectedStack?.name === item.name ? 'text-emerald-700 dark:text-emerald-400' : 'text-neutral-900 dark:text-neutral-100'">
                  {{ selectedStack?.name === item.name ? `> ${item.name}` : item.name }}
                </span>
                <span class="text-xs text-neutral-500 dark:text-neutral-500">{{ item.category }}</span>
              </button>
            </div>

            <div
              v-if="selectedStack"
              :key="selectedStack.name"
              class="pt-3 border-t border-neutral-200 dark:border-neutral-800 text-xs sm:text-sm text-neutral-600 dark:text-neutral-400 flex items-baseline justify-between gap-4 terminal-line-in"
            >
              <span>
                <span class="text-emerald-700 dark:text-emerald-400 font-semibold">{{ selectedStack.name }}:</span>
                {{ selectedStack.note }}
              </span>
              <button
                type="button"
                @click="selectedStack = null"
                class="text-xs text-neutral-500 hover:text-neutral-900 dark:hover:text-neutral-200 shrink-0"
              >
                [x]
              </button>
            </div>
          </div>
        </section>

        <!-- Projects -->
        <section id="projects" class="scroll-mt-20 space-y-4">
          <div class="flex items-center gap-2">
            <span class="text-emerald-700 dark:text-emerald-400">$</span>
            <span class="font-semibold">ls -la ./projects</span>
          </div>

          <div class="space-y-3">
            <a
              v-for="project in projects"
              :key="project.name"
              :href="project.url"
              target="_blank"
              rel="noopener noreferrer"
              class="block border border-neutral-300 dark:border-neutral-800 bg-white/60 dark:bg-[#111413] p-5 sm:p-6 hover:border-emerald-600 dark:hover:border-emerald-500 transition-colors group"
            >
              <div class="flex flex-wrap items-baseline justify-between gap-2">
                <span class="text-lg font-bold text-neutral-900 dark:text-white group-hover:text-emerald-700 dark:group-hover:text-emerald-400 transition-colors">
                  ./{{ project.name }}
                </span>
                <span class="text-xs text-emerald-700 dark:text-emerald-400 underline underline-offset-4">
                  {{ project.displayUrl }} ->
                </span>
              </div>
              <p class="text-neutral-600 dark:text-neutral-400 mt-2">
                {{ project.desc }}
              </p>
            </a>
          </div>
        </section>

        <!-- Experience -->
        <section id="experience" class="scroll-mt-20 space-y-4">
          <div class="flex items-center gap-2">
            <span class="text-emerald-700 dark:text-emerald-400">$</span>
            <span class="font-semibold">cat experience.log</span>
          </div>

          <div
            v-for="exp in experience"
            :key="exp.company"
            class="border border-neutral-300 dark:border-neutral-800 bg-white/60 dark:bg-[#111413] p-5 sm:p-6 space-y-6"
          >
            <div class="flex flex-wrap items-baseline justify-between gap-2 border-b border-neutral-200 dark:border-neutral-800 pb-3">
              <div>
                <span class="text-lg font-bold text-neutral-900 dark:text-white">{{ exp.company }}</span>
                <span class="text-neutral-500 dark:text-neutral-400 ml-2 text-xs">({{ exp.note }})</span>
              </div>
              <span class="text-xs text-emerald-700 dark:text-emerald-400">[{{ exp.period }}]</span>
            </div>

            <div v-for="role in exp.roles" :key="role.title" class="space-y-2">
              <h3 class="font-semibold text-neutral-900 dark:text-neutral-100">
                > {{ role.title }}
              </h3>
              <ul class="space-y-1.5 pl-4 text-neutral-600 dark:text-neutral-400">
                <li v-for="(bullet, idx) in role.bullets" :key="idx" class="flex gap-2.5">
                  <span class="text-emerald-700 dark:text-emerald-400 select-none">-</span>
                  <span>{{ bullet }}</span>
                </li>
              </ul>
            </div>
          </div>
        </section>

        <!-- Education -->
        <section id="education" class="scroll-mt-20 space-y-4">
          <div class="flex items-center gap-2">
            <span class="text-emerald-700 dark:text-emerald-400">$</span>
            <span class="font-semibold">cat education.log</span>
          </div>

          <div class="border border-neutral-300 dark:border-neutral-800 bg-white/60 dark:bg-[#111413] p-5 sm:p-6 space-y-4">
            <div
              v-for="edu in education"
              :key="edu.degree"
              class="flex flex-col sm:flex-row sm:items-baseline sm:justify-between gap-1 border-b last:border-b-0 border-dashed border-neutral-300 dark:border-neutral-800 pb-3 last:pb-0"
            >
              <div>
                <div class="font-semibold text-neutral-900 dark:text-white">{{ edu.degree }}</div>
                <div class="text-neutral-600 dark:text-neutral-400 text-xs sm:text-sm">{{ edu.school }}</div>
              </div>
              <span class="text-xs text-emerald-700 dark:text-emerald-400 shrink-0">[{{ edu.period }}]</span>
            </div>
          </div>
        </section>

        <!-- Interactive Prompt -->
        <section
          @click="inputRef?.focus()"
          class="border border-neutral-300 dark:border-neutral-800 bg-white/60 dark:bg-[#111413] p-5 sm:p-6 space-y-4 cursor-text"
        >
          <div class="flex flex-wrap items-center justify-between gap-2 text-xs text-neutral-500 dark:text-neutral-500 border-b border-neutral-200 dark:border-neutral-800 pb-3">
            <span>Interactive shell — press '/' to focus, Tab to autocomplete</span>
            <div class="flex flex-wrap gap-1.5">
              <button
                v-for="qcmd in quickCommands"
                :key="qcmd"
                type="button"
                @click.stop="executeCommand(qcmd)"
                class="px-1.5 py-0.5 border border-neutral-300 dark:border-neutral-700 hover:border-emerald-600 dark:hover:border-emerald-400 hover:text-emerald-700 dark:hover:text-emerald-400 transition-colors"
              >
                {{ qcmd }}
              </button>
            </div>
          </div>

          <div v-for="(entry, i) in commandHistory" :key="i" class="space-y-1">
            <div class="flex items-center gap-2 terminal-line-in">
              <span class="text-emerald-700 dark:text-emerald-400 phosphor-glow">$</span>
              <span>{{ entry.cmd }}</span>
            </div>
            <div
              v-for="(line, j) in entry.output"
              :key="j"
              :style="{ animationDelay: `${j * 30}ms` }"
              class="pl-4 text-neutral-600 dark:text-neutral-400 whitespace-pre-wrap terminal-line-in"
            >
              {{ line }}
            </div>
          </div>

          <form @submit.prevent="runCommand" class="flex items-center gap-2">
            <label for="terminal-cmd" class="text-emerald-700 dark:text-emerald-400 select-none">$</label>
            <input
              id="terminal-cmd"
              ref="inputRef"
              v-model="commandInput"
              @keydown="handleInputKeydown"
              type="text"
              autocomplete="off"
              spellcheck="false"
              placeholder="type 'help' or click a command above..."
              class="w-full bg-transparent outline-none text-neutral-900 dark:text-neutral-100 placeholder:text-neutral-400 dark:placeholder:text-neutral-600"
            />
          </form>
        </section>

        <footer class="pt-4 pb-8 text-xs text-neutral-500 dark:text-neutral-600 flex flex-wrap justify-between gap-2 border-t border-neutral-300 dark:border-neutral-800">
          <span>EOF — manosanjay</span>
          <button @click="scrollTo('top')" class="hover:text-emerald-700 dark:hover:text-emerald-400 transition-colors">
            [top ^]
          </button>
        </footer>
      </main>
    </div>
  </div>
</template>
