# Check Fácil

PWA de gestão de festas e eventos com check-in e check-out de convidados. O organizador monta a festa e a lista de convidados, a equipe confirma a entrada e a saída na portaria, e os avisos saem por WhatsApp e notificação push.

Desenvolvido pela [Forja Corp](https://github.com/ForjaCorp) para um espaço de festas infantis.

## O que o sistema faz

- **Festas**: o espaço cria a festa, o organizador completa os dados (convidados, fornecedores, playlist) por um link enviado por WhatsApp.
- **Check-in e check-out**: a equipe registra a chegada e a saída de cada convidado, e o responsável recebe a confirmação.
- **Convite e confirmação**: o convidado confirma presença, de adulto ou de criança, por um fluxo público, sem criar conta.
- **Perfil familiar**: a família cadastra os filhos uma vez e reaproveita os dados nas próximas festas. A recuperação é protegida por código de uso único (OTP) enviado por WhatsApp. O fluxo está descrito em [docs/FLUXO_PERFIL_FAMILIAR_CONVIDADOS.md](docs/FLUXO_PERFIL_FAMILIAR_CONVIDADOS.md).
- **Eventos do espaço**: eventos abertos e temáticos, com divulgação e link de compra. Planejamento em [docs/planejamento-eventos-espaco-notificacoes.md](docs/planejamento-eventos-espaco-notificacoes.md).
- **Notificações**: Web Push no aparelho e mensagens de WhatsApp pela Evolution API, com lembretes agendados (`node-cron`).
- **Exportação**: listas de convidados em planilha (`exceljs`).
- **Painel da equipe**: gestão de administradores, eventos e playlists.

## Stack

| Área | Tecnologia |
| :--- | :--- |
| Monorepo | Yarn 4 (workspaces), Turborepo, TypeScript, ESLint, Prettier, Husky + lint-staged |
| Frontend (`client/`) | React 19, Vite 6, Tailwind CSS 4, shadcn/ui (Radix), TanStack Query, React Hook Form + Zod, React Router 7, PWA (`vite-plugin-pwa`) |
| Backend (`server/`) | Node.js, Express 5, Sequelize 6, MySQL, JWT, `web-push` |
| Mensageria | [Evolution API](https://github.com/EvolutionAPI/evolution-api) (WhatsApp), serviço em `server/src/services/whatsappService.js` |
| Infra (`infra/`) | Docker, Docker Compose, deploy pelo [Coolify](https://coolify.io/) |

A documentação do frontend (componentes, rotas, hooks e convenções) está em [docs/FRONTEND.md](docs/FRONTEND.md).

## Estrutura

```text
client/   PWA (interface da equipe, do organizador e do convidado)
server/   API REST, modelos Sequelize, jobs agendados e serviços
infra/    Dockerfile, docker-compose e init.sql com o schema de referência
docs/     planejamento, fluxos e documentação do frontend
```

## Como rodar

Requisitos: Node.js 22 ou superior, Yarn 4, MySQL (ou Docker) e, para o envio de mensagens, uma instância da Evolution API.

```bash
git clone https://github.com/ForjaCorp/checkFacil.git
cd checkFacil
yarn install
```

Crie o banco antes de subir (o `sync` cria as tabelas, não o schema):

```sql
CREATE DATABASE checkfacil_db;
```

Crie `server/.env`:

```env
PORT=3001
DB_HOST=localhost
DB_PORT=3306
DB_USER=usuario
DB_PASSWORD=senha
DB_NAME=checkfacil_db
JWT_SECRET=troque_por_um_segredo_longo

# Opcionais: sem elas o sistema roda, mas não envia WhatsApp
EVOLUTION_API_URL=https://sua-evolution-api
EVOLUTION_API_KEY=sua_chave
EVOLUTION_INSTANCE_NAME=nome_da_instancia

# Base dos links enviados por WhatsApp
FRONT_URL=http://localhost:5173
```

Para o Web Push, defina também `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` e, opcionalmente, `VAPID_SUBJECT`. Sem as duas primeiras, o push fica desligado.

Crie `client/.env.development` com os e-mails que liberam as opções de administrador na interface. Repita os mesmos valores em `client/.env.production` para o build.

```env
VITE_ADM_EMAIL_1=admin1@exemplo.com
VITE_ADM_EMAIL_2=admin2@exemplo.com
```

Suba tudo em modo de desenvolvimento, a partir da raiz:

```bash
yarn dev
```

## Scripts

Execute sempre a partir da raiz.

| Comando | O que faz |
| :--- | :--- |
| `yarn dev` | frontend e backend com hot-reload |
| `yarn build` | build de todos os pacotes |
| `yarn lint` / `yarn lint:fix` | verifica / corrige o lint |
| `yarn format` / `yarn format:check` | formata / verifica a formatação |
| `yarn workspace @checkfacil/server sync` | cria as tabelas que faltam |
| `yarn workspace @checkfacil/server sync --alter` | ajusta as colunas existentes aos modelos |
| `yarn docker:build` / `docker:up` / `docker:down` | testa a imagem de produção localmente |

O projeto usa `sequelize.sync()`, sem migrations. O `--alter` não apaga tabelas nem dados, mas revise o diff antes de aplicá-lo em produção. O schema completo de referência está em [infra/init.sql](infra/init.sql).

## Qualidade

- Hook de pre-commit (Husky + lint-staged) roda `eslint --fix` e `prettier --write` nos arquivos alterados.
- Ainda não há testes automatizados nem pipeline de CI. O `test` do servidor é um placeholder.

## Deploy

A produção roda em Docker, orquestrada pelo Coolify a partir de [infra/docker-compose.yml](infra/docker-compose.yml). O `FRONT_URL` e as credenciais do banco, do JWT e da Evolution API entram como variáveis de ambiente do Coolify.

## Contribuindo

Abra uma issue ou um pull request. A `main` recebe alterações por PR.

## Licença

Ainda não definida. Sem uma licença, o código fica visível, mas todos os direitos continuam reservados à Forja Corp.
