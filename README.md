# Hua Chen

### Senior Full-Stack Software Engineer | Node.js & Python/Django | React & Next.js | React Native/Expo | AI Engineering

I’m a software engineer based in Ontario, Canada, with **17+ years of professional software development experience** building and maintaining production applications. I work across frontend architecture, Node.js and Python backend APIs, third-party integrations, relational and document databases, automated testing, and delivery pipelines. More recently, I’ve been building practical **AI-powered applications** using LangGraph, OpenAI APIs, retrieval-augmented generation (RAG), and vector search.

**Open to opportunities:** Senior Software Engineer · Full-Stack Developer · AI Application Engineer

[United Supermarket live website](https://adelaide.unitedsupermarketlondon.ca/) · [Appointment Booking live demo](https://appointment.founderdesign.com/) · [QR Code Creator live demo](https://qrcode.founderdesigngroup.ca/) · [GitHub repositories](https://github.com/huachenlihx?tab=repositories) · [Python packages on PyPI](https://pypi.org/user/huachenlihx/) · [npm packages](https://www.npmjs.com/~huachenlihx) · [Docker Hub](https://hub.docker.com/u/huachenlihx)

## What I bring

- **Production full-stack engineering:** React, Next.js, TypeScript, Node.js, Python, Django, Django REST Framework, REST APIs, and WebSockets. My earlier Node.js backend work at United Supermarket included user authentication and product-management services.
- **Enterprise software delivery:** Developed and maintained production applications at **NCR / Candescent (2021–2026)**, including reusable React components shared across multiple applications and development teams, and real-time UI updates powered by WebSockets.
- **API and business-system integration:** Built REST APIs, payment workflows with Stripe Checkout and webhooks, data exports, scheduled synchronization and business-process automation; worked across frontend, backend and database boundaries.
- **AI application development:** Designed document ingestion and chunking, embedding and vector retrieval pipelines, LangGraph orchestration, grounded LLM responses, and AI-assisted training features.
- **Quality and delivery:** Authored and maintained Jenkinsfiles and Jenkins CI jobs, investigated build failures, developed Playwright end-to-end tests, and worked with Git, Docker, code reviews, and WCAG guidance.
- **AI-assisted engineering workflows:** Use Claude Code, Cursor, and OpenAI Codex (configured in VS Code); developed and customized Cursor skills, rules, hooks, and automation for code reviews, task planning, performance analysis, and Git/Jira workflows.
- **Experience beyond the JavaScript ecosystem:** Professional Java development at Tekdesk, C#, AWS services, SQL databases, and backend systems.

## Technology stack

| Area | Technologies |
| --- | --- |
| **Frontend** | React, Next.js, React Native (Expo), TypeScript, JavaScript, Tailwind CSS, shadcn/ui |
| **Backend** | Node.js (REST APIs, authentication, product management), Next.js route handlers and middleware, Python, Django, Django REST Framework, REST APIs, WebSockets, Java, C# |
| **AI / LLM** | LangGraph, LangChain, OpenAI APIs, RAG, embeddings, FAISS, PyTorch, multilingual MiniLM, Qwen |
| **AI coding agents** | Claude Code, Cursor, OpenAI Codex (VS Code), MCP tools, reusable skills, rules, hooks, and workflows |
| **Databases** | PostgreSQL, MySQL, MariaDB, Microsoft SQL Server; MongoDB (development projects) |
| **Integration & Search** | Stripe Checkout and webhooks, REST API integration, MySQL/MariaDB FULLTEXT search, FAISS vector retrieval, CSV/XLSX data exchange |
| **Cloud & DevOps** | AWS (EC2, S3, RDS, Lambda, Elastic Beanstalk), Docker, Jenkins (Jenkinsfiles, CI jobs, build troubleshooting), Git, CI/CD, cPanel |
| **Testing & Quality** | Playwright, Vitest, Jest, Django tests, pytest, accessibility / WCAG, API testing |
| **Collaboration** | Jira, Agile development, code reviews, cross-team reusable components |

## Selected work

### Professional Node.js Backend Work — United Supermarket

**Node.js · REST APIs · User Authentication · Product Management**

- Developed Node.js backend services for user authentication and product management.
- Designed REST API endpoints and implemented server-side business logic supporting these functions.

*This describes my earlier professional role at United Supermarket (2018–2019), separately from the more recent Next.js/Django applications described below. The original project source is not publicly available.*

### United Supermarket — Business Applications & AI Integration

**Next.js · Django REST Framework · Python · React Native · SQL · LangGraph · OpenAI APIs · RAG · FAISS**

Built multilingual business-facing web and administrative applications with workflow automation, an AI-powered customer chat assistant, and AI-assisted employee training.

- Developed customer-facing interfaces and Django-backed content and administrative workflows.
- Implemented operational reporting, PDF document generation, and CSV/XLSX exports.
- Built product search using MySQL/MariaDB FULLTEXT search, modular search providers, scheduled data synchronization, and filtering across Django REST APIs and the React/Next.js interface.
- Built scheduled training reminders and other business-process automation features.
- Built a **LangGraph-based RAG chat assistant** that ingests business knowledge from PDF, Markdown, and text documents, uses OpenAI embeddings and FAISS semantic retrieval, and generates document-grounded answers.
- Added **AI-assisted training-question generation** in English and Chinese using OpenAI APIs, including caching and regeneration when training content changes.
- Independently resolved cross-subdomain authentication and CSRF issues across Next.js and Django services.

**[Live website](https://adelaide.unitedsupermarketlondon.ca/)**

*Application source code is not publicly shared.*

### United Supermarket Adelaide — React Native Mobile App

**React Native · Expo · TypeScript · Django REST APIs · Firebase Cloud Messaging**

Developed a mobile application for United Supermarket Adelaide, connecting shoppers to store information and weekly promotions while integrating with the existing Django backend.

- Built weekly flyer browsing with image previews and zoom interactions, alongside store information and contact screens.
- Implemented mobile push notifications using Firebase Cloud Messaging and Expo, with in-app announcements and navigation to relevant content.
- Added application version checks and support for portrait and landscape layouts.
- Integrated the mobile experience with Django REST APIs used by the broader United Supermarket platform.

*Private repository; mobile application not publicly released.*

### QR Code Creator — Full-Stack Web Application

**Next.js · React · TypeScript · Python · Django REST Framework · Stripe**

A production-oriented QR code generator with customizable designs, logo overlays, downloadable PNG/SVG/PDF assets and ZIP bundles, responsive UI, API integration, and Stripe donation checkout.

- Designed frontend and backend capabilities for QR asset creation and delivery.
- Implemented form protection, API integrations, Stripe Checkout, and payment webhook handling.
- Worked on PostgreSQL integration and deployment workflows for the Django backend.

**[Live demo](https://qrcode.founderdesigngroup.ca/)** · **[Frontend source](https://github.com/huachenlihx/qr-code-creator-frontend)**

### Appointment Booking Platform — Full-Stack Web Application

**Next.js 16 · React 19 · TypeScript · Tailwind CSS · Python · Django REST Framework · PostgreSQL · MySQL / MariaDB · Docker · AWS · Vitest**

Designed, developed, and deployed a full-stack appointment scheduling platform with separate customer-facing and backend applications, secure session authentication, role-based permissions, and automated appointment notifications. The production application runs across two HTTPS subdomains under `founderdesign.com`.

### [appointment-booking-docker](https://github.com/huachenlihx/appointment-booking-docker)

A public Docker Compose distribution is available for developers to explore and run the application locally. Clone the repository, pull the prebuilt frontend and backend images from my [Docker Hub](https://hub.docker.com/u/huachenlihx), and follow the README quick-start instructions to launch the complete application stack, including PostgreSQL and Mailpit. No application source code, separate runtime installations, or local image builds are required.

**Frontend — `appointment_web` (private repository)**

- Built a responsive five-step booking flow covering contact information, service selection, date, time, and confirmation, with sign-in required before proceeding and validated contact details.
- Implemented customer account management, appointment history, cancellation and rescheduling workflows, and accessible help dialogs.
- Added TypeScript checks and Vitest tests; deployed a Next.js static export to cPanel.

**Backend — `appointment_api` (private repository)**

- Developed Django REST APIs for appointment availability, capacity-controlled bookings, staff assignments, cancellations, and rescheduling.
- Implemented Django session authentication, CSRF protection, role-based permissions, and customer/staff email notifications with calendar invitations.
- Built scheduled appointment reminders with independent customer/staff send tracking, selective retries after email failures, and concurrency protection for scheduled runs.
- Configured PostgreSQL and MySQL/MariaDB compatibility, database migrations, Docker-based development and deployment environments, and production deployment on cPanel.

**Cloud & Deployment**

- Containerized the application stack using Docker Compose with Django, PostgreSQL, Next.js, Nginx, and Mailpit.
- Worked with AWS S3 APIs for static frontend asset storage and website-hosting experiments, alongside Lambda API testing.
- Configured environment-specific deployment workflows, HTTPS, cross-origin authentication, and CSRF protection.

**[Live appointment website](https://appointment.founderdesign.com/)** · **[Live API](https://api-appointment.founderdesign.com/)**

*Both GitHub repositories (`appointment_web` and `appointment_api`) are private; source code is not publicly accessible.*

### Appointment Booking — JWT, MongoDB & Hybrid Administration

**Next.js · React · TypeScript · Python · Django REST Framework · JWT · MongoDB · Docker · Playwright**

Developed a complete full-stack appointment booking platform with JWT authentication, MongoDB persistence, and an integrated Django Admin and Next.js dashboard.

- Implemented JWT access and refresh tokens, token rotation, revocation, and role-based access controls.
- Integrated the Django MongoDB backend with ObjectId-compatible migrations and a Docker-based MongoDB replica set for transaction support.
- Built a same-origin hybrid administration interface with shared navigation, branding, and light/dark theme controls using the published [react-admin-branding-fdg](https://www.npmjs.com/package/react-admin-branding-fdg) package.
- Developed a 25-case Playwright test suite covering public APIs, authentication, customer workflows, administration, and booking/calendar synchronization.

*Completed development project; source code is private.*

### Current project — In progress

- **[Appointment Booking — Android App](https://github.com/huachenlihx/appointment-mobile):** React Native, Expo, TypeScript and Django REST API integration.

### AI Engineering — RAG, Agents & Multilingual Document Q&A

**LangGraph · LangChain · OpenAI APIs · FAISS · PyTorch · MiniLM · Qwen**

I design and develop practical AI capabilities that connect language models to application workflows and source documents, including:

- **Production-integrated RAG (United Supermarket):** Personally designed and implemented a RAG pipeline using document loading and chunking, OpenAI embeddings, FAISS semantic retrieval, and LangGraph orchestration, integrated with a Django REST Framework-powered AI chat assistant. Used GPT-4o mini for document-grounded responses and fallback behavior when relevant information is unavailable.
- **AI-assisted employee training (United Supermarket):** Integrated OpenAI-powered English/Chinese question suggestions into training workflows. This is *document-grounded content generation*, distinct from the FAISS-backed chat retrieval pipeline.
- **Local multilingual document Q&A (exploratory project):** Worked with multilingual MiniLM embeddings, PyTorch-based similarity retrieval, LangGraph, and a local Qwen model to explore private, document-based question answering. Evaluated grounding limitations when a model's answer did not reliably follow retrieved context.

*The United Supermarket implementation is part of the business application above; private application code and business content are not publicly shared.*

## AI Coding Agents & Developer Workflows

**Claude Code · Cursor · OpenAI Codex (VS Code) · Bash · PowerShell · Python · Git/Jira**

Alongside building AI-enabled applications, I use AI coding agents in day-to-day engineering and have developed and customized supporting development workflows:

- Configured OpenAI Codex in Visual Studio Code and worked with Claude Code and Cursor for development, debugging, and code review.
- Developed and customized Cursor skills and rules for React code review, performance optimization, and persistent planning across multi-step tasks.
- Worked with Bash/PowerShell hooks and Python scripts supporting agent workflows, browser automation, and Git/Jira branch synchronization.
- Configured reusable agent skills and Model Context Protocol (MCP) tools for browser inspection, persistent planning, database exploration, and development verification.
- Use automated tests, code review, and CI validation to assess generated code rather than treating AI output as automatically correct.

*Some tools and supporting workflow components are third-party; the description above refers to my own configuration, development, and customization work.*

## Open-source Python packages

I develop and publish reusable Python and Django packages on PyPI, with source code and documentation on GitHub.

| Package | PyPI | GitHub | Keywords | Purpose |
| --- | --- | --- | --- | --- |
| **django-admin-management-fdg** | [PyPI](https://pypi.org/project/django-admin-management-fdg/) | [Repository](https://github.com/huachenlihx/django-admin-management-fdg) | Python, Django Admin, REST, RBAC, audit logging | Adds custom model- and object-level management buttons, pages, protected endpoints, grouped navigation and dashboard components. |
| **django-admin-branding-fdg** | [PyPI](https://pypi.org/project/django-admin-branding-fdg/) | [Repository](https://github.com/huachenlihx/django-admin-branding-fdg) | Python, Django Admin, branding, static assets | Customizes the admin header, browser title, login logo, favicon and optional footer through configuration. |
| **django-notfound-page-fdg** | [PyPI](https://pypi.org/project/django-notfound-page-fdg/) | [Repository](https://github.com/huachenlihx/django-notfound-page-fdg) | Python, Django, HTTP 404, JSON APIs, templates | Provides configurable 404 pages with optional JSON responses for API requests. |
| **django-accounts-framework-fdg** | [PyPI](https://pypi.org/project/django-accounts-framework-fdg/) | [Repository](https://github.com/huachenlihx/django-accounts-framework-fdg) | Python, Django, DRF, authentication, RBAC, UUID | Provides reusable account registration, activation, password resets, user administration and role management for new Django projects. |
| **custom-timezone-fdg** | [PyPI](https://pypi.org/project/custom-timezone-fdg/) | [Repository](https://github.com/huachenlihx/custom_timezone_fdg) | Python, ZoneInfo, IANA time zones, DST, Django | Provides configurable business time zones, aware datetime conversion, parsing and formatting, with DST edge-case handling and optional Django integration. |

**[View my PyPI profile](https://pypi.org/user/huachenlihx/)**

## Open-source React / TypeScript packages

I publish reusable frontend components and data-processing utilities on npm for React and Next.js development.

### [npm-package-integration-demo](https://github.com/huachenlihx/npm-package-integration-demo)

An interactive Next.js 16, React 19, and TypeScript demo showcasing three of my published npm packages: **pdfjs-embed-viewer**, **form_recaptcha**, and **pagination-dropdown-select**. Developers can explore the integration examples and test the components locally using either the GitHub source code or the prebuilt Docker image.

**[GitHub repository](https://github.com/huachenlihx/npm-package-integration-demo)** · **[Docker Hub image](https://hub.docker.com/r/huachenlihx/npm_package_integration_demo)**

### Selected packages

| Package | npm | GitHub | Keywords | Purpose |
| --- | --- | --- | --- | --- |
| **react-admin-branding-fdg** | [npm](https://www.npmjs.com/package/react-admin-branding-fdg) | [Repository](https://github.com/huachenlihx/react-admin-branding-fdg) | React, Next.js, TypeScript, Django Admin, CSS themes | Provides a reusable admin layout with shared branding, navigation, user actions, footer and light/dark/auto themes across React and Django administration applications. |
| **pdfjs-embed-viewer** | [npm](https://www.npmjs.com/package/pdfjs-embed-viewer) | [Repository](https://github.com/huachenlihx/pdfjs-embed-viewer) | React, Next.js, TypeScript, PDF.js | Embeds and renders PDF documents in React and Next.js applications. |
| **form_recaptcha** | [npm](https://www.npmjs.com/package/form_recaptcha) | [Repository](https://github.com/huachenlihx/form_recaptcha) | React, Next.js, TypeScript, CAPTCHA, forms | Provides a reusable CAPTCHA component with controlled state for web forms. |
| **pagination-dropdown-select** | [npm](https://www.npmjs.com/package/pagination-dropdown-select) | [Repository](https://github.com/huachenlihx/pagination-dropdown-select) | React, Next.js, TypeScript, pagination, accessibility | Provides page navigation and page-size selection with keyboard accessibility. |
| **complex-column-csv-exporter** | [npm](https://www.npmjs.com/package/complex-column-csv-exporter) | [Repository](https://github.com/huachenlihx/complex-column-csv-exporter) | CSV, data export, complex data structures | Exports complex data structures to CSV. |
| **json-column-csv-blob** | [npm](https://www.npmjs.com/package/json-column-csv-blob) | [Repository](https://github.com/huachenlihx/json-column-csv-blob) | JSON, CSV, Blob, data conversion | Provides CSV and Blob utilities for JSON-based data. |
| **display-buffered-pdf** | [npm](https://www.npmjs.com/package/display-buffered-pdf) | [Repository](https://github.com/huachenlihx/display-buffered-pdf) | React, Next.js, TypeScript, PDF, accessibility | Displays buffered PDF data with page navigation and download support. |

**[View my npm profile](https://www.npmjs.com/~huachenlihx)**

## Engineering approach

I care about **maintainability, reusable architecture, accessible interfaces, reliable APIs, and production-ready delivery**. I enjoy taking ownership of features end to end—from problem analysis and implementation through debugging, testing, and deployment. I approach integrations with attention to authentication, data consistency, error handling, concurrency, and clear API contracts, and value communicating technical trade-offs during cross-team delivery. My AI interests build on that foundation: integrating LLMs into software systems with practical use cases and clear operational boundaries.

## Connect

- **Email:** `huachenlihx@gmail.com`
- **GitHub:** [github.com/huachenlihx](https://github.com/huachenlihx)
- **PyPI:** [pypi.org/user/huachenlihx](https://pypi.org/user/huachenlihx/)
- **npm:** [npmjs.com/~huachenlihx](https://www.npmjs.com/~huachenlihx)
- **Docker Hub:** [hub.docker.com/u/huachenlihx](https://hub.docker.com/u/huachenlihx)
- **Live business application:** [United Supermarket Adelaide](https://adelaide.unitedsupermarketlondon.ca/)
- **Appointment Booking:** [Live website](https://appointment.founderdesign.com/)
- **Demo:** [QR Code Creator](https://qrcode.founderdesigngroup.ca/)

I’m interested in opportunities where I can contribute to **senior and staff-level full-stack engineering, frontend platforms, backend services, business-system integrations, search, or AI-enabled products**.
