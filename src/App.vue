<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted, watch, nextTick } from 'vue'
import PartnerSection from './components/PartnerSection.vue'
import WorkFlow from './components/WorkFlow.vue'
import ClientTestimonial from './components/ClientTestimonial.vue'
import ProjectEstimator from './components/ProjectEstimator.vue'
import FaqSection from './components/FaqSection.vue'

interface NavItem {
    id: string
    label: string
}

interface Project {
    number: string
    tag: string
    title: string
    category: 'Portfolio' | 'System' | 'Web App'
    categoryLabel: string
    status: 'Shipped' | 'In Progress'
    summary: string
    year: string
    url: string
    liveAvailable: boolean
    image: string
    overview: string
    problem: string
    solution: string
    highlights: string[]
    roles: { member: string; task: string }[]
}

const isMobileMenuOpen = ref<boolean>(false)
const activeSection = ref<string>('home')
const selectedCategory = ref<string>('All')
const selectedProject = ref<Project | null>(null)
const copiedEmail = ref<boolean>(false)

// Live Local Time (WIB / Medan)
const localTime = ref<string>('')
const updateLocalTime = () => {
    try {
        localTime.value = new Intl.DateTimeFormat('en-GB', {
            timeZone: 'Asia/Jakarta',
            hour: '2-digit',
            minute: '2-digit',
            second: '2-digit',
            hour12: false,
        }).format(new Date())
    } catch {
        localTime.value = ''
    }
}

// Command Palette (Ctrl+K / Cmd+K) State
const isCommandOpen = ref<boolean>(false)
const commandQuery = ref<string>('')
const commandInputRef = ref<HTMLInputElement | null>(null)

const openCommandPalette = async () => {
    isCommandOpen.value = true
    commandQuery.value = ''
    await nextTick()
    commandInputRef.value?.focus()
}

// Interactive WhatsApp Inquiry Builder State
const selectedInquiryService = ref<string>('Web Development')
const selectedInquiryScope = ref<string>('New Build / MVP')

const inquiryServices = [
    'Web Development',
    'UI/UX Design',
    'Editing Foto & Video',
    'Social Media Manager',
]

const inquiryScopes = [
    'New Build / MVP',
    'Redesign / Upgrade',
    'Monthly Retainer',
]

const whatsappLink = computed(() => {
    const message = `Halo EmGee., saya tertarik untuk berdiskusi mengenai project.\n\n• Layanan: ${selectedInquiryService.value}\n• Kebutuhan: ${selectedInquiryScope.value}\n\nBoleh kita jadwalkan diskusi singkat?`
    return `https://wa.me/6285762647933?text=${encodeURIComponent(message)}`
})

const copyEmail = async () => {
    try {
        await navigator.clipboard.writeText('mgilangchandra1@gmail.com')
        copiedEmail.value = true
        setTimeout(() => {
            copiedEmail.value = false
        }, 2200)
    } catch {
        copiedEmail.value = false
    }
}

const handleSelectNav = (id: string) => {
    activeSection.value = id
    isMobileMenuOpen.value = false
}

const navItems: NavItem[] = [
    { id: 'home', label: 'Home' },
    { id: 'team', label: 'Partners' },
    { id: 'projects', label: 'Projects' },
    { id: 'about', label: 'About' },
    { id: 'services', label: 'Services' },
    { id: 'contact', label: 'Contact' },
]

const trackedSectionIds = [
    'home',
    'team',
    'projects',
    'workflow',
    'about',
    'testimonials',
    'services',
    'estimator',
    'faq',
    'contact',
]

const sectionToNavMap: Record<string, string> = {
    home: 'home',
    team: 'team',
    projects: 'projects',
    workflow: 'projects',
    about: 'about',
    testimonials: 'about',
    services: 'services',
    estimator: 'services',
    faq: 'services',
    contact: 'contact',
}

const capabilityTicker = [
    'NUXT 4 & VUE ARCHITECTURE',
    'POSTGRESQL & PRISMA ORM',
    'MIDTRANS PAYMENT INTEGRATION',
    'MULTI-ROLE RBAC SYSTEMS',
    'CLOUDFLARE EDGE DEPLOYMENT',
    'UI/UX DESIGN SYSTEMS',
    'COMMERCIAL PHOTO & MOTION EDIT',
]

const projectCategories = ['All', 'System', 'Web App', 'Portfolio']

const projects: Project[] = [
    {
        number: '01',
        tag: '2025 • CLASS PORTFOLIO',
        title: 'STEMASI',
        category: 'Portfolio',
        categoryLabel: 'Class Portfolio Website',
        status: 'Shipped',
        summary: 'Vue.js • TailwindCSS',
        year: '2025',
        url: 'https://stemasi.site',
        liveAvailable: true,
        image: 'https://tarucdn.kurokidaizaya.my.id/uploads/32b554af-f02c-4fcc-a301-c8b5e01d29c3.jpeg',
        overview:
            'An interactive class archive and digital showcase documenting academic milestones, gallery moments, and student profiles.',
        problem:
            'Class memories, event documentation, and student rosters were scattered across chat groups with no unified visual home.',
        solution:
            'Built a fast, responsive editorial web showcase featuring structured galleries, member directories, and mobile-first navigation.',
        highlights: [
            'Responsive editorial layout with smooth section transitions',
            'Optimized image loading for gallery archives',
            'Custom domain deployment with zero-downtime static delivery',
        ],
        roles: [
            { member: 'M. Gilang Chandra Winata', task: 'Frontend Architecture' },
        ],
    },
    {
        number: '02',
        tag: '2026 • ACADEMIC SYSTEM',
        title: 'SIAKAD',
        category: 'System',
        categoryLabel: 'Academic Information System',
        status: 'In Progress',
        summary: 'Nuxt • TailwindCSS • PostgreSQL • Prisma',
        year: '2026',
        url: 'https://siakad.example.com',
        liveAvailable: false,
        image: '/images/siakad.png',
        overview:
            'Multi-role school management and digital attendance platform unifying students, teachers, homeroom advisors, and administrators.',
        problem:
            'Manual attendance tracking, fragmented grade reporting, and scheduling conflicts slowed down daily academic operations.',
        solution:
            'Engineered a role-based academic portal with GPS-verified attendance, automated schedule conflict checks, and synchronized report cards.',
        highlights: [
            'Multi-role RBAC for Students, Teachers, BK Counselors, and Admin',
            'GPS geofencing check-in & real-time attendance monitoring',
            'Automated class schedule & grade synchronization via PostgreSQL',
        ],
        roles: [
            { member: 'M. Gilang Chandra Winata', task: 'Full-Stack Nuxt UI, Role Dashboards, API, Infrastructure & Database Schema' },
        ],
    },
    {
        number: '03',
        tag: '2026 • RENTAL PAYMENTS',
        title: 'OUTDOORENT',
        category: 'Web App',
        categoryLabel: 'Rental & Payment Platform',
        status: 'In Progress',
        summary: 'Nuxt • TailwindCSS • PostgreSQL • Prisma',
        year: '2026',
        url: 'https://outdoorent.example.com',
        liveAvailable: false,
        image: '/images/outdoorent.png',
        overview:
            'End-to-end outdoor gear rental catalog, booking workflow, and payment tracking web application.',
        problem:
            'Equipment availability checks and rental deposit tracking relied on manual chat confirmations prone to double bookings.',
        solution:
            'Created a real-time gear catalog with structured booking states, automated cost calculation, and admin order management.',
        highlights: [
            'Real-time equipment availability & duration-based pricing',
            'Streamlined checkout and payment verification states',
            'Admin inventory control with automated image optimization',
        ],
        roles: [
            { member: 'M. Gilang Chandra Winata', task: 'Full-Stack, API, Infrastructure & Database Schema' },
        ],
    },
    {
        number: '04',
        tag: '2026 • PHILANTHROPY PLATFORM',
        title: 'PEDULI KEBAIKAN',
        category: 'Web App',
        categoryLabel: 'Crowdfunding & Donation Platform',
        status: 'In Progress',
        summary: 'Nuxt 4 • Prisma • Midtrans • TailwindCSS',
        year: '2026',
        url: 'https://pedulikebaikan.com',
        liveAvailable: false,
        image: '/images/pedulikebaikan.png',
        overview:
            'Transparent social fundraising and Zakat platform connecting donors with verified community campaigns.',
        problem:
            'Donors needed a frictionless mobile donation experience with instant payment settlement and transparent campaign updates.',
        solution:
            'Developed a slug-based campaign platform integrated with Midtrans payment gateway, Zakat calculator, and campaign management tools.',
        highlights: [
            'Integrated Midtrans checkout & built-in Zakat calculator',
            'SEO-friendly campaign slugs and real-time progress tracking',
            'Dedicated admin panel for program verification & updates',
        ],
        roles: [
            { member: 'M. Gilang Chandra Winata', task: 'Frontend Experience' },
            { member: 'Khalis Tofari', task: 'API Architecture & Webhook Security' },
        ],
    },
]

