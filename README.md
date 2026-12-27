<p align="center">
  <img src="assets/banner.svg?v=5" alt=" Sandro Dezerio. Senior full-stack engineer. Systems that hold up in production." width="100%">
</p>

<p align="center">
  <a href="https://blog.sandrodezerio.dev"><b>Blog</b></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/sandro-dezerio/"><b>LinkedIn</b></a> &nbsp;·&nbsp;
  <a href="https://dev.to/sandrosd"><b>dev.to</b></a> &nbsp;·&nbsp;
  <a href="mailto:sdezerio@gmail.com"><b>Email</b></a>
</p>

## About

Nine years building web products end to end in TypeScript and JavaScript. Right now I'm a full-stack contract engineer at Xebia, working for a global apparel brand on its e-commerce storefront in Vue and Nuxt, which is moving to a headless commerce platform. Until mid-2026 I worked on their internal product planning tool with React, GraphQL, PostgreSQL and AWS. Before that, at Distillery, I worked mostly on backends across three client projects: a NestJS + GraphQL API on MongoDB, a migration to AWS Lambda with Amplify and DynamoDB, and an event-driven AWS SAM system with SQS and EventBridge.

Lately I've been going deeper on reliability: what happens when third-party APIs, queues and background jobs fail, and how to design for it with retries with backoff, idempotency, dead-letter queues and structured logs. I write about it as I learn (see Writing below).

I also review code, mentor teammates and run technical interviews, and I'm working toward a tech lead role. Based in Buenos Aires, Argentina. Open to senior full-stack roles, remote.

## Now learning: Blockchain Development

<p align="center">
  <img src="assets/learning.svg?v=2" alt="Decentralized systems. Blockchain development on the Solana ecosystem, with Rust for Solana programs." width="100%">
</p>

I’m learning blockchain development alongside my full-stack work. I’m in a Solana bootcamp, writing programs in Rust, the language for Solana programs, and learning the ecosystem tools as the course goes on.

On-chain code handles value directly, so the habits I already rely on matter even more: idempotency, careful failure handling and treating correctness as a requirement, not a nice-to-have.

## Stack

<p align="center">
  <img src="assets/stack.svg?v=4" alt="Technology stack: languages, backend, frontend, databases, cloud, messaging and cache, tools, AI tooling, and what I am currently learning (Rust and Solana)." width="100%">
</p>

## Writing

I write short, practical posts with small examples you can run in one command.

**Reliable background jobs in Node.js, from zero** (10-part series)

1. [What is a job queue, and why does my API need one?](https://blog.sandrodezerio.dev/what-is-a-job-queue/)
2. [How many jobs should a Node.js queue run at once?](https://blog.sandrodezerio.dev/node-job-queue-concurrency/)
3. [How to retry failed jobs in Node.js without making it worse](https://blog.sandrodezerio.dev/node-job-queue-retries/)
4. [Ten steps at 99% is 90%: retrying multi-step jobs](https://blog.sandrodezerio.dev/multi-step-jobs-retries/)
5. [Jobs that run twice: idempotency keys in Node.js](https://blog.sandrodezerio.dev/idempotency-keys-node-jobs/)
6. [Jobs that survive a crash: Node.js and BullMQ](https://blog.sandrodezerio.dev/node-job-queue-redis-bullmq/)
7. [Failed jobs in Node.js: dead-letter handling with BullMQ](https://blog.sandrodezerio.dev/node-failed-jobs-dead-letter-bullmq/)
8. [Structured logs and correlation IDs for Node.js job queues](https://blog.sandrodezerio.dev/node-job-queue-structured-logs-correlation-id/)
9. [Rate-limited, delayed, and scheduled jobs in Node.js](https://blog.sandrodezerio.dev/node-job-queue-rate-limit-delayed-scheduled/)
10. [Adding an LLM step to a Node.js job queue](https://blog.sandrodezerio.dev/node-job-queue-llm-step-validation-cost-checkpoints/)

Bonus: [12 things to check before shipping a background job](https://blog.sandrodezerio.dev/bullmq-production-checklist/)

**Postgres Under Pressure** (in progress, [code](https://github.com/SandroSD/postgres-under-pressure))

1. [Postgres connection limit: why a second worker breaks jobs](https://blog.sandrodezerio.dev/postgres-connection-limit-node/)
2. [Same code, opposite advice: sizing a Postgres pool](https://blog.sandrodezerio.dev/postgres-connection-pool-size/)

Posts are published on the [blog](https://blog.sandrodezerio.dev) and mirrored on [dev.to](https://dev.to/sandrosd).
