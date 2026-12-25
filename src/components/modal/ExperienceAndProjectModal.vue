<!-- ExperienceAndProjectModal -->
<template>
  <Teleport to="body">
    <Transition name="modal">
      <div
        v-if="project"
        class="fixed inset-0 bg-slate-950/85 backdrop-blur-md flex items-center justify-center z-50 p-4 modal-overlay"
        @click.self="$emit('close')"
      >
        <button
          v-if="projectsList.length > 1"
          @click="previousProject"
          class="absolute left-3 md:left-8 top-1/2 -translate-y-1/2 z-30 w-8 h-8 md:w-16 md:h-16 rounded-full bg-slate-900/80 backdrop-blur-lg border border-teal-400/50 flex items-center justify-center transition-all duration-300 ease-out hover:bg-cyan-500/20 hover:border-cyan-300 hover:shadow-[0_0_25px_rgba(56,189,248,0.5)] active:scale-95"
        >
          <svg class="w-4 h-4 md:w-8 md:h-8 text-cyan-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M15 19l-7-7 7-7" />
          </svg>
        </button>

        <button
          v-if="projectsList.length > 1"
          @click="nextProject"
          class="absolute right-3 md:right-8 top-1/2 -translate-y-1/2 z-30 w-8 h-8 md:w-16 md:h-16 rounded-full bg-slate-900/80 backdrop-blur-lg border border-teal-400/50 flex items-center justify-center transition-all duration-300 ease-out hover:bg-cyan-500/20 hover:border-cyan-300 hover:shadow-[0_0_25px_rgba(56,189,248,0.5)] active:scale-95"
        >
          <svg class="w-4 h-4 md:w-8 md:h-8 text-cyan-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M9 5l7 7-7 7" />
          </svg>
        </button>

        <!-- VerticalSlider hidden on mobile -->
        <div class="absolute right-0 top-1/2 -translate-y-1/2 z-60 hidden md:block">
          <VerticalSlider :scroll-container="modalContentRef" />
        </div>

        <div
          class="bg-gradient-to-br from-[#0a182f] via-[#091e36] to-[#071322] rounded-2xl max-w-4xl w-full max-h-[90vh] overflow-hidden border border-teal-500/40 shadow-[0_0_60px_rgba(45,212,191,0.25)] relative"
          @wheel.stop
          data-aos="fade-up"
        >
          <!-- Modal Header -->
          <div class="bg-slate-900/90 backdrop-blur-md p-4 md:p-6 border-b border-teal-500/30">
            <div class="flex items-start justify-between gap-3">
              <div class="flex-1 min-w-0">
                <h3 class="text-base md:text-2xl font-bold text-white leading-tight">
                  <span class="text-slate-400 text-sm md:text-base font-normal block md:inline">Project Showcase: </span>
                  <span class="bg-gradient-to-r from-cyan-300 via-teal-200 to-emerald-300 bg-clip-text text-transparent drop-shadow-[0_0_15px_rgba(45,212,191,0.6)]">{{ currentProjectData.name }}</span>
                </h3>
                <p v-if="projectsList.length > 1" class="text-cyan-200/70 text-xs md:text-sm mt-1">
                  {{ currentIndex + 1 }} / {{ projectsList.length }}
                </p>
              </div>
              <button
                @click="$emit('close')"
                class="shrink-0 w-8 h-8 md:w-10 md:h-10 bg-slate-800 hover:bg-slate-700 border border-slate-700 hover:border-cyan-400 rounded-lg flex items-center justify-center transition-colors text-white"
              >
                <span class="text-xl md:text-2xl leading-none">×</span>
              </button>
            </div>
          </div>

          <!-- Modal Content - native scroll on mobile, Lenis on desktop -->
          <div
            ref="modalContentRef"
            class="p-4 md:p-6 overflow-y-auto max-h-[calc(90vh-130px)] modal-content"
          >
            <Transition name="slide" mode="out-in" @after-enter="onSlideTransitionEnd">
              <div :key="currentIndex">
                <p class="text-slate-200 mb-6 text-center text-sm md:text-base leading-relaxed">
                  {{ currentProjectData.description }}
                </p>

                <!-- Project Image -->
                <div class="bg-slate-800/60 rounded-xl overflow-hidden border border-slate-700/80 mb-6 shadow-md">
                  <div v-if="currentProjectData.image" class="relative bg-gradient-to-br from-slate-900 to-[#071322] h-64 md:h-110">
                    <img
                      :src="currentProjectData.image"
                      :alt="currentProjectData.name"
                      decoding="async"
                      class="w-full h-full object-cover"
                      @error="handleImageError"
                      @load="handleImageLoad"
                    />
                    <div v-if="imageLoading" class="absolute inset-0 flex items-center justify-center bg-slate-950/60 backdrop-blur-xs">
                      <div class="text-center">
                        <div class="animate-spin rounded-full h-12 w-12 border-b-2 border-cyan-400 mx-auto mb-2"></div>
                        <p class="text-cyan-200 text-sm">Loading image...</p>
                      </div>
                    </div>
                  </div>
                  <div v-else class="aspect-video flex items-center justify-center bg-gradient-to-br from-slate-900 to-[#071322]">
                    <div class="text-center">
                      <p class="text-slate-300 font-semibold">{{ currentProjectData.imageTitle }}</p>
                      <p class="text-cyan-200/60 text-sm mt-2">{{ currentProjectData.imageSubtitle }}</p>
                    </div>
                  </div>
                </div>

                <!-- Project Details -->
                <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-6">
                  <div class="bg-slate-800/40 rounded-xl p-4 border border-teal-500/25">
                    <h4 class="text-center bg-gradient-to-r from-cyan-300 to-teal-300 bg-clip-text text-transparent font-semibold mb-3 drop-shadow-[0_0_10px_rgba(56,189,248,0.3)]">Technologies</h4>
                    <div class="flex justify-center flex-wrap gap-2">
                      <span
                        v-for="tech in currentProjectData.technologies"
                        :key="tech"
                        class="bg-slate-800/90 text-cyan-200 px-3 py-1 rounded-full text-xs md:text-sm border border-teal-500/40 shadow-[0_0_8px_rgba(45,212,191,0.2)]"
                      >
                        {{ tech }}
                      </span>
                    </div>
                  </div>
                  <div class="bg-slate-800/40 rounded-xl p-4 border border-teal-500/25 flex flex-col items-center justify-center min-h-[120px]">
                    <h4 class="text-center bg-gradient-to-r from-cyan-300 to-teal-300 bg-clip-text text-transparent font-semibold mb-2 drop-shadow-[0_0_10px_rgba(56,189,248,0.3)]">Role</h4>
                    <div class="flex-1 flex items-center justify-center">
                      <p class="text-center text-white font-semibold text-sm md:text-base tracking-wide px-2">{{ currentProjectData.role }}</p>
                    </div>
                  </div>
                </div>

                <!-- Key Achievements -->
                <div
                  v-if="currentProjectData.achievements && currentProjectData.achievements.length > 0"
                  class="bg-slate-800/40 rounded-xl p-4 border border-teal-500/25"
                >
                  <h4 class="bg-gradient-to-r from-cyan-300 to-teal-300 bg-clip-text text-transparent font-semibold mb-3 drop-shadow-[0_0_10px_rgba(56,189,248,0.3)]">Key Achievements</h4>
                  <ul class="space-y-2">
                    <li
                      v-for="achievement in currentProjectData.achievements"
                      :key="achievement"
                      class="text-slate-300 text-sm flex items-start gap-2"
                    >
                      <span class="text-cyan-400 font-bold mt-1">✓</span>
                      <span>{{ achievement }}</span>
                    </li>
                  </ul>
                </div>
              </div>
            </Transition>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<script setup>
