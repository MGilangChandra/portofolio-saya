<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

interface WorkflowStep {
    step: string
    duration: string
    title: string
    subtitle: string
    description: string
    deliverables: string[]
}

const sectionRef = ref<HTMLElement | null>(null)
const visibleSteps = ref<Set<number>>(new Set())
const lineProgress = ref<number>(0)

const steps: WorkflowStep[] = [
    {
        step: '01',
        duration: 'Day 1 — 3',
        title: 'Discovery & Scope',
        subtitle: 'Alignment & Technical Mapping',
        description:
            'Mapping business goals, user workflows, technical requirements, and realistic release milestones before writing a single line of code.',
        deliverables: ['Requirement Brief', 'Feature Roadmap'],
    },
    {
        step: '02',
        duration: 'Day 4 — 7',
        title: 'Architecture & UI',
        subtitle: 'System Schema & Interface Design',
        description:
            'Structuring database schemas, API contracts, wireframes, and high-contrast visual systems built for clarity and maintainability.',
        deliverables: ['Database ERD', 'Interactive Wireframes'],
    },
    {
        step: '03',
        duration: 'Week 2 — 4',
        title: 'Iterative Build',
        subtitle: 'Full-Stack Engineering & Staging',
        description:
            'Developing frontend and backend modules in transparent sprints with live staging previews for continuous feedback and testing.',
        deliverables: ['Staging Preview', 'API & UI Integration'],
    },
    {
        step: '04',
        duration: 'Launch Week',
        title: 'Launch & Handover',
        subtitle: 'Production Deployment & Support',
        description:
            'Zero-downtime deployment, performance tuning, documentation handover, and post-launch technical assistance.',
        deliverables: ['Production Live', 'System Documentation'],
    },
]

let observer: IntersectionObserver | null = null

const updateTimelineLine = () => {
    if (!sectionRef.value) return
    const rect = sectionRef.value.getBoundingClientRect()
    const windowHeight = window.innerHeight
    const startOffset = windowHeight * 0.72
    const totalScrollable = rect.height - windowHeight * 0.25

    if (totalScrollable <= 0) {
        lineProgress.value = 100
        return
    }

    const scrolled = startOffset - rect.top
    const pct = Math.min(100, Math.max(0, (scrolled / totalScrollable) * 100))
    lineProgress.value = pct
}

onMounted(() => {
    observer = new IntersectionObserver(
        (entries) => {
            entries.forEach((entry) => {
                if (entry.isIntersecting) {
                    const idx = Number((entry.target as HTMLElement).dataset.stepIndex)
                    if (!Number.isNaN(idx)) {
                        visibleSteps.value.add(idx)
                    }
                }
            })
        },
        { threshold: 0.2 }
    )

    const items = sectionRef.value?.querySelectorAll('[data-step-index]')
    items?.forEach((el) => observer?.observe(el))

    window.addEventListener('scroll', updateTimelineLine, { passive: true })
    window.addEventListener('resize', updateTimelineLine, { passive: true })
    updateTimelineLine()
})

onUnmounted(() => {
    observer?.disconnect()
    window.removeEventListener('scroll', updateTimelineLine)
    window.removeEventListener('resize', updateTimelineLine)
})
</script>

