# Infraestrutura e Deploy (DigitalOcean)

Toda a produção roda na DigitalOcean:

```
push na main
    │
    ▼
GitHub Actions ── lint + testes (gates) ── SSH ──▶ Droplet
                                                    │
                                                    ├─ Traefik (rede `proxy`)
                                                    │    TLS Let's Encrypt
                                                    │    Host: ajude-o-colegio-sao-jose.com
                                                    │        │
                                                    ├─ app `donation` (Next.js, porta 3000)
                                                    │        │  rede `internal`
                                                    ├─ PostgreSQL (container `postgres`,
                                                    │    banco `donation`, rede `internal`)
                                                    │
DigitalOcean Spaces (nyc3) ◀── uploads/downloads (S3 API + URLs assinadas)
Resend ◀── emails (agradecimento e comunicados)
```

## Componentes

| Componente | Onde | Observações |
|------------|------|-------------|
| App Next.js | Container `donation` na Droplet (`compose.traefik.yaml`) | Build multi-etapa simples (`Dockerfile`), `npm start` na porta 3000 |
| Proxy / TLS | Traefik na Droplet (stack separada, rede externa `proxy`) | Certresolver `letsencrypt`; labels no compose roteiam o host |
| Banco | Container Postgres na rede externa `internal` | Acessado como `postgres:5432/donation`; não é exposto publicamente |
| Storage | DigitalOcean Spaces (S3-compatível) | Buckets: `receipts` (privado), `pix-qr`, `product-photos` e `broadcast-images` (públicos) |
| Emails | Resend | `RESEND_API_KEY` / `RESEND_FROM_EMAIL` |
| CI/CD | GitHub Actions (`.github/workflows/deploy.yml`) | Deploy por SSH executando `scripts/deploy.sh` |

## Fluxo de deploy

A cada push na branch `main` (ou manualmente em **Actions → Deploy (DigitalOcean) → Run workflow**):

1. **CI** (`jobs.ci`): `npm ci` → `npm run lint` → `npm test`. **Lint e testes são gates** — se qualquer um falhar, o deploy não roda.
2. **Deploy** (`jobs.deploy`): pede `deploy sspx-donation` ao `ci-gate` da Droplet, que roda `git reset --hard origin/main` → `bash scripts/deploy.sh`, que reconstrói a imagem e sobe o serviço:
   `docker compose -f compose.traefik.yaml up -d --build --remove-orphans`.

O `.env` de produção (na raiz do repo clonado na Droplet) é montado como secret `app_env` durante o build (`next build` precisa dele) e injetado via `env_file` no runtime.

## Secrets do GitHub (Settings → Secrets and variables → Actions)

| Secret                | Descrição                                                         |
| --------------------- | ----------------------------------------------------------------- |
| `CI_GATE_SSH_KEY`     | Chave **privada** do CI (`ci-gate@sspx-donation/production`)      |
| `CI_GATE_KNOWN_HOSTS` | Host key da Droplet (`ssh-keyscan -t ed25519 64.225.15.219`)      |

A chave do CI não abre shell: no `~/.ssh/authorized_keys` do `renan` ela fica
presa ao `ci-gate` (`restrict,command="/home/renan/.ci-gate/ci-gate sspx-donation"`),
que só aceita `deploy sspx-donation`. O porteiro então roda, no servidor,
`git fetch` + `git reset --hard origin/main` + `scripts/deploy.sh`, com o mesmo
lock do `git push production main`. Código e instruções do porteiro:
`sspx-school/infra/ci-gate/README.md`. Para revogar a chave, apague a linha com
`ci-gate@sspx-donation/production` do `authorized_keys`.

## Pré-requisitos na Droplet

- Docker + Docker Compose instalados.
- Redes externas `proxy` e `internal` criadas (`docker network create proxy` / `internal`).
- **Traefik** em execução na rede `proxy`, com entrypoint `websecure` e certresolver `letsencrypt`.
- **PostgreSQL** em execução na rede `internal`, resolvível como `postgres`, com o banco `donation` criado.
- Repositório clonado em `$DEPLOY_PATH` com o remote `origin` apontando para este repo.
- Arquivo `.env` de produção na raiz do clone (não é versionado) com **todas** as variáveis do [`.env.example`](../.env.example) preenchidas — em especial:
  - `DATABASE_URL=postgresql://<user>:<senha>@postgres:5432/donation`
  - `DO_SPACES_*` (endpoint, região, credenciais e os quatro buckets)
  - `NEXT_PUBLIC_SPACES_PIX_QR_URL` / `NEXT_PUBLIC_SPACES_PRODUCT_PHOTOS_URL` e `NEXT_PUBLIC_SITE_URL` (viram build args — mudanças neles exigem rebuild)
  - `ADMIN_USERNAME`, `ADMIN_PASSWORD`, `SESSION_PASSWORD` (32+ caracteres)
  - `RESEND_API_KEY`, `RESEND_FROM_EMAIL`

