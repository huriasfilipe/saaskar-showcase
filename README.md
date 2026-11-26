# SaasKar

**A product for used-car dealerships: a public website plus an internal panel for stock, leads, scheduling and finance, with AI features that never publish without human approval.**

This repository is a showcase only. The source code is private.

> **Status:** core product built and tested; **no client yet.** No dealership has been onboarded.

## The problem

A dealership needs a website, a stock panel and a lead CRM, and each one wants its own brand and keeps its own data. Writing every vehicle listing and every follow-up message by hand takes time, but letting a robot talk to customers unsupervised is a risk the dealer does not want.

## The product

- **Public website** with a vehicle catalog, a page per vehicle, SEO and a WhatsApp contact button, plus lead capture that feeds the CRM.
- **Internal panel** for the dealership team: stock with photo upload, a CRM pipeline, scheduling, a dashboard, notifications, finance records, users and settings.
- **Roles enforced on the server:** Admin, Manager and Salesperson each see only what they should, and the check happens on the API, not just by hiding buttons.
- **AI with mandatory human review:** Claude drafts vehicle listings and suggests lead follow-up messages. The AI output stays in a separate draft until a person approves it, and every approval is logged.
- **One instance per dealership:** each client gets its own database, deploy, domain and brand, from one shared template.

## Architecture overview

```mermaid
flowchart LR
  T["Shared product template"] -->|"one theme per client"| Inst
  subgraph Inst["Dealership instance (one per client)"]
    Site["Public website"]
    Panel["Internal panel"]
    DB[("Own PostgreSQL database")]
    Files["Own photo storage"]
  end
  Site --> DB
  Panel --> DB
  Panel --> Files
  Panel --> AI["Claude: listing drafts and follow-up suggestions"]
  AI -->|"draft only"| Review["Human approval"]
  Review --> Site
```

- **Not a shared multi-tenant system.** Every dealership is a separate instance with its own database, so one client's data never sits next to another's.
- **Brand lives in one theme file.** Name, colors, copy and logo come from configuration, so the same product can look like each dealership without changing the code.
- **AI drafts, people decide.** AI text is stored apart from what the public sees, and only a human approval publishes or sends it.

## Stack (high level)

TypeScript · Next.js · React · PostgreSQL (via Prisma) · Tailwind CSS · S3-compatible photo storage · Claude (Anthropic API) · Vitest · GitHub Actions

## Screenshots

_Screenshots will be added here (demo data only)._

## My role (Hurias Filipe)

SaasKar is a co-authored project. I built the first rounds of the product: the foundation and data model, the public website, authentication with role-based access and the panel layout, stock management with AI listing drafts, and the CRM pipeline with AI follow-up suggestions. I later added a marketing module with a Google Ads integration. Other parts of the product were built by my co-authors.

---

## 🇧🇷 Em português

**SaasKar** é um produto para revendas de seminovos: site público e painel interno de estoque, leads, agenda e financeiro, com IA que só publica depois de aprovação humana. Cada revenda tem a própria instância, com banco, domínio e marca próprios. **Ainda não há cliente.**

**Meu papel:** projeto em coautoria. Construí as primeiras rodadas: a base e o modelo de dados, o site público, a autenticação com perfis de acesso e o layout do painel, o estoque com rascunho de descrição por IA e o funil de CRM com sugestão de follow-up por IA. Depois acrescentei o módulo de marketing com integração ao Google Ads. As outras partes foram feitas pelos coautores.

Este repositório é só uma vitrine; o código não está aqui.

---

**© Hurias Filipe / Littz and co-authors. All rights reserved. Commercial project; source code is private.**

**© Hurias Filipe / Littz e coautores. Todos os direitos reservados. Projeto comercial; o código é privado.**
