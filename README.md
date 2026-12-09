# Welth — AI-Powered Personal Finance Management Platform

Production-ready, full-stack AI personal finance SaaS platform that combines multi-account ledger tracking, Gemini-powered receipt OCR, event-driven budget alerts, and automated monthly financial insights — containerized with Docker and deployed on AWS ECS behind Nginx with a zero-touch GitHub Actions CI/CD pipeline.

---
## 📂 Project Structure

```text
welth-ai-finance/
├── .github/workflows/       # GitHub Actions CI/CD pipeline (build, push, ECS deploy)
├── actions/                 # Next.js Server Actions (accounts, budgets, transactions, receipt OCR)
├── app/                     # App Router pages, Clerk auth routes, and /api/inngest webhook
├── components/              # Reusable UI components (ShadCN, Recharts analytics, drawers)
├── lib/                     # Prisma client singleton, Arcjet rate-limiter, Inngest client & jobs
├── prisma/                  # PostgreSQL schema & migrations
├── Dockerfile               # Multi-stage production container build
└── package.json
```

## 🚀 Live Demo

* **Live Application (AWS ECS + Nginx + HTTPS):**
  [https://welth-app.duckdns.org](https://welth-app.duckdns.org)
* **GitHub Repository:**
  [https://github.com/saumil-777/welth-ai-finance](https://github.com/saumil-777/welth-ai-finance)

> **Deployment Note:** The application runs in a multi-stage Docker container orchestrated by **Amazon ECS (EC2 launch type)**, fronted by an **Nginx** reverse proxy with **Let's Encrypt SSL/TLS** via Certbot and **DuckDNS** dynamic DNS. Runtime secrets are injected securely via ECS Task Definitions, and every push to `main` triggers an automated ~4-minute zero-touch rollout via GitHub Actions.

---
> **Quick Recruiter Access:** You can sign in instantly with Google OAuth, or use the pre-populated demo account (`demo.welth@example.com` / `Demo@1234`) to inspect existing multi-account analytics, budgets, and receipt entries without setting up data from scratch.
---
## 📌 Overview

**Welth** is a full-stack financial management platform built to streamline expense logging and proactive budgeting. Users can manage multiple bank and wallet accounts, track income and expenses with atomic ledger integrity, scan physical or digital receipts using **Google Gemini AI**, and receive automated threshold alerts and monthly financial coaching reports via background workflows.

What separates this from a standard CRUD expense tracker is its **production engineering foundation**:

| Layer | What It Solves |
| :--- | :--- |
| **Atomic Financial Ledger** | Wraps transaction mutations and balance adjustments in Prisma `$transaction` blocks so account totals stay consistent under concurrent edits or deletes. |
| **AI Receipt OCR & Insights** | Uses Google Gemini API to parse raw receipt images into structured JSON fields and synthesize personalized monthly spending recommendations. |
| **Durable Event-Driven Jobs** | Uses Inngest (rather than fragile in-memory cron jobs) for recurring transactions, deduplicated 80% budget alerts, and scheduled monthly reports. |
| **Cloud & CI/CD Automation** | Containerized with multi-stage Docker builds and deployed on AWS ECS behind Nginx + SSL with automated GitHub Actions rollouts. |

---

## 🎯 Objective

Personal finance tracking often breaks down because manual entry is tedious and spending insights arrive too late. Welth was engineered to:

* **Automate Expense Capture:** Convert receipt photos directly into categorized transactions using multimodal AI.
* **Protect Ledger Consistency:** Enforce relational integrity and ACID-compliant balance updates across multi-account workflows.
* **Deliver Proactive Alerts:** Notify users via email when monthly spending crosses 80% of their configured budget—before overspending happens.
* **Demonstrate Production Cloud Operations:** Run a real, SSL-secured, containerized workload on AWS with automated CI/CD, least-privilege IAM roles, and edge rate limiting.

---

## ✨ Key Features

### Multi-Account & Atomic Ledger Management
* **Multi-Account Support:** Create and switch between multiple accounts (Checking, Savings) with a designated default account and real-time net balance tracking.
* **ACID-Compliant Mutations:** All transaction creations, edits, bulk deletions, and recurring postings execute inside atomic `prisma.$transaction` blocks, computing net balance deltas so account balances remain accurate.
* **Interactive Analytics:** Visual breakdown of monthly income vs. expenses and category-wise spending distribution powered by **Recharts**.
* **Search, Filter & Bulk Actions:** Filter transactions by account, type (`INCOME` / `EXPENSE`), category, or recurring status, with multi-select bulk deletion.

### AI Receipt Scanner & Financial Insights (Google Gemini)
* **Multimodal Receipt OCR:** Upload receipt images (JPEG/PNG/WebP); the server encodes the image to base64 and prompts **Gemini API** to extract `amount`, `date`, `merchant/description`, and `category` in strict JSON format, auto-populating the transaction form.
* **Personalized Monthly AI Reports:** Aggregates monthly category-wise spend and total income/expenses, feeding structured metrics into Gemini to generate actionable, human-readable financial advice.

### Event-Driven Background Workflows (Inngest + Resend)
* **Automated Recurring Transactions:** Scheduled daily Inngest cron jobs query due recurring transactions (`DAILY`, `WEEKLY`, `MONTHLY`, `YEARLY`), insert new ledger entries, update account balances, and advance `nextRecurringDate`.
* **Deduplicated 80% Budget Alerts:** Periodic background checks compare current monthly expenses against the user's budget threshold; upon crossing 80%, an HTML alert email is dispatched via **Resend** and `lastAlertSent` is updated to avoid duplicate alert emails within the same billing month.
* **Scheduled Monthly Digest:** Automated end-of-month workflow triggers AI insight generation and emails a formatted financial summary to each active user.

### Security & Edge Protection
* **Authentication & Route Protection:** Powered by **Clerk** with Next.js middleware guarding private dashboard, account, and transaction routes.
* **Rate Limiting & Bot Shield:** Integrated **Arcjet** token-bucket rate limiting and bot detection on sensitive server actions and AI endpoints to mitigate API abuse.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    User([User Browser]) -->|HTTPS :443| DNS[DuckDNS: welth-app.duckdns.org]
    DNS --> Nginx[Nginx Reverse Proxy + Certbot SSL on AWS EC2]
    Nginx -->|HTTP :3000 + X-Forwarded-* Headers| ECS[AWS ECS Container: Next.js 14 App]

    subgraph AppLayer [Application & Security Layer]
        ECS --> MW[Clerk Auth + Arcjet Rate Limiting Middleware]
        MW --> Actions[Next.js Server Actions & REST API Routes]
    end

    Actions -->|Prisma ORM / Atomic $transaction| DB[(PostgreSQL on Supabase)]
    Actions -->|Receipt Image / Spending Stats| Gemini[Google Gemini API]

    subgraph AsyncLayer [Event-Driven Background Workflows]
        Inngest[Inngest Cloud Scheduler] -->|Webhook /api/inngest| ECS
        ECS -->|Budget Alerts & Monthly Digests| Resend[Resend Transactional Email]
    end

    subgraph CICD [CI/CD Pipeline]
        GH[GitHub Push to main] --> GHA[GitHub Actions Runner]
        GHA -->|Build & Push Image| DH[Docker Hub]
        GHA -->|Register Task Def & Force Deploy| ECS
    end
```

---

## ⚖️ Key Architectural Trade-offs

| Decision | Chosen Approach | Alternative Considered | Why This Trade-Off Was Made |
| :--- | :--- | :--- | :--- |
| **Container Orchestration** | AWS ECS (EC2 Launch Type) | AWS ECS Fargate / EKS | Eliminates Fargate/EKS control-plane hourly fees to stay within Free Tier limits while still demonstrating Task Definitions, IAM roles, and zero-downtime service rollouts. |
| **Background Scheduling** | Inngest (Event-Driven) | `node-cron` inside Next.js | In-memory cron timers break during container restarts and scale poorly; Inngest gives step isolation, retries, and webhook observability out of the box. |
| **Build Execution** | GitHub Actions Runner | Building on EC2 host | Prevents out-of-memory (OOM) freezes on a low-RAM EC2 instance and keeps the production server strictly focused on serving runtime traffic. |
| **Database Layer** | PostgreSQL + Prisma | MongoDB | Financial ledgers require strict relational integrity, decimal precision, and multi-table ACID `$transaction` rollbacks. |


## 🔄 End-to-End Workflows

### 1. Request, Authentication & Reverse-Proxy Flow
1. A user accesses `https://welth-app.duckdns.org`.
2. **Nginx** on the EC2 host terminates TLS (managed via Certbot / Let's Encrypt) and proxies requests to port `3000` inside the running **ECS** container.
3. Nginx injects `Host`, `X-Real-IP`, `X-Forwarded-For`, and `X-Forwarded-Proto` headers so **Clerk** validates OAuth/session redirects accurately over HTTPS.
4. **Arcjet** middleware evaluates bot signatures and enforces per-user rate limits before requests reach Server Actions or API routes.

### 2. AI Receipt Scanning Flow
1. User uploads a receipt image from the transaction creation UI.
2. A server-side action validates file type/size, converts the buffer to base64, and sends it to **Gemini API** with a structured extraction prompt.
3. The response is parsed and sanitized into structured fields (`amount`, `date`, `description`, `category`) and returned to pre-fill the form for user review before committing to PostgreSQL.

### 3. Atomic Transaction & Balance Update Flow
1. On transaction creation, update, or bulk deletion, the server computes the exact net balance impact (`+amount` for `INCOME`, `-amount` for `EXPENSE`).
2. Both the `Transaction` table mutation and the `Account.balance` update execute inside a single `prisma.$transaction([...])` call—providing all-or-nothing persistence.

### 4. Background Automation Flow (Inngest)
1. **Inngest Cloud** invokes the application's `/api/inngest` webhook endpoint on scheduled cron intervals or event triggers.
2. Step-isolated functions execute with automatic retries for:
   * Processing due recurring transactions.
   * Evaluating 80% monthly budget thresholds (`lastAlertSent` guard).
   * Generating and emailing monthly AI financial summaries via **Resend**.

### 5. Zero-Touch CI/CD Rollout Flow
1. Merging or pushing code to `main` triggers the **GitHub Actions** workflow.
2. The runner builds a multi-stage Docker image (injecting build-time `NEXT_PUBLIC_*` arguments) and pushes the tagged image to **Docker Hub**.
3. Using least-privilege **AWS IAM** credentials, the workflow fetches the active ECS Task Definition, injects runtime secrets (database URL, Clerk secret, Gemini key, Inngest keys), registers a new Task Definition revision, and triggers `aws ecs update-service --force-new-deployment`.
4. ECS pulls the updated container and replaces the running task in **~4 minutes** with zero manual SSH intervention.

---


## 🗄️ Database Schema (PostgreSQL + Prisma)

Welth uses a normalized relational schema managed via **Prisma ORM**:

* **`User`**: Stores Clerk user mapping (`clerkUserId`), profile metadata, email, and relations to accounts, transactions, and budgets.
* **`Account`**: Represents individual financial accounts (`CURRENT`, `SAVINGS`), current `balance` (`Decimal`), `isDefault` flag, and cascading ownership to `User`.
* **`Transaction`**: Records `type` (`INCOME` / `EXPENSE`), `amount` (`Decimal`), `description`, `date`, `category`, `receiptUrl`, `isRecurring`, `recurringInterval`, `nextRecurringDate`, and `status`, indexed on `userId` and `accountId` for fast ledger queries.
* **`Budget`**: Tracks each user's monthly spending target (`amount`) and `lastAlertSent` timestamp to enforce once-per-cycle 80% threshold notifications.

---

## 🛠️ Technology Stack

| Technology | Role | Why Used |
| :--- | :--- | :--- |
| **Next.js 14 (App Router)** | Full-stack framework | Keeps sensitive database queries and AI keys on the server while delivering fast SSR, `next/font` optimization, and unified routing. |
| **JavaScript (ES6+)** | Application language | Rapid full-stack development across React Server/Client Components, Server Actions, and API routes. |
| **Tailwind CSS & ShadCN UI** | Styling & components | Accelerates accessible, responsive UI development with clean data tables, modals, and forms. |
| **PostgreSQL (Supabase)** | Primary database | Relational ACID guarantees essential for financial ledgers, foreign keys, and decimal precision. |
| **Prisma ORM** | Data access & migrations | Schema-driven queries, declarative migrations, and atomic `$transaction` support. |
| **Clerk** | Authentication | Secure session management, OAuth support, and route-protection middleware out of the box. |
| **Arcjet** | Security & rate limiting | Protects AI receipt scanning and server actions from bot abuse and request spikes. |
| **Google Gemini API** | AI OCR & insights | Multimodal vision capabilities parse receipt images into JSON and generate tailored monthly financial summaries. |
| **Inngest** | Background workflows | Durable, step-isolated cron and event-driven execution that survives container restarts (unlike `node-cron`). |
| **Resend** | Transactional email | Reliable API for delivering 80% budget alerts and formatted monthly insight digests. |
| **Docker** | Containerization | Multi-stage builds produce lightweight, reproducible production images isolated from host dependencies. |
| **AWS ECS (EC2 Launch Type)** | Container orchestration | Manages container lifecycle, health checks, and runtime secret injection via Task Definitions within low-cost limits. |
| **AWS IAM** | Access management | Enforces least-privilege permissions for ECS task execution and GitHub Actions deployments. |
| **Nginx & Certbot** | Reverse proxy & TLS | Routes external HTTPS (`443`) traffic to container port `3000` with automated Let's Encrypt SSL renewal. |
| **GitHub Actions** | CI/CD automation | Offloads Docker builds from EC2 and automates zero-touch ECS rolling deployments on push to `main`. |

---

## 🔍 Engineering & Cloud Compatibility Notes

* **Offloading Builds to Avoid EC2 OOM Crashes:** Building Next.js directly on a memory-constrained EC2 instance can trigger out-of-memory (OOM) freezes. Offloading `docker build` to GitHub Actions runners ensures EC2 only pulls and runs the lightweight pre-built runtime container.
* **Build-Time vs. Runtime Environment Variables:** Next.js inlines `NEXT_PUBLIC_*` variables during `next build`, whereas server secrets must remain dynamic. The Dockerfile accepts public variables via `ARG` during the GitHub Actions build step, while sensitive server keys are injected dynamically at startup via **AWS ECS Task Definitions**.
* **Reverse Proxy Header Forwarding:** Clerk authentication callbacks and Inngest webhook verifications require accurate protocol and host awareness behind Nginx. Configuring `X-Forwarded-Proto` and `X-Forwarded-Host` in Nginx resolves HTTPS redirect mismatches.

---

## 🚀 Local Setup

### Prerequisites
* **Node.js** `18.17+` (or `20+` LTS)
* **PostgreSQL** database (local instance or free **Supabase** project)
* API keys for **Clerk**, **Google Gemini**, **Inngest**, **Resend**, and **Arcjet**

### Installation

```bash
# Clone the repository
git clone [https://github.com/saumil-777/welth-ai-finance.git](https://github.com/saumil-777/welth-ai-finance.git)
cd welth-ai-finance

# Install dependencies
npm install


### Environment Configuration

Create a `.env` file in the project root:

```env
# Database (PostgreSQL / Supabase)
DATABASE_URL="postgresql://user:password@host:5432/welth?pgbouncer=true"
DIRECT_URL="postgresql://user:password@host:5432/welth"

# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up

# Google Gemini API (Receipt OCR & Monthly Insights)
GEMINI_API_KEY=your_gemini_api_key_here

# Resend (Budget Alerts & Monthly Reports)
RESEND_API_KEY=re_...

# Arcjet (Rate Limiting & Bot Protection)
ARCJET_KEY=ajkey_...
```

### Database Setup & Running Locally

```bash
# Generate Prisma client and push schema to PostgreSQL
npx prisma generate
npx prisma db push

# Start the Next.js development server
npm run dev

# (Optional) In a separate terminal, start the local Inngest Dev Server for background jobs
npx inngest-cli@latest dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Running with Docker

```bash
# Build the production container image
docker build \
  --build-arg NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_key \
  --build-arg NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in \
  --build-arg NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up \
  -t welth-app .

# Run the container with runtime secrets
docker run -p 3000:3000 --env-file .env welth-app
```

---

## 🔐 Security & Secrets Management

* `.env` and local secret files are excluded via `.gitignore` and are not committed to version control.
* Production secrets are stored in **GitHub Encrypted Secrets** and injected into containers at runtime via **AWS ECS Task Definitions**.
* AWS deployment credentials follow least-privilege **IAM** policies scoped strictly to ECS service and task-definition updates.
* Server Actions enforce Clerk user-ID ownership checks on every database query to block unauthorized cross-user data access.

---

## ⚠️ Known Limitations

* **Dynamic DNS IP Updates:** Because the production instance uses DuckDNS (`welth-app.duckdns.org`), stopping and restarting the underlying EC2 instance without an Elastic IP requires updating the DuckDNS record to the new public IPv4 address.
* **AI Receipt OCR Accuracy:** Receipt parsing depends on image clarity and Google Gemini API availability; low-resolution or heavily crumpled receipts may require minor manual edits in the pre-filled form before saving.
* **Single-Node EC2 Capacity:** Running ECS on a single Free-Tier-sized EC2 host keeps cloud costs near zero for portfolio hosting, though scaling to multi-AZ high availability would require an Application Load Balancer (ALB) and multiple ECS tasks.

---

## 🤝 Contributing

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes and verify the production build: `npm run build`
4. Submit a pull request.

---

## 📄 License

MIT License — free for personal, educational, and commercial use.

---

## 👨‍💻 Author

**Saumil Singhal**
* GitHub: [https://github.com/saumil-777](https://github.com/saumil-777)
* Live Project: [https://welth-app.duckdns.org](https://welth-app.duckdns.org)