import { ref, computed, watch, onUnmounted, nextTick } from "vue";
import VerticalSlider from "../slider/VerticalSlider.vue";
import Lenis from "@studio-freight/lenis";

const props = defineProps({
  project: String,
  initialScrollPosition: {
    type: Number,
    default: null,
  },
});

const emit = defineEmits(["close"]);

const currentIndex = ref(0);
const imageLoading = ref(true);
const modalContentRef = ref(null);

let mainLenis = null;
let modalLenis = null;
let rafId = null;

const getMainLenis = () => {
  if (!mainLenis && window.lenis) mainLenis = window.lenis;
  return mainLenis;
};

let scrollPosition = 0;
let originalOverflow = "";
let isModalOpen = false;

const isMobile = () => window.innerWidth < 768;

const setupModal = async () => {
  if (isModalOpen) return;
  isModalOpen = true;

  const lenis = getMainLenis();
  if (
    typeof props.initialScrollPosition === "number" &&
    props.initialScrollPosition > 0
  ) {
    scrollPosition = props.initialScrollPosition;
  } else if (lenis && typeof lenis.scroll === "number" && lenis.scroll > 0) {
    scrollPosition = Math.round(lenis.scroll);
  } else {
    scrollPosition = Math.round(
      window.scrollY ||
        window.pageYOffset ||
        document.documentElement.scrollTop ||
        0
    );
  }

  originalOverflow = document.body.style.overflow;
  document.body.style.overflow = "hidden";

  if (lenis) {
    lenis.stop();
  }

  await nextTick();
  await nextTick();

  // Only use Lenis on desktop
  if (!isMobile() && modalContentRef.value && !modalLenis) {
    modalLenis = new Lenis({
      wrapper: modalContentRef.value,
      content: modalContentRef.value,
      duration: 1.2,
      easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
      orientation: "vertical",
      gestureOrientation: "vertical",
      smoothWheel: true,
      wheelMultiplier: 1,
      touchMultiplier: 2,
      infinite: false,
      autoResize: true,
    });
    const raf = (time) => {
      if (modalLenis) {
        modalLenis.raf(time);
        rafId = requestAnimationFrame(raf);
      }
    };
    rafId = requestAnimationFrame(raf);
  }
};

