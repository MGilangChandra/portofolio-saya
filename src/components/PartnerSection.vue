<script setup lang="ts">
import { ref, computed } from 'vue'

interface PartnerMember {
    number: string
    name: string
    alias: string
    role: string
    division: string
    location: string
    badge: string
    image: string
    tabs: {
        id: string
        label: string
        heading: string
        content: string
        tags: string[]
    }[]
    socials: { label: string; url: string }[]
}

const activePartnerIndex = ref<number>(0)
const activeTabId = ref<string>('overview')

const partners: PartnerMember[] = [
    {
        number: '01',
        name: 'Gilang Chandra Winata',
        alias: 'EmGee. / MJ',
        role: 'FrontEnd Engineer',
        division: 'UI Architecture & Web Systems',
        location: 'Medan, Indonesia',
        badge: 'EMGEESTUDIO • FRONTEND',
        image: 'https://tarucdn.kurokidaizaya.my.id/uploads/326bd1eb-1585-48e1-9a4d-e6d04fded188.png',
        tabs: [
            {
                id: 'overview',
                label: 'Role & Focus',
                heading: 'Frontend Architecture & Design Systems',
                content:
                    'Focuses on accessible component libraries, responsive editorial layouts, and high-performance web applications built with Vue 3, Nuxt 4, and TypeScript.',
                tags: ['Vue 3 / Nuxt 4', 'TypeScript', 'Tailwind CSS', 'UI/UX Systems'],
            },
            {
                id: 'builds',
                label: 'Key Contributions',
                heading: 'End-to-End Interface Engineering',
                content:
                    'Architected the frontend experience for STEMASI, SIAKAD multi-role dashboards, Outdoorent booking flows, and the Peduli Kebaikan fundraising platform.',
                tags: ['SIAKAD Portal', 'Peduli Kebaikan', 'Outdoorent', 'STEMASI'],
            },
            {
                id: 'principles',
                label: 'Work Principles',
                heading: 'Clarity, Speed & Maintainability',
                content:
                    'Prioritizes clean component boundaries, predictable state management, and sub-second perceived performance across mobile and desktop viewports.',
                tags: ['Responsive First', 'Clean Code', 'Iterative Delivery'],
            },
        ],
        socials: [
            { label: 'GitHub', url: 'https://github.com/MGilangChandra' },
            { label: 'LinkedIn', url: 'https://www.linkedin.com/in/m-gilang-chandra-winata/' },
            { label: 'Instagram', url: 'https://www.instagram.com/em.gee5handra_/' },
        ],
    },
    {
        number: '02',
        name: 'Andika Pratama',
        alias: 'Andika',
        role: 'Backend Engineer',
        division: 'API, Database & Infrastructure',
        location: 'Medan, Indonesia',
        badge: 'TARULAB • BACKEND',
        image: 'https://cdn.tarulab.id/uploads/b2c2f335-f790-4715-bde4-174a3e2cbef7.png',
        tabs: [
            {
                id: 'overview',
                label: 'Role & Focus',
                heading: 'Server Architecture & Data Reliability',
                content:
                    'Specializes in microservices architecture, relational database optimization, automated CI/CD pipelines, and high-availability Linux server infrastructure.',
                tags: ['Node.js', 'PostgreSQL', 'Prisma ORM', 'Docker & Linux'],
            },
            {
                id: 'builds',
                label: 'Key Contributions',
                heading: 'Core Engines & Academic Schemas',
                content:
                    'Engineered the database schemas, role-based access control APIs, and order processing engines powering SIAKAD and Outdoorent.',
                tags: ['RBAC Security', 'Database ERD', 'REST APIs', 'Cloudflare'],
            },
            {
                id: 'principles',
                label: 'Work Principles',
                heading: 'Resilience & Zero-Downtime Ops',
                content:
                    'Designs data models with strict integrity constraints, predictable query latency, and automated deployment workflows.',
                tags: ['Data Integrity', 'CI/CD', 'Scalable APIs'],
            },
        ],
        socials: [
            { label: 'Team Profile', url: 'https://tarulab.id/team' },
        ],
    },
    {
        number: '03',
        name: 'Darell Gadhi Purnomo',
        alias: 'Darellix Franchestein',
        role: 'Multimedia Specialist',
        division: 'Creative Direction & Motion',
        location: 'Medan, Indonesia',
        badge: 'TARULAB • MULTIMEDIA',
        image: 'https://darellixfranchestein.my.id/Darell.jpeg',
        tabs: [
            {
                id: 'overview',
                label: 'Role & Focus',
                heading: 'Visual Storytelling & Brand Media',
                content:
                    'Crafts cohesive visual assets, color-graded photography, motion graphics, and digital media tailored for modern web and product launches.',
                tags: ['Color Grading', 'Motion Edit', '3D & Visuals', 'Brand Assets'],
            },
            {
                id: 'builds',
                label: 'Key Contributions',
                heading: 'Product Visuals & Campaign Assets',
                content:
                    'Directed visual curation and media assets for STEMASI, Outdoorent product showcases, and Tarulab creative collaborations.',
                tags: ['Visual Curation', 'Promo Video', 'Social Media'],
            },
            {
                id: 'principles',
                label: 'Work Principles',
                heading: 'Rhythm, Atmosphere & Cohesion',
                content:
                    'Aligns every frame, transition, and visual asset with the product identity so engineering and aesthetics feel unified.',
                tags: ['Visual Rhythm', 'Brand Consistency', 'Editorial Eye'],
            },
        ],
        socials: [
            { label: 'Portfolio', url: 'https://darellixfranchestein.my.id' },
            { label: 'Team Profile', url: 'https://tarulab.id/team' },
        ],
    },
]

