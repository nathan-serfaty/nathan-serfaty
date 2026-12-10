# Nathan Serfaty

**Software Engineering · Artificial Intelligence · Entrepreneurship**

MSc in Data Science for Business at École Polytechnique × HEC Paris.

Co-founder of [**NSJ Agency**](https://nsjagency.com/), a tech & design studio based in Paris.

I design, build, and ship software products, from the initial idea to production. My work spans full-stack engineering, AI systems, SaaS platforms, financial modeling, and autonomous growth infrastructure.

I am particularly interested in the intersection of engineering, artificial intelligence, and business: building technology that solves real problems, operates reliably, and creates measurable value.

Most of my professional work is hosted in private repositories due to client confidentiality and contractual obligations. My public repositories primarily contain academic and experimental projects. This portfolio provides an overview of the products, systems, and architectures I have worked on.

---

## Engineering at a Glance

| Metric | Overview |
|---|---:|
| Commits attributed to my Git identities across private repositories | 1,670+ |
| Private repositories contributed to | 21 |
| Destokr pull requests | 204 |
| Destokr test files | 258 |
| Destokr database migrations | 43 |
| NSJ Growth Engine agents | 8 |
| Destokr automated SEO workflows | 14 |

Commit counts include automated workflow contributions.

---

## Explore My Work

| Project | Description |
|---|---|
| [**Destokr**](https://destokr.com/) | B2B marketplace for surplus inventory and wholesale clearance |
| [**NSJ Agency**](https://nsjagency.com/) | Tech & design studio building custom software and digital products |
| [**DataAnalyse**](https://dataanalyse.fr/) | AI-powered data analysis and business intelligence |
| [**E-Smiles**](https://esmiles.ai/) | AI-powered orthodontic diagnostic assistance — team contribution |
| [**Personal Portfolio**](https://portfolio-nathan-ten.vercel.app/) | An overview of my work and engineering background |

---

## Flagship Projects

### [Destokr](https://destokr.com/)

**B2B Marketplace · Full-Stack Engineering · AI Agents · Growth Automation**

Destokr is my flagship product: a B2B marketplace designed to help wholesalers and professional buyers trade surplus inventory.

I work across the entire product lifecycle, from software architecture and business logic to security, payments, deployment, search engine optimization, and customer acquisition.

#### Platform Architecture

- FastAPI backend deployed on Render
- React Router 7 frontend with server-side rendering, deployed on Vercel
- PostgreSQL, authentication, and object storage through Supabase
- Stripe payment infrastructure
- Docker and automated CI/CD pipelines
- Mobile-first, bilingual French and English interface

#### Marketplace Infrastructure

The platform includes:

- Buyer and wholesaler onboarding
- Product listings and inventory management
- Order processing and payment workflows
- Invoice generation
- Shipping and delivery tracking
- Dispute management
- Internal messaging and reviews
- Customer support
- Marketplace administration

The main repository contains:

- 18 backend routing modules
- 72 backend services
- 1,300+ files
- 258 test files
- 43 SQL migrations
- 204 pull requests

#### Security and Reliability

- Database-level access controls
- Row-level security across database tables
- Backend-only database access for marketplace operations
- Server-side calculation of transaction amounts and order statuses
- Input validation and abuse-prevention mechanisms
- Security audits and remediation
- Protected production branch
- Four automated CI jobs running on pull requests
- End-to-end testing with Playwright
- Mobile PageSpeed optimization targeting scores of 90+

#### Autonomous SEO & GEO Engine

I developed an automated content and search visibility infrastructure designed to improve discovery across traditional search engines and generative AI platforms.

The system includes:

- 14 GitHub Actions workflows
- 11 specialized skills
- Automated data collection and content strategy
- AI-powered article generation
- Content scoring and quality control
- Automated publishing and content retirement
- Operational safeguards and emergency controls
- Telegram-based monitoring and orchestration
- 44 published articles

The engine has a dedicated sandbox environment for experimentation and testing before changes are introduced into production.

#### AI Growth Engine

An AI-powered growth infrastructure designed to coordinate customer acquisition and activation missions.

The system can:

- Identify and research companies using public data sources
- Analyze buyer and wholesaler journeys
- Generate acquisition and activation strategies
- Propose operational and technical actions
- Open pull requests
- Schedule recurring growth missions
- Monitor execution and spending
- Request human approval through Telegram before executing external actions

The architecture integrates mission-level budgets, daily quotas, human-in-the-loop validation, and emergency shutdown mechanisms.

---

### [NSJ Agency](https://nsjagency.com/)

**Co-founder · Software Engineering · AI · Product Development**

NSJ Agency is a tech & design studio I co-founded with Jérémy Manset, who leads art direction, branding, and UI/UX.

I lead software development, AI engineering, technical architecture, and product development.

We help entrepreneurs and businesses turn ideas into functional digital products.

#### What We Build

- Minimum viable products (MVPs)
- SaaS platforms
- Custom business software
- Web applications
- AI-powered products
- Internal tools and process automation
- Marketplaces
- Websites and digital experiences

Our approach combines product strategy, design, software engineering, and deployment.

#### Agency Infrastructure

The agency's own infrastructure includes:

- Website deployment on Vercel
- Supabase-backed event tracking
- Calendly booking integration
- Google Ads and Google Tag Manager
- Google Analytics 4 and Consent Mode v2
- Conversion tracking based on completed appointment bookings
- Stripe integration

#### NSJ Growth Engine

I designed a multi-agent AI infrastructure to orchestrate and automate the agency's acquisition and growth operations.

The system consists of eight specialized agents:

| Agent | Responsibilities |
|---|---|
| Chief Growth Officer | Strategy, prioritization, and orchestration |
| SEO Agent | Organic search strategy and optimization |
| Google Ads Agent | Paid acquisition and campaign analysis |
| Content Agent | Content strategy and generation |
| Outbound Agent | Lead research and prospecting |
| Closing Assistant | Sales support and opportunity management |
| Developer Agent | Technical implementation and improvements |
| Analytics Agent | Performance monitoring and reporting |

The agents operate through a centralized command center integrating:

- Supabase-backed mission queues
- Telegram-based operational control
- Automated webhooks and scheduled routines
- Centralized reporting
- Linear-based approval workflows
- Instantly for outbound campaigns
- Search Atlas for SEO and paid acquisition
- Four levels of operational autonomy
- Budget management and spending limits
- Human-in-the-loop approval mechanisms

The objective is to build a growth infrastructure capable of reasoning about business objectives, proposing actions, coordinating specialized agents, and executing approved strategies.

---

### [DataAnalyse](https://dataanalyse.fr/)

**Artificial Intelligence · Data Science · RAG · Analytics**

An AI-powered data analysis platform designed to make advanced analytics accessible through natural language.

Users can upload datasets, explore their data, generate visualizations, and ask questions without writing code.

#### Core Features

- CSV and Excel ingestion
- Real-time import progress
- Automated data profiling
- Statistical analysis
- Correlation analysis
- Outlier detection
- Clustering
- Automatically generated charts
- LLM-powered analytical summaries
- Natural language question answering over datasets
- Source-row retrieval and traceability
- PDF and Markdown report generation

#### Technical Architecture

- FastAPI backend
- Next.js App Router frontend
- FAISS and pgvector for retrieval-augmented generation
- Google Cloud Storage
- Google Cloud Tasks
- Asynchronous background workers
- API key authentication
- Docker
- Bilingual French and English interface

The platform combines traditional statistical analysis with large language models and retrieval systems.

---

## Client Engineering Projects

A selection of SaaS products, platforms, and technical solutions developed through client engagements.

Some projects are private, in development, or accessible only through restricted environments. Client identities are omitted where appropriate.

### Financial Forecasting for Entrepreneurs

**Financial Engineering · SaaS · Accounting Logic**

A financial planning platform designed to help entrepreneurs build financial forecasts and prepare financing applications for banks, Bpifrance, and investors.

- Financial modeling engine
- Automated financing application generation
- AI-powered financial assistant
- PDF report generation
- Version-controlled financial forecasts
- PostgreSQL with row-level security
- Dedicated application-level database roles
- Stripe integration
- OpenAI and Anthropic integration
- 184 automated tests, including accounting invariants
- Browser-based testing of critical user journeys

The system is designed to combine deterministic financial calculations with AI-powered assistance.

---

### Financial Forecasting for the Restaurant Industry

**Financial Modeling · Deterministic Engine · Full-Stack SaaS**

A specialized financial forecasting platform for restaurant owners and hospitality entrepreneurs.

- Support for six restaurant business formats
- Structured onboarding through 12 questions
- Deterministic financial forecasting over 36 months
- Scenario analysis
- Financial consistency checks
- Integrated AI assistant
- Reconciliation against the client's reference Excel financial model
- Decimal-precision financial calculations using decimal.js

**Architecture**

- Next.js 16
- NestJS API
- TypeScript
- Tailwind CSS 4
- Supabase and PostgreSQL
- Row-level security
- Stripe and Resend integration groundwork

**Testing**

- 40 financial engine tests
- 16 shared library tests
- 22 API tests
- Playwright end-to-end testing

The platform is currently accessible through a restricted environment.

---

### AI-Powered Mental Health Navigation Platform

**HealthTech · AI Systems · Secure Architecture**

A mental health navigation platform designed to guide users toward appropriate resources and professionals without providing medical diagnoses.

The architecture includes three specialized AI services focused on:

- Initial user interaction
- Mental health navigation
- Psychoeducation

**Technical Architecture**

- Monorepo architecture
- Next.js 16
- NestJS 11
- PostgreSQL 17
- pgvector
- Drizzle ORM
- Shared Zod validation contracts
- AWS Bedrock
- AWS Chime for video conferencing
- Amazon S3 for file storage
- Clerk authentication
- Professional registration verification through RPPS

The project includes 41 test files, 26 database migrations, and 13 draft compliance documents.

Its guiding principle is to assist and orient users, never to diagnose them.

---

### Visa Application Analysis Platform

**Document Workflows · Secure SaaS · AI-Assisted Analysis**

A digital platform designed to support users throughout different stages of the visa application process.

Three core workflows:

- **Check:** Review an application before submission
- **Review:** Analyze an application following a refusal
- **Ask:** Address specific visa-related questions

**Technical Architecture**

- Next.js 16
- Supabase
- 25 PostgreSQL tables
- Eight database migrations
- Row-level security
- Role-based access control
- Email-based authentication
- TOTP multi-factor authentication for internal staff
- Private document storage
- Signed URLs
- Demonstration environment

The architecture prioritizes document confidentiality, access control, and separation between customer and internal operational environments.

---

### Recruitment and Candidate Matching Platform

**HRTech · Matching Algorithms · Responsible Software Design**

A recruitment platform connecting small and medium-sized businesses with candidates through professional alignment and workplace values.

Features include:

- Dedicated recruiter and candidate workspaces
- Transparent, deterministic matching indicators
- Values, skills, and remote-work preference matching
- Private resume storage
- PDF file validation
- Account deletion workflows
- Accessibility testing
- GDPR-oriented data handling

The matching algorithm is based on explicit, explainable criteria rather than opaque automated ranking.

Candidate applications are not automatically ranked by their matching scores, and the scoring feature can be disabled.

**Stack**

Next.js 16, Supabase, Zod, Vitest, Playwright, axe-core.

---

### Hotel Customer Conversation Analytics

**LLMs · RAG · Business Intelligence**

An AI-powered analytics solution designed to transform historical customer conversations into actionable insights for hotel management teams.

The system uses retrieval-augmented generation to analyze customer interactions and generate structured executive reports.

Analytical modules cover:

- Operational performance
- Hidden trends
- Sentiment analysis
- Customer interaction categories
- Root cause analysis
- Management recommendations
- 30-, 60-, and 90-day action plans
- Operational playbooks

**Stack**

Python, FastAPI, FAISS, LLMs, RAG, PDF generation.

---

### Bilingual Editorial Platform

**Web Engineering · Content Management · Digital Publishing**

A bilingual editorial website built for a literary project and its publishing activities.

- French and English content management
- Custom editorial back office
- Forms and data collection
- SEO configuration
- Redirect management
- Content import and export
- Editorial journal
- RSS feeds

**Stack**

Next.js 16, Payload CMS, Neon, PostgreSQL, Vercel Blob, shadcn/ui.

The project has a deployed preview environment.

---

### Additional Engineering Projects

#### Outbound Acquisition Infrastructure

A prospecting and sales automation pipeline integrating:

- Lead collection and enrichment
- LinkedIn prospecting
- Email campaigns
- CRM infrastructure
- Content publishing tools

#### Automated Contract Generation

A Python-based document generation prototype that automatically produces Word contracts from structured business data using a simulated Monday.com database.

Built with Python and docxtpl.

#### Energy Efficiency Eligibility Tool

A web application designed to assess eligibility for financial incentives related to heat pump installation.

Built with Next.js and Supabase. Currently under development.

---

## Collaborative Engineering Contributions

Alongside my own products and agency engagements, I have contributed to software projects within multidisciplinary engineering teams.

### [E-Smiles](https://esmiles.ai/)

**HealthTech · Orthodontics · AI-Powered Diagnostic Assistance**

A platform helping dental professionals leverage artificial intelligence in orthodontic assessments.

My contributions included:

- English localization
- User interface improvements
- Improvements to the automated photo sorting workflow
- Photo counter functionality

**Project Stack**

React, Material UI, Auth0, AWS Cognito, Stripe.

---

### Fintech & Wealth Management Platform

**Financial Data Engineering · Banking Integrations · Software Reliability**

Contributed to a wealth management platform within an engineering team of five or more developers.

My work included:

- Bank account and financial transaction aggregation
- Foreign exchange transaction aggregation
- Banking data integration
- Corrections to financial data processing
- Vault processing bug fixes
- OTC transaction corrections
- Playwright end-to-end testing

The platform's repository contains more than 2,000 commits and 255 pull requests, with contributions from multiple engineers.

---

### AI Voice Agent for E-commerce

**Conversational AI · Telephony · Security · Performance**

Contributed to an AI-powered telephone voice agent designed for e-commerce applications.

My work included:

- International Revenue Share Fraud (IRSF) prevention
- Geographic call restrictions
- Rate limiting
- Call duration safeguards
- HTTP/2 infrastructure fixes
- Demonstration interfaces
- Frontend performance optimization
- Lazy loading of 3D assets
- Lighthouse performance scores above 90

**Project Stack**

Python, Astro, Docker, Nginx, Retell AI, Twilio.

---

### Mistral AI Hackathon

**Large Language Models · Fine-Tuning · Code Generation**

Worked on fine-tuning a Mistral language model to generate web scraping code.

The project leveraged technical content from developer communities, including Stack Overflow and DEV Community, to specialize the model in scraping-related code generation.

---

## Academic & Experimental Projects

My public repositories include projects exploring:

- Machine learning
- Deep learning
- Voice assistance for visually impaired users
- AI-powered recommendation systems
- Financial investment decision tools
- WebSocket communication
- Medical assistant applications
- Chess analysis
- Statistical modeling
- Kaggle experiments

These repositories complement my professional work with academic experimentation and exploration of new technical approaches.

---

## Technical Expertise

### Software Engineering

- Full-stack application development
- REST API design
- Monorepo architecture
- Server-side rendering
- Asynchronous processing
- Database design and migrations
- Multi-tenant application architecture
- Financial computation engines
- Third-party integrations
- Software testing and quality assurance

### Artificial Intelligence & Data Science

- Large language models
- Retrieval-augmented generation (RAG)
- Multi-agent systems
- Agent orchestration
- Human-in-the-loop architectures
- Fine-tuning
- Vector databases and semantic search
- Statistical analysis
- Automated data profiling
- AI-powered decision-support systems

### Infrastructure & Security

- Cloud deployment
- CI/CD pipelines
- Docker containerization
- Row-level security
- Role-based access control
- Multi-factor authentication
- Secure document storage
- Automated testing
- Security audit remediation
- Operational monitoring
- Budget controls and emergency shutdown mechanisms

### Product & Business

- Product architecture
- MVP development
- SaaS business models
- Marketplace infrastructure
- Payment integration
- Growth engineering
- Customer acquisition automation
- SEO and GEO
- Conversion tracking
- Business process automation

---

## Technology Stack

| Domain | Technologies |
|---|---|
| Languages | TypeScript, JavaScript, Python, SQL |
| Frontend | React, Next.js, React Router 7, Tailwind CSS, Astro, shadcn/ui |
| Backend | FastAPI, NestJS, Node.js |
| Databases | PostgreSQL, Supabase, Neon |
| ORM & Validation | Drizzle, Prisma, Zod |
| AI & LLMs | OpenAI, Anthropic, Mistral AI, AWS Bedrock |
| Retrieval & Search | FAISS, pgvector, RAG |
| Cloud & Infrastructure | AWS, Google Cloud, Vercel, Render, Docker, Nginx |
| Authentication | Supabase Auth, Clerk, Auth0, AWS Cognito |
| Testing | Playwright, Vitest, axe-core |
| DevOps | GitHub Actions, CI/CD, SQL migrations |
| Payments | Stripe |
| Automation & Growth | Telegram, Linear, Instantly, Search Atlas, Google Ads |
| Analytics | Google Analytics 4, Google Tag Manager |
| Content Management | Payload CMS |
| Communication | Twilio, Retell AI, Resend, AWS Chime |
| Financial Engineering | decimal.js, deterministic financial modeling |

---

## How I Build

I approach software development as an end-to-end discipline rather than a collection of isolated technical tasks.

My engineering philosophy is based on five principles:

**Build around real problems.**  
Technology should address an identifiable user or business need.

**Design for production.**  
Security, testing, data integrity, reliability, and maintainability are part of the product, not afterthoughts.

**Use AI where it creates value.**  
Combine deterministic systems with intelligent components when appropriate, rather than relying on language models for everything.

**Keep automation accountable.**  
Autonomous systems should operate within explicit budgets, permissions, safeguards, and human approval mechanisms.

**Think beyond deployment.**  
A successful product needs more than functional code. It requires distribution, acquisition, analytics, and continuous improvement.

---

## Let's Build Something

I am always interested in ambitious engineering projects, challenging technical problems, and opportunities to build meaningful products at the intersection of AI, software, and business.

Whether you have a project in mind, want to explore a technical architecture, see a product demonstration, or discuss a collaboration, feel free to reach out.

- **Email:** [contact@nsjagency.com](mailto:contact@nsjagency.com)
- **LinkedIn:** [Nathan Serfaty](https://www.linkedin.com/in/nathan-serfaty-11a620292)
- **Agency:** [nsjagency.com](https://nsjagency.com/)
- **Portfolio:** [Personal Website](https://portfolio-nathan-ten.vercel.app/)
