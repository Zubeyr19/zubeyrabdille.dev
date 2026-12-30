<template>
  <main>

    <!-- HERO -->
    <section class="hero">
      <div class="container hero-container">
        <div class="avatar">
          <img src="/avatar.jpg" alt="Zubeyr Abdille" />
        </div>
        <h1>Zubeyr Abdille</h1>
        <p class="hero-title">{{ t.hero.title }}</p>
        <p class="hero-bio">{{ t.hero.bio }}</p>
        <p class="hero-status">
          <span class="status-dot"></span>
          {{ t.hero.location }} &nbsp;&bull;&nbsp; <span class="status-text">{{ t.hero.status }}</span>
        </p>
        <div class="hero-links">
          <a href="/Zubeyr_CV.pdf" target="_blank" class="btn-primary">{{ t.hero.downloadCv }}</a>
          <a href="#contact" class="btn-outline">{{ t.hero.contactMe }}</a>
        </div>
      </div>
    </section>

    <!-- ABOUT -->
    <section id="about">
      <div class="container">
        <p class="section-label">{{ t.about.label }}</p>
        <p class="about-text">{{ t.about.text }}</p>
      </div>
    </section>

    <!-- EXPERIENCE -->
    <section id="experience">
      <div class="container">
        <p class="section-label">{{ t.experience.label }}</p>
        <div class="exp-timeline">
          <div v-for="job in t.experience.jobs" :key="job.role" class="exp-timeline-item">
            <div class="exp-dot" :style="{ background: job.dotColor, boxShadow: `0 0 0 4px ${job.dotColor}25` }"></div>
            <div class="exp-card" :style="{ borderLeftColor: job.accentColor }">
              <div class="exp-card-top">
                <div class="exp-logo-company">
                  <div v-if="job.logo" class="exp-logo-img" :class="{ 'logo-white-bg': job.logoWhiteBg }">
                    <img :src="job.logo" :alt="job.company" />
                  </div>
                  <div v-else class="exp-logo" :class="job.logoClass">{{ job.logoChar }}</div>
                  <span class="exp-company">{{ job.company }}</span>
                </div>
                <span v-if="job.badge" class="badge-current">{{ job.badge }}</span>
              </div>
              <h3 class="exp-role">{{ job.role }}</h3>
              <div class="exp-meta-row">
                <span class="exp-meta-item">
                  <svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>
                  {{ job.date }}
                </span>
                <span class="exp-meta-item">
                  <svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>
                  {{ job.location }}
                </span>
              </div>
              <p class="exp-industry">{{ job.industry }}</p>
              <ul class="exp-bullets">
                <li v-for="bullet in job.bullets" :key="bullet">{{ bullet }}</li>
              </ul>
              <div class="tag-row">
                <span v-for="tag in job.tags" :key="tag" class="tag">{{ tag }}</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- PROJECTS -->
    <section id="projects">
      <div class="container">
        <p class="section-label">{{ t.projects.label }}</p>
        <p class="section-sub">{{ t.projects.sub }}</p>
        <div class="projects-grid">
          <div v-for="proj in t.projects.items" :key="proj.title" class="project-card">
            <div class="project-header" :class="proj.headerClass">
              <span class="project-type">{{ proj.type }}</span>
            </div>
            <div class="project-body">
              <h3>{{ proj.title }}</h3>
              <p>{{ proj.desc }}</p>
              <div class="tag-row">
                <span v-for="tag in proj.tags" :key="tag" class="tag">{{ tag }}</span>
              </div>
              <a v-if="proj.link" :href="proj.link" target="_blank" rel="noopener" class="project-link">View on GitHub →</a>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- SKILLS -->
    <section id="skills">
      <div class="container">
        <p class="section-label">{{ t.skills.label }}</p>
        <p class="section-sub">{{ t.skills.sub }}</p>
        <div class="skills-grid">
          <div v-for="group in t.skills.groups" :key="group.name" class="skill-group">
            <h3>{{ group.name }}</h3>
            <div class="tag-row">
              <span v-for="skill in group.skills" :key="skill" class="tag">{{ skill }}</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- EDUCATION -->
    <section id="education">
      <div class="container">
        <p class="section-label">{{ t.education.label }}</p>
        <div class="edu-list">
          <div v-for="edu in t.education.items" :key="edu.degree" class="edu-card">
            <div class="edu-left">
              <h3>{{ edu.degree }}</h3>
              <p class="edu-school">{{ edu.school }}</p>
            </div>
            <span class="edu-dates">{{ edu.dates }}</span>
          </div>
        </div>
      </div>
    </section>

    <!-- CONTACT -->
    <section id="contact" class="contact-section">
      <div class="container">
        <h2>{{ t.contact.heading }}</h2>
        <p>{{ t.contact.sub }}</p>
        <div class="contact-links">
          <a href="mailto:zubeyrabdille@gmail.com">zubeyrabdille@gmail.com</a>
          <a href="https://www.linkedin.com/in/zubeyr-abdille-6b8665311/" target="_blank">LinkedIn</a>
          <a href="https://github.com/Zubeyr19" target="_blank">GitHub</a>
        </div>
      </div>
    </section>

    <footer>
      <div class="container footer-inner">
        <p>&copy; 2026 Zubeyr Abdille</p>
        <a href="https://github.com/Zubeyr19/zubeyrabdille.dev" target="_blank">{{ t.footer.source }}</a>
      </div>
    </footer>

  </main>