const filteredProjects = computed(() => {
    if (selectedCategory.value === 'All') return projects
    return projects.filter((p) => p.category === selectedCategory.value)
})

const services = [
    {
        number: '01',
        title: 'Web Development',
        description:
            'Responsive websites, web applications, and clean frontend & backend systems built for reliability and speed.',
    },
    {
        number: '02',
        title: 'UI/UX Design',
        description:
            'Structured user flows, clear wireframes, and modern interfaces focused on usability and visual consistency.',
    },
    {
        number: '03',
        title: 'Editing Foto & Video',
        description:
            'Color grading, retouching, and short-form or promotional video editing tailored for digital channels.',
    },
    {
        number: '04',
        title: 'Social Media Manager',
        description:
            'Content planning, consistent publishing cadence, and audience-focused curation across social platforms.',
    },
]

const techStacks = [
    {
        group: 'Frontend',
        items: ['Vue 3', 'Nuxt 4', 'TypeScript', 'Tailwind CSS'],
    },
    {
        group: 'Backend & Data',
        items: ['Node.js', 'PostgreSQL', 'Prisma ORM', 'REST API'],
    },
    {
        group: 'Infrastructure',
        items: ['Cloudflare', 'Linux', 'GitHub Actions', 'Docker'],
    },
    {
        group: 'Design & Media',
        items: ['Figma', 'Affinity Suite', 'Color Grading', 'Motion Edit'],
    },
]

const teamMembers = [
    {
        name: 'M. Gilang Chandra Winata',
        role: 'FrontEnd Engineer',
        bio: 'Focuses on accessible component libraries, responsive design systems, and high-performance web experiences.',
        image: 'https://tarucdn.kurokidaizaya.my.id/uploads/326bd1eb-1585-48e1-9a4d-e6d04fded188.png',
    },
    {
        name: 'Andika Pratama',
        role: 'Backend Engineer',
        bio: 'Specializes in microservices architecture, database optimization, CI/CD pipelines, and high-availability infrastructure.',
        image: 'https://cdn.tarulab.id/uploads/b2c2f335-f790-4715-bde4-174a3e2cbef7.png',
    },
    {
        name: 'Darell Gadhi Purnomo',
        role: 'Multimedia Specialist',
        bio: 'Crafts cohesive visual assets, motion graphics, and digital media tailored for modern web and product experiences.',
        image: 'https://tarucdn.kurokidaizaya.my.id/uploads/4b4d0680-d19c-4523-adba-1746f14e6159.png',
    },
]

// Command Palette Actions List
interface CommandAction {
    id: string
    group: string
    title: string
    subtitle: string
    run: () => void
}

const commandActions = computed<CommandAction[]>(() => [
    {
        id: 'nav-projects',
        group: 'Navigation',
        title: 'Jump to Projects',
        subtitle: 'Inspect selected builds & case studies',
        run: () => {
            document.getElementById('projects')?.scrollIntoView({ behavior: 'smooth' })
        },
    },
    {
        id: 'nav-workflow',
        group: 'Navigation',
        title: 'Jump to Workflow Timeline',
        subtitle: '4-phase execution pipeline',
        run: () => {
            document.getElementById('workflow')?.scrollIntoView({ behavior: 'smooth' })
        },
    },
    {
        id: 'nav-estimator',
        group: 'Interactive Lab',
        title: 'Open Build Timeline Estimator',
        subtitle: 'Calculate project duration & stack',
        run: () => {
            document.getElementById('estimator')?.scrollIntoView({ behavior: 'smooth' })
        },
    },
    {
        id: 'nav-faq',
        group: 'Navigation',
        title: 'Jump to FAQ',
        subtitle: 'Common inquiries on timelines & scope',
        run: () => {
            document.getElementById('faq')?.scrollIntoView({ behavior: 'smooth' })
        },
    },
    ...projects.map((p) => ({
        id: `proj-${p.number}`,
        group: 'Case Studies',
        title: `Inspect Case Study: ${p.title}`,
        subtitle: `${p.categoryLabel} (${p.status})`,
        run: () => {
            selectedProject.value = p
        },
    })),
    {
        id: 'act-email',
        group: 'Quick Actions',
        title: 'Copy Direct Email',
        subtitle: 'mgilangchandra1@gmail.com',
        run: () => {
            copyEmail()
        },
    },
    {
        id: 'act-wa',
        group: 'Quick Actions',
        title: 'Start WhatsApp Inquiry',
        subtitle: 'Direct chat with EmGee.',
        run: () => {
            window.open(whatsappLink.value, '_blank', 'noopener,noreferrer')
        },
    },
])

