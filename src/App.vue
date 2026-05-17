<script setup lang="ts">
import { onMounted, onUnmounted, ref } from 'vue'

type ContactField = 'name' | 'email' | 'message'

const navOpen = ref(false)
const activeSection = ref('home')
const contactForm = ref({
  name: '',
  email: '',
  message: '',
})

const skills = [
  'JavaScript',
  'TypeScript',
  'Vue',
  'Frontend Architecture',
  'Responsive Design',
  'API Integration',
  'Performance Optimization',
  'UI/UX Implementation',
]

const projects = [
  {
    title: 'Business Platform Dashboard',
    summary:
      'A responsive admin dashboard for tracking operations, analytics, and client activity with a clean executive-style interface.',
    stack: ['Vue', 'TypeScript', 'Charts', 'REST API'],
  },
  {
    title: 'Developer Portfolio System',
    summary:
      'A conversion-focused portfolio experience built to present technical strengths, trust signals, and clear contact pathways.',
    stack: ['Vue', 'Animations', 'Responsive UI'],
  },
  {
    title: 'Service Booking Web App',
    summary:
      'A modern booking flow for businesses that need enquiry capture, service discovery, and polished mobile usability.',
    stack: ['Frontend', 'Form UX', 'Component Design'],
  },
]

const services = [
  {
    title: 'Frontend Development',
    description:
      'I build fast, responsive, and polished user interfaces that feel modern across mobile and desktop.',
  },
  {
    title: 'Website Revamps',
    description:
      'I improve outdated websites with cleaner structure, stronger visual trust, and better user experience.',
  },
  {
    title: 'Custom Web Interfaces',
    description:
      'I turn product ideas into professional digital experiences for startups, founders, and growing businesses.',
  },
]

const stats = [
  { value: '6+', label: 'Years of Programming' },
  { value: '10+', label: 'Projects Built' },
  { value: '100%', label: 'Responsive Delivery Focus' },
]

const quickLinks = ['home', 'about', 'skills', 'projects', 'services', 'contact']

const closeMenu = () => {
  navOpen.value = false
}