</template>

<script setup lang="ts">
const { lang } = useLang()

const translations = {
  en: {
    hero: {
      title: 'Software Engineer',
      location: 'Kolding, Denmark',
      bio: 'Backend and fullstack developer with production experience in Java, PHP, Python and TypeScript. Built real-world systems from IoT data platforms to AI chatbots, and delivered client-facing web solutions. Open to backend, fullstack, web developer and cloud roles across all of Denmark.',
      status: 'Available immediately',
      downloadCv: 'Download CV',
      contactMe: 'Contact me',
    },
    about: {
      label: 'About',
      text: 'Software Engineer currently doing a Software master\'s at SDU (BEng Software Technology, 2026) with 2 years of production experience. At VemcoGroup I built a multi-tenant IoT data platform, an AI chatbot with LangChain and production PHP/Laravel pipelines on AWS S3. I have also worked as a web developer and fullstack developer, building client-facing applications and UI solutions from scratch. I write backend-first, think end-to-end, and ship things that actually run in production. Curious enough to learn what is new, ambitious enough to do it right.',
    },
    experience: {
      label: 'Experience',
      jobs: [
        {
          role: 'Fullstack Developer',
          company: 'BuildSOM I/S',
          meta: '2026 · Odense, Denmark · Startup',
          date: '2026 — Present',
          location: 'Odense, Denmark',
          industry: 'Startup · Client software',
          accentColor: '#f59e0b',
          dotColor: '#f59e0b',
          badge: 'Current',
          logo: '/buildsom-logo.png',
          logoChar: 'B',
          logoClass: 'logo-b',
          bullets: [
            'Developed PoC software solutions and modern UI/UX frontends for clients.',
            'Direct client contact from initial dialogue through requirements specification to delivery.',
            'Built an async Rust web crawler for an auction listing platform, bringing search query response times down to under 0.7 seconds.',
          ],
          tags: ['JavaScript', 'Rust', 'Frontend', 'Client work'],
        },
        {
          role: 'Student Software Engineer / Intern',
          company: 'VemcoGroup',
          meta: '2025 · Fredericia, Denmark · Industrial IoT',
          date: '2025 — 2026',
          location: 'Fredericia, Denmark',
          industry: 'Industrial IoT · SaaS',
          accentColor: '#2d3f5e',
          dotColor: '#2d3f5e',
          badge: null,
          logo: '/vemcogroup-logo.png',
          logoChar: 'V',
          logoClass: 'logo-v',
          bullets: [
            'Built a LangChain AI chatbot integrated against live business APIs, giving customers self-service access to business data.',
            'Developed automated PHP and Laravel data pipelines on AWS S3 with integrity validation.',
            'Delivered Vue.js and TypeScript frontend features in production, including a real-time notification system with infinite scroll.',
          ],
          tags: ['PHP', 'Laravel', 'Python', 'LangChain', 'Vue.js', 'TypeScript', 'AWS S3'],
        },
        {
          role: 'Warehouse Worker',
          company: 'FedEx',
          meta: '2020 – 2026 · Kolding, Denmark · Logistics',
          date: '2020 — 2026',
          location: 'Kolding, Denmark',
          industry: 'Logistics',
          accentColor: '#7c4dff',
          dotColor: '#7c4dff',
          badge: null,
          logo: null,
          logoChar: 'F',
          logoClass: 'logo-f',
          bullets: [
            'Six years in the same job, most of them alongside my studies at SDU.',
            'Taught me responsibility, reliability and delivering under deadlines, however busy it gets.',
          ],
          tags: ['Reliability', 'Teamwork', 'Deadlines'],
        },
        {
          role: 'Web Developer',
          company: 'Somalisk Studenterorganisation (SSO)',
          meta: '2023 – 2024 · Odense, Denmark · Student Organisation',
          date: '2023 — 2024',
          location: 'Odense, Denmark',
          industry: 'Student Organisation',
          accentColor: '#fb923c',
          dotColor: '#fb923c',
          badge: null,
          logo: '/sso-logo.png',
          logoWhiteBg: true,
          logoChar: 'S',
          logoClass: 'logo-s',
          bullets: [
            'Built and maintained web applications as a student web developer at the university.',
            'Delivered web solutions using JavaScript and modern frontend tooling.',
            'Deployed and managed applications on Azure using C# on the backend.',
          ],
          tags: ['C#', 'Azure', 'JavaScript', 'HTML / CSS', 'Web Development'],
        },
        {
          role: 'Cashier',
          company: 'Aldi',
          meta: '2017 – 2018 · Kolding, Denmark · Retail',
          date: '2017 — 2018',
          location: 'Kolding, Denmark',
          industry: 'Retail',
          accentColor: '#38bdf8',
          dotColor: '#38bdf8',
          badge: null,
          logo: null,
          logoChar: 'A',
          logoClass: 'logo-a',
          bullets: [
            'Customer service and checkout in a busy retail store.',
            'Early experience with responsibility, teamwork and keeping a cool head during busy periods.',
          ],
          tags: ['Customer service', 'Retail', 'Teamwork'],
        },
      ],
    },
    projects: {
      label: 'Projects',
      sub: 'Selected work and personal projects.',
      items: [
        {
          type: 'BACHELOR THESIS · BACKEND',
          headerClass: 'header-iot',
          title: 'Multi-tenant IoT Data Platform',
          desc: 'Production platform processing real-world sensor data from enterprise IoT devices. Built from scratch in Java Spring Boot with Elasticsearch. Triple-layer security, concurrent multi-tenant queries and live enterprise data from day one.',
          tags: ['Java', 'Spring Boot', 'Elasticsearch', 'Docker'],
        },
        {
          type: 'INTERNSHIP · AI',
          headerClass: 'header-ai',
          title: 'LangChain AI Chatbot',
          desc: 'Production AI chatbot built with Python and LangChain, integrated against internal business APIs. Gave customers self-service access to live business data. Deployed and in active use at VemcoGroup.',
          tags: ['Python', 'LangChain', 'TypeScript', 'OpenAI API'],
        },
        {
          type: 'INTERNSHIP · BACKEND',
          headerClass: 'header-pipeline',
          title: 'Automated Data Pipeline',
          desc: 'Event-driven pipeline in PHP and Laravel managing sensor configuration data against AWS S3. Integrity validation, retention management and continuous operation against live sensor data streams.',
          tags: ['PHP', 'Laravel', 'AWS S3', 'MySQL'],
        },
        {
          type: 'CLIENT PROJECT · RUST',
          headerClass: 'header-rust',
          title: 'Rust Web Crawler',
          desc: 'Async web crawler built in Rust for an auction listing platform. Crawls and indexes auction data to bring search query response times down to under 0.7 seconds.',
          tags: ['Rust', 'Async', 'Web Crawling', 'Search Optimization'],
        },
        {
          type: 'PERSONAL · BACKEND',
          headerClass: 'header-dotnet',
          title: 'Azure Task API',
          desc: 'Production-style REST API in ASP.NET Core 8 with Entity Framework Core. Runs on SQLite by default and supports SQL Server and Azure SQL through the connection string. Full CRUD, layered architecture and xUnit tests, built and tested on every push with GitHub Actions.',
          tags: ['C#', '.NET 8', 'EF Core', 'xUnit', 'GitHub Actions'],
          link: 'https://github.com/Zubeyr19/azure-task-api',
        },
        {
          type: 'PERSONAL · DATA',
          headerClass: 'header-etl',
          title: 'Weather ETL Pipeline',
          desc: 'Python ETL pipeline pulling live weather from the Open-Meteo API, staging raw payloads in Azure Blob Storage and loading cleaned records into SQLite or Azure SQL. Runs once or on a schedule, with a pytest suite across every stage.',
          tags: ['Python', 'Azure Blob', 'SQLAlchemy', 'APScheduler', 'pytest'],
          link: 'https://github.com/Zubeyr19/etl-pipeline-demo',
        },
        {
          type: 'PERSONAL · INTEGRATION',
          headerClass: 'header-n8n',
          title: 'Vipps MobilePay n8n Node',
          desc: 'A community node for n8n that integrates the Vipps MobilePay ePayment API across Denmark, Norway and Finland. Create, capture, cancel and refund payments, plus a webhook trigger for payment events. Written in TypeScript.',
          tags: ['TypeScript', 'n8n', 'Payments API', 'Webhooks'],
          link: 'https://github.com/Zubeyr19/n8n-nodes-vipps-mobilepay',
        },
        {
          type: 'PERSONAL · BACKEND',
          headerClass: 'header-webhook',
          title: 'Webhook Inspector',
          desc: 'Self-hostable tool for catching and inspecting incoming webhooks in real time. Captured requests are streamed to the browser over a WebSocket and can be replayed or forwarded to any URL. Ships as a single Rust binary with the web UI built in.',
          tags: ['Rust', 'axum', 'Tokio', 'WebSocket', 'Docker'],
          link: 'https://github.com/Zubeyr19/webhook-inspector',
        },
        {
          type: 'PERSONAL · FULLSTACK',
          headerClass: 'header-power',
          title: 'Danish Power Price Optimizer',
          desc: 'Shows live Danish electricity prices and recommends whether to run an appliance now or wait for a cheaper hour. An ASP.NET Core API averages 15-minute day-ahead prices from Energi Data Service into hourly prices and caches them, with a Vue frontend on top.',
          tags: ['C#', '.NET 8', 'Vue 3', 'REST API', 'xUnit'],
          link: 'https://github.com/Zubeyr19/dk-power-price-optimizer',
        },
        {
          type: 'PERSONAL · AI',
          headerClass: 'header-cv',
          title: 'AI CV Tailor',
          desc: 'Compares a job posting with a CV, shows which requirements are covered and where the gaps are, and drafts a cover letter in Danish or English. FastAPI backend with LangChain and a Nuxt frontend. Runs offline with a built-in mock model.',
          tags: ['Python', 'FastAPI', 'LangChain', 'Nuxt 3', 'pytest'],
          link: 'https://github.com/Zubeyr19/ai-cv-tailor',
        },
      ],
    },
    skills: {
      label: 'Skills',
      sub: 'Technologies I work with, grouped by where I spend most of my time.',
      groups: [
        { name: 'Backend', skills: ['Java', 'PHP', 'C#', 'Python', 'Rust', 'REST APIs'] },
        { name: 'Frontend', skills: ['TypeScript', 'JavaScript', 'Vue.js', 'Nuxt', 'HTML / CSS'] },
        { name: 'Cloud & DevOps', skills: ['Docker', 'AWS S3', 'Azure', 'GitLab CI/CD', 'Linux'] },
        { name: 'Databases', skills: ['MySQL', 'PostgreSQL', 'Elasticsearch'] },
        { name: 'AI / LLM', skills: ['LangChain', 'OpenAI API', 'RAG'] },
      ],
    },
    education: {
      label: 'Education',
      items: [
        {
          degree: 'MSc in Software Engineering',
          school: 'University of Southern Denmark (SDU)',
          dates: '2026 – Present · Odense',
        },
        {
          degree: 'BEng Software Technology',
          school: 'University of Southern Denmark (SDU)',
          dates: '2022 – 2026 · Odense',
        },
      ],
    },
    contact: {
      heading: 'Get in touch',
      sub: 'Open to backend, fullstack, web developer and cloud roles across all of Denmark.',
    },
    footer: {
      source: 'Source code on GitHub',
    },
  },

  da: {
    hero: {
      title: 'Softwareingeniør',
      location: 'Kolding, Danmark',
      bio: 'Backend- og fullstack-udvikler med produktionserfaring i Java, PHP, Python og TypeScript. Har bygget systemer fra IoT-dataplatforme til AI-chatbots og leveret kundevendte webløsninger. Åben for backend-, fullstack-, web- og cloud-stillinger i hele Danmark.',
      status: 'Tilgængelig med det samme',
      downloadCv: 'Hent CV',
      contactMe: 'Kontakt mig',
    },
    about: {
      label: 'Om',
      text: 'Softwareingeniør i gang med kandidaten i software på SDU (Diplomingeniør Software Teknologi, 2026) med 2 års produktionserfaring. Hos VemcoGroup byggede jeg en multi-tenant IoT-dataplatform, en AI-chatbot med LangChain og produktions-PHP/Laravel-pipelines på AWS S3. Jeg har også arbejdet som webudvikler og fullstack-udvikler og leveret kundeapplikationer og UI-løsninger fra bunden. Jeg skriver backend-first, tænker end-to-end og shipper ting der rent faktisk kører i produktion. Nysgerrig nok til at lære det nye, ambitiøs nok til at gøre det rigtigt.',
    },
    experience: {
      label: 'Erfaring',
      jobs: [
        {
          role: 'Fullstack-udvikler',
          company: 'BuildSOM I/S',
          meta: '2026 · Odense, Danmark · Startup',
          date: '2026 — Nu',
          location: 'Odense, Danmark',
          industry: 'Startup · Kundesoftware',
          accentColor: '#f59e0b',
          dotColor: '#f59e0b',
          badge: 'Nuværende',
          logo: '/buildsom-logo.png',
          logoChar: 'B',
          logoClass: 'logo-b',
          bullets: [
            'Udviklede PoC-softwareløsninger og moderne UI/UX-frontends til kunder.',
            'Direkte kundekontakt fra første dialog over kravspecifikation til levering.',
            'Byggede en asynkron Rust web crawler til en auktionslisteplatform, der bragte søgeforespørgsler ned under 0,7 sekunder.',
          ],
          tags: ['JavaScript', 'Rust', 'Frontend', 'Kundeprojekter'],
        },
        {
          role: 'Softwareudvikler / Praktikant',
          company: 'VemcoGroup',
          meta: '2025 · Fredericia, Danmark · Industriel IoT',
          date: '2025 — 2026',
          location: 'Fredericia, Danmark',
          industry: 'Industriel IoT · SaaS',
          accentColor: '#2d3f5e',
          dotColor: '#2d3f5e',
          badge: null,
          logo: '/vemcogroup-logo.png',
          logoChar: 'V',
          logoClass: 'logo-v',
          bullets: [
            "Byggede en LangChain AI-chatbot integreret mod levende business-API'er, der gav kunderne self-service adgang til forretningsdata.",
            'Udviklede automatiserede PHP- og Laravel-datapipelines på AWS S3 med integritetssikring.',
            'Leverede Vue.js- og TypeScript-frontend-features i produktion, herunder et realtids-notifikationssystem med uendelig scroll.',
          ],
          tags: ['PHP', 'Laravel', 'Python', 'LangChain', 'Vue.js', 'TypeScript', 'AWS S3'],
        },
        {
          role: 'Lagermedarbejder',
          company: 'FedEx',
          meta: '2020 – 2026 · Kolding, Danmark · Logistik',
          date: '2020 — 2026',
          location: 'Kolding, Danmark',
          industry: 'Logistik',
          accentColor: '#7c4dff',
          dotColor: '#7c4dff',
          badge: null,
          logo: null,
          logoChar: 'F',
          logoClass: 'logo-f',
          bullets: [
            'Seks år i samme job, de fleste af dem ved siden af studiet på SDU.',
            'Har lært mig ansvar, pålidelighed og at levere under deadlines, uanset hvor travlt det bliver.',
          ],
          tags: ['Pålidelighed', 'Samarbejde', 'Deadlines'],
        },
        {
          role: 'Webudvikler',
          company: 'Somalisk Studenterorganisation (SSO)',
          meta: '2023 – 2024 · Odense, Danmark · Studenterorganisation',
          date: '2023 — 2024',
          location: 'Odense, Danmark',
          industry: 'Studenterorganisation',
          accentColor: '#fb923c',
          dotColor: '#fb923c',
          badge: null,
          logo: '/sso-logo.png',
          logoWhiteBg: true,
          logoChar: 'S',
          logoClass: 'logo-s',
          bullets: [
            'Byggede og vedligeholdt webapplikationer som studenter-webudvikler ved universitetet.',
            'Leverede webløsninger med JavaScript og moderne frontend-teknologier.',
            'Deployerede og administrerede applikationer på Azure med C# på backend.',
          ],
          tags: ['C#', 'Azure', 'JavaScript', 'HTML / CSS', 'Webudvikling'],
        },
        {
          role: 'Kassemedarbejder',
          company: 'Aldi',
          meta: '2017 – 2018 · Kolding, Danmark · Detail',
          date: '2017 — 2018',
          location: 'Kolding, Danmark',
          industry: 'Detail',
          accentColor: '#38bdf8',
          dotColor: '#38bdf8',
          badge: null,
          logo: null,
          logoChar: 'A',
          logoClass: 'logo-a',
          bullets: [
            'Kundebetjening og kasseekspedition i en travl detailbutik.',
            'Tidlig erfaring med ansvar, samarbejde og at holde hovedet koldt i travle perioder.',
          ],
          tags: ['Kundeservice', 'Detail', 'Samarbejde'],
        },
      ],
    },
    projects: {
      label: 'Projekter',
      sub: 'Udvalgte arbejds- og personlige projekter.',
      items: [
        {
          type: 'BACHELORPROJEKT · BACKEND',
          headerClass: 'header-iot',
          title: 'Multi-tenant IoT-dataplatform',
          desc: 'Produktionsplatform der behandler real-world sensordata fra enterprise IoT-enheder. Bygget fra bunden i Java Spring Boot med Elasticsearch. Trelags sikkerhed, samtidige multi-tenant forespørgsler og levende enterprise-data fra dag ét.',
          tags: ['Java', 'Spring Boot', 'Elasticsearch', 'Docker'],
        },
        {
          type: 'PRAKTIK · AI',
          headerClass: 'header-ai',
          title: 'LangChain AI-chatbot',
          desc: "Produktions AI-chatbot bygget med Python og LangChain, integreret mod interne business-API'er. Gav kunderne self-service adgang til levende forretningsdata. Deployeret og i aktiv brug hos VemcoGroup.",
          tags: ['Python', 'LangChain', 'TypeScript', 'OpenAI API'],
        },
        {
          type: 'PRAKTIK · BACKEND',
          headerClass: 'header-pipeline',
          title: 'Automatiseret datapipeline',
          desc: 'Event-drevet pipeline i PHP og Laravel til håndtering af sensorkonfigurationsdata mod AWS S3. Integritetssikring, retentionsstyring og kontinuerlig drift mod levende sensordatastrømme.',
          tags: ['PHP', 'Laravel', 'AWS S3', 'MySQL'],
        },
        {
          type: 'KUNDEPROJEKT · RUST',
          headerClass: 'header-rust',
          title: 'Rust Web Crawler',
          desc: 'Asynkron web crawler bygget i Rust til en auktionslisteplatform. Crawler og indekserer auktionsdata for at bringe søgeforespørgsler ned under 0,7 sekunder.',
          tags: ['Rust', 'Async', 'Web Crawling', 'Søgeoptimering'],
        },
        {
          type: 'PERSONLIGT · BACKEND',
          headerClass: 'header-dotnet',
          title: 'Azure Task API',
          desc: 'Produktionsagtig REST API i ASP.NET Core 8 med Entity Framework Core. Kører som standard på SQLite og understøtter SQL Server og Azure SQL via connection string. Fuld CRUD, lagdelt arkitektur og xUnit-tests, som bygges og køres ved hvert push med GitHub Actions.',
          tags: ['C#', '.NET 8', 'EF Core', 'xUnit', 'GitHub Actions'],
          link: 'https://github.com/Zubeyr19/azure-task-api',
        },
        {
          type: 'PERSONLIGT · DATA',
          headerClass: 'header-etl',
          title: 'Vejr-ETL-pipeline',
          desc: "Python ETL-pipeline der henter live vejrdata fra Open-Meteo API, mellemlagrer rådata i Azure Blob Storage og indlæser rensede records i SQLite eller Azure SQL. Kører én gang eller på skema, med pytest-tests på tværs af alle trin.",
          tags: ['Python', 'Azure Blob', 'SQLAlchemy', 'APScheduler', 'pytest'],
          link: 'https://github.com/Zubeyr19/etl-pipeline-demo',
        },
        {
          type: 'PERSONLIGT · INTEGRATION',
          headerClass: 'header-n8n',
          title: 'Vipps MobilePay n8n-node',
          desc: 'En community-node til n8n der integrerer Vipps MobilePay ePayment API på tværs af Danmark, Norge og Finland. Opret, hæv, annuller og refunder betalinger, plus en webhook-trigger til betalingshændelser. Skrevet i TypeScript.',
          tags: ['TypeScript', 'n8n', 'Payments API', 'Webhooks'],
          link: 'https://github.com/Zubeyr19/n8n-nodes-vipps-mobilepay',
        },
        {
          type: 'PERSONLIGT · BACKEND',
          headerClass: 'header-webhook',
          title: 'Webhook Inspector',
          desc: 'Værktøj til selv at hoste, som opfanger og viser indgående webhooks i realtid. Requests streames til browseren over en WebSocket og kan gensendes eller videresendes til en valgfri URL. Leveres som én Rust-binær med indbygget webinterface.',
          tags: ['Rust', 'axum', 'Tokio', 'WebSocket', 'Docker'],
          link: 'https://github.com/Zubeyr19/webhook-inspector',
        },
        {
          type: 'PERSONLIGT · FULLSTACK',
          headerClass: 'header-power',
          title: 'Dansk elprisoptimering',
          desc: 'Viser aktuelle danske elpriser og anbefaler, om et apparat skal startes nu eller vente på en billigere time. Et ASP.NET Core API omregner 15-minutters day-ahead-priser fra Energi Data Service til timepriser og cacher dem, med en Vue-frontend ovenpå.',
          tags: ['C#', '.NET 8', 'Vue 3', 'REST API', 'xUnit'],
          link: 'https://github.com/Zubeyr19/dk-power-price-optimizer',
        },
        {
          type: 'PERSONLIGT · AI',
          headerClass: 'header-cv',
          title: 'AI CV Tailor',
          desc: 'Sammenligner et jobopslag med et CV, viser hvilke krav der er dækket, og hvor der er huller, og skriver et udkast til en ansøgning på dansk eller engelsk. FastAPI-backend med LangChain og en Nuxt-frontend. Kører offline med en indbygget mock-model.',
          tags: ['Python', 'FastAPI', 'LangChain', 'Nuxt 3', 'pytest'],
          link: 'https://github.com/Zubeyr19/ai-cv-tailor',
        },
      ],
    },
    skills: {
      label: 'Kompetencer',
      sub: 'Teknologier jeg arbejder med, gruperet efter hvor jeg bruger mest tid.',
      groups: [
        { name: 'Backend', skills: ['Java', 'PHP', 'C#', 'Python', 'Rust', 'REST API\'er'] },
        { name: 'Frontend', skills: ['TypeScript', 'JavaScript', 'Vue.js', 'Nuxt', 'HTML / CSS'] },
        { name: 'Cloud & DevOps', skills: ['Docker', 'AWS S3', 'Azure', 'GitLab CI/CD', 'Linux'] },
        { name: 'Databaser', skills: ['MySQL', 'PostgreSQL', 'Elasticsearch'] },
        { name: 'AI / LLM', skills: ['LangChain', 'OpenAI API', 'RAG'] },
      ],
    },
    education: {
      label: 'Uddannelse',
      items: [
        {
          degree: 'Civilingeniør i Software (kandidat)',
          school: 'Syddansk Universitet (SDU)',
          dates: '2026 – Nu · Odense',
        },
        {
          degree: 'Diplomingeniør – Software Teknologi',
          school: 'Syddansk Universitet (SDU)',
          dates: '2022 – 2026 · Odense',
        },
      ],
    },
    contact: {
      heading: 'Tag fat i mig',
      sub: 'Åben for backend-, fullstack-, web- og cloud-stillinger i hele Danmark.',
    },
    footer: {
      source: 'Kildekode på GitHub',
    },
  },
}

