<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

interface FaqItem {
    number: string
    tag: string
    question: string
    summary: string
    answer: string
    keyPoints: string[]
}

const sectionRef = ref<HTMLElement | null>(null)
const activeIndex = ref<number>(0)
const scrollStageProgress = ref<number>(0)

const faqs: FaqItem[] = [
    {
        number: '01',
        tag: 'Timeline',
        question: 'Berapa lama estimasi pengerjaan website atau sistem aplikasi?',
        summary: '1–2 minggu untuk company profile, 3–6 minggu untuk custom web app.',
        answer:
            'Landing page atau company profile umumnya memakan waktu 1–2 minggu dari tahap wireframe hingga rilis. Untuk web application custom dengan database, autentikasi multi-role, atau integrasi payment gateway, estimasi berkisar antara 3–6 minggu tergantung kompleksitas modul.',
        keyPoints: [
            '1–2 Minggu: Company Profile & Editorial Showcase',
            '3–6 Minggu: Custom Web App, RBAC & Payment Gateway',
            'Progress staging dapat dipantau setiap minggu',
        ],
    },
    {
        number: '02',
        tag: 'Scope',
        question: 'Apakah bisa memesan layanan spesifik saja (Frontend, UI/UX, atau Editing)?',
        summary: 'Bisa secara modular maupun paket penuh end-to-end.',
        answer:
            'Bisa. Anda dapat bekerja sama secara modular sesuai kebutuhan tim Anda—baik hanya untuk pengembangan frontend Vue/Nuxt, perancangan sistem UI/UX di Figma, editing foto & video promosi, maupun paket penuh dari arsitektur hingga deployment.',
        keyPoints: [
            'Modular: Frontend Only, UI/UX Design, atau Media Editing',
            'Full-Cycle: Perancangan sistem, coding, hingga rilis',
            'Kompatibel untuk kolaborasi dengan tim internal Anda',
        ],
    },
    {
        number: '03',
        tag: 'Payment',
        question: 'Bagaimana alur pembayaran dan revisi selama proyek berjalan?',
        summary: 'Sistem termin berbasis milestone dengan sesi review terukur.',
        answer:
            'Pengerjaan dibagi per tahapan (milestone) dengan sistem DP di awal dan pelunasan bertahap setelah versi staging disetujui. Setiap tahap mencakup sesi review dan revisi terukur agar hasil akhir presisi tanpa biaya tersembunyi.',
        keyPoints: [
            'Pembayaran bertahap mengikuti pencapaian milestone',
            'Review interaktif di link staging sebelum rilis',
            'Transparansi ruang lingkup kerja sejak awal',
        ],
    },
    {
        number: '04',
        tag: 'Support',
        question: 'Apakah termasuk setup domain, server, dan maintenance setelah rilis?',
        summary: 'Termasuk konfigurasi deployment, SSL, dan opsi pendampingan.',
        answer:
            'Ya. Kami membantu konfigurasi deployment (Cloudflare, VPS Linux, atau managed hosting), pengaturan SSL dan DNS, serah terima dokumentasi teknis, serta menyediakan opsi dukungan maintenance berkala setelah sistem resmi mengudara.',
        keyPoints: [
            'Setup Cloudflare DNS, SSL & Production Server',
            'Handover source code & dokumentasi penggunaan',
            'Opsi retainer maintenance & pembaruan fitur',
        ],
    },
]

const activeFaq = computed<FaqItem>(() => faqs[activeIndex.value] ?? faqs[0]!)

// Klik nomor atau kartu langsung melompat ke posisi scroll tahap tersebut di desktop
const selectFaq = (index: number) => {
    activeIndex.value = index

    if (window.innerWidth >= 1024 && sectionRef.value) {
        const rect = sectionRef.value.getBoundingClientRect()
        const sectionTop = window.scrollY + rect.top
        const scrollableDistance = rect.height - window.innerHeight
        if (scrollableDistance > 0) {
            const targetRatio = (index + 0.15) / faqs.length
            const targetScrollY = sectionTop + scrollableDistance * Math.min(0.95, targetRatio)
            window.scrollTo({ top: targetScrollY, behavior: 'smooth' })
        }
    }
}

