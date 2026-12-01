<h1 align="center">Hey, I'm Sahil</h1>
<p align="center"><strong>Backend Engineer · SaaS Developer · AI &amp; LLM Integrations</strong></p>
<p align="center">Building systems that work beyond localhost.</p>
<p align="center">
  <img src="assets/banners/profile-header.svg" width="600" alt="Backends, multi-tenant SaaS, and LLM integrations">
</p>
<p align="center">
  <a href="https://sahil-who-develops.vercel.app/"><strong>Portfolio</strong></a> ·
  <a href="https://www.linkedin.com/in/sahil02824/"><strong>LinkedIn</strong></a> ·
  <a href="https://github.com/sahil-develop"><strong>GitHub</strong></a> ·
  <a href="https://www.snapshelf.in/"><strong>SnapShelf</strong></a>
</p>
<p align="center">
  <strong>Open to work · Nearly 4 years of professional experience · Available immediately</strong><br>
  Based in India · Open to remote work and relocation
</p>
<p align="center">
  <a href="#snapshelf">Flagship project</a> ·
  <a href="#selected-projects">Projects</a> ·
  <a href="#engineering-impact">Impact</a> ·
  <a href="#technology-stack">Stack</a> ·
  <a href="#github-activity">Activity</a>
</p>

I build scalable backend systems with Node.js, NestJS, and TypeScript. My work spans REST APIs, event-driven microservices, multi-tenant SaaS, and LLM integrations that retrieve documents or call application tools.

## SnapShelf

**From shelf to store. Start selling in minutes.**

SnapShelf is an independently developed, WhatsApp-first, multi-tenant e-commerce SaaS platform. It gives small businesses and creators their own storefront, with tools to manage products and inventory, track orders, and sell through WhatsApp. It’s live and under active development.

<a href="https://www.snapshelf.in/"><img src="assets/banners/snapshelf-showcase.webp" width="100%" alt="SnapShelf’s live landing page in a desktop browser alongside the Wick &amp; Whisper demo storefront on mobile"></a>