const t = computed(() => translations[lang.value])
</script>

<style scoped>
/* HERO */
.hero {
  padding: 130px 0 90px;
}

.hero-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.avatar {
  width: 290px;
  height: 300px;
  border-radius: 50%;
  border: 2px solid var(--accent);
  margin-bottom: 24px;
  overflow: hidden;
  position: relative;
  background: var(--accent-dim);
  display: flex;
  align-items: center;
  justify-content: center;
}

.avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center 28%;
  border-radius: 50%;
}

.hero h1 {
  font-size: clamp(1.8rem, 5vw, 2.4rem);
  margin-bottom: 6px;
}

.hero-title {
  color: var(--text-muted);
  font-size: 1rem;
  margin-bottom: 20px;
}

.hero-bio {
  max-width: 560px;
  color: var(--text-muted);
  font-size: 0.925rem;
  line-height: 1.8;
  margin-bottom: 20px;
}

.hero-status {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.875rem;
  color: var(--text-muted);
  margin-bottom: 32px;
}

.status-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #22c55e;
  flex-shrink: 0;
  animation: pulse 2.5s infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.4; }
}

.status-text {
  color: #22c55e;
  font-weight: 500;
}

.hero-links {
  display: flex;
  gap: 12px;
  flex-wrap: wrap;
  justify-content: center;
}

