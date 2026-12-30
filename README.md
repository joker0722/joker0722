<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Pedro Henrique Gomes — Engenharia de Software Full-Stack e Back-end" src="./assets/banner-dark.svg" width="100%" />
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/pedro-henrique-gomes-da-silva-193b493b7" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-Conectar-0A66C2?style=flat-square&logo=linkedin&logoColor=white&labelColor=11161F" alt="LinkedIn" /></a>
  <a href="https://github.com/joker0722?tab=repositories" target="_blank"><img src="https://img.shields.io/badge/GitHub-Reposit%C3%B3rios-10B981?style=flat-square&logo=github&logoColor=white&labelColor=11161F" alt="Repositórios no GitHub" /></a>
  <a href="https://wowsystems.vercel.app" target="_blank"><img src="https://img.shields.io/badge/Demo%20Live-WOW%20Systems-E6192E?style=flat-square&logo=vercel&logoColor=white&labelColor=11161F" alt="WOW Systems em Produção" /></a>
  <a href="https://gomesgrafica.discloud.dev" target="_blank"><img src="https://img.shields.io/badge/Produ%C3%A7%C3%A3o-Gomes%20Gr%C3%A1fica-1D5CFF?style=flat-square&logo=googlechrome&logoColor=white&labelColor=11161F" alt="Gomes Gráfica em Produção" /></a>
  <a href="https://drops-biel.vercel.app" target="_blank"><img src="https://img.shields.io/badge/Produ%C3%A7%C3%A3o-Drops%20Biel-38BDF8?style=flat-square&logo=vercel&logoColor=white&labelColor=11161F" alt="Drops Biel em Produção" /></a>
  <img src="https://img.shields.io/badge/Status-Aberto%20a%20Oportunidades-10B981?style=flat-square&labelColor=11161F" alt="Aberto a Oportunidades" />
</p>

> Aberto a **vagas Full-Stack / Back-end**, **projetos freelancer** (sistemas web, APIs, PDV/automação e integrações com IA) e **contribuições open-source**.

---

### Sobre

Desenvolvedor focado na engenharia por trás de aplicações web e sistemas operacionais completos — **arquitetura back-end, APIs seguras, modelagem de dados multi-tenant, autenticação em camadas, tempo real e integrações com IA**.

Trabalho no dia a dia com **TypeScript, Node.js, Next.js, Fastify, Electron e PostgreSQL (Prisma)**, construindo produtos prontos para operação real com atenção rigorosa a segurança defensiva, experiência limpa e código sustentável.

---

### Projetos em Destaque

<p align="center">
  <a href="https://github.com/joker0722/wow-systems">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/project-wow-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/project-wow-light.svg" />
      <img alt="WOW Systems — CRM de Prospecção Ativa, WhatsApp e IA" src="./assets/project-wow-dark.svg" width="49%" />
    </picture>
  </a>
  <a href="https://github.com/joker0722/food-saas-restaurante">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/project-food-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/project-food-light.svg" />
      <img alt="MesaFlow by WOW Systems — Gestão Omnichannel para Restaurantes" src="./assets/project-food-dark.svg" width="49%" />
    </picture>
  </a>
  <br />
  <a href="https://github.com/joker0722/gomes-grafica-catalogo">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/project-gomes-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/project-gomes-light.svg" />
      <img alt="Gomes Gráfica — Catálogo Corporativo B2B, Simulador 360° e PDF Sob Medida" src="./assets/project-gomes-dark.svg" width="49%" />
    </picture>
  </a>
  <a href="https://github.com/joker0722/drops-biel">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/project-drops-biel-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/project-drops-biel-light.svg" />
      <img alt="Drops Biel — Vitrine Streetwear sob Encomenda e Command Center Financeiro" src="./assets/project-drops-biel-dark.svg" width="49%" />
    </picture>
  </a>
</p>