const cleanupModal = () => {
  if (!isModalOpen) return;
  isModalOpen = false;

  const lenis = getMainLenis();
  if (rafId) {
    cancelAnimationFrame(rafId);
    rafId = null;
  }
  if (modalLenis) {
    modalLenis.destroy();
    modalLenis = null;
  }

  document.body.style.overflow = originalOverflow || "";

  if (lenis) {
    lenis.start();
    lenis.scrollTo(scrollPosition, { immediate: true, force: true });
  } else {
    window.scrollTo({ top: scrollPosition, behavior: "instant" });
    window.scrollTo(0, scrollPosition);
  }
};

const handleImageLoad = () => { imageLoading.value = false; };
const handleImageError = (e) => {
  imageLoading.value = false;
  console.warn("Failed to load image:", e.target.src);
};

const projectsData = {
  "ASTRA INTERNATIONAL": [
    {
      name: "Digiroom by Auto2000",
      description:
        "Digiroom by Auto2000 is an automotive e-commerce platform that enables customers to purchase Toyota vehicles, spare parts, and accessories, as well as access various after-sales services. Developed within the Auto2000 digital ecosystem, the platform integrates commerce, payment processing, product search, customer engagement, and other business services to deliver a seamless end-to-end customer experience. My role focused on developing and maintaining backend services across SAP Commerce Cloud (Hybris) and Spring Boot microservices, integrating payment gateways and event-driven systems, implementing search capabilities, and supporting the reliability and scalability of a high-traffic e-commerce platform.",
      image: "/img/projects/digiroom.png",
      imageTitle: "Digiroom by Auto2000",
      imageSubtitle: "Scalable automotive e-commerce & backend engineering",
      technologies: [
        "Java",
        "Spring Boot",
        "SAP Commerce Cloud (Hybris)",
        "SAP Emarsys",
        "Apache Kafka",
        "Apache Solr",
        "Redis",
        "Microservices",
        "Payment Gateway Integration",
        "OCC API",
        "Azure DevOps",
        "SonarCloud",
        "Docker",
        "SQL",
        "Grafana"
      ],
      role: "Java & SAP Developer",
      achievements: [
        "Developed and maintained backend services in SAP Commerce Cloud (Hybris), implementing business logic and REST APIs to support core e-commerce functionalities and customer transactions.",
        "Developed Spring Boot microservices and integrated them with the e-commerce platform to support business processes and communication between services.",
        "Implemented and maintained payment gateway integrations to support secure and reliable payment processing across e-commerce transaction workflows.",
        "Developed event-driven integrations using Apache Kafka to support asynchronous communication and processing between backend services.",
        "Worked with Apache Solr to support product search and retrieval capabilities within the e-commerce platform.",
        "Contributed to customer engagement and marketing integrations using SAP Emarsys, supporting business-driven customer communication and engagement workflows.",
        "Supported application scalability, performance, and reliability by developing and optimizing backend services designed to handle concurrent users and high-volume e-commerce transactions.",
        "Collaborated across backend components and integrated services to troubleshoot production issues, improve system stability, and maintain reliable end-to-end transaction flows."
      ]
    }
  ],
  "PLN ICON PLUS": [
    {
      name: "Aplikasi Pelayanan Pelanggan Terpusat (AP2T)",
      description: "CRM Report Ultimate is one of the reporting services within AP2T (Aplikasi Pelayanan Pelanggan Terpusat), a centralized enterprise platform used by PT PLN (Persero) to handle end-to-end customer and billing operations across Indonesia. The service is designed to support large-scale report generation and distribution, enabling operational and analytical insights for high-volume processes such as billing, meter data processing, and customer lifecycle management",
      image: "/img/projects/ap2t.png",
      imageTitle: "PLN Customer Service Reporting",
      imageSubtitle: "Automated report generation & distribution",
      technologies: ["Java", "Quarkus", "Spring Boot" ,"PostgreSQL", "Oracle DB", "Redis", "Apache Kafka", "PL SQL", "Microservices", "Apache Nexus Repository", "Jesper Reports", "Crystal Reports", "Docker", "GItLab", "SonarCloud"],
      role: "Backend Developer",
      achievements: [
        "Led the migration from a Java Spring Boot and Oracle PL/SQL–centric architecture to a Java Quarkus–based backend with PostgreSQL, consolidating business logic into the application layer.",
        "Re-architected the system using reactive programming to improve throughput and ensure stable performance under high-volume reporting workloads.",
        "Mentored junior developers by providing technical guidance, code reviews, and hands-on support to resolve development challenges.",
        "Optimized database design by applying selective denormalization and removing unused tables, improving query efficiency and reducing system complexity.",
        "Performed end-to-end performance tuning across application and database layers, significantly enhancing report generation speed and system responsiveness.",
      ],
    },
    {
      name: "PLN Mobile",
      description: "CRM Report Transaction is a backend service within the PLN Mobile ecosystem, designed to manage and process customer transaction data. It serves as a core component for handling transaction-related reporting, enabling data integration across multiple internal systems, and providing reliable data for other services within PLN Mobile.",
      image: "/img/projects/pln-mobile.png",
      imageTitle: "PLN Transaction Analytics",
      imageSubtitle: "Data integration & customer management hub",
      technologies: ["Java", "Quarkus", "PostgreSQL", "Oracle DB", "Redis", "Apache Kafka", "GRPC" ,"PL SQL", "Microservices", "Apache Nexus Repository", "GRPC", "Docker", "GItLab", "SonarCloud"],
      role: "Backend Developer",
      achievements: [
        "Migrated transaction processing logic from Oracle PL/SQL and Java Spring Boot into a Java Quarkus backend with PostgreSQL, centralizing business logic within the service layer.",
        "Implemented a fully reactive programming model to handle high concurrency, improving system scalability and response time for transaction-heavy operations.",
        "Collaborated with and mentored junior developers, assisting in troubleshooting issues and ensuring consistent development practices.",
        "Enhanced data model efficiency by denormalizing relevant tables and eliminating unused structures to streamline data processing.",
        "Continuously tuned application and database performance, resulting in more efficient transaction processing and improved system stability.",
      ],
    },
  ],
  "PT FIFGROUP": [
    {
      name: "HUMAN CAPITAL MANAGEMENT SYSTEM",
      description: "HCMS (Human Capital Management System) at FIFGROUP is an enterprise platform that manages the entire lifecycle and operations of thousands of employees across Indonesia. The system is designed with a robust microservices architecture to handle critical HR business processes, ranging from centralized data management and payroll systems to automated information distribution. ",
      image: "/img/projects/hcms.png",
      imageTitle: "FIFGROUP HCMS",
      imageSubtitle: "Enterprise Human Resource & Operations",
      technologies: ["Java", "Spring Boot", "Spring Security", "JWT", "Oracle DB", "Flyway Migration","Redis", "Apache Kafka" ,"Microservices", "Spring Mail", "Spring Scheduler", "Apache POI", "Docker", "Gitlab", "JUnit"],
      role: "Backend Developer",
      achievements: [
        "Engineered an automated email scheduling system to handle high-volume internal notifications and payroll alerts with guaranteed delivery.",
        "Developed high-performance Excel generation modules for complex HR data exports, ensuring efficient processing of large datasets without system lag.",
        "Significantly improved application responsiveness by optimizing legacy queries and implementing efficient server-side caching strategies.",
        "Spearheaded the integration of new functional modules into a mature system, ensuring seamless interoperability with existing HR workflows.",
      ],
    },
  ],
  "PT BNI": [
    {
      name: "OPEX MANAGEMENT SYSTEM",
      description: "OPEX Monitoring Application is internal enterprise application used by BNI Head Office to support operational excellence. The system consolidates multiple internal tools such as automated Excel-based reporting, email scheduling, employee management for out-of-town staff, and other operational support modules.",
      image: "/img/projects/opex.jpg",
      imageTitle: "BNI Internal OPEX System",
      imageSubtitle: "Operational excellence & internal management platform",
      technologies: ["Java", "Spring Boot", "Spring Security", "JWT", "PostgreSQL", "Flyway Migration", "Redis", "RabbitMQ" , "Spring Mail", "Spring Scheduler", "Docker", "Gitlab", "JUnit"],
      role: "Backend Developer",
      achievements: [
        "Built and enhanced internal operational modules used by head office teams",
        "Developed automated reporting features that generate and distribute Excel reports via scheduled emails",
        "Implemented employee management features for monitoring and coordinating out-of-town staff",
        "Integrated messaging and caching mechanisms to ensure system reliability and performance",
        "Improved internal operational efficiency by reducing manual reporting and follow-up processes",
      ],
    },
  ],
  "PT INDESSO CULINAROMA INTERNATIONAL": [
    {
      name: "E - FORMULA",
      description: "E-Formula is an integrated application used for managing product formula creation at PT Indesso Culinaroma International. It enables end-to-end formula management, including material composition setup, contaminant control, and regulatory compliance handling. The application consolidates two existing systems (Culinaroma and Cheezaroma) into a single unified platform to streamline and standardize R&D processes.",
      image: "/img/projects/indesso.png",
      imageTitle: "Indesso Formula Management",
      imageSubtitle: "R&D Formula & Compliance System",
      technologies: ["Java", "Spring Boot", "Spring Data JPA" , "Flyway Migration","SQL server", "LDAP", "Redis", "Caffeine", "Spring Scheduler", "Apache kafka", "Apache POI", "Apache Nifi", "Apache Nexus Repository",],
      role: "Backend Developer & Technical Lead",
      achievements: [
        "Migrated and developed the application using Java Spring Boot with a microservices architecture.",
        "Led and mentored junior Java backend developers, including providing technical guidance and code reviews.",
        "Optimized system architecture to ensure high-speed performance when processing large-scale formula datasets and complex calculations.",
        "Implemented Apache Kafka for event streaming to enable asynchronous communication between services.",
        "Engineered high-efficiency Excel generation and bulk data import features, significantly reducing processing time for R&D teams.",
        "Implemented multi-level caching using Redis and Caffeine to minimize database load and enhance application responsiveness.",
        "Performed data migration from existing legacy systems into the new unified platform."
      ],
    },
  ],
  "PT Metrodata": [
    {
      name: "PICKME",
      description: "PickMe is a Talent Sourcing and Recruitment platform developed by PT Mitra Integrasi Informatika (MII) to connect IT talent providers with companies in need of skilled professionals. The application is designed to modernize the recruitment process through the management of a curated talent database based on expertise, in-depth candidate profile exploration including portfolios and certifications, and integrated interview scheduling features.",
      image: "/img/projects/pickme.png",
      imageTitle: "PICKME CLIENT MAPPING",
      technologies: ["Java", "Spring Boot", "Spring Data JPA" ,"Spring Security" ,"MySQL", "Caffeine", "Spring Mail", "Thymeleaf", "HTML", "CSS", "Javascript","Tailwind CSS"],
      role: "Fullstack Developer",
      achievements: [
        "Successfully migrated legacy features from external applications into the PickMe ecosystem.",
        "Improved system performance and response time through code refactoring and database query optimization.",
        "Developed and integrated new core modules to enhance employee-to-client mapping accuracy.",
        "Resolved critical bugs across multiple features, ensuring a stable and reliable user experience.",
      ],
    },
    {
      name: "Metrodata Academy",
      description: "Metrodata Academy is a Learning Management System (LMS) and digital talent development platform managed by PT Mitra Integrasi Informatika (MII), serving as the central hub for IT education within the Metrodata Group. It is designed to train, certify, and prepare IT talent for industry needs through structured learning programs. The platform provides a wide range of IT courses, participant management for programs such as internships and bootcamps, automated digital certification upon completion, and integration with recruitment platforms like PickMe to streamline talent distribution into the workforce.",
      image: "/img/projects/metrodata-academy.png",
      imageTitle: "Metrodata Academy",
      technologies: ["Java", "Spring Boot", "Spring Data JPA" , "Spring Security" , "OAuth2", "JWT","MySQL", "Redis", "Apache Kafka", "Microservices", "Spring Mail" ,"Spring Boot Scheduler", "Midtrans"],
      role: "Backend Developer",
      achievements: [
        "Led the development of complex backend services requiring high scalability and rigorous security standards.",
        "Engineered efficient classroom and room management modules using Kafka for real-time data processing.",
        "Implemented high-performance caching strategies with Redis to handle high traffic during peak registration periods.",
        "Designed and maintained secure student-teacher interaction modules to protect educational data integrity.",
      ],
    },
    {
      name: "Inventory Management System",
      description: "Inventory Management System is an internal enterprise application used within PT Mitra Integrasi Informatika (MII) to systematically track and manage company assets and inventory. As a leading system integrator, MII utilizes this system to monitor the movement of hardware such as servers, laptops, and network devices as well as software licenses used internally or delivered to clients. The system includes features such as end to end asset tracking from warehouse intake to allocation and delivery, automated stock monitoring with low level alerts, detailed audit trails for tracking changes and asset movements, and reporting dashboards that provide insights into asset value, depreciation, and periodic stock mutations.",
      image: "/img/projects/ims.png",
      imageTitle: "IMS",
      technologies: ["Java", "Spring Boot", "Spring Data JPA", "Spring Security" ,"Spring Security"  ,"MySQL", "Caffeine", "Spring Mail", "Crystal Reports", "Fast Excel", "Spring Boot Scheduler", "HTML", "CSS", "Javascript", "Tailwind CSS"],
      role: "Fullstack Developer",
      achievements: [
        "Developed a comprehensive tracking system for asset lifecycle management, from procurement to borrowing status.",
        "Integrated automated email notification services to alert administrators of status changes and deadlines.",
        "Engineered an automated Excel reporting feature for seamless inventory audits and management summaries.",
        "Designed a user-friendly dashboard for Head Admins to monitor real-time stock levels and asset distribution.",
      ],
    },
  ],
  "Surabaya City Government": [
    {
      name: "SIRUMI",
      description: "A centralized management system for religious facilities across Surabaya, enabling organizations to register houses of worship and providing government officials with robust reporting tools.",
      image: "/img/projects/sirumi.png",
      imageTitle: "House Of Worship Management System",
      imageSubtitle: "City-wide facility management",
      technologies: ["PHP", "Laravel", "MySQL", "Tailwind CSS", "Chart.js"],
      role: "Fullstack Developer",
      achievements: [
        "Developed a streamlined registration workflow for religious organizations to register their facilities legally.",
        "Created an administrative reporting module to help the city government monitor and manage religious sites efficiently.",
        "Built a data visualization dashboard using Chart.js to display the distribution and status of houses of worship.",
        "Implemented a responsive UI with Tailwind CSS to ensure accessibility for government staff across different devices.",
      ],
    },
  ],
  "Glorindo Group": [
    {
      name: "Glorindo Book Catalog",
      description: "An integrated digital library and e-commerce platform where users can browse an extensive book catalog, read content online, and make direct purchases.",
      image: "/img/projects/glorindo-group.png",
      imageTitle: "Book Catalog & E-Reader",
      imageSubtitle: "Digital Library & E-commerce",
      technologies: ["Javascript", "Typescript",  "Express.js", "Vue.js", "OAuth 2.0", "JWT", "MySQL", "Redis", "AWS S3"],
      role: "Fullstack Developer",
      achievements: [
        "Architected and developed an end-to-end digital library and e-commerce platform featuring online reading, book management, and shopping cart functionality.",
        "Implemented OAuth 2.0 authentication for customers and Basic Authentication for administrative access control.",
        "Optimized catalog browsing and book content delivery using Redis caching, reducing response times and improving user experience.",
        "Developed a responsive Vue.js frontend with an interactive reading interface and seamless navigation across devices.",
        "Integrated AWS S3 for scalable storage and delivery of book covers, digital assets, and reading materials.",
        "Built secure transaction workflows for purchasing both physical and digital books."
      ]
    },
  ],
  "Eka Berkat Jaya": [
    {
      name: "Projenta",
      description: "A specialized project management tool tailored for the construction industry, inspired by Jira's workflow but optimized for large-scale construction project lifecycles.",
      image: "/img/projects/projenta.png",
      imageTitle: "Construction Project Management",
      imageSubtitle: "Jira-style construction management",
      technologies: [
        "Java",
        "Spring Boot",
        "PostgreSQL",
        "Thymeleaf",
        "Flyway",
        "Spring Security",
        "Tailwind CSS",
        "MinIO"
      ],
      role: "Fullstack Developer",
      achievements: [
        "Designed and developed a Jira-inspired task tracking system to manage complex construction milestones, workflows, and project timelines.",
        "Implemented role-based access control and secured application endpoints using Spring Security with Basic Authentication.",
        "Built a robust backend using Spring Boot and PostgreSQL to manage multi-layered project data, task hierarchies, and resource allocation.",
        "Managed database versioning and schema evolution using Flyway migrations, ensuring consistent deployments across environments.",
        "Integrated MinIO object storage for efficient management of project documents, images, and file attachments while keeping database storage lightweight.",
        "Developed an interactive project monitoring dashboard with Thymeleaf and Tailwind CSS to provide real-time visibility into project progress and deadlines.",
        "Implemented automated notifications and reporting features to keep stakeholders informed of construction progress and project status."
      ]
    },
  ],
  PersonalPal: [
    {
      name: "Personal Pal",
      description: "Personal Pal is a personal daily tracking application designed to help users manage their finances and personal well-being. The app allows users to record daily income and expenses, track savings and debts, and automatically generate monthly reports that are sent directly to the user's email. In addition to financial tracking, Personal Pal includes health monitoring features such as weekly health logs and progress tracking, as well as a menstrual cycle tracker for female users.",
      image: "/img/projects/personal-pal.png",
      imageTitle: "Personal Daily Management App",
      imageSubtitle: "Finance, Health, and Lifestyle Tracking",
      technologies: ["JavaScript", "Node.js", "Express.js", "MySQL", "Redis", "Kafka", "Microservices", "JWT"],
      role: "Backend Developer",
      achievements: [
        "Built backend services for daily financial tracking, including income, expenses, savings, and debt records.",
        "Implemented a monthly report generation feature with automated email delivery to users.",
        "Improved data access performance by using Redis caching for frequently requested report data.",
        "Handled asynchronous communication between services using Kafka for background processing tasks.",
        "Implemented JWT-based authentication to secure user data across multiple services.",
      ],
    },
  ],
  Spendly: [
    {
      name: "Spendly",
      description: "Spendly is a mobile-first expense management application designed for couples to collaboratively manage shared finances. The application allows both partners to record expenses, assign and track payable balances between each other, and maintain transparency in daily spending.",
      image: "/img/projects/spendly.png",
      imageTitle: "Couple Expense Management App",
      imageSubtitle: "Shared Finance Tracking for Partners",
      technologies: ["JavaScript", "Node.js", "Express.js", "Vue.js", "PostgreSQL", "Supabase", "Redis", "JWT", "SonarCloud", "GitHub Actions", "Vercel"],
      role: "Fullstack Developer",
      achievements: [
        "Developed a mobile-first expense tracking system tailored for couples, enabling shared financial visibility and accountability.",
        "Implemented a balance tracking feature that allows users to assign expenses and automatically calculate payable amounts between partners.",
        "Designed and built RESTful APIs using Node.js and Express.js to handle transaction management and user interactions.",
        "Built responsive frontend interfaces using Vue.js optimized for mobile user experience.",
        "Integrated PostgreSQL database hosted on Supabase for reliable and scalable data storage.",
        "Implemented JWT-based authentication to ensure secure access to user data.",
        "Set up CI pipeline using SonarCloud to maintain code quality and enforce best practices.",
        "Configured CD pipeline using GitHub Actions to automate deployment to Vercel.",
        "Improved application performance and responsiveness through efficient API design and caching strategy using Redis.",
      ],
    },
  ],
  SpringIntializr: [
    {
      name: "Serverapp Initialzr",
      description: "Serverapp Initialzr is a community-driven backend generator platform designed to accelerate the development of scalable backend applications. The platform allows developers to generate ready-to-use backend projects with customizable configurations such as base entity structure, JWT authentication, standardized API response format, and other common backend patterns.",
      image: "/img/projects/Spring-Intializr.png",
      imageTitle: "Backend Generator Platform",
      imageSubtitle: "Automated Backend Setup for Multiple Tech Stacks",
      technologies: ["Java", "Spring Boot", "PostgreSQL", "REST API", "Code Generation"],
      role: "Backend Developer",
      achievements: [
        "Designed and developed a backend generator system to automate the creation of production-ready backend services.",
        "Implemented configurable project scaffolding, allowing users to customize features such as base entity, authentication (JWT), and standardized API response structure.",
        "Built RESTful APIs using Spring Boot to handle dynamic project generation and configuration management.",
        "Designed database schema using PostgreSQL to support flexible configuration and template management.",
        "Structured the application to support multi-framework generation, including future support for Quarkus, Golang, and Express.js.",
        "Applied modular and scalable architecture to ensure extensibility for additional features and frameworks.",
        "Planned and initiated implementation of centralized logging system to enhance monitoring and debugging capabilities.",
        "Collaborated in a community-driven development environment, contributing to system design and feature evolution.",
      ],
    },
  ],
};