<template>
    <section id="workflow" ref="sectionRef"
        class="py-24 sm:py-32 px-6 sm:px-12 lg:px-16 max-w-7xl mx-auto border-t border-white/10 overflow-hidden">
        <!-- Section Header -->
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-16 sm:mb-24">
            <div>
                <p class="text-[11px] tracking-[0.24em] uppercase text-white/50">
                    Execution Process
                </p>
                <h2 class="mt-3 text-3xl sm:text-4xl font-normal tracking-tight text-white">
                    Workflow Timeline
                </h2>
            </div>
            <p class="max-w-md text-sm text-white/65 leading-relaxed">
                A structured, transparent build pipeline taking ideas from initial architecture to
                production release without unnecessary friction.
            </p>
        </div>

        <!-- Timeline Container -->
        <div class="relative">
            <!-- Base Vertical Rail (Left on Mobile, Center on Desktop) -->
            <div aria-hidden="true"
                class="absolute top-2 bottom-2 left-4 md:left-1/2 md:-translate-x-1/2 w-px bg-white/12">
                <!-- Animated Scroll Progress Fill -->
                <div class="w-full bg-gradient-to-b from-emerald-400 via-white to-white/70 transition-[height] duration-150 ease-out"
                    :style="{ height: `${lineProgress}%` }" />
            </div>

            <!-- Timeline Items -->
            <div class="space-y-12 sm:space-y-16 md:space-y-20">
                <div v-for="(item, index) in steps" :key="item.step" :data-step-index="index"
                    class="relative flex flex-col md:grid md:grid-cols-2 md:gap-22 md:items-center">
                    <!-- Center / Left Timeline Node -->
                    <div aria-hidden="true"
                        class="absolute left-4 md:left-1/2 -translate-x-1/2 top-7 md:top-1/2 md:-translate-y-1/2 z-10 flex items-center justify-center">
                        <span :class="[
                            'flex h-8 w-8 items-center justify-center rounded-full border text-[10px] font-mono transition-all duration-500',
                            visibleSteps.has(index)
                                ? 'border-emerald-400/70 bg-[#0c0e10] text-emerald-300 shadow-[0_0_20px_rgba(52,211,153,0.3)] scale-100'
                                : 'border-white/20 bg-[#0c0e10] text-white/40 scale-90',
                        ]">
                            {{ item.step }}
                        </span>
                    </div>

                    <!-- Card (Kolom 1 di Desktop untuk Genap, Kolom 2 di Desktop untuk Ganjil) -->
                    <div :class="[
                        'pl-12 md:pl-0 transition-all duration-700 ease-out',
                        index % 2 === 0 ? 'md:col-start-1' : 'md:col-start-2',
                        visibleSteps.has(index)
                            ? 'opacity-100 translate-y-0 md:translate-x-0'
                            : index % 2 === 0
                                ? 'opacity-0 translate-y-6 md:-translate-x-8'
                                : 'opacity-0 translate-y-6 md:translate-x-8',
                    ]" :style="{ transitionDelay: `${index * 90}ms` }">
                        <article :class="[
                            'group border border-white/10 bg-white/[0.02] p-6 sm:p-7 hover:border-white/30 hover:bg-white/[0.035] transition-all duration-300',
                            index % 2 === 0 ? 'md:text-right' : 'text-left',
                        ]">
                            <div :class="[
                                'flex items-center justify-between gap-3 border-b border-white/10 pb-3.5',
                                index % 2 === 0 ? 'md:flex-row-reverse' : '',
                            ]">
                                <span class="text-[10px] font-mono uppercase tracking-[0.2em] text-emerald-400/90">
                                    Phase {{ item.step }}
                                </span>
                                <span
                                    class="text-[10px] font-mono uppercase tracking-[0.16em] text-white/45 border border-white/10 px-2 py-0.5">
                                    {{ item.duration }}
                                </span>
                            </div>

                            <h3 class="mt-4 text-xl font-normal text-white group-hover:text-white transition-colors">
                                {{ item.title }}
                            </h3>
                            <p class="mt-1 text-[11px] uppercase tracking-[0.14em] text-white/45">
                                {{ item.subtitle }}
                            </p>
                            <p class="mt-3.5 text-sm text-white/70 leading-relaxed font-light">
                                {{ item.description }}
                            </p>

                            <div :class="[
                                'mt-5 flex flex-wrap gap-2',
                                index % 2 === 0 ? 'md:justify-end' : 'justify-start',
                            ]">
                                <span v-for="deliv in item.deliverables" :key="deliv"
                                    class="text-[10px] font-mono uppercase tracking-wider border border-white/12 bg-white/[0.02] px-2.5 py-1 text-white/65">
                                    {{ deliv }}
                                </span>
                            </div>
                        </article>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>