## DigitalOcean Spaces

- Buckets usados: `receipts` (**privado** — comprovantes), `pix-qr`, `product-photos` e `broadcast-images` (**públicos** — ACL `public-read` aplicada no upload).
- Downloads de comprovantes usam URLs assinadas (5 min); os uploads de QR Code, fotos de produtos e comprovantes vão direto do browser e exigem **CORS liberado** (método `PUT`) para a origem do site.
- Imagens de comunicados passam pelo Server Action autenticado (até 2 MB após otimização), sem depender de CORS. A aplicação remove objetos em `temporary/` com mais de 7 dias oportunisticamente em novos uploads, exceto imagens ainda referenciadas por um rascunho salvo; uma regra de ciclo de vida no bucket não deve remover esses objetos sem aplicar a mesma exceção.
- As URLs públicas ficam em `NEXT_PUBLIC_SPACES_*_URL`. Os buckets consumidos pelo componente `next/image` também precisam estar nos `remotePatterns` de `next.config.ts`.

## Migrações em produção

O deploy **não aplica migrações**. Um push na `main`, inclusive por merge, já inicia a publicação. O Drizzle pode consultar uma coluna nova mesmo quando ela é opcional.

- **Adicionar coluna ou tabela:** antes do merge ou push, leve o SQL revisado de `src/lib/db/migrations/` à Droplet, aplique-o e confira a estrutura no banco `donation`. A versão em produção precisa continuar funcionando durante a mudança. Só então publique o código que usa a estrutura nova.
- **Remover coluna ou tabela:** publique primeiro uma versão que não a utilize. Confirme que a versão anterior não está mais em uso e considere o rollback antes da remoção.

Use uma das opções abaixo. Trabalhe em uma pasta de preparação separada do clone de produção. O clone ainda não tem os arquivos novos e o deploy o redefine para `origin/main`. A chave do CI só dispara deploy. Para migrar, use acesso administrativo autorizado.

**Opção A — psql no container do Postgres (recomendada)**

Defina `SQL_FILE` com o caminho do SQL revisado na Droplet, `POSTGRES_CONTAINER` com o container do Postgres e `POSTGRES_USER` com o usuário autorizado a executar DDL.

```bash
docker exec -i "$POSTGRES_CONTAINER" psql -X -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d donation < "$SQL_FILE"
```

Confira a saída e a definição resultante. Uma falha pode deixar comandos anteriores aplicados. O psql não atualiza o histórico do Drizzle. Prefira SQL aditivo e idempotente (`IF NOT EXISTS`) e confira o histórico antes de alternar métodos.

**Opção B — Drizzle na rede `internal`**

Prepare uma cópia limpa do commit revisado, com o SQL, os metadados e o lockfile. Antes de executar, confira **todas** as migrações pendentes e o destino de `DATABASE_URL_MIGRATE` (se definido, prevalece sobre `DATABASE_URL`). Aponte `DEPLOY_PATH` para o clone com o ambiente de produção e rode o comando da pasta de preparação, sem copiar o arquivo de segredos.

```bash
docker run --rm -v "$PWD":/app -w /app node:22-alpine npm ci &&
docker run --rm --network internal --env-file "${DEPLOY_PATH:?}/.env" \
  -v "$PWD":/app -w /app node:22-alpine \
  npm run db:migrate
```

## Deploy manual e rollback

```bash
# Deploy manual (na Droplet, na raiz do repo):
bash scripts/deploy.sh

# Rollback para um commit anterior:
git fetch origin
git reset --hard <sha-estável>
docker compose -f compose.traefik.yaml up -d --build
# (ou reverta o commit na main e deixe o CI fazer o deploy)
```

Logs e status:

```bash
docker compose -f compose.traefik.yaml ps
docker compose -f compose.traefik.yaml logs -f donation
```