const filteredCommands = computed(() => {
    const q = commandQuery.value.trim().toLowerCase()
    if (!q) return commandActions.value
    return commandActions.value.filter(
        (c) =>
            c.title.toLowerCase().includes(q) ||
            c.subtitle.toLowerCase().includes(q) ||
            c.group.toLowerCase().includes(q)
    )
})

const executeCommand = (action: CommandAction) => {
    isCommandOpen.value = false
    action.run()
}

const handleImageError = (event: Event, title: string) => {
    const target = event.target as HTMLImageElement
    target.onerror = null
    target.src = `https://placehold.co/1200x750/13161a/9ca3af?text=${encodeURIComponent(title)}`
}

const scrollProgress = ref<number>(0)
const showScrollTop = ref<boolean>(false)

const handleScroll = () => {
    const scrollY = window.scrollY || document.documentElement.scrollTop
    const docHeight = document.documentElement.scrollHeight - window.innerHeight
    scrollProgress.value = docHeight > 0 ? Math.min(100, Math.max(0, (scrollY / docHeight) * 100)) : 0
    showScrollTop.value = scrollY > 400

    const scrollPosition = scrollY + window.innerHeight * 0.4
    for (const id of trackedSectionIds) {
        const el = document.getElementById(id)
        if (el) {
            const top = el.offsetTop
            const height = el.offsetHeight
            if (scrollPosition >= top && scrollPosition < top + height) {
                activeSection.value = sectionToNavMap[id] || id
                break
            }
        }
    }
}

const handleKeydown = (e: KeyboardEvent) => {
    if ((e.metaKey || e.ctrlKey) && e.key.toLowerCase() === 'k') {
        e.preventDefault()
        if (isCommandOpen.value) {
            isCommandOpen.value = false
        } else {
            openCommandPalette()
        }
        return
    }

    if (e.key === 'Escape') {
        if (isCommandOpen.value) {
            isCommandOpen.value = false
        } else if (selectedProject.value) {
            selectedProject.value = null
        }
    }
}

watch([selectedProject, isCommandOpen], ([projVal, cmdVal]) => {
    document.body.style.overflow = projVal || cmdVal ? 'hidden' : ''
})

let clockTimer: ReturnType<typeof setInterval> | null = null

onMounted(() => {
    updateLocalTime()
    clockTimer = setInterval(updateLocalTime, 1000)

    window.addEventListener('scroll', handleScroll, { passive: true })
    window.addEventListener('resize', handleScroll, { passive: true })
    window.addEventListener('keydown', handleKeydown)
    handleScroll()
})

onUnmounted(() => {
    if (clockTimer) clearInterval(clockTimer)
    window.removeEventListener('scroll', handleScroll)
    window.removeEventListener('resize', handleScroll)
    window.removeEventListener('keydown', handleKeydown)
    document.body.style.overflow = ''
})

const scrollToTop = () => {
    window.scrollTo({ top: 0, behavior: 'smooth' })
    activeSection.value = 'home'
    isMobileMenuOpen.value = false
}
</script>

