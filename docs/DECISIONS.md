# Decisions

Short records of the important choices in this project: what was chosen, what else was considered, and why. Newest at the bottom. Old entries are never edited; when a decision changes, a new entry replaces it and the old one is marked "Superseded by 00X".

## 001: Saudi Labor Law as the domain

- **Date:** 9 Dec 2026
- **Status:** Accepted

**Context:** I need one domain for a bilingual (Arabic and English) RAG assistant that shows Arabic AI skills for government-facing work. The source documents must be official, public, and available in both languages.

**Decision:** Saudi Labor Law, from the official HRSD pages in Arabic and English.

**Alternatives considered:**

| Option | For | Against |
|---|---|---|
| Saudi Labor Law (chosen) | Official text in both languages; organized by article, so citations are easy to check; everyday questions (leave, end-of-service); a natural agent tool (end-of-service calculator, Article 84) | The law gets amended (latest in force 19 Feb 2025), so the corpus must be dated |
| PDPL (personal data protection law) | Very relevant to government clients | Shorter text and fewer everyday questions |

**Consequences:**
- Arabic is the source of truth: the law was issued in Arabic, and HRSD's terms name the Arabic text as the reference. Answers cite the Arabic article.
- English pages can lag behind: Parts 8 and 15 were updated in Arabic in Oct 2026 but not in English.
- Not legal advice: the README and the app say "Not legal advice. Not affiliated with HRSD.", and raw pages stay out of GitHub.
- PDPL can be added later as a second corpus.

## 002: One repo for the web app, API and shared types

- **Date:** 9 Dec 2026
- **Status:** Accepted

**Context:** The project has a Next.js web app and a Node.js API, built by one developer. Both must agree on the shape of the data they exchange, for example an answer with its cited articles.

**Decision:** One repo (monorepo) with pnpm workspaces and three packages: `apps/web`, `apps/api` and `packages/shared`.

**Alternatives considered:**

| Option | For | Against |
|---|---|---|
| One repo with pnpm workspaces (chosen) | A changed API shape breaks the build, not production | CI and tooling get heavier as the repo grows |
| Two repos + a published types package | Each repo stays small and deploys on its own | Every type change means publishing a new version, then updating the other repo |
| Two repos, type files copied by hand | Simplest setup, no tooling needed | The two copies can drift apart without any error |

**Consequences:**
- I had to set up `pnpm-workspace.yaml` (`apps/*` and `packages/*`).
- One pull request can change the API and the web app together.
- CI runs per package with `pnpm --filter <package>`, so a change to one app doesn't rebuild everything.

## 003: Self-built RAG on Postgres with pgvector

- **Date:** 9 Dec 2026
- **Status:** Accepted

**Context:** The app must retrieve the right article for Arabic and English questions and cite it. Arabic text needs its own preprocessing (normalization), and I want to measure each step (chunking, retrieval, answer) separately.

**Decision:** Build the RAG pipeline myself: one chunk per article with its article number, Arabic normalization in my own code, embeddings from Cohere Embed v4 on Bedrock, and vectors stored in Postgres with pgvector.

**Alternatives considered:**

| Option | For | Against |
|---|---|---|
| Self-built on Postgres + pgvector (chosen) | Full control of chunking and Arabic normalization; each step can be tested; uses PostgreSQL, which I already know | More code to write and maintain |
| Amazon Bedrock Knowledge Bases | Managed ingestion, chunking and retrieval with little code | Chunking and preprocessing happen inside the managed pipeline; custom logic needs extra Lambda functions; harder to test each step |
| A dedicated vector database (e.g. OpenSearch Serverless) | Built for large-scale vector search | Bills by the hour even when idle; far more than this project needs |

**Consequences:**
- Citations are reliable because each chunk is exactly one article with its number.
- Normalization rules live in `docs/ARABIC.md` and can be switched on and off for experiments.
- Found later (15 Dec): the Nova 2 Lite model card lists Knowledge Bases as not supported, so a Knowledge Base would also have limited the answer model.