#### [`wow-systems`](https://github.com/joker0722/wow-systems) · CRM Multi-marca de Prospecção Ativa, WhatsApp & IA · [`wowsystems.vercel.app ↗`](https://wowsystems.vercel.app)
- **Back-end, Multi-marca & Concorrência:** Next.js 15 (App Router), Prisma ORM, PostgreSQL, validação com `Zod`, isolamento entre marcas (**WOW Systems & Vendra**), funil Kanban, catálogo de ofertas, contratos e trava atômica para eliminar *race conditions*.
- **Segurança em Camadas:** PIN de 6 dígitos (`bcrypt` + `HMAC-SHA256`), **WebAuthn / Passkeys** (biometria por dispositivo), JWT `HttpOnly` no Edge Middleware + DB, criptografia `AES-256-GCM`, rate limit progressivo por IP e proteção contra IDOR e *CSV Formula Injection*.
- **IA, WhatsApp & Storage:** **Google Gemini** (prospecção e copiloto comercial), piloto **Meta WhatsApp Cloud API**, API oficial do IBGE (**27 estados / 5.571 municípios**), comprovantes em **Vercel Blob Privado** validados por *magic bytes* e app instalável (**PWA**).

#### [`food-saas-restaurante`](https://github.com/joker0722/food-saas-restaurante) · MesaFlow (by WOW Systems) — Plataforma Omnichannel para Restaurantes *(Licença de estudo e testes locais)*
- **Monorepo Multi-plataforma:** 4 workspaces TypeScript coordenados — `apps/web` (Next.js 15 + React 19), `apps/api` (Fastify 5 + Prisma + PostgreSQL), `apps/desktop` (PDV offline em Electron 35 + Vite) e `packages/shared`.
- **Operação Ponta a Ponta:** cardápio digital via QR na mesa sem cadastro, pizza meio a meio, cashback, fila de cozinha (**KDS**) em tempo real via **SSE**, entregas com GPS, PDV desktop offline com impressão térmica **ESC/POS**, estoque e **DRE**.
- **Hardening & Resiliência:** política *default-deny* em `/api/`, JWT com rotação de *refresh token*, **2FA (TOTP)** opcional, isolamento multi-loja server-side, backups diários criptografados em `AES-256-GCM` com verificação de integridade e suíte automatizada em **Vitest**.

#### [`gomes-grafica-catalogo`](https://github.com/joker0722/gomes-grafica-catalogo) · Gomes Gráfica — Catálogo Corporativo B2B & Comunicação Visual · [`gomesgrafica.discloud.dev ↗`](https://gomesgrafica.discloud.dev) *(Licença proprietária Ed25519)*
- **Vitrine B2B & Simulador 360°:** catálogo unificado (+3.600 produtos entre API XBZ com Cron 4×/dia e linha própria), barra de categorias navegável, tema automático claro/escuro pelo sistema, sacola de orçamento com envio 1-clique no WhatsApp e simulador de estampa local com validação de *magic bytes* e sanitização em `<canvas>`.
- **Motor PDF em Streaming & Discloud 24/7:** geração de catálogos A4 via `PDFKit` com streaming direto (`doc.pipe(res)`), semáforo global de concorrência, proteção anti-SSRF via DNS, cache HTTP imutável e operação enxuta em container de 512 MB.
- **Segurança & LGPD:** licenciamento criptográfico obrigatório **Ed25519**, painel administrativo oculto (`/admin` retorna `404`), sessão `HttpOnly` + **2FA (TOTP)**, **CSP estrito (`script-src 'self'`)**, banner de cookies sem *dark patterns* e páginas dedicadas de Privacidade, Cookies e Termos.

#### [`drops-biel`](https://github.com/joker0722/drops-biel) · Drops Biel — Vitrine Streetwear & Command Center Financeiro · [`drops-biel.vercel.app ↗`](https://drops-biel.vercel.app)
- **Vitrine Sob Encomenda & Conversão:** Next.js 15 (App Router), React 19, TypeScript e Tailwind CSS 4 com busca instantânea, filtros por categoria, tabela de tamanhos em centímetros, preços ocultos por padrão no servidor (*server-side*) e conversão direta no WhatsApp com modelo, SKU e tamanho.
- **Command Center Financeiro (`/vault`):** dashboard executiva com faturamento, lucro bruto, margem, inadimplência, ranking de indicações, controle de parcelas/lucro dividido, cobrança amigável com Pix e gestão do saldo real em **3 Potes** (`Investimentos 20%`, `Caixa Loja 70%`, `Conta Pessoal 10%`).
- **Acesso Stealth, Segurança & LGPD/CDC:** acesso administrativo oculto multi-dispositivo (atalho no desktop, código na busca, gesto no logo ou rota PWA `/acesso/<slug>` com `404` em `/admin` e `/login`), hash `scrypt`, **2FA (TOTP)** com códigos de recuperação, cookies `HttpOnly`, validação `Zod`, proteção contra *CSV Formula Injection*, banner de cookies e páginas de Privacidade, Cookies e Termos.

