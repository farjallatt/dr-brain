# Dr. Brain

Aplicação web com frontend em Next.js e backend serverless via Supabase Edge Functions. O projeto inclui módulos de CRM (pacientes e leads), prontuários, agenda, financeiro (assinaturas, cobranças e transações), estoque (produtos, lotes e movimentações), dashboards/analytics, integrações (Google Calendar, n8n, Evolution API) e ferramentas de coleta de feedback.

## Tecnologias

- Frontend: Next.js 15, React 19, TypeScript, Tailwind CSS, React Query, FullCalendar, Recharts
- Backend: Supabase (Postgres + Edge Functions em Deno/TypeScript, Migrations)
- Outras integrações: Google Calendar, n8n, Evolution API

## Arquitetura do Repositório

- `frontend/` — Aplicação Next.js (App Router)  
  - `app/` — Páginas, rotas e hooks de dados  
  - `components/` — Componentes de UI e layout  
  - `context/` — Contextos globais (auth, app)  
  - `lib/` — Cliente do Supabase (`supabaseClient.ts`)  
  - `styles/`, `tailwind.config.js` — Estilos e Tailwind  
- `supabase/` — Configurações, migrations e Edge Functions  
  - `migrations/` — Arquivos SQL  
  - `functions/` — Funções serverless (Deno/TypeScript)  
  - `functions/_shared/` — Utilitários compartilhados (auth, crypto, tokens)  
- `frontend/next.config.js` — Rewrites para Supabase Functions  

## Pré‑requisitos

- Node.js 18.18+ (recomendado 20+) e npm
- Supabase CLI 2.x (`npm i -g supabase` ou conforme docs)
- Conta/projeto no Supabase (para chaves e URL)

## Variáveis de Ambiente

Crie um arquivo `frontend/.env.local` e defina:

```bash
# Frontend (obrigatórios)
NEXT_PUBLIC_SUPABASE_URL=<https://xxxx.supabase.co>
NEXT_PUBLIC_SUPABASE_ANON_KEY=<chave_anon>

# Frontend (recomendado para chamadas às Edge Functions)
# Dica: use /edge/v1 para casar com o rewrite do next.config.js
NEXT_PUBLIC_SUPABASE_FUNCTIONS_URL=/edge/v1

# Frontend (opcional)
NEXT_PUBLIC_ADMIN_USER_ID=<uuid_admin_opcional>
```

As Edge Functions utilizam variáveis no ambiente do Supabase (Dashboard -> Project Settings -> Functions -> Secrets), entre elas:

- Acesso Supabase: `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_ENV`  
- Segurança/cripto: `ENCRYPTION_KEY`, `JWT_SECRET`, `WORKFLOW_API_KEY`  
- Admin: `ADMIN_USER_ID`  
- Google Calendar: `GOOGLE_CALENDAR_CLIENT_ID`, `GOOGLE_CALENDAR_CLIENT_SECRET`, `GCAL_CALLBACK_URI_DEV`, `GCAL_CALLBACK_URI_PROD`, `FRONTEND_URL`  
- Evolution API: `EVOLUTION_API_URL`, `EVOLUTION_MASTER_API_KEY`  
- n8n: `N8N_PRONTUARIOS_WEBHOOK_URL`, `N8N_SECRETARIA_IA_AGENDAMENTO_WEBHOOK_URL`, `N8N_PLAYGROUND_SECRETARIA_IA_CHAT_URL`, `N8N_PLAYGROUND_BOB_CHAT_URL`, `N8N_ONBOARDING_WEBHOOK_URL`, `N8N_INTERNAL_SECRET`  

Observação: algumas funções também fazem logs de variáveis para diagnóstico. Garanta que os valores estejam definidos no ambiente de execução (local/produção) antes de usar.

## Execução Local

1) Instale dependências

```bash
# na raiz (se aplicável)
npm i

# no frontend
cd frontend
npm i
```

2) Configure o rewrite das Edge Functions  
O arquivo `frontend/next.config.js` já possui um rewrite padrão para:

```js
// frontend/next.config.js
async rewrites() {
  return [
    {
      source: '/edge/v1/:path*',
      destination: 'https://erutqtbknunsjfnkeevt.supabase.co/functions/v1/:path*',
    },
  ];
}
```

- Em desenvolvimento local, você pode:
  - Manter o rewrite e definir `NEXT_PUBLIC_SUPABASE_FUNCTIONS_URL=/edge/v1`; ou
  - Alterar `destination` para o URL do seu projeto Supabase; ou
  - Remover o rewrite e apontar `NEXT_PUBLIC_SUPABASE_FUNCTIONS_URL` diretamente para `https://<seu-projeto>.supabase.co/functions/v1`.

3) Rode o frontend

```bash
cd frontend
npm run dev
# App em http://localhost:3000
```

4) (Opcional) Executar Supabase local

```bash
# iniciar serviços locais
supabase start

# aplicar migrations
supabase db reset

# servir uma função (exemplo)
supabase functions serve get-dashboard-summary --env-file supabase/.env
```

Caso use Supabase local, ajuste `destination` no `next.config.js` ou `NEXT_PUBLIC_SUPABASE_FUNCTIONS_URL` para apontar ao host/porta local das funções.

## Scripts úteis (Frontend)

```bash
npm run dev     # desenvolvimento
npm run build   # build de produção
npm run start   # servir build
npm run lint    # lint
```

## Estrutura de Funcionalidades (Resumo)

- CRM: pacientes, leads e documentos (`supabase/functions/crm-*`)
- Prontuários: criação, CRUD e processamento (`prontuarios-*`, `iniciar-processamento-prontuario`)
- Agenda: eventos e integração com Google Calendar (`agenda-*`, `google-calendar-*`)
- Financeiro: assinaturas, cobranças e webhooks (`financeiro-*`)
- Estoque: produtos, lotes e movimentações (`estoque-*`)
- Dashboards: dados agregados (`dashboard-analytics-*`, `get-dashboard-summary`)
- Playground/Chat/Feedback: interação e histórico (`playground-*`, `feedback-*`, `onboarding-*`)

## Deploy

- Frontend: qualquer provedor compatível com Next.js (Vercel, etc.). Configure as variáveis do `.env` no provedor.
- Edge Functions: via Supabase CLI/Dashboard  
  - CLI (exemplo): `supabase functions deploy <nome-da-funcao>`  
  - Configure os secrets no projeto antes do deploy.

## Contribuindo

1) Crie um branch de feature: `git checkout -b feat/minha-feature`  
2) Faça commits claros e objetivos  
3) Abra um Pull Request descrevendo o que foi feito

## Licença

ISC — veja o arquivo `package.json`.

---

Se precisar de ajuda para configurar as variáveis ou ajustar os rewrites do Next.js para o seu projeto Supabase, abra uma issue ou descreva seu ambiente (local/produção) no PR.