.btn-primary {
  padding: 10px 22px;
  background: var(--accent);
  border-radius: 6px;
  color: #0f0f0f;
  font-size: 0.875rem;
  font-weight: 600;
  transition: opacity 0.2s;
}

.btn-primary:hover {
  opacity: 0.85;
  text-decoration: none;
}

.btn-outline {
  padding: 10px 22px;
  border: 1px solid var(--border);
  border-radius: 6px;
  color: var(--text);
  font-size: 0.875rem;
  font-weight: 500;
  transition: border-color 0.2s, color 0.2s;
}

.btn-outline:hover {
  border-color: var(--accent);
  color: var(--accent);
  text-decoration: none;
}

/* SECTION LABELS */
.section-label {
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: var(--text-muted);
  font-weight: 600;
  margin-bottom: 28px;
}

.section-sub {
  color: var(--text-muted);
  font-size: 0.9rem;
  margin-top: -18px;
  margin-bottom: 32px;
}

/* ABOUT */
.about-text {
  color: var(--text-muted);
  font-size: 0.95rem;
  line-height: 1.85;
  max-width: 680px;
}

/* EXPERIENCE */
.exp-timeline {
  display: flex;
  flex-direction: column;
  position: relative;
  padding-left: 28px;
}

.exp-timeline::before {
  content: '';
  position: absolute;
  left: 5px;
  top: 16px;
  bottom: 16px;
  width: 1px;
  background: var(--border);
}