---

### Arquitetura End-to-End

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/architecture-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/architecture-light.svg" />
  <img alt="Arquitetura End-to-End — Interfaces, Borda, Core Back-end, Dados e IA" src="./assets/architecture-dark.svg" width="100%" />
</picture>

---

### Stack & Competências

| Camada | Tecnologias |
| :--- | :--- |
| **Back-end & APIs** | ![Node.js](https://img.shields.io/badge/Node.js-11161F?style=flat-square&logo=nodedotjs&logoColor=339933) ![TypeScript](https://img.shields.io/badge/TypeScript-11161F?style=flat-square&logo=typescript&logoColor=3178C6) ![Fastify](https://img.shields.io/badge/Fastify-11161F?style=flat-square&logo=fastify&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-11161F?style=flat-square&logo=nextdotjs&logoColor=white) ![Zod](https://img.shields.io/badge/Zod-11161F?style=flat-square&logo=zod&logoColor=3E67B1) |
| **Dados & Storage** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-11161F?style=flat-square&logo=postgresql&logoColor=4169E1) ![Prisma](https://img.shields.io/badge/Prisma_ORM-11161F?style=flat-square&logo=prisma&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-11161F?style=flat-square&logo=docker&logoColor=2496ED) ![Vercel Blob](https://img.shields.io/badge/Vercel_Blob-11161F?style=flat-square&logo=vercel&logoColor=white) |
| **Web & Desktop** | ![React](https://img.shields.io/badge/React-11161F?style=flat-square&logo=react&logoColor=61DAFB) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-11161F?style=flat-square&logo=tailwindcss&logoColor=06B6D4) ![Electron](https://img.shields.io/badge/Electron-11161F?style=flat-square&logo=electron&logoColor=47848F) ![Vite](https://img.shields.io/badge/Vite-11161F?style=flat-square&logo=vite&logoColor=646CFF) ![PWA](https://img.shields.io/badge/PWA-11161F?style=flat-square&logo=pwa&logoColor=10B981) |
| **Segurança, IA & Qualidade** | ![WebAuthn](https://img.shields.io/badge/WebAuthn_%2F_2FA-11161F?style=flat-square&logo=letsencrypt&logoColor=10B981) ![JWT](https://img.shields.io/badge/JWT_%2B_AES--256-11161F?style=flat-square&logo=jsonwebtokens&logoColor=38BDF8) ![Google Gemini](https://img.shields.io/badge/Google_Gemini-11161F?style=flat-square&logo=googlegemini&logoColor=8E75B2) ![Vitest](https://img.shields.io/badge/Vitest_%2F_E2E-11161F?style=flat-square&logo=vitest&logoColor=6E9F18) ![Git](https://img.shields.io/badge/Git_%26_GitHub-11161F?style=flat-square&logo=git&logoColor=F05032) |

---

### Princípios de Engenharia

| Pilar | Na Prática |
| :--- | :--- |
| **Back-end sólido primeiro** | Regras de negócio no servidor, integridade transacional, locks atômicos e APIs previsíveis. |
| **Contratos estritos** | TypeScript de ponta a ponta com esquemas validados na entrada (`Zod`) e fronteiras claras entre camadas. |
| **Segurança por padrão** | *Default-deny*, criptografia em repouso (`AES-256-GCM`), autenticação forte (`WebAuthn` / `2FA`), proteção anti-IDOR e rate limiting. |
| **Entrega para produção** | Código testável, backups verificáveis e interfaces limpas pensadas para o uso real da equipe e do cliente. |

---

### Disponibilidade & Contato

Interessado em **oportunidades Full-Stack / Back-end**, **projetos sob demanda** e **colaborações técnicas**.

- **LinkedIn:** [linkedin.com/in/pedro-henrique-gomes-da-silva-193b493b7](https://www.linkedin.com/in/pedro-henrique-gomes-da-silva-193b493b7)
- **GitHub:** [github.com/joker0722](https://github.com/joker0722)

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
  <img alt="Arquitetura Limpa · Segurança por Padrão · Pronto para Produção — @joker0722" src="./assets/footer-dark.svg" width="100%" />
</picture>
