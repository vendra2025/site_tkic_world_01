## TKIC World - visao geral (ETAPA 1)

Plataforma para gestao global da TKIC (conteudo institucional, hierarquia mundial->estadual, filiacao/assinaturas, loja, marketplace, split de pagamentos, verificacao publica e dashboards multilingues).

### Stack definida (base)
- Frontend + API: Next.js 16 (App Router) com TypeScript.
- Estilo: Tailwind CSS 4.
- ORM/Banco (proxima etapa): Prisma + PostgreSQL.
- Auth (proxima etapa): NextAuth (JWT/session).
- Pagamentos: Stripe (Stripe Connect para split).
- Infra: npm + .env; Docker Compose para banco (a definir na ETAPA 2/3).

### Estrutura de pastas (atual)
- `web/` - app Next.js (frontend + rotas API), Tailwind, configs.
  - `web/src/app/` - App Router, paginas e route handlers.
  - `web/public/` - assets estaticos.
- `web/prisma/` - schema Prisma inicial.
- `docs/` - documentacao (modelo de dominio).
- `site_tkic_world_projeto.txt` - plano de etapas original.

Proximas adicoes previstas: `prisma/` (schema e migracoes), `infra/` (docker-compose), `docs/` (diagramas, decisoes), pastas de modulos API.

### Rotas API (stubs criados na Etapa 3)
- `/api/auth`
- `/api/auth/[...nextauth]` (NextAuth App Router)
- `/api/auth/register` (registro basico com bcrypt)
- `/api/cms` (visao geral)
- `/api/cms/pages` (GET/POST)
- `/api/cms/styles` (GET/POST)
- `/api/cms/persons` (GET/POST)
- `/api/hierarchy` (visao geral)
- `/api/hierarchy/continents` (GET/POST)
- `/api/hierarchy/continents/[id]` (PUT/DELETE)
- `/api/hierarchy/countries` (GET/POST)
- `/api/hierarchy/countries/[id]` (PUT/DELETE)
- `/api/hierarchy/states` (GET/POST)
- `/api/hierarchy/states/[id]` (PUT/DELETE)
- `/api/membership` (visao geral)
- `/api/membership/plans` (GET para todos, POST para Admin Mundial)
- `/api/membership/subscribe` (POST cria assinatura Stripe para MEMBER/INSTRUCTOR)
- `/api/payments`
- `/api/payments/split` (GET/POST config de repasse em basis points, Admin Mundial)
- `/api/store` (visao geral)
- `/api/store/products` (GET listagem; POST cria produto TKIC)
- `/api/store/checkout` (POST cria pagamento e pedido Stripe)
- `/api/sponsors`
- `/api/sponsors/plans` (GET para sponsor/admin, POST cria plano de patrocinio)
- `/api/sponsors/products` (GET/POST sugestoes de produtos de patrocinador, aguardam aprovacao)
- `/api/verify` (+ `/api/verify/membership`, `/api/verify/instructor`) com busca por code/name
- `/api/dashboard/member` (dados de filiacao/pedidos do usuario)
- `/api/dashboard/instructor` (dados de instrutor)
- `/api/dashboard/admin` (stats e escopos do admin)
- `/api/logs` (GET ultimos logs, Admin Mundial)

### i18n (base)
- Rotas principais via `/[locale]/` com traducoes em pt-BR, en, es (home).
- `src/app/page.tsx` redireciona para `/pt-BR` por padrao.

### Seguranca / LGPD / Logs
- Modelo `AuditLog` no Prisma e helper `logAction` para auditar acoes (usado em split).
- `/api/logs` protegido (Admin Mundial) lista ultimos registros.
- Paginas placeholder de Politica de Privacidade e Termos em `src/app/[locale]/privacy` e `src/app/[locale]/terms`.

### Entrega e testes
- Checklist final em `docs/checklist-final.md` e amostra de roteiro de testes manuais.
- Rodar `npm run lint` antes de entregar; cobrir fluxos principais (auth, CMS, hierarquia, planos, loja, patrocinio, split, verificacao).

### Conteudo institucional (amostras)
- `docs/cms-institutional-sample.json` traz mock de paginas `/about`, `/about/history-karate`, `/about/tkic-history`, `/about/leadership`, `/about/values` com secoes, estilos e liderancas para seed.

### Como rodar localmente
1) Requisitos: Node 20+, npm.
2) Instale deps: `cd web && npm install` (inclui next-auth, prisma e bcryptjs).
3) Crie `.env` a partir de `web/.env.example`.
4) Suba o dev server: `npm run dev` (porta 3000).

### Scripts uteis (web/)
- `npm run dev` - modo desenvolvimento.
- `npm run build` - build de producao.
- `npm run start` - server de producao.
- `npm run lint` - lint.

### Proximos passos (macro)
Etapas 2-17: modelagem de dominio/DB, backend/API, autenticacao multinivel, CMS, hierarquia, conteudo institucional, planos/Stripe, dashboards, loja, marketplace, split, verificacao publica, i18n, UX/UI premium, seguranca/LGPD, testes e documentacao final.