const projectsList = computed(() => {
  if (!props.project) return [];
  return projectsData[props.project] || [];
});

const currentProjectData = computed(() => {
  if (projectsList.value.length === 0) {
    return {
      name: "Project Not Found",
      description: "Project details coming soon...",
      image: null,
      imageTitle: "Project Screenshot",
      imageSubtitle: "Image placeholder - to be added",
      technologies: ["Java", "Spring Boot"],
      role: "Developer",
      achievements: [],
    };
  }
  return projectsList.value[currentIndex.value];
});

const nextProject = () => {
  currentIndex.value = currentIndex.value < projectsList.value.length - 1 ? currentIndex.value + 1 : 0;
};

const previousProject = () => {
  currentIndex.value = currentIndex.value > 0 ? currentIndex.value - 1 : projectsList.value.length - 1;
};

watch(() => props.project, () => {
  currentIndex.value = 0;
  imageLoading.value = true;
});

watch(currentIndex, async () => {
  imageLoading.value = true;
  if (modalLenis) {
    modalLenis.scrollTo(0, { immediate: true });
  } else if (modalContentRef.value) {
    modalContentRef.value.scrollTop = 0;
  }

  await nextTick();
  if(modalLenis){
    modalLenis.resize();
  }
});

const handleKeydown = (e) => {
  if (!props.project) return;
  if (e.key === "ArrowLeft") previousProject();
  else if (e.key === "ArrowRight") nextProject();
  else if (e.key === "Escape") emit("close");
};

import Aos from "aos";

watch(
  () => props.project,
  async (newVal, oldVal) => {
    if (newVal) {
      await setupModal();
      await nextTick();
      Aos.refreshHard();
      window.addEventListener("keydown", handleKeydown);
    } else if (oldVal) {
      cleanupModal();
      window.removeEventListener("keydown", handleKeydown);
    }
  }
);

onUnmounted(() => {
  cleanupModal();
  window.removeEventListener("keydown", handleKeydown);
});

const onSlideTransitionEnd = () => {
  if (modalLenis) {
    modalLenis.resize();
  }
};
</script>

<style scoped>
.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.3s ease;
}
.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}
.slide-enter-active,
.slide-leave-active {
  transition: all 0.3s ease;
}
.slide-enter-from {
  opacity: 0;
  transform: translateX(30px);
}
.slide-leave-to {
  opacity: 0;
  transform: translateX(-30px);
}
img {
  transition: opacity 0.3s ease;
}
.modal-content {
  scrollbar-width: none;
  -ms-overflow-style: none;
  -webkit-overflow-scrolling: touch;
}
.modal-content::-webkit-scrollbar {
  display: none;
}
</style>