.exp-timeline-item {
  position: relative;
  margin-bottom: 16px;
}

.exp-timeline-item:last-child {
  margin-bottom: 0;
}

.exp-dot {
  position: absolute;
  left: -23px;
  top: 22px;
  width: 11px;
  height: 11px;
  border-radius: 50%;
  z-index: 1;
}

.exp-card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-left-width: 3px;
  border-radius: 12px;
  padding: 26px 28px;
  transition: background 0.3s;
}

.exp-card-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10px;
}

.exp-logo-company {
  display: flex;
  align-items: center;
  gap: 10px;
}

.exp-logo {
  width: 80px;
  height: 52px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 1.2rem;
  flex-shrink: 0;
}

.logo-b { background: rgba(74, 222, 128, 0.08); color: #4ade80; border: 1px solid rgba(74, 222, 128, 0.2); }
.logo-v { background: rgba(45, 63, 94, 0.12); color: #2d3f5e; border: 1px solid rgba(45, 63, 94, 0.3); }
.logo-s { background: rgba(251, 146, 60, 0.08); color: #fb923c; border: 1px solid rgba(251, 146, 60, 0.2); }
.logo-f { background: rgba(124, 77, 255, 0.10); color: #a78bfa; border: 1px solid rgba(124, 77, 255, 0.3); }
.logo-a { background: rgba(0, 156, 218, 0.10); color: #38bdf8; border: 1px solid rgba(0, 156, 218, 0.3); }

.exp-logo-img {
  width: 80px;
  height: 52px;
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 10px;
  overflow: hidden;
  box-sizing: border-box;
}
.exp-logo-img.logo-white-bg {
  background: #fff;
  padding: 5px;
}
.exp-logo-img img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.exp-company {
  font-size: 1rem;
  font-weight: 600;
  color: var(--text);
}

.exp-role {
  font-size: 0.95rem;
  font-weight: 500;
  color: var(--text-muted);
  margin-bottom: 10px;
}

.exp-meta-row {
  display: flex;
  gap: 18px;
  flex-wrap: wrap;
  margin-bottom: 4px;
}

.exp-meta-item {
  display: flex;
  align-items: center;
  gap: 5px;
  color: var(--text-muted);
  font-size: 0.8rem;
}

.exp-industry {
  color: var(--text-muted);
  font-size: 0.78rem;
  opacity: 0.6;
  margin-bottom: 18px;
  margin-top: 3px;
}

.badge-current {
  font-size: 0.72rem;
  padding: 4px 12px;
  border-radius: 20px;
  background: rgba(34, 197, 94, 0.1);
  color: #22c55e;
  border: 1px solid rgba(34, 197, 94, 0.25);
  white-space: nowrap;
  flex-shrink: 0;
}

.exp-bullets {
  list-style: none;
  margin-bottom: 16px;
}

.exp-bullets li {
  color: var(--text-muted);
  font-size: 0.92rem;
  padding-left: 16px;
  position: relative;
  margin-bottom: 8px;
  line-height: 1.65;
}

.exp-bullets li::before {
  content: '\2022';
  position: absolute;
  left: 0;
  color: var(--accent);
}

/* PROJECTS */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 16px;
}

.project-card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 10px;
  overflow: hidden;
  transition: border-color 0.2s, background 0.3s;
}

.project-card:hover {
  border-color: #444;
}

.project-header {
  height: 110px;
  display: flex;
  align-items: flex-end;
  padding: 14px 18px;
}

.header-iot      { background: linear-gradient(135deg, #071f1f 0%, #0d3030 100%); }
.header-ai       { background: linear-gradient(135deg, #130a1f 0%, #1e0a2e 100%); }
.header-pipeline { background: linear-gradient(135deg, #071219 0%, #0a1e0d 100%); }
.header-rust     { background: linear-gradient(135deg, #1a0d00 0%, #2e1500 100%); }
.header-dotnet   { background: linear-gradient(135deg, #04121f 0%, #0a2540 100%); }
.header-etl      { background: linear-gradient(135deg, #04161c 0%, #0a2e30 100%); }
.header-n8n      { background: linear-gradient(135deg, #1f0410 0%, #3a0a22 100%); }
.header-webhook  { background: linear-gradient(135deg, #1a0d00 0%, #33200a 100%); }
.header-power    { background: linear-gradient(135deg, #171503 0%, #2e2a08 100%); }
.header-cv       { background: linear-gradient(135deg, #0a0a1f 0%, #14143a 100%); }
.project-link    { display: inline-block; margin-top: 0.9rem; font-size: 0.85rem; font-weight: 600; color: var(--accent, #6ea8fe); text-decoration: none; }
.project-link:hover { text-decoration: underline; }

.project-type {
  font-size: 0.68rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  color: var(--accent);
}

.project-body {
  padding: 18px;
}

.project-body h3 {
  font-size: 0.95rem;
  font-weight: 600;
  margin-bottom: 10px;
}

.project-body p {
  color: var(--text-muted);
  font-size: 0.875rem;
  line-height: 1.65;
  margin-bottom: 14px;
}

/* SKILLS */
.skills-grid {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.skill-group h3 {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--text);
  margin-bottom: 10px;
}

/* EDUCATION */
.edu-list {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.edu-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 20px 24px;
  gap: 16px;
  flex-wrap: wrap;
  transition: background 0.3s, border-color 0.3s;
}

.edu-card h3 {
  font-size: 0.95rem;
  font-weight: 600;
  margin-bottom: 4px;
}

.edu-school {
  color: var(--accent);
  font-size: 0.85rem;
}

.edu-dates {
  color: var(--text-muted);
  font-size: 0.8rem;
  white-space: nowrap;
}

/* CONTACT */
.contact-section {
  text-align: center;
}

.contact-section h2 {
  font-size: 1.7rem;
  font-weight: 700;
  margin-bottom: 12px;
  color: var(--text);
}

.contact-section p {
  color: var(--text-muted);
  margin-bottom: 28px;
  font-size: 0.95rem;
}

.contact-links {
  display: flex;
  gap: 24px;
  justify-content: center;
  flex-wrap: wrap;
}

.contact-links a {
  font-size: 0.95rem;
  font-weight: 500;
  color: var(--accent);
}

/* FOOTER */
footer {
  padding: 24px 0;
  border-top: 1px solid var(--border);
}

.footer-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
}

footer p {
  color: var(--text-muted);
  font-size: 0.8rem;
}

footer a {
  color: var(--text-muted);
  font-size: 0.8rem;
}

footer a:hover {
  color: var(--accent);
  text-decoration: none;
}

/* SHARED */
.tag-row {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}
</style>