[**Visit live website ↗**](https://www.snapshelf.in/) · [**Explore demo storefront ↗**](https://www.snapshelf.in/s/wick-and-whisper)

**Stack** · Next.js, NestJS, TypeScript, MongoDB Atlas, Vercel

<details>
<summary><strong>Engineering details</strong></summary>

- **Multi-tenant storefronts.** Each store resolves to its own catalog through a shareable storefront route or a store-specific subdomain.
- **Catalog and inventory.** Product variants, stock tracking, low-stock indicators, and per-order limits support day-to-day seller workflows.
- **Ordering and customer accounts.** The storefront combines customer sign-in, cart-based order requests, and prefilled WhatsApp messages. Sellers manage orders in one place.
- **Subscription features.** Plans gate features such as advanced seller analytics, customer management, and custom storefront subdomains.
- **Store discovery.** Public storefronts render product content and store-specific page titles server-side. The link-in-bio builder can surface a seller’s links, social profiles, and catalog on one page.

</details>

<details>
<summary><strong>Screenshot gallery</strong></summary>

**Live landing page**

<a href="https://www.snapshelf.in/"><img src="assets/projects/snapshelf/landing-desktop.webp" width="100%" alt="SnapShelf landing page on desktop"></a>

**Wick &amp; Whisper public demo**

<a href="https://www.snapshelf.in/s/wick-and-whisper"><img src="assets/projects/snapshelf/storefront-desktop.webp" width="100%" alt="Wick &amp; Whisper demo storefront on desktop"></a>

**Product details**

<a href="https://www.snapshelf.in/s/wick-and-whisper/brass-candle-stand-hxq1ou"><img src="assets/projects/snapshelf/product.webp" width="100%" alt="Brass Candle Stand product page with pricing, stock, quantity controls and ordering options"></a>

**Mobile landing page and storefront**

<a href="https://www.snapshelf.in/"><img src="assets/projects/snapshelf/landing-mobile.webp" width="43%" alt="SnapShelf landing page on mobile"></a>
<a href="https://www.snapshelf.in/s/wick-and-whisper"><img src="assets/projects/snapshelf/storefront-mobile.webp" width="43%" alt="Wick &amp; Whisper demo storefront on mobile"></a>

</details>

## Selected projects

### AI Order Chat System

A multi-tenant customer support backend that routes natural-language requests to order lookup and cancellation, inventory search, or policy retrieval. It keeps conversation history per session and uses store-scoped retrieval to ground answers in the right policies.

**Stack** · Python, Flask, Flask-RESTX, Groq, ChromaDB<br>
[**Source repository ↗**](https://github.com/sahil-develop/ai-order-chat-system)

### ADR Automation Platform

A multi-tenant dispute-resolution platform supporting arbitration, mediation, and related services. It brings case intake, scheduling, role-based access, and billing into one workflow, with Zoom for hearings, QuickBooks for invoicing, and asynchronous processing for background work.

**Stack** · NestJS, TypeScript, PostgreSQL, Redis, BullMQ<br>
[**Public booking portal ↗**](https://adr-booking-fe.vercel.app/)

<details>
<summary>Public booking portal screenshot</summary>

<a href="https://adr-booking-fe.vercel.app/"><img src="assets/projects/adr-platform/public-home.webp" width="760" alt="Public ADR Booking landing page describing scheduling, case management, and invoices"></a>

</details>

### HR Policy RAG System

A document Q&A backend for organizational policies. It extracts and chunks PDFs, uses semantic search to retrieve relevant passages, and passes those passages to an LLM to answer the question.

**Conceptual workflow**<br>
Question → Semantic search → Relevant policy passages → LLM → Answer

**Stack** · Python, FastAPI, MongoDB, ChromaDB, Sentence Transformers, Groq / DeepSeek<br>
[**Source repository ↗**](https://github.com/sahil-develop/hr-policy-rag-system)

### ThAImis

I contributed backend APIs, WebSocket-based real-time communication, and role-based access to an AI-assisted employment and labour law platform. I also worked on API performance through query optimization.

**Stack** · NestJS, TypeScript, MongoDB, Redis, WebSockets<br>
[**Public product site ↗**](https://thaimis.com/)

<details>
<summary>Public product site screenshot</summary>

<a href="https://thaimis.com/"><img src="assets/projects/thaimis-ai/public-home.webp" width="760" alt="ThAImis public landing page introducing its employment and labour law research tool"></a>

</details>

<details>
<summary><strong>More projects</strong></summary>

- **[Large File Processing System](https://github.com/sahil-develop/RadicalMinds-large-file)** — Streaming and resumable uploads, S3 multipart upload, and background CSV processing with Redis and BullMQ.
- **Budget Forecasting Platform** — Budget planning and forecasting.
- **Multi-tenant Inventory Service** — Inventory management across tenants.
- **ShopXD** — Cross-store product discovery and gift-card-powered purchases.
- **GiftXD** — A service for exchanging unused gift cards for Bitcoin.

</details>

## Engineering impact

| Scale | Context |
| --- | --- |
| **Nearly 4 years** | Professional software development |
| **15+ projects** | Work across SaaS, legal tech, commerce, healthcare, and applied AI |
| **27,000+ users** | Production reach of ThAImis, where I contributed to the backend |
| **25+ services** | Workflows supported by the ADR platform |

## Technology stack

- **Core backend** · **Node.js, NestJS, TypeScript**, Express.js, JavaScript, REST APIs, GraphQL, WebSockets
- **Databases and messaging** · **PostgreSQL, MongoDB, Redis**, MySQL, RabbitMQ, BullMQ
- **Cloud and DevOps** · **AWS, Docker**, GitHub Actions, Linux, Vercel, CI/CD
- **AI and LLM integrations** · OpenAI, Groq, LangChain, ChromaDB, RAG, vector databases, tool calling
- **Additional technologies** · Python, FastAPI, Django, Flask, Next.js, React

<details>
<summary><strong>Currently learning</strong></summary>

Advanced system design, Kubernetes, Terraform, Model Context Protocol (MCP), advanced AI agents, Go, and Java with Spring Boot.

</details>

## GitHub activity

[GitHub contribution activity ↗](https://github.com/sahil-develop) · [All public repositories ↗](https://github.com/sahil-develop?tab=repositories)

- [AI Job Application Tracker](https://github.com/sahil-develop/ai-job-application-tracker) — NestJS, PostgreSQL, and BullMQ backend that classifies Gmail updates with LLMs and maintains a job status timeline.
- [AI Order Chat System](https://github.com/sahil-develop/ai-order-chat-system) — Flask API for multi-tenant, tool-calling customer support.
- [HR Policy RAG System](https://github.com/sahil-develop/hr-policy-rag-system) — FastAPI document ingestion and semantic search.
