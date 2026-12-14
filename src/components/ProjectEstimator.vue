<script setup lang="ts">
import { ref, computed } from 'vue'

interface EstimatorModule {
    id: string
    label: string
    category: string
    weeks: number
    stackHint: string
}

const modules: EstimatorModule[] = [
    {
        id: 'landing',
        label: 'Editorial Landing / Company Profile',
        category: 'Frontend',
        weeks: 1.5,
        stackHint: 'Nuxt 4 • Tailwind CSS',
    },
    {
        id: 'uiux',
        label: 'Custom UI/UX Design System',
        category: 'Design',
        weeks: 1,
        stackHint: 'Figma Prototype',
    },
    {
        id: 'rbac',
        label: 'Multi-Role Auth & Admin Dashboard',
        category: 'Full-Stack',
        weeks: 2,
        stackHint: 'PostgreSQL • Prisma ORM',
    },
    {
        id: 'payment',
        label: 'Payment Gateway Integration',
        category: 'Commerce',
        weeks: 1.5,
        stackHint: 'Midtrans Webhook',
    },
    {
        id: 'media',
        label: 'Brand Photo & Promo Video Pack',
        category: 'Multimedia',
        weeks: 1,
        stackHint: 'Color Grading & Motion',
    },
]

const selectedIds = ref<string[]>(['landing', 'uiux'])

const toggleModule = (id: string) => {
    if (selectedIds.value.includes(id)) {
        if (selectedIds.value.length > 1) {
            selectedIds.value = selectedIds.value.filter((item) => item !== id)
        }
    } else {
        selectedIds.value.push(id)
    }
}

const selectedModules = computed(() =>
    modules.filter((m) => selectedIds.value.includes(m.id))
)

const estimatedWeeks = computed(() => {
    const raw = selectedModules.value.reduce((acc, m) => acc + m.weeks, 0)
    const min = Math.max(1, Math.floor(raw))
    const max = Math.ceil(raw + (selectedModules.value.length > 2 ? 1 : 0.5))
    return `${min}–${max} Weeks`
})

const recommendedStack = computed(() => {
    const hints = new Set<string>()
    selectedModules.value.forEach((m) => hints.add(m.stackHint))
    hints.add('Cloudflare Edge')
    return Array.from(hints)
})

const estimatorWhatsappLink = computed(() => {
    const list = selectedModules.value.map((m) => `• ${m.label}`).join('\n')
    const msg = `Halo EmGee., saya mencoba Project Scope Estimator di website.\n\nModul yang dipilih:\n${list}\n\nEstimasi Timeline: ${estimatedWeeks.value}\n\nBoleh kita diskusikan detail dan penawarannya?`
    return `https://wa.me/6285762647933?text=${encodeURIComponent(msg)}`
})
</script>

<template>
    <section id="estimator" class="py-24 sm:py-32 px-6 sm:px-12 lg:px-16 max-w-7xl mx-auto border-t border-white/10">
        <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-14">
            <div>
                <p class="text-[11px] tracking-[0.24em] uppercase text-white/50">
                    Interactive Lab • Scope Simulator
                </p>
                <h2 class="mt-3 text-3xl sm:text-4xl font-normal tracking-tight text-white">
                    Build Timeline Estimator
                </h2>
            </div>
            <p class="max-w-md text-sm text-white/65 leading-relaxed">
                Select the modules your project requires to preview estimated delivery windows and
                recommended engineering architecture.
            </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
            <!-- Left: Module Checkboxes -->
            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-4">
                <button v-for="mod in modules" :key="mod.id" type="button" @click="toggleModule(mod.id)" :class="[
                    'text-left border p-5 transition-all duration-200 cursor-pointer flex flex-col justify-between',
                    selectedIds.includes(mod.id)
                        ? 'border-white/55 bg-white/[0.05] text-white'
                        : 'border-white/10 bg-white/[0.015] text-white/65 hover:border-white/30 hover:text-white',
                ]">
                    <div class="flex items-center justify-between gap-3">
                        <span class="text-[10px] font-mono uppercase tracking-[0.18em] text-white/45">
                            {{ mod.category }}
                        </span>
                        <span :class="[
                            'flex h-5 w-5 items-center justify-center border text-[11px] font-mono transition-colors',
                            selectedIds.includes(mod.id)
                                ? 'border-emerald-400 bg-emerald-400 text-[#0c0e10] font-bold'
                                : 'border-white/25 text-transparent',
                        ]">
                            ✓
                        </span>
                    </div>

                    <div class="mt-4">
                        <p class="text-sm sm:text-base font-normal leading-snug">
                            {{ mod.label }}
                        </p>
                        <p class="mt-1.5 text-[11px] font-mono text-white/45">
                            +{{ mod.weeks }}w est. · {{ mod.stackHint }}
                        </p>
                    </div>
                </button>
            </div>

            <!-- Right: Live Output Card -->
            <div class="lg:col-span-5 border border-white/20 bg-white/[0.025] p-7 sm:p-8 flex flex-col justify-between">
                <div>
                    <div class="flex items-center justify-between border-b border-white/10 pb-4">
                        <span class="text-[11px] font-mono uppercase tracking-[0.2em] text-emerald-400">
                            Live Estimate
                        </span>
                        <span class="text-xs font-mono text-white/50">
                            {{ selectedModules.length }} Module(s)
                        </span>
                    </div>

                    <div class="mt-6">
                        <p class="text-[11px] uppercase tracking-[0.18em] text-white/45">
                            Estimated Delivery Window
                        </p>
                        <p class="mt-2 text-4xl sm:text-5xl font-normal tracking-tight text-white">
                            {{ estimatedWeeks }}
                        </p>
                    </div>

                    <div class="mt-6 pt-5 border-t border-white/10">
                        <p class="text-[11px] uppercase tracking-[0.18em] text-white/45 mb-3">
                            Recommended Architecture
                        </p>
                        <div class="flex flex-wrap gap-2">
                            <span v-for="tech in recommendedStack" :key="tech"
                                class="border border-white/15 bg-black/30 px-2.5 py-1 text-xs font-mono text-white/80">
                                {{ tech }}
                            </span>
                        </div>
                    </div>
                </div>

                <div class="mt-8 pt-5 border-t border-white/10">
                    <a :href="estimatorWhatsappLink" target="_blank" rel="noopener noreferrer"
                        class="w-full inline-flex items-center justify-center gap-3 border border-white/45 bg-white text-[#0c0e10] px-5 py-3.5 text-xs font-medium tracking-[0.18em] uppercase hover:bg-transparent hover:text-white transition-colors">
                        <span>Send Estimate to WhatsApp</span>
                        <span aria-hidden="true">↗</span>
                    </a>
                </div>
            </div>
        </div>
    </section>
</template>