## 004: Admin access through IAM Identity Center

- **Date:** 11 Dec 2026
- **Status:** Accepted

**Context:** I need daily admin access to AWS from the console and the CLI. The account previously used IAM users, and the root user should never be used for daily work.

**Decision:** Sign in through IAM Identity Center with MFA, using an AdministratorAccess permission set with 4-hour sessions. The root user is break-glass only.

**Alternatives considered:**

| Option | For | Against |
|---|---|---|
| IAM Identity Center (chosen) | Short-lived credentials; no access keys on my laptop; MFA on every sign-in | A little more setup; sessions expire and need a new sign-in |
| IAM user with access keys | Quick to set up | Long-lived keys on disk can leak, for example in a commit |
| Root user | Already exists | Unlimited power and can't be restricted; a leak means losing the whole account |

**Consequences:**
- The CLI uses `aws sso login`; there are no long-lived keys on my Mac.
- Old IAM users were deleted, and the root user has MFA and no access keys.
- On AWS, the app itself uses IAM roles, not keys.

## 005: 15 USD a month hard cap

- **Date:** 13 Dec 2026
- **Status:** Accepted

**Context:** My AWS credits expired on 11 Dec 2026, so every charge is real money. The project still needs a live demo.

**Decision:** Keep total AWS spend at or under 15 USD a month. Build locally in Docker, run nothing always-on, and plan a pay-per-use deployment: Lambda, Aurora Serverless v2 that pauses when idle, and the web app as static files on S3 and CloudFront.

**Alternatives considered:**

| Option | For | Against |
|---|---|---|
| Pay-per-use services, nothing always-on (chosen) | Costs close to zero when nobody is using the demo | The first request after idle is slow (about 15 seconds while the database resumes) |
| ECS Fargate with a load balancer | Always warm, a classic container setup | About 2.5 USD a day even with no users, so over the cap |
| Keep Redis (ElastiCache) for rate limits | Fast counters | About 12 USD a month for the smallest node |

**Consequences:**
- An AWS budget of 15 USD alerts at 5 and 10 USD actual and at 15 USD forecast. A budget only alerts; it doesn't stop spending.
- Redis is removed; rate limits and a global daily question cap live in Postgres.
- Never used: NAT gateways, load balancers, ElastiCache, OpenSearch Serverless, Kendra.
- The demo must handle a slow first request after idle. The final deployment shape is confirmed in Phase 8.

## 006: Amazon Nova 2 Lite as the answer model, Claude later

- **Date:** 14 Dec 2026
- **Status:** Accepted

**Context:** The plan was Claude Haiku 5.5 on Bedrock. Every call returned 403 "not available for this account". After fixing a missing Marketplace agreement, the cause was a tokens-per-minute quota of 0 for the model on my new account. AWS automatically denied the quota increase on 14 Dec.

**Decision:** Use Amazon Nova 2 Lite through the EU route (`eu.amazon.nova-2-lite-v1:0`) for now, and request the Claude quota again around 28 Dec. The model ID lives in `BEDROCK_CHAT_MODEL_ID`, so switching is a config change.

**Alternatives considered:**

| Option | For | Against |
|---|---|---|
| Amazon Nova 2 Lite (chosen) | Works on my account today; Amazon's own model, so no Marketplace agreement; stays in EU regions; 1M-token context | Weaker on my baseline than I'd like: wrong answers and fake citations without RAG |
| Wait for the Claude quota | My preferred model | Could take weeks and blocks Phases 1 to 3 |
| Anthropic API directly | Claude available right away | Data leaves AWS; a separate key and bill |
| Older Claude Haiku 4.5 on Bedrock | Claude on AWS | About 10x the price of Haiku 5.5, and needs a use-case form |

**Consequences:**
- The no-RAG baseline uses Nova 2 Lite, the same model as the app (`docs/eval/baseline-no-rag.md`).
- Prompts avoid model-specific features, so a switch stays cheap.
- If Claude opens up, I'll run the same evaluation on both models and record the result as a new decision that supersedes this one.