<template>
    <div class="min-h-screen bg-[#0c0e10] text-[#f3f4f6] selection:bg-white/20 selection:text-white">
        <!-- Top Brand Header -->
        <header
            class="absolute top-0 left-0 right-0 z-30 flex items-center justify-between px-6 py-7 sm:px-12 lg:px-16">
            <a href="#home"
                class="text-xs sm:text-sm font-medium tracking-[0.22em] uppercase text-white/95 hover:text-white transition-colors">
                EmGee.
            </a>
            <div class="flex items-center gap-4 sm:gap-6">
                <span
                    class="hidden md:inline-flex items-center gap-2 text-[11px] tracking-[0.18em] uppercase text-white/65">
                    <span class="h-1.5 w-1.5 rounded-full bg-emerald-400 animate-pulse" />
                    Available for Projects
                </span>

                <span v-if="localTime"
                    class="hidden lg:inline-block text-[11px] font-mono tracking-[0.16em] uppercase text-white/45">
                    MEDAN • {{ localTime }} WIB
                </span>

                <button type="button" @click="openCommandPalette"
                    class="inline-flex items-center gap-2 border border-white/20 bg-white/[0.03] px-3 py-1.5 text-[10px] font-mono uppercase tracking-[0.16em] text-white/75 hover:border-white/50 hover:text-white transition-colors cursor-pointer">
                    <span>Search</span>
                    <kbd class="border border-white/20 px-1.5 py-0.5 text-[9px] text-white/60">⌘K</kbd>
                </button>
            </div>
        </header>

        <!-- HERO SECTION -->
        <section id="home" class="relative min-h-screen w-full flex flex-col justify-between overflow-hidden">
            <img src="https://images.unsplash.com/photo-1518770660439-4636190af475?auto=format&fit=crop&w=2000&q=85"
                alt="Modern software architecture backdrop"
                class="absolute inset-0 h-full w-full object-cover object-center opacity-55" />

            <div class="absolute inset-0 bg-linear-to-r from-[#090b0d]/92 via-[#090b0d]/65 to-[#090b0d]/35" />
            <div class="absolute inset-0 bg-linear-to-t from-[#0c0e10] via-transparent to-[#090b0d]/50" />

            <div class="relative z-10 w-full max-w-7xl mx-auto px-6 sm:px-12 lg:px-16 pt-36 sm:pt-44 pb-16 my-auto">
                <div class="max-w-3xl">
                    <h1
                        class="text-4xl sm:text-6xl md:text-7xl lg:text-[5.25rem] font-normal tracking-[-0.02em] leading-[1.03] uppercase text-white/95">
                        BUILD CLEAN<br />
                        DIGITAL SYSTEMS
                    </h1>

                    <p class="mt-6 sm:mt-8 max-w-md text-sm sm:text-base leading-relaxed text-white/75 font-light">
                        A full-stack software development practice crafting scalable web
                        applications, cloud APIs, and modern digital products for startups and
                        institutions.
                    </p>

                    <div class="mt-9 sm:mt-11 flex flex-wrap items-center gap-4">
                        <a href="#projects"
                            class="inline-flex items-center gap-4 border border-white/45 bg-white text-[#0c0e10] px-6 py-3.5 text-[11px] sm:text-xs font-medium tracking-[0.2em] uppercase hover:bg-transparent hover:text-white transition-colors duration-200">
                            <span>VIEW PROJECTS</span>
                            <span aria-hidden="true">→</span>
                        </a>
                        <a href="#estimator"
                            class="inline-flex items-center gap-3 border border-white/25 px-6 py-3.5 text-[11px] sm:text-xs font-medium tracking-[0.2em] uppercase text-white/85 hover:border-white/60 hover:text-white transition-colors duration-200">
                            <span>ESTIMATE BUILD</span>
                        </a>
                    </div>
                </div>
            </div>

            <!-- Vertical Scroll Indicator -->
            <div
                class="hidden sm:flex flex-col items-center gap-3 absolute right-8 lg:right-12 bottom-24 z-10 text-white/55">
                <span class="text-[10px] tracking-[0.28em] uppercase [writing-mode:vertical-rl]">
                    SCROLL
                </span>
                <span class="w-px h-10 bg-white/35" />
            </div>

            <!-- Infinite Capability Marquee Strip -->
            <div
                class="relative z-10 w-full border-t border-white/10 bg-[#090b0d]/70 backdrop-blur-sm py-3.5 overflow-hidden">
                <div class="animate-marquee flex items-center gap-10">
                    <template v-for="loop in 2" :key="loop">
                        <div v-for="item in capabilityTicker" :key="`${loop}-${item}`"
                            class="flex items-center gap-10 shrink-0">
                            <span class="text-[11px] font-mono tracking-[0.22em] uppercase text-white/55">
                                {{ item }}
                            </span>
                            <span class="h-1 w-1 rounded-full bg-emerald-400/70" />
                        </div>
                    </template>
                </div>
            </div>
        </section>

        <!-- Partner Section -->
        <PartnerSection/>

        <!-- PROJECTS SECTION -->
        <section id="projects" class="py-24 sm:py-32 px-6 sm:px-12 lg:px-16 max-w-7xl mx-auto border-t border-white/10">
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-10">
                <div>
                    <p class="text-[11px] tracking-[0.24em] uppercase text-white/50">
                        02 / Selected Builds
                    </p>
                    <h2 class="mt-3 text-4xl sm:text-5xl font-normal tracking-[-0.02em] uppercase text-white">
                        PROJECTS
                    </h2>
                </div>
                <p class="max-w-sm text-xs sm:text-sm text-white/60 leading-relaxed md:text-right">
                    Selected web applications and digital systems crafted with clean
                    architecture. Select any build to inspect its case study.
                </p>
            </div>

            <!-- Category Filter Bar -->
            <div class="flex flex-wrap items-center gap-2 mb-14 sm:mb-16">
                <button v-for="cat in projectCategories" :key="cat" type="button" @click="selectedCategory = cat"
                    :class="[
                        'px-4 py-2 text-[11px] tracking-[0.18em] uppercase border transition-colors cursor-pointer',
                        selectedCategory === cat
                            ? 'border-white bg-white text-[#0c0e10] font-medium'
                            : 'border-white/15 bg-white/[0.02] text-white/65 hover:border-white/40 hover:text-white',
                    ]">
                    {{ cat }}
                </button>
            </div>

            <!-- Staggered Editorial Grid -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-x-10 gap-y-16 md:gap-y-24 items-start">
                <article v-for="(project, index) in filteredProjects" :key="project.number"
                    @click="selectedProject = project" role="button" tabindex="0"
                    @keydown.enter="selectedProject = project" :class="[
                        'group block cursor-pointer focus:outline-none',
                        index % 2 === 1 ? 'md:mt-20' : '',
                    ]">
                    <div
                        class="relative aspect-[16/10] w-full overflow-hidden bg-white/[0.03] mb-4 border border-white/10">
                        <img :src="project.image" :alt="project.title" @error="handleImageError($event, project.title)"
                            class="h-full w-full object-cover group-hover:scale-[1.03] transition-transform duration-300" />
                        <span :class="[
                            'absolute top-3 right-3 px-2.5 py-1 text-[10px] font-mono tracking-[0.16em] uppercase backdrop-blur-md border',
                            project.status === 'Shipped'
                                ? 'bg-emerald-950/75 border-emerald-400/30 text-emerald-300'
                                : 'bg-black/70 border-white/20 text-white/80',
                        ]">
                            {{ project.status }}
                        </span>
                    </div>

                    <p class="text-[10px] sm:text-[11px] font-mono tracking-[0.18em] uppercase text-white/45">
                        {{ project.number }} / {{ project.tag }}
                    </p>

                    <div class="mt-2 flex flex-col sm:flex-row sm:items-baseline justify-between gap-1 sm:gap-4">
                        <h3
                            class="text-xl sm:text-2xl font-normal tracking-[0.04em] uppercase text-white group-hover:text-white/80 transition-colors">
                            {{ project.title }} ↗
                        </h3>
                        <span class="text-xs text-white/55 shrink-0">
                            {{ project.summary }}
                        </span>
                    </div>

                    <p class="mt-1.5 text-xs sm:text-sm text-white/60 font-light">
                        {{ project.categoryLabel }} — {{ project.year }} ·
                        <span class="underline decoration-white/30 underline-offset-4 group-hover:text-white/90">
                            View Case Study
                        </span>
                    </p>
                </article>
            </div>
        </section>

        <!-- MODULAR WORKFLOW COMPONENT -->
        <WorkFlow />

        <!-- ABOUT SECTION -->
        <section id="about" class="py-24 sm:py-32 px-6 sm:px-12 lg:px-16 max-w-7xl mx-auto border-t border-white/10">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
                <div class="lg:col-span-5">
                    <p class="text-[11px] tracking-[0.24em] uppercase text-white/50">
                        03 / About &amp; Collaboration
                    </p>
                    <h2 class="mt-3 text-3xl sm:text-4xl font-normal tracking-tight text-white leading-snug">
                        Built through shared craft, real builds, and close collaboration.
                    </h2>
                    <p class="mt-4 text-sm text-white/60 leading-relaxed">
                        We work side by side as partners—combining clean frontend engineering,
                        structured backend systems, and cohesive visual media from concept to
                        release.
                    </p>
                </div>

                <div class="lg:col-span-7 space-y-8 text-white/75 text-base leading-relaxed font-light">
                    <div class="space-y-5">
                        <p>
                            EmGee. grows out of collaborative product builds rather than rigid
                            hierarchies. Every engagement starts by understanding how people actually
                            use the product, then translating that workflow into a responsive,
                            maintainable web experience.
                        </p>
                        <p>
                            Whether launching a fresh idea or refining an active platform, we stay
                            involved across interface architecture, data flow, and visual polish so
                            every piece feels intentional.
                        </p>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 pt-6 border-t border-white/10">
                        <div class="border border-white/10 bg-white/[0.02] p-5">
                            <p class="text-[11px] tracking-[0.2em] uppercase text-white/45">
                                Completed &amp; Ongoing Builds
                            </p>
                            <ul class="mt-4 space-y-3 text-sm text-white/80">
                                <li v-for="proj in projects" :key="proj.number"
                                    class="flex items-start justify-between gap-3 border-b border-white/10 pb-2.5 last:border-b-0 last:pb-0">
                                    <div>
                                        <p class="text-white font-normal">{{ proj.title }}</p>
                                        <p class="text-xs text-white/55">{{ proj.categoryLabel }}</p>
                                    </div>
                                    <span :class="[
                                        'text-[11px] uppercase tracking-wider shrink-0',
                                        proj.status === 'Shipped' ? 'text-emerald-400/90' : 'text-white/65',
                                    ]">
                                        {{ proj.status }}
                                    </span>
                                </li>
                            </ul>
                        </div>

                        <div class="border border-white/10 bg-white/[0.02] p-5 flex flex-col justify-between">
                            <div>
                                <p class="text-[11px] tracking-[0.2em] uppercase text-white/45">
                                    How We Partner
                                </p>
                                <p class="mt-4 text-sm text-white/80 leading-relaxed">
                                    We collaborate with communities, institutions, and independent
                                    founders who value clear communication, iterative feedback, and
                                    dependable execution.
                                </p>
                            </div>

                            <div
                                class="mt-6 pt-4 border-t border-white/10 flex flex-wrap gap-2 text-[11px] uppercase tracking-wider text-white/65">
                                <span class="border border-white/15 px-2.5 py-1">Co-Creation</span>
                                <span class="border border-white/15 px-2.5 py-1">Iterative Builds</span>
                                <span class="border border-white/15 px-2.5 py-1">End-to-End Care</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- MODULAR PARTNER TESTIMONIALS COMPONENT -->
        <ClientTestimonial />

        <!-- SERVICES & TECH STACK SECTION -->
        <section id="services" class="py-24 sm:py-32 px-6 sm:px-12 lg:px-16 max-w-7xl mx-auto border-t border-white/10">
            <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-14">
                <div>
                    <p class="text-[11px] tracking-[0.24em] uppercase text-white/50">
                        04 / Capabilities &amp; Stack
                    </p>
                    <h2 class="mt-3 text-3xl sm:text-4xl font-normal tracking-tight text-white">
                        Services
                    </h2>
                </div>
                <p class="max-w-md text-sm text-white/65 leading-relaxed">
                    End-to-end digital execution across engineering, interface design,
                    visual media editing, and social presence management.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <article v-for="service in services" :key="service.number"
                    class="border border-white/10 bg-white/[0.02] p-6 sm:p-7 hover:border-white/25 transition-colors flex flex-col justify-between">
                    <div>
                        <span class="text-xs font-mono text-white/45">{{ service.number }}</span>
                        <h3 class="mt-3 text-xl font-normal text-white">
                            {{ service.title }}
                        </h3>
                        <p class="mt-3 text-sm text-white/70 leading-relaxed font-light">
                            {{ service.description }}
                        </p>
                    </div>
                </article>
            </div>

            <!-- Core Technology Stack -->
            <div class="mt-14 pt-10 border-t border-white/10">
                <p class="text-[11px] tracking-[0.24em] uppercase text-white/45 mb-6">
                    Core Tools &amp; Technologies
                </p>
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
                    <div v-for="stack in techStacks" :key="stack.group"
                        class="border border-white/10 bg-white/[0.015] p-5">
                        <p class="text-xs font-mono uppercase tracking-[0.16em] text-white/55">
                            {{ stack.group }}
                        </p>
                        <div class="mt-3.5 flex flex-wrap gap-2">
                            <span v-for="tech in stack.items" :key="tech"
                                class="border border-white/12 bg-white/[0.03] px-2.5 py-1 text-xs text-white/85">
                                {{ tech }}
                            </span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- MODULAR INTERACTIVE BUILD ESTIMATOR -->
        <ProjectEstimator />

        <!-- MODULAR FAQ COMPONENT -->
        <FaqSection />

        <!-- CONTACT SECTION -->
        <section id="contact"
            class="pt-24 pb-24 sm:pt-32 sm:pb-28 px-6 sm:px-12 lg:px-16 max-w-7xl mx-auto border-t border-white/10">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
                <!-- Left Column -->
                <div class="lg:col-span-5">
                    <p class="text-[11px] tracking-[0.24em] uppercase text-white/50">
                        05 / Contact
                    </p>
                    <h2 class="mt-3 text-3xl sm:text-4xl font-normal tracking-tight text-white">
                        Start a Project with EmGee.
                    </h2>
                    <p class="mt-4 text-sm sm:text-base text-white/65 max-w-md leading-relaxed">
                        Open for custom web development, technical consulting, and full-stack
                        product engineering collaborations.
                    </p>

                    <!-- Direct Email Copy Box -->
                    <div class="mt-8">
                        <span class="text-white/45 uppercase tracking-wider text-xs block">Direct Email</span>
                        <div
                            class="mt-2.5 inline-flex items-center gap-2 border border-white/15 bg-white/[0.02] px-3.5 py-2">
                            <a href="mailto:mgilangchandra1@gmail.com"
                                class="text-xs sm:text-sm text-white/85 hover:text-white transition-colors">
                                mgilangchandra1@gmail.com
                            </a>
                            <button type="button" @click="copyEmail"
                                class="ml-2 border border-white/20 px-2.5 py-1 text-[10px] uppercase tracking-wider text-white/75 hover:bg-white hover:text-[#0c0e10] transition-colors cursor-pointer">
                                {{ copiedEmail ? 'Copied!' : 'Copy' }}
                            </button>
                        </div>
                    </div>

                    <!-- Socials -->
                    <div class="mt-7 text-sm text-white/80">
                        <span class="text-white/45 uppercase tracking-wider text-xs block">Socials</span>
                        <div class="mt-2.5 flex items-center gap-3">
                            <!-- GitHub -->
                            <a href="https://github.com/MGilangChandra" target="_blank" rel="noopener noreferrer"
                                aria-label="GitHub"
                                class="flex h-10 w-10 items-center justify-center border border-white/15 bg-white/[0.03] text-white/80 hover:border-white/45 hover:bg-white/10 hover:text-white transition-colors">
                                <svg class="h-4 w-4 fill-current" viewBox="0 0 24 24" aria-hidden="true">
                                    <path fill-rule="evenodd" clip-rule="evenodd"
                                        d="M12 2C6.477 2 2 6.484 2 12.017c0 4.425 2.865 8.18 6.839 9.504.5.092.682-.217.682-.483 0-.237-.008-.868-.013-1.703-2.782.605-3.369-1.343-3.369-1.343-.454-1.158-1.11-1.466-1.11-1.466-.908-.62.069-.608.069-.608 1.003.07 1.53 1.032 1.53 1.032.892 1.53 2.341 1.088 2.91.832.092-.647.35-1.088.636-1.338-2.22-.253-4.555-1.113-4.555-4.951 0-1.093.39-1.988 1.029-2.688-.103-.253-.446-1.272.098-2.65 0 0 .84-.27 2.75 1.026A9.564 9.564 0 0112 6.844c.85.004 1.705.115 2.504.337 1.909-1.296 2.747-1.027 2.747-1.027.546 1.379.202 2.398.1 2.651.64.7 1.028 1.595 1.028 2.688 0 3.848-2.339 4.695-4.566 4.943.359.309.678.92.678 1.855 0 1.338-.012 2.419-.012 2.747 0 .268.18.58.688.482A10.019 10.019 0 0022 12.017C22 6.484 17.522 2 12 2z" />
                                </svg>
                            </a>

                            <!-- Instagram -->
                            <a href="https://www.instagram.com/em.gee5handra_/" target="_blank"
                                rel="noopener noreferrer" aria-label="Instagram"
                                class="flex h-10 w-10 items-center justify-center border border-white/15 bg-white/[0.03] text-white/80 hover:border-white/45 hover:bg-white/10 hover:text-white transition-colors">
                                <svg class="h-4 w-4 fill-current" viewBox="0 0 24 24" aria-hidden="true">
                                    <path fill-rule="evenodd" clip-rule="evenodd"
                                        d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z" />
                                </svg>
                            </a>

                            <!-- LinkedIn -->
                            <a href="https://www.linkedin.com/in/m-gilang-chandra-winata/" target="_blank"
                                rel="noopener noreferrer" aria-label="LinkedIn"
                                class="flex h-10 w-10 items-center justify-center border border-white/15 bg-white/[0.03] text-white/80 hover:border-white/45 hover:bg-white/10 hover:text-white transition-colors">
                                <svg class="h-4 w-4 fill-current" viewBox="0 0 24 24" aria-hidden="true">
                                    <path
                                        d="M19 3A2 2 0 0 1 21 5V19A2 2 0 0 1 19 21H5A2 2 0 0 1 3 19V5A2 2 0 0 1 5 3H19ZM18.5 18.5V13.2A3.26 3.26 0 0 0 15.24 9.94C14.39 9.94 13.4 10.46 12.92 11.24V10.13H10.13V18.5H12.92V13.57C12.92 12.8 13.54 12.17 14.31 12.17A1.4 1.4 0 0 1 15.71 13.57V18.5H18.5ZM6.88 8.56A1.68 1.68 0 0 0 8.56 6.88C8.56 5.95 7.81 5.19 6.88 5.19A1.69 1.69 0 0 0 5.19 6.88C5.19 7.81 5.95 8.56 6.88 8.56ZM8.27 18.5V10.13H5.5V18.5H8.27Z" />
                                </svg>
                            </a>
                        </div>
                    </div>
                </div>

                <!-- Right Column: Interactive Direct WhatsApp CTA Card -->
                <div class="lg:col-span-7">
                    <div class="border border-white/15 bg-white/[0.02] p-7 sm:p-9">
                        <div class="flex items-center gap-2.5 text-xs tracking-[0.18em] uppercase text-emerald-400/90">
                            <span class="h-2 w-2 rounded-full bg-emerald-400" />
                            <span>Direct Channel • Scope Builder</span>
                        </div>

                        <h3 class="mt-4 text-2xl sm:text-[1.7rem] font-normal tracking-tight text-white leading-snug">
                            Have an idea or system to build? Configure your inquiry below.
                        </h3>

                        <!-- Quick Select Service -->
                        <div class="mt-6">
                            <p class="text-[11px] uppercase tracking-[0.18em] text-white/50 mb-2.5">
                                1. Select Service
                            </p>
                            <div class="flex flex-wrap gap-2">
                                <button v-for="srv in inquiryServices" :key="srv" type="button"
                                    @click="selectedInquiryService = srv" :class="[
                                        'px-3.5 py-2 text-xs border transition-colors cursor-pointer',
                                        selectedInquiryService === srv
                                            ? 'border-white bg-white text-[#0c0e10] font-medium'
                                            : 'border-white/15 bg-white/[0.02] text-white/75 hover:border-white/40',
                                    ]">
                                    {{ srv }}
                                </button>
                            </div>
                        </div>

                        <!-- Quick Select Scope -->
                        <div class="mt-5">
                            <p class="text-[11px] uppercase tracking-[0.18em] text-white/50 mb-2.5">
                                2. Engagement Type
                            </p>
                            <div class="flex flex-wrap gap-2">
                                <button v-for="scp in inquiryScopes" :key="scp" type="button"
                                    @click="selectedInquiryScope = scp" :class="[
                                        'px-3.5 py-2 text-xs border transition-colors cursor-pointer',
                                        selectedInquiryScope === scp
                                            ? 'border-white bg-white text-[#0c0e10] font-medium'
                                            : 'border-white/15 bg-white/[0.02] text-white/75 hover:border-white/40',
                                    ]">
                                    {{ scp }}
                                </button>
                            </div>
                        </div>

                        <div
                            class="mt-7 pt-6 border-t border-white/10 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                            <a :href="whatsappLink" target="_blank" rel="noopener noreferrer"
                                class="inline-flex items-center justify-center gap-3 border border-white/45 bg-white text-[#0c0e10] px-6 py-3.5 text-xs font-medium tracking-[0.2em] uppercase hover:bg-transparent hover:text-white transition-colors">
                                <svg class="h-4 w-4 fill-current" viewBox="0 0 24 24" aria-hidden="true">
                                    <path
                                        d="M12.031 2c-5.516 0-9.969 4.453-9.969 9.969 0 1.758.459 3.475 1.331 4.988L2 22l5.188-1.359a9.927 9.927 0 0 0 4.843 1.249h.004c5.515 0 9.969-4.454 9.969-9.969A9.937 9.937 0 0 0 19.08 4.92 9.912 9.912 0 0 0 12.031 2zm5.814 14.287c-.245.69-1.425 1.32-1.976 1.402-.505.075-1.143.107-1.844-.116-.425-.135-.971-.315-1.671-.617-2.941-1.27-4.861-4.234-5.008-4.43-.147-.196-1.196-1.591-1.196-3.035 0-1.444.756-2.154 1.024-2.448.268-.294.585-.367.78-.367.195 0 .39.002.561.01.18.009.421-.068.659.503.245.588.831 2.032.904 2.179.073.147.122.318.024.514-.098.196-.147.318-.293.49-.147.171-.308.382-.44.514-.147.146-.3.305-.129.599.171.294.759 1.253 1.63 2.03 1.12.999 2.064 1.309 2.357 1.456.293.147.464.122.635-.074.171-.196.732-.856.927-1.15.195-.294.39-.245.659-.147.268.098 1.708.806 2.001.953.293.147.488.22.561.343.073.122.073.709-.172 1.399z" />
                                </svg>
                                <span>Send via WhatsApp</span>
                            </a>

                            <span class="text-[11px] tracking-wider uppercase text-white/45">
                                Usually replies within hours
                            </span>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- MINIMALIST FOOTER -->
        <footer class="border-t border-white/10 pb-28 pt-10 px-6 sm:px-12 lg:px-16 max-w-7xl mx-auto">
            <div
                class="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4 text-xs text-white/45">
                <p class="tracking-[0.16em] uppercase">
                    © 2026 EmGee. — M. Gilang Chandra Winata &amp; Partners
                </p>
                <p class="tracking-[0.16em] uppercase">
                    Medan, Indonesia
                </p>
            </div>
        </footer>

        <!-- TELEPORT FIXED FLOATING ELEMENTS TO <body> -->
        <Teleport to="body">
            <!-- COMMAND PALETTE MODAL (Ctrl+K / Cmd+K) -->
            <Transition enter-active-class="transition-opacity duration-150 ease-out" enter-from-class="opacity-0"
                enter-to-class="opacity-100" leave-active-class="transition-opacity duration-100 ease-in"
                leave-from-class="opacity-100" leave-to-class="opacity-0">
                <div v-if="isCommandOpen" @click.self="isCommandOpen = false" role="dialog" aria-modal="true"
                    aria-label="Command Palette"
                    class="fixed inset-0 z-50 flex items-start justify-center bg-black/80 backdrop-blur-sm p-4 pt-20 sm:pt-28">
                    <div
                        class="w-full max-w-xl border border-white/20 bg-[#111418] text-white shadow-2xl overflow-hidden">
                        <div class="flex items-center gap-3 border-b border-white/10 px-4 py-3.5">
                            <span class="text-xs font-mono text-emerald-400">&gt;_</span>
                            <input ref="commandInputRef" v-model="commandQuery" type="text"
                                placeholder="Jump to section, open case study, or trigger action..."
                                class="w-full bg-transparent text-sm text-white placeholder-white/40 focus:outline-none" />
                            <button type="button" @click="isCommandOpen = false"
                                class="border border-white/15 px-2 py-0.5 text-[10px] font-mono uppercase text-white/60 hover:text-white cursor-pointer">
                                ESC
                            </button>
                        </div>

                        <div class="max-h-80 overflow-y-auto divide-y divide-white/5">
                            <button v-for="cmd in filteredCommands" :key="cmd.id" type="button"
                                @click="executeCommand(cmd)"
                                class="w-full flex items-center justify-between gap-4 px-4 py-3 text-left hover:bg-white/[0.06] transition-colors cursor-pointer group">
                                <div>
                                    <p class="text-sm text-white group-hover:text-emerald-300 transition-colors">
                                        {{ cmd.title }}
                                    </p>
                                    <p class="text-xs text-white/50">
                                        {{ cmd.subtitle }}
                                    </p>
                                </div>
                                <span
                                    class="text-[10px] font-mono uppercase tracking-wider border border-white/10 px-2 py-0.5 text-white/45 shrink-0">
                                    {{ cmd.group }}
                                </span>
                            </button>

                            <div v-if="filteredCommands.length === 0"
                                class="px-4 py-8 text-center text-xs text-white/45">
                                No matching commands found.
                            </div>
                        </div>
                    </div>
                </div>
            </Transition>

            <!-- CASE STUDY MODAL -->
            <Transition enter-active-class="transition-opacity duration-200 ease-out" enter-from-class="opacity-0"
                enter-to-class="opacity-100" leave-active-class="transition-opacity duration-150 ease-in"
                leave-from-class="opacity-100" leave-to-class="opacity-0">
                <div v-if="selectedProject" @click.self="selectedProject = null" role="dialog" aria-modal="true"
                    :aria-label="selectedProject.title"
                    class="fixed inset-0 z-50 flex items-center justify-center bg-black/80 backdrop-blur-sm p-4 sm:p-6 overflow-y-auto">
                    <div
                        class="relative w-full max-w-3xl border border-white/15 bg-[#111418] text-white p-6 sm:p-9 my-auto max-h-[90vh] overflow-y-auto">
                        <div class="flex items-start justify-between gap-4 border-b border-white/10 pb-5">
                            <div>
                                <p class="text-[11px] font-mono tracking-[0.2em] uppercase text-white/50">
                                    {{ selectedProject.number }} / {{ selectedProject.tag }}
                                </p>
                                <h3 class="mt-1.5 text-2xl sm:text-3xl font-normal uppercase tracking-wide text-white">
                                    {{ selectedProject.title }}
                                </h3>
                                <p class="mt-1 text-xs text-white/60">
                                    {{ selectedProject.summary }}
                                </p>
                            </div>

                            <button type="button" @click="selectedProject = null" aria-label="Close modal"
                                class="border border-white/20 px-3 py-1.5 text-xs uppercase tracking-widest text-white/75 hover:bg-white hover:text-[#0c0e10] transition-colors cursor-pointer">
                                ESC / Close
                            </button>
                        </div>

                        <div class="mt-6 aspect-[16/9] w-full overflow-hidden border border-white/10 bg-white/5">
                            <img :src="selectedProject.image" :alt="selectedProject.title"
                                @error="handleImageError($event, selectedProject.title)"
                                class="h-full w-full object-cover" />
                        </div>

                        <p class="mt-6 text-sm sm:text-base text-white/80 leading-relaxed font-light">
                            {{ selectedProject.overview }}
                        </p>

                        <div class="mt-6 grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div class="border border-white/10 bg-white/[0.02] p-4">
                                <p class="text-[10px] font-mono uppercase tracking-[0.2em] text-white/45">
                                    The Challenge
                                </p>
                                <p class="mt-2 text-xs sm:text-sm text-white/75 leading-relaxed">
                                    {{ selectedProject.problem }}
                                </p>
                            </div>
                            <div class="border border-white/10 bg-white/[0.02] p-4">
                                <p class="text-[10px] font-mono uppercase tracking-[0.2em] text-white/45">
                                    Engineering Solution
                                </p>
                                <p class="mt-2 text-xs sm:text-sm text-white/75 leading-relaxed">
                                    {{ selectedProject.solution }}
                                </p>
                            </div>
                        </div>

                        <div class="mt-6 grid grid-cols-1 sm:grid-cols-2 gap-6 pt-5 border-t border-white/10">
                            <div>
                                <p class="text-[10px] font-mono uppercase tracking-[0.2em] text-white/45 mb-3">
                                    Key Deliverables
                                </p>
                                <ul class="space-y-2 text-xs sm:text-sm text-white/80">
                                    <li v-for="item in selectedProject.highlights" :key="item"
                                        class="flex items-start gap-2">
                                        <span class="text-white/40">—</span>
                                        <span>{{ item }}</span>
                                    </li>
                                </ul>
                            </div>

                            <div>
                                <p class="text-[10px] font-mono uppercase tracking-[0.2em] text-white/45 mb-3">
                                    Team Contribution
                                </p>
                                <ul class="space-y-2.5 text-xs sm:text-sm">
                                    <li v-for="r in selectedProject.roles" :key="r.member">
                                        <p class="text-white font-medium">{{ r.member }}</p>
                                        <p class="text-white/60 text-xs">{{ r.task }}</p>
                                    </li>
                                </ul>
                            </div>
                        </div>

                        <div
                            class="mt-8 pt-5 border-t border-white/10 flex flex-wrap items-center justify-between gap-4">
                            <span class="text-xs uppercase tracking-widest text-white/50">
                                Status: {{ selectedProject.status }}
                            </span>

                            <div class="flex items-center gap-3">
                                <a v-if="selectedProject.liveAvailable" :href="selectedProject.url" target="_blank"
                                    rel="noopener noreferrer"
                                    class="inline-flex items-center gap-2 border border-white bg-white text-[#0c0e10] px-5 py-2.5 text-xs font-medium uppercase tracking-[0.18em] hover:bg-transparent hover:text-white transition-colors">
                                    <span>Visit Live Site</span>
                                    <span>↗</span>
                                </a>
                                <a v-else :href="whatsappLink" target="_blank" rel="noopener noreferrer"
                                    class="inline-flex items-center gap-2 border border-white/40 px-5 py-2.5 text-xs font-medium uppercase tracking-[0.18em] text-white hover:bg-white hover:text-[#0c0e10] transition-colors">
                                    <span>Request Demo</span>
                                </a>
                            </div>
                        </div>
                    </div>
                </div>
            </Transition>

            <!-- BOTTOM FLOATING LIQUID GLASS NAVBAR -->
            <div class="floating-dock-wrapper">
                <nav aria-label="Primary Navigation" class="flex flex-col items-end sm:items-center gap-2.5">
                    <Transition enter-active-class="transition-all duration-200 ease-out"
                        enter-from-class="opacity-0 translate-y-2" enter-to-class="opacity-100 translate-y-0"
                        leave-active-class="transition-all duration-150 ease-in"
                        leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 translate-y-2">
                        <ul v-if="isMobileMenuOpen"
                            class="sm:hidden liquid-glass flex flex-col items-stretch gap-1 rounded-2xl p-2 min-w-[180px]">
                            <li v-for="item in navItems" :key="item.id">
                                <a :href="`#${item.id}`" @click="handleSelectNav(item.id)" :class="[
                                    'liquid-glass-text block rounded-xl px-4 py-2 text-center text-xs font-medium tracking-[0.14em] uppercase transition-colors duration-200',
                                    activeSection === item.id
                                        ? 'bg-white text-[#0c0e10] [text-shadow:none] shadow-sm'
                                        : 'text-white/90 hover:text-white hover:bg-white/15',
                                ]">
                                    {{ item.label }}
                                </a>
                            </li>
                        </ul>
                    </Transition>

                    <button type="button" :aria-expanded="isMobileMenuOpen" aria-label="Toggle Navigation Menu"
                        @click="isMobileMenuOpen = !isMobileMenuOpen"
                        class="sm:hidden liquid-glass flex h-12 w-12 items-center justify-center rounded-full cursor-pointer focus:outline-none">
                        <span class="relative flex h-4 w-5 flex-col justify-between">
                            <span :class="[
                                'block h-[1.5px] w-5 bg-white transition-transform duration-200 origin-center',
                                isMobileMenuOpen ? 'translate-y-[7.25px] rotate-45' : '',
                            ]" />
                            <span :class="[
                                'block h-[1.5px] w-5 bg-white transition-opacity duration-150',
                                isMobileMenuOpen ? 'opacity-0' : 'opacity-100',
                            ]" />
                            <span :class="[
                                'block h-[1.5px] w-5 bg-white transition-transform duration-200 origin-center',
                                isMobileMenuOpen ? '-translate-y-[7.25px] -rotate-45' : '',
                            ]" />
                        </span>
                    </button>

                    <ul class="hidden sm:flex liquid-glass items-center justify-center gap-2 rounded-full px-3 py-2.5">
                        <li v-for="item in navItems" :key="item.id">
                            <a :href="`#${item.id}`" @click="activeSection = item.id" :class="[
                                'liquid-glass-text block rounded-full px-4 py-2 text-xs font-medium tracking-[0.12em] uppercase transition-colors duration-200 whitespace-nowrap',
                                activeSection === item.id
                                    ? 'bg-white text-[#0c0e10] [text-shadow:none] shadow-sm'
                                    : 'text-white/90 hover:text-white hover:bg-white/15',
                            ]">
                                {{ item.label }}
                            </a>
                        </li>
                    </ul>
                </nav>
            </div>

            <!-- ANIMATED SCROLL TO TOP SHORTCUT BUTTON -->
            <Transition enter-active-class="transition-opacity duration-300 ease-out" enter-from-class="opacity-0"
                enter-to-class="opacity-100" leave-active-class="transition-opacity duration-200 ease-in"
                leave-from-class="opacity-100" leave-to-class="opacity-0">
                <div v-if="showScrollTop" class="floating-top-wrapper">
                    <button type="button" @click="scrollToTop" aria-label="Scroll back to top" title="Back to Top"
                        class="group liquid-glass flex h-12 w-12 items-center justify-center rounded-full text-white/90 hover:text-white hover:scale-105 active:scale-90 transition-[transform,color] duration-200 cursor-pointer focus:outline-none">
                        <svg class="absolute inset-0 h-full w-full -rotate-90 pointer-events-none" viewBox="0 0 48 48"
                            aria-hidden="true">
                            <circle cx="24" cy="24" r="21" fill="none" stroke="rgba(255, 255, 255, 0.12)"
                                stroke-width="1.5" />
                            <circle cx="24" cy="24" r="21" fill="none" stroke="rgba(255, 255, 255, 0.85)"
                                stroke-width="1.5" stroke-linecap="round" :stroke-dasharray="131.95"
                                :stroke-dashoffset="131.95 - (scrollProgress / 100) * 131.95"
                                class="transition-[stroke-dashoffset] duration-150 ease-out" />
                        </svg>

                        <svg class="relative z-10 h-4 w-4 fill-none stroke-current transition-transform duration-200 ease-out group-hover:-translate-y-1"
                            viewBox="0 0 24 24" stroke-width="1.8" aria-hidden="true">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M5 15l7-7 7 7" />
                        </svg>
                    </button>
                </div>
            </Transition>
        </Teleport>
    </div>
</template>