const scrollToSection = (sectionId: string) => {
  closeMenu()
  document.getElementById(sectionId)?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

const handleField = (field: ContactField, event: Event) => {
  const target = event.target as HTMLInputElement | HTMLTextAreaElement
  contactForm.value[field] = target.value
}

const submitContactForm = () => {
  const { name, email, message } = contactForm.value
  const subject = encodeURIComponent(`Portfolio enquiry from ${name || 'Website visitor'}`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\n\nMessage:\n${message}`,
  )

  window.location.href = `mailto:micahokperuvwe@gmail.com?subject=${subject}&body=${body}`
}

let observer: IntersectionObserver | null = null

onMounted(() => {
  const sections = document.querySelectorAll<HTMLElement>('[data-section]')
  const revealItems = document.querySelectorAll<HTMLElement>('[data-reveal]')

  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.target instanceof HTMLElement && entry.isIntersecting) {
          entry.target.classList.add('is-visible')

          if (entry.target.dataset.section) {
            activeSection.value = entry.target.dataset.section
          }
        }
      })
    },
    {
      threshold: 0.35,
      rootMargin: '-10% 0px -15% 0px',
    },
  )

  sections.forEach((section) => observer?.observe(section))
  revealItems.forEach((item) => observer?.observe(item))
})

onUnmounted(() => {
  observer?.disconnect()
})
</script>

<template>
  <div class="page-shell">
    <header class="site-header">
      <nav class="navbar container">
        <button class="brand" type="button" @click="scrollToSection('home')">
          <span class="brand-mark">M</span>
          <span class="brand-text">Micah Okperuvwe</span>
        </button>

        <button
          class="nav-toggle"
          type="button"
          :aria-expanded="navOpen"
          aria-label="Toggle navigation"
          @click="navOpen = !navOpen"
        >
          <span></span>
          <span></span>
          <span></span>
        </button>

        <div class="nav-links" :class="{ open: navOpen }">
          <button
            v-for="link in quickLinks"
            :key="link"
            type="button"
            class="nav-link"
            :class="{ active: activeSection === link }"
            @click="scrollToSection(link)"
          >
            {{ link }}
          </button>
        </div>
      </nav>
    </header>

    <main>
      <section id="home" class="hero-section container" data-section="home">
        <div class="hero-copy" data-reveal>
          <p class="eyebrow">Programmer • Frontend Developer • Problem Solver</p>
          <h1>
            Building modern digital experiences that make
            <span>skill feel visible.</span>
          </h1>
          <p class="hero-text">
            I’m Micah Okperuvwe, a programmer with six years of experience creating clean,
            professional, and responsive web experiences that help brands and businesses stand out.
          </p>
          <div class="hero-actions">
            <button type="button" class="button button-primary" @click="scrollToSection('projects')">
              View My Work
            </button>
            <button type="button" class="button button-secondary" @click="scrollToSection('contact')">
              Hire Me
            </button>
          </div>
        </div>

        <div class="hero-panel" data-reveal>
          <div class="hero-card">
            <p class="hero-card-label">Professional Focus</p>
            <h2>Crafting reliable interfaces for ambitious products.</h2>
            <div class="stat-grid">
              <article v-for="item in stats" :key="item.label" class="stat-card">
                <strong>{{ item.value }}</strong>
                <span>{{ item.label }}</span>
              </article>
            </div>
          </div>
          <div class="code-card">
            <div class="code-dots">
              <span></span>
              <span></span>
              <span></span>
            </div>
            <pre><code>const developer = {
  name: 'Micah Okperuvwe',
  experience: '6 years',
  specialty: 'Modern web interfaces',
  availableForWork: true
}</code></pre>
          </div>
        </div>
      </section>

      <section id="about" class="content-section container" data-section="about">
        <div class="section-heading" data-reveal>
          <p class="eyebrow">About Me</p>
          <h2>A professional developer focused on clarity, quality, and impact.</h2>
        </div>
        <div class="about-grid">
          <article class="panel" data-reveal>
            <p>
              I help businesses, clients, and teams present their ideas through well-built digital
              products. My work combines clean code, responsive layouts, and thoughtful user
              experience.
            </p>
            <p>
              Over the last six years, I’ve developed the discipline to ship interfaces that look
              polished, perform well, and communicate professionalism from the first impression.
            </p>
          </article>
          <article class="panel highlight-panel" data-reveal>
            <p class="mini-title">What visitors should feel</p>
            <ul class="feature-list">
              <li>Confidence in my technical experience</li>
              <li>Trust in my professional presentation</li>
              <li>Clarity about how to contact or hire me</li>
            </ul>
          </article>
        </div>
      </section>

      <section id="skills" class="content-section container" data-section="skills">
        <div class="section-heading" data-reveal>
          <p class="eyebrow">Skills</p>
          <h2>Tools and strengths I bring to each build.</h2>
        </div>
        <div class="skills-grid">
          <article class="panel skill-intro" data-reveal>
            <p class="mini-title">Core Strengths</p>
            <p>
              I focus on translating ideas into elegant interfaces with maintainable code,
              accessible layouts, and a strong visual finish.
            </p>
          </article>
          <div class="skills-cloud" data-reveal>
            <span v-for="skill in skills" :key="skill" class="skill-pill">{{ skill }}</span>
          </div>
        </div>
      </section>

      <section id="projects" class="content-section container" data-section="projects">
        <div class="section-heading" data-reveal>
          <p class="eyebrow">Projects</p>
          <h2>Selected portfolio concepts that reflect my developer style.</h2>
        </div>
        <div class="card-grid">
          <article v-for="project in projects" :key="project.title" class="project-card" data-reveal>
            <div class="card-topline"></div>
            <p class="mini-title">Featured Project</p>
            <h3>{{ project.title }}</h3>
            <p>{{ project.summary }}</p>
            <div class="tag-row">
              <span v-for="item in project.stack" :key="item" class="tag">{{ item }}</span>
            </div>
          </article>
        </div>
      </section>

      <section id="services" class="content-section container" data-section="services">
        <div class="section-heading" data-reveal>
          <p class="eyebrow">Services</p>
          <h2>How I can help clients, startups, and companies.</h2>
        </div>
        <div class="card-grid service-grid">
          <article v-for="service in services" :key="service.title" class="service-card" data-reveal>
            <div class="service-icon">
              <span></span>
            </div>
            <h3>{{ service.title }}</h3>
            <p>{{ service.description }}</p>
          </article>
        </div>
      </section>

      <section id="contact" class="content-section container" data-section="contact">
        <div class="section-heading" data-reveal>
          <p class="eyebrow">Contact</p>
          <h2>Let’s talk about your next project.</h2>
        </div>
        <div class="contact-grid">
          <article class="panel contact-panel" data-reveal>
            <p>
              If you need a professional programmer to build or improve a web experience, I’m
              available for conversations about freelance work, collaborations, and opportunities.
            </p>
            <div class="contact-links">
              <a href="tel:08083633036">08083633036</a>
              <a href="mailto:micahokperuvwe@gmail.com">micahokperuvwe@gmail.com</a>
            </div>
          </article>

          <form class="contact-form panel" data-reveal @submit.prevent="submitContactForm">
            <label>
              <span>Name</span>
              <input
                type="text"
                name="name"
                placeholder="Your name"
                :value="contactForm.name"
                @input="handleField('name', $event)"
              />
            </label>
            <label>
              <span>Email</span>
              <input
                type="email"
                name="email"
                placeholder="your@email.com"
                :value="contactForm.email"
                @input="handleField('email', $event)"
              />
            </label>
            <label>
              <span>Message</span>
              <textarea
                name="message"
                rows="5"
                placeholder="Tell me about your project"
                :value="contactForm.message"
                @input="handleField('message', $event)"
              ></textarea>
            </label>
            <button type="submit" class="button button-primary">Send Message</button>
          </form>
        </div>
      </section>
    </main>

    <footer class="site-footer">
      <div class="container footer-content">
        <div>
          <p class="footer-title">Micah Okperuvwe</p>
          <p>Programmer focused on modern, professional web experiences.</p>
        </div>
        <div class="footer-links">
          <a href="mailto:micahokperuvwe@gmail.com">Email</a>
          <a href="tel:08083633036">Phone</a>
          <button type="button" @click="scrollToSection('home')">Back to top</button>
        </div>
      </div>
    </footer>
  </div>
</template>
