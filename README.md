<h1 align="center">Hi, I'm Caíque Neves Ferreira 👋</h1>

<p align="center">
  <b>Senior .NET Engineer · Core Banking & Payments</b> · 15 years building mission-critical backend systems<br>
  Banking · Payments · Retail · Public Sector<br>
  Recife, Brazil (UTC-3) — full overlap with US business hours · available as a contractor (PJ / EOR)
</p>

<p align="center">
  <a href="https://linkedin.com/in/caique-neves-ferreira">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:caiquenevesdesenvolvimento@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</p>

---

I build backend systems for **banks and payments** with C# and .NET: integrations with the **Matera core banking** platform, **PIX**, bank slip (**boleto**) collection, **CNAB** payment files, credit analysis and **Central Bank of Brazil (Bacen)** regulatory reporting — at **Banco CSF (Grupo Carrefour)**, **Banco ABC Brasil** and **Banco Money**. I also design **event-driven architectures** with **Apache Kafka** on **AWS**, processing **30M+ events/month**, and use **LLMs (Claude, OpenAI)** in day-to-day engineering, including an automated PR review agent.

## 🚀 Core Stack

![.NET](https://img.shields.io/badge/.NET_8-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle_PL%2FSQL-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)

## 🏦 Banking & Payments

| Area | What I delivered |
|---|---|
| Core banking | .NET integrations with the **Matera** core, keeping account and card data consistent across the bank's satellite systems |
| Collections | End-to-end **boleto** flow: issuing and registering slips with Matera and Bradesco, and payment settlement |
| PIX | PIX features in banking systems; **Saga orchestration + Circuit Breaker** to handle delayed bank confirmations |
| Bacen regulatory | Historical card-invoice reporting, unclaimed customer balances (SVR) and **Cadastro Positivo** with real-time credit-bureau integration |
| Credit | Credit-approval analysis with credit bureaus and Bacen; collateral (guarantees) module for corporate and agribusiness clients |
| Payment files | **CNAB** remittance files for payment orders and bank-return processing (TRF5) |

## 📊 Proven Impact

| Metric | Result |
|---|---|
| 💰 Cost reduction | BRL 400K/year (~US$70K) on the card notifications platform at Banco CSF |
| 📨 Event throughput | 30M+ events/month — platform evolved from RabbitMQ to Kafka with priority topics |
| ⏱️ Real-time status | Order status in e-commerce went from a 2–3 hour delay to real time (event-driven integration) |
| ☁️ Cloud optimization | ~20% AWS spend reduction |
| 😊 Customer satisfaction | +30% CSAT after the messaging platform migration |
| 🤖 Process automation | BRL 200K/year saved with an RPA for financial controllership (Grupo Moura) |

## 🔥 Featured Projects

| Project | Description | Stack |
|---|---|---|
| [pr-review-agent](https://github.com/caique-neves-ferreira/pr-review-agent) | AI-powered PR review agent: reads the real diff, validates it against team standards versioned in Git, comments on the PR and can block the merge on protected branches | .NET 8 · GitHub Actions · OpenAI |
| [obra-facil](https://github.com/caique-neves-ferreira/obra-facil) · [live demo](https://obra-facil-eta.vercel.app) | Construction-management SaaS: projects, phases and users, with Free/Pro plans | .NET 8 · React · PostgreSQL |
| [CleanArchMvc](https://github.com/caique-neves-ferreira/CleanArchMvc) | Clean Architecture reference implementation with DDD and CQRS | .NET · DDD · CQRS |

## 🏗️ Architecture I Work With

```
┌──────────────────────────────────────────────────┐
│               Application Layer                  │
│   .NET 8  │  Clean Architecture  │  DDD  │  BFF  │
├──────────────────────────────────────────────────┤
│              Messaging & Events                  │
│  Apache Kafka  │  RabbitMQ  │  SQS/SNS  │ Workers│
├──────────────────────────────────────────────────┤
│                  Resilience                      │
│  Saga  │  Circuit Breaker  │  Idempotency │ Retry│
├──────────────────────────────────────────────────┤
│            Infrastructure & Cloud                │
│      AWS (ECS)  │  Azure  │  Kubernetes │ Docker │
├──────────────────────────────────────────────────┤
│               Observability                      │
│             Datadog  │  CloudWatch               │
└──────────────────────────────────────────────────┘
```

## 💼 Industry Experience

- 🏦 **Banking** — Banco CSF (Grupo Carrefour), Banco ABC Brasil, Banco Money: Matera core banking, PIX, boleto, credit and Bacen regulatory
- 🛒 **Retail** — Grupo Azzas 2154: event-driven order integration and PIX payment confirmation
- 🏭 **Industry** — Grupo Moura: RPA for financial controllership integrated with Microsoft Dynamics AX
- 🏛️ **Public Sector** — TRF5 (court-ordered payments and CNAB bank files), Detran-PE

## 📫 Get in touch

Open to senior backend work in banking and payments.
[LinkedIn](https://linkedin.com/in/caique-neves-ferreira) · caiquenevesdesenvolvimento@gmail.com

---

<details>
<summary>🇧🇷 <b>Versão em Português</b></summary>

<br>

**Desenvolvedor .NET Sênior | Core Banking e Meios de Pagamento**, com 15 anos de experiência em backend com C# e .NET.

No **Banco CSF (Grupo Carrefour)**, no **Banco ABC Brasil** e no **Banco Money**, atuei com integração ao **core bancário Matera**, **PIX**, **cobrança por boleto**, análise de crédito com birôs e **envios regulatórios ao Bacen** (base histórica de faturas, SVR e Cadastro Positivo). No TRF5, gerei arquivos de remessa no padrão **CNAB** e processei os retornos bancários de ordens de pagamento.

Também projeto **arquiteturas orientadas a eventos com Kafka** na **AWS**, com **30M+ eventos/mês** e **R$ 400 mil/ano de economia** na plataforma de notificações de cartões, e uso IA (Claude, OpenAI) no dia a dia da engenharia.

Recife, Brasil (UTC-3) · disponível como PJ.

📫 **Contato:** [LinkedIn](https://linkedin.com/in/caique-neves-ferreira) · caiquenevesdesenvolvimento@gmail.com

</details>