const currentPartner = computed<PartnerMember>(
    () => partners[activePartnerIndex.value] ?? partners[0]!
)

const currentTab = computed(() => {
    return (
        currentPartner.value.tabs.find((t) => t.id === activeTabId.value) ??
        currentPartner.value.tabs[0]!
    )
})

const selectPartner = (index: number) => {
    activePartnerIndex.value = index
    activeTabId.value = 'overview'
}
</script>

<template>
    <section id="team" class="py-24 sm:py-32 px-6 sm:px-12 lg:px-16 max-w-7xl mx-auto border-t border-white/10">
        <!-- Top Header Row -->
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
            <div>
                <p class="text-[11px] tracking-[0.24em] uppercase text-white/50">
                    — 01 / Engineering Team
                </p>
                <h2 class="mt-3 text-3xl sm:text-4xl lg:text-5xl font-normal tracking-tight text-white">
                    Partners.
                </h2>
            </div>

            <!-- Partner Selector Pills -->
            <div class="flex flex-wrap items-center gap-2">
                <button v-for="(member, idx) in partners" :key="member.number" type="button" @click="selectPartner(idx)"
                    :class="[
                        'px-3.5 py-2 text-xs font-mono tracking-wider border transition-all duration-200 cursor-pointer',
                        activePartnerIndex === idx
                            ? 'border-white bg-white text-[#0c0e10] font-medium'
                            : 'border-white/15 bg-white/[0.02] text-white/60 hover:border-white/40 hover:text-white',
                    ]">
                    {{ member.number }} · {{ member.name.split(' ')[0] }}
                </button>
            </div>
        </div>

        <!-- Split Dossier Layout -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-7 lg:gap-8 items-stretch">
            <!-- LEFT: Portrait Visual Card -->
            <div class="lg:col-span-5">
                <div
                    class="relative h-[430px] sm:h-[490px] w-full overflow-hidden rounded-2xl border border-white/15 bg-white/[0.03] group">
                    <!-- Top Story Progress Bars (3 segments) -->
                    <div class="absolute top-4 left-4 right-4 z-20 grid grid-cols-3 gap-1.5">
                        <button v-for="(p, i) in partners" :key="p.number" type="button" :aria-label="`View ${p.name}`"
                            @click="selectPartner(i)"
                            class="h-1 rounded-full overflow-hidden bg-white/25 cursor-pointer">
                            <span :class="[
                                'block h-full transition-all duration-300',
                                i <= activePartnerIndex ? 'w-full bg-white' : 'w-0 bg-white',
                            ]" />
                        </button>
                    </div>

                    <!-- Top Floating Badges -->
                    <div class="absolute top-8 left-4 right-4 z-20 flex items-center justify-between gap-2">
                        <span
                            class="rounded-full border border-white/15 bg-black/55 backdrop-blur-md px-3 py-1 text-[10px] font-mono uppercase tracking-[0.16em] text-white/85">
                            {{ currentPartner.badge }}
                        </span>
                        <span
                            class="rounded-full border border-white/15 bg-black/55 backdrop-blur-md px-3 py-1 text-[10px] font-mono tracking-widest text-white/80">
                            {{ activePartnerIndex + 1 }} / {{ partners.length }}
                        </span>
                    </div>

                    <!-- Portrait Image with Smooth Crossfade -->
                    <Transition mode="out-in" enter-active-class="transition-all duration-300 ease-out"
                        enter-from-class="opacity-0 scale-[1.02]" enter-to-class="opacity-100 scale-100"
                        leave-active-class="transition-all duration-200 ease-in"
                        leave-from-class="opacity-100 scale-100" leave-to-class="opacity-0">
                        <img :key="currentPartner.number" :src="currentPartner.image" :alt="currentPartner.name"
                            class="h-full w-full object-cover object-top grayscale contrast-110 group-hover:grayscale-0 transition-all duration-500" />
                    </Transition>

                    <!-- Bottom Gradient Overlay -->
                    <div
                        class="absolute inset-x-0 bottom-0 h-44 bg-gradient-to-t from-[#090b0d] via-[#090b0d]/80 to-transparent pointer-events-none" />

                    <!-- Bottom Identity Overlay -->
                    <div class="absolute bottom-5 left-5 right-5 z-20 flex items-end justify-between gap-4">
                        <div>
                            <h3 class="text-xl sm:text-2xl font-medium text-white tracking-tight">
                                {{ currentPartner.name }}
                            </h3>
                            <p class="mt-1 text-xs text-white/65">
                                {{ currentPartner.location }} • {{ currentPartner.role }}
                            </p>
                        </div>

                        <!-- Slide Dots -->
                        <div class="flex items-center gap-1.5 pb-1">
                            <button v-for="(p, i) in partners" :key="p.number" type="button"
                                :aria-label="`Select ${p.name}`" @click="selectPartner(i)" :class="[
                                    'h-1.5 rounded-full transition-all duration-300 cursor-pointer',
                                    activePartnerIndex === i
                                        ? 'w-5 bg-white'
                                        : 'w-1.5 bg-white/35 hover:bg-white/60',
                                ]" />
                        </div>
                    </div>
                </div>
            </div>

            <!-- RIGHT: Dossier Details Card -->
            <div class="lg:col-span-7">
                <div
                    class="h-full rounded-2xl border border-white/15 bg-white/[0.02] p-6 sm:p-8 lg:p-9 flex flex-col justify-between">
                    <div>
                        <!-- Top Pill Tabs -->
                        <div class="flex flex-wrap items-center gap-2 border-b border-white/10 pb-5">
                            <button v-for="tab in currentPartner.tabs" :key="tab.id" type="button"
                                @click="activeTabId = tab.id" :class="[
                                    'rounded-full px-4 py-2 text-xs font-medium transition-all duration-200 cursor-pointer',
                                    activeTabId === tab.id
                                        ? 'bg-white text-[#0c0e10] shadow-sm'
                                        : 'border border-white/12 bg-white/[0.02] text-white/65 hover:border-white/35 hover:text-white',
                                ]">
                                {{ tab.label }}
                            </button>
                        </div>

                        <!-- Structured Metadata Grid -->
                        <Transition mode="out-in" enter-active-class="transition-all duration-200 ease-out"
                            enter-from-class="opacity-0 translate-y-1.5" enter-to-class="opacity-100 translate-y-0"
                            leave-active-class="transition-all duration-150 ease-in"
                            leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-1.5">
                            <div :key="`${currentPartner.number}-${currentTab.id}`" class="mt-6 space-y-6">
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                                    <div>
                                        <p class="text-[10px] font-mono uppercase tracking-[0.2em] text-white/45">
                                            Full Name
                                        </p>
                                        <p class="mt-1.5 text-sm sm:text-base font-medium text-white">
                                            {{ currentPartner.name }}
                                        </p>
                                    </div>

                                    <div>
                                        <p class="text-[10px] font-mono uppercase tracking-[0.2em] text-white/45">
                                            Moniker / Handle
                                        </p>
                                        <p class="mt-1.5 text-sm sm:text-base font-medium text-white">
                                            {{ currentPartner.alias }}
                                        </p>
                                    </div>

                                    <div>
                                        <p class="text-[10px] font-mono uppercase tracking-[0.2em] text-white/45">
                                            Specialization
                                        </p>
                                        <p class="mt-1.5 text-sm text-white/85">
                                            {{ currentPartner.division }}
                                        </p>
                                    </div>

                                    <div>
                                        <p class="text-[10px] font-mono uppercase tracking-[0.2em] text-white/45">
                                            Core Role
                                        </p>
                                        <p class="mt-1.5 text-sm font-mono text-emerald-400">
                                            {{ currentPartner.role }}
                                        </p>
                                    </div>
                                </div>

                                <!-- Active Tab Description -->
                                <div class="pt-4 border-t border-white/10">
                                    <p class="text-[10px] font-mono uppercase tracking-[0.2em] text-white/45">
                                        {{ currentTab.heading }}
                                    </p>
                                    <p class="mt-2.5 text-sm sm:text-base text-white/75 leading-relaxed font-light">
                                        {{ currentTab.content }}
                                    </p>

                                    <div class="mt-4 flex flex-wrap gap-2">
                                        <span v-for="tag in currentTab.tags" :key="tag"
                                            class="border border-white/12 bg-white/[0.03] px-2.5 py-1 text-[11px] font-mono text-white/75">
                                            {{ tag }}
                                        </span>
                                    </div>
                                </div>
                            </div>
                        </Transition>
                    </div>

                    <!-- Bottom Row: Social Pills + See More Team Button -->
                    <div class="mt-8 pt-5 border-t border-white/10 flex flex-wrap items-center justify-between gap-4">
                        <div class="flex flex-wrap items-center gap-2">
                            <a v-for="soc in currentPartner.socials" :key="soc.label" :href="soc.url" target="_blank"
                                rel="noopener noreferrer"
                                class="inline-flex items-center gap-1.5 rounded-full border border-white/15 bg-white/[0.02] px-3.5 py-1.5 text-xs text-white/75 hover:border-white/45 hover:text-white transition-colors">
                                <span>{{ soc.label }}</span>
                                <span aria-hidden="true">↗</span>
                            </a>
                        </div>

                        <!-- See More Team Button -->
                        <a href="https://tarulab.id/team" target="_blank" rel="noopener noreferrer"
                            class="group inline-flex items-center gap-3 rounded-full border border-white/35 bg-white text-[#0c0e10] px-5 py-2.5 text-[11px] font-medium tracking-[0.18em] uppercase hover:bg-transparent hover:text-white transition-colors duration-200">
                            <span>See More...</span>
                            <span aria-hidden="true"
                                class="transition-transform duration-200 group-hover:translate-x-0.5">↗</span>
                        </a>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>