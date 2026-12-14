<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

interface Testimonial {
    quote: string
    author: string
    role: string
    project: string
    initials: string
}

const sectionRef = ref<HTMLElement | null>(null)
const isVisible = ref<boolean>(false)
const activeSlide = ref<number>(0)

const testimonials: Testimonial[] = [
    {
        quote: 'EmGee. translated our operational needs into a clean, fast web system. Communication throughout every iteration was clear, structured, and dependable.',
        author: 'Program Coordinator',
        role: 'Yayasan Peduli Kebaikan Dunia',
        project: 'Peduli Kebaikan Platform',
        initials: 'YP',
    },
    {
        quote: 'From interface architecture to final domain deployment, the attention to visual detail and responsiveness made the entire build process effortless.',
        author: 'STEMASI Cohort',
        role: 'Class Representative — STEMASI',
        project: 'STEMASI Web Showcase',
        initials: 'ST',
    },
    {
        quote: 'Their full-stack workflow bridged complex academic scheduling and attendance rules into an interface our teachers and students immediately understood.',
        author: 'Academic Operations',
        role: 'Institutional Partner — Medan',
        project: 'SIAKAD System',
        initials: 'AO',
    },
]

let observer: IntersectionObserver | null = null

onMounted(() => {
    observer = new IntersectionObserver(
        (entries) => {
            if (entries[0]?.isIntersecting) {
                isVisible.value = true
                observer?.disconnect()
            }
        },
        { threshold: 0.15 }
    )
    if (sectionRef.value) observer.observe(sectionRef.value)
})

onUnmounted(() => {
    observer?.disconnect()
})
</script>

<template>
    <section id="testimonials" ref="sectionRef"
        class="py-24 sm:py-32 px-6 sm:px-12 lg:px-16 max-w-7xl mx-auto border-t border-white/10">
        <!-- Header -->
        <div :class="[
            'flex flex-col md:flex-row md:items-end justify-between gap-6 mb-14 transition-all duration-700 ease-out',
            isVisible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-6',
        ]">
            <div>
                <p class="text-[11px] tracking-[0.24em] uppercase text-white/50">
                    Partner Endorsements
                </p>
                <h2 class="mt-3 text-3xl sm:text-4xl font-normal tracking-tight text-white">
                    Words from Collaborators
                </h2>
            </div>
            <p class="max-w-md text-sm text-white/65 leading-relaxed">
                Feedback from organizations and teams we have partnered with across web platforms
                and digital systems.
            </p>
        </div>

        <!-- Responsive Grid (1 col mobile, 2 cols tablet, 3 cols desktop) -->
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 lg:gap-8">
            <figure v-for="(item, index) in testimonials" :key="item.project" :class="[
                'group relative border border-white/10 bg-white/[0.02] p-6 sm:p-8 flex flex-col justify-between hover:border-white/30 hover:-translate-y-1 transition-all duration-500 ease-out overflow-hidden',
                isVisible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-8',
            ]" :style="{ transitionDelay: `${index * 120}ms` }">
                <!-- Top Hover Accent Line -->
                <span aria-hidden="true"
                    class="absolute top-0 left-0 right-0 h-[2px] bg-gradient-to-r from-emerald-400/80 via-white/80 to-transparent scale-x-0 origin-left group-hover:scale-x-100 transition-transform duration-500 ease-out" />

                <div>
                    <div class="flex items-center justify-between">
                        <span
                            class="text-2xl font-serif leading-none text-white/30 group-hover:text-emerald-400/80 transition-colors">
                            “
                        </span>
                        <span
                            class="text-[10px] font-mono uppercase tracking-[0.16em] border border-white/12 px-2.5 py-1 text-white/55 group-hover:border-white/25 group-hover:text-white/80 transition-colors">
                            {{ item.project }}
                        </span>
                    </div>

                    <blockquote class="mt-5 text-sm sm:text-base font-light text-white/85 leading-relaxed">
                        {{ item.quote }}
                    </blockquote>
                </div>

                <figcaption class="mt-8 pt-5 border-t border-white/10 flex items-center gap-3.5">
                    <div
                        class="flex h-9 w-9 shrink-0 items-center justify-center border border-white/20 bg-white/[0.04] text-[11px] font-mono tracking-wider text-white/85 group-hover:border-emerald-400/50 transition-colors">
                        {{ item.initials }}
                    </div>
                    <div class="min-w-0">
                        <p class="text-sm font-medium text-white truncate">
                            {{ item.author }}
                        </p>
                        <p class="text-xs text-white/55 truncate mt-0.5">
                            {{ item.role }}
                        </p>
                    </div>
                </figcaption>
            </figure>
        </div>
    </section>
</template>