const handleScroll = () => {
    if (window.innerWidth < 1024 || !sectionRef.value) return

    const rect = sectionRef.value.getBoundingClientRect()
    const scrollableDistance = rect.height - window.innerHeight

    if (scrollableDistance <= 0) return

    // Hitung seberapa jauh user sudah scroll di dalam track sticky #faq (0 s/d 1)
    const scrolledInside = -rect.top
    const progress = Math.min(1, Math.max(0, scrolledInside / scrollableDistance))
    scrollStageProgress.value = progress * 100

    // Bagi progress menjadi 4 zona merata untuk 01, 02, 03, 04
    const nextIndex = Math.min(faqs.length - 1, Math.floor(progress * faqs.length))
    activeIndex.value = nextIndex
}

onMounted(() => {
    window.addEventListener('scroll', handleScroll, { passive: true })
    window.addEventListener('resize', handleScroll, { passive: true })
    handleScroll()
})

onUnmounted(() => {
    window.removeEventListener('scroll', handleScroll)
    window.removeEventListener('resize', handleScroll)
})
</script>

<template>
    <!-- Track Scroll Tinggi di Desktop (lg:min-h-[280vh]) agar ke-4 item dapat giliran sticky penuh -->
    <section id="faq" ref="sectionRef"
        class="relative py-24 sm:py-32 lg:py-0 px-6 sm:px-12 lg:px-16 max-w-7xl mx-auto border-t border-white/10 lg:min-h-[280vh]">
        <!-- Sticky Stage yang Mengunci Kedua Kolom di Layar Desktop -->
        <div class="lg:sticky lg:top-0 lg:min-h-screen lg:flex lg:flex-col lg:justify-center ">
            <!-- Top Header + Numbered Step Pills (01 02 03 04) -->
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-10 lg:mb-12">
                <div>
                    <p class="text-[11px] tracking-[0.24em] uppercase text-white/50">
                        — Scroll Storytelling • Common Inquiries
                    </p>
                    <h2 class="mt-3 text-3xl sm:text-4xl lg:text-5xl font-normal tracking-tight text-white">
                        Frequently Asked Questions
                    </h2>
                </div>

                <!-- Interactive Number Pills -->
                <div class="inline-flex items-center gap-1.5 border border-white/15 bg-white/[0.02] p-1.5 w-fit">
                    <button v-for="(item, idx) in faqs" :key="item.number" type="button" @click="selectFaq(idx)" :class="[
                        'px-3.5 py-1.5 text-xs font-mono tracking-wider transition-all duration-200 cursor-pointer',
                        activeIndex === idx
                            ? 'bg-white text-[#0c0e10] font-medium'
                            : 'text-white/50 hover:text-white',
                    ]">
                        {{ item.number }}
                    </button>
                </div>
            </div>

            <!-- Split Sticky Grid -->
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 lg:gap-10 items-stretch">
                <!-- LEFT COLUMN: 4 Question Cards -->
                <div class="lg:col-span-5 flex flex-col justify-between gap-3.5">
                    <article v-for="(item, index) in faqs" :key="item.number" @click="selectFaq(index)" role="button"
                        tabindex="0" @keydown.enter="selectFaq(index)" :class="[
                            'border p-5 transition-all duration-300 cursor-pointer focus:outline-none',
                            activeIndex === index
                                ? 'border-white/50 bg-white/[0.045] opacity-100 shadow-[0_12px_32px_rgba(0,0,0,0.4)]'
                                : 'border-white/10 bg-white/[0.015] opacity-40 hover:opacity-75 hover:border-white/25',
                        ]">
                        <div class="flex items-center justify-between gap-3">
                            <span :class="[
                                'text-[10px] font-mono uppercase tracking-[0.2em] transition-colors',
                                activeIndex === index ? 'text-emerald-400' : 'text-white/45',
                            ]">
                                INQUIRY {{ item.number }}
                            </span>
                            <span
                                class="text-[10px] font-mono uppercase tracking-[0.16em] border border-white/15 px-2 py-0.5 text-white/65">
                                {{ item.tag }}
                            </span>
                        </div>

                        <h3 class="mt-2.5 text-base sm:text-lg font-normal text-white leading-snug">
                            {{ item.question }}
                        </h3>

                        <!-- Mobile-Only Accordion Answer -->
                        <div :class="[
                            'lg:hidden grid transition-[grid-template-rows,opacity] duration-300 ease-out',
                            activeIndex === index
                                ? 'grid-rows-[1fr] opacity-100 mt-4 pt-4 border-t border-white/10'
                                : 'grid-rows-[0fr] opacity-0',
                        ]">
                            <div class="overflow-hidden">
                                <p class="text-sm text-white/80 leading-relaxed font-light">
                                    {{ item.answer }}
                                </p>
                                <ul class="mt-4 space-y-1.5 text-xs text-white/65">
                                    <li v-for="point in item.keyPoints" :key="point" class="flex items-start gap-2">
                                        <span class="text-emerald-400">—</span>
                                        <span>{{ point }}</span>
                                    </li>
                                </ul>
                            </div>
                        </div>
                    </article>
                </div>

                <!-- RIGHT COLUMN: Sticky Answer Stage (Desktop) -->
                <div class="hidden lg:flex lg:col-span-7">
                    <div
                        class="relative w-full border border-white/20 bg-white/[0.025] p-9 xl:p-11 flex flex-col justify-between overflow-hidden">
                        <!-- Top Smooth Scroll Progress Bar -->
                        <div aria-hidden="true" class="absolute top-0 left-0 right-0 h-[2px] bg-white/10">
                            <div class="h-full bg-gradient-to-r from-emerald-400 via-white to-white/75 transition-[width] duration-150 ease-out"
                                :style="{ width: `${Math.max(15, scrollStageProgress)}%` }" />
                        </div>

                        <!-- Smooth Content Swap Transition -->
                        <Transition mode="out-in" enter-active-class="transition-all duration-250 ease-out"
                            enter-from-class="opacity-0 translate-y-2" enter-to-class="opacity-100 translate-y-0"
                            leave-active-class="transition-all duration-150 ease-in"
                            leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-2">
                            <div v-if="activeFaq" :key="activeFaq.number">
                                <!-- Header Meta -->
                                <div class="flex items-center justify-between border-b border-white/10 pb-5">
                                    <div class="flex items-center gap-3">
                                        <span class="h-2 w-2 rounded-full bg-emerald-400" />
                                        <span class="text-xs font-mono uppercase tracking-[0.2em] text-white/60">
                                            {{ activeFaq.number }} / {{ activeFaq.tag }}
                                        </span>
                                    </div>
                                    <span class="text-xs font-mono text-white/40">
                                        {{ activeIndex + 1 }} of {{ faqs.length }}
                                    </span>
                                </div>

                                <!-- Active Question -->
                                <h3 class="mt-6 text-2xl xl:text-[1.75rem] font-normal text-white leading-snug">
                                    {{ activeFaq.question }}
                                </h3>

                                <!-- Detailed Answer -->
                                <p class="mt-5 text-base text-white/80 leading-relaxed font-light">
                                    {{ activeFaq.answer }}
                                </p>

                                <!-- Key Highlights Box -->
                                <div class="mt-8 border border-white/10 bg-black/30 p-5">
                                    <p class="text-[10px] font-mono uppercase tracking-[0.2em] text-white/45 mb-3">
                                        Key Takeaways
                                    </p>
                                    <ul class="space-y-2.5 text-sm text-white/80">
                                        <li v-for="point in activeFaq.keyPoints" :key="point"
                                            class="flex items-start gap-2.5">
                                            <span class="text-emerald-400 font-mono">—</span>
                                            <span>{{ point }}</span>
                                        </li>
                                    </ul>
                                </div>
                            </div>
                        </Transition>

                        <!-- Bottom Action -->
                        <div class="mt-8 pt-5 border-t border-white/10 flex items-center justify-between">
                            <span class="text-xs text-white/45">
                                Keep scrolling to cycle through 01 — 04
                            </span>
                            <a href="#contact"
                                class="inline-flex items-center gap-2 text-xs font-mono uppercase tracking-[0.18em] text-white hover:text-emerald-300 transition-colors">
                                <span>Discuss Your Scope</span>
                                <span aria-hidden="true">→</span>
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>
</template>