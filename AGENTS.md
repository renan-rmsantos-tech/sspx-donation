# Orientações para agentes — sspx-donation

Plataforma de doações do Colégio São José (`ajude-o-colegio-sao-jose.com`): catálogo público de itens, doação em dinheiro por PIX com comprovante, promessa de doação física e uma área administrativa. Em produção.

Next.js 15 (App Router), Drizzle + PostgreSQL, iron-session, DigitalOcean Spaces, Resend, Tailwind + shadcn/ui, Vitest.

## Estrutura

| Caminho | Responsabilidade |
| --- | --- |
| `src/app/(public)` | Catálogo e fluxo de doação. |
| `src/app/admin` | Área administrativa; o layout confere a sessão em `/admin/*`. |
| `src/features/<domínio>` | Um módulo por domínio (`donations`, `products`, `categories`, `pix`, `broadcasts`, `dashboard`): schemas, actions, queries e componentes. |
| `src/lib/db` | Cliente, `schema.ts` (fonte da verdade do banco) e `migrations/`. |
| `src/lib/auth`, `src/lib/storage` | Sessão do administrador e cliente do Spaces. |
| `docs/deploy.md` | Produção: Droplet, Compose, Traefik, migrações e variáveis. |

## Contratos

- **Toda mutação é uma Server Action**; não há rotas de API. Leituras são queries no servidor.
- Actions devolvem `{ success, data?, error?, details? }`, com `error` em `VALIDATION_ERROR`, `PRODUCT_NOT_FOUND`, `UNAUTHORIZED` ou `INTERNAL_ERROR`. Actions administrativas conferem a sessão.
- Toda entrada passa por um schema Zod antes de chegar ao banco. Telefone no formato brasileiro (10 ou 11 dígitos).
- **Dinheiro é inteiro em centavos**, nunca ponto flutuante.
- `products.currentAmount` é desnormalizado para o catálogo ler rápido. Toda escrita de doação ou de transferência entre produtos roda em transação, para o valor não divergir das doações.
- O administrador é uma credencial fixa em variáveis de ambiente (`ADMIN_USERNAME`, `ADMIN_PASSWORD`), com sessão iron-session de 7 dias; `SESSION_PASSWORD` precisa de 32 caracteres ou mais.
- O cliente do Postgres é lazy: não conecta durante o `next build`. Não introduza consulta em tempo de build.

## Arquivos (Spaces)

O acesso passa por `src/lib/storage/spaces.ts`. Os buckets têm nomes em `DO_SPACES_BUCKET_*`:

- `receipts` é **privado** (comprovantes de PIX): só URL assinada, com validade de 5 minutos.
- `pix-qr`, `product-photos` e `broadcast-images` são públicos; a URL vem de `NEXT_PUBLIC_SPACES_*_URL`. Bucket exibido por `next/image` também precisa estar em `remotePatterns` no `next.config.ts`.
- QR, foto de produto e comprovante sobem do navegador direto para o Spaces por URL assinada (depende do CORS do bucket). Imagens de e-mail passam por uma Server Action autenticada.

## Banco e migrações

```bash
npm run supabase:start   # Postgres local (Supabase CLI + Docker); só banco de desenvolvimento
npm run db:generate      # depois de mudar src/lib/db/schema.ts
npm run db:migrate
npm run supabase:reset   # só local: aplica supabase/migrations/ + supabase/seed.sql
```

- Revise o SQL gerado em `src/lib/db/migrations/` (fonte da verdade) e **espelhe-o em `supabase/migrations/<timestamp>_<nome>.sql`**, porque o reset local usa essa pasta.
- **O deploy não aplica migrações**; em produção elas são aplicadas à mão na Droplet (comandos em `docs/deploy.md`, "Migrações em produção"). As queries do Drizzle leem todas as colunas do schema, então publicar o código antes da migração quebra a leitura da tabela. Para tabela ou coluna nova, aplique a migração aditiva e idempotente (`IF NOT EXISTS`) **antes** do push na `main`; para remover coluna, publique primeiro o código que não a usa.
- Se o `DATABASE_URL` de execução não puder rodar DDL, defina `DATABASE_URL_MIGRATE`.
- **Se o shell exporta um `DATABASE_URL` de produção, use `npm run dev:local`** em vez de `npm run dev`: ele remove a variável e o app usa o `.env.local`.

## Verificação e entrega

```bash
npm run lint
npm test                 # vitest
npm run test:coverage    # meta: 80% ou mais nos caminhos críticos (schemas de doação e produto, utilitários)
```

**Todo push na `main` publica em produção**: o workflow `.github/workflows/deploy.yml` roda lint e testes e, se passarem, reconstrói o container na Droplet por SSH. Funcionalidade nova segue os padrões acima e vem com testes.

O `.env` de produção vive na Droplet e nunca entra no Git.

## Protótipos (`@protohq/cli`)

A galeria de protótipos renderiza as views reais com fixtures: `npm run proto dev` (http://127.0.0.1:4400/p/<projeto>/) e `npm run proto check` antes da revisão. Protótipos ficam ao lado da view (`product-detail.proto.tsx` + `product-detail.fixtures.ts`), drafts em `src/drafts/<slug>/index.proto.tsx`. Views de cliente pedem server actions com `useServerAction` (`src/components/server-actions.tsx`) em vez de importar `actions.ts`. Regras completas em `docs/design/prototyping.md`.

## Skills

`.agents/skills/` fica fora do Git. Os links versionados em `.agent/skills/`, `.claude/skills/`, `.trae/skills/` e `.kilocode/skills/` apontam para lá e ficam quebrados quando a skill não está instalada na máquina; isso não é erro do projeto. `proto` e `proto-apply-comments` instalam com `npx proto init --skills`.
