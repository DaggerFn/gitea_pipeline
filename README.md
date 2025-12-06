# Gitea Docker Compose

Este repositório contém uma configuração Docker Compose para executar um servidor Gitea auto-hospedado, um banco de dados PostgreSQL e um runner para CI/CD (ações/execuções), com persistência de dados em volumes locais.

## Visão Geral

- Serviço `server` (container `gitea`): executa o Gitea (interface web e SSH para git).
- Serviço `db`: servidor PostgreSQL (armazenamento de dados do Gitea).
- Serviço `runner` (container `gitea_runner`): executor de actions/CI integrado ao Gitea.
- Rede docker definida: `gitea_net` (nome interno da rede: `gitea`).

Os dados persistentes são montados em diretórios locais:

- `./gitea_data` — dados do Gitea (repositórios, attachments, indexers, etc.).
- `./postgres_data` — dados do PostgreSQL.
- `./runner_data` — dados do runner.

## Estrutura do projeto

Veja os principais arquivos e diretórios na raiz do projeto:

- `docker-compose.yml` — definição dos serviços (Gitea, Postgres, Runner).
- `runner-config.yaml` — arquivo de configuração montado no runner.
- `gitea_data/` — dados internos do Gitea (persistidos).
- `postgres_data/` — dados do banco Postgres.
- `runner_data/` — dados do runner.

## Ports expostas

- Gitea (web): `3000` (mapeado para `3000` do host).
- Gitea (SSH): `222` no host mapeado para `22` do container (use `ssh -p 222 git@localhost`).

## Variáveis e configuração importantes

As variáveis de ambiente definidas no `docker-compose.yml` já estão ajustadas para uso local:

- Banco:
  - `POSTGRES_USER=gitea`
  - `POSTGRES_PASSWORD=gitea`
  - `POSTGRES_DB=gitea`

- Gitea (conexão com DB):
  - `GITEA__database__DB_TYPE=postgres`
  - `GITEA__database__HOST=db:5432`
  - `GITEA__database__NAME=gitea`
  - `GITEA__database__USER=gitea`
  - `GITEA__database__PASSWD=gitea`

- Runner:
  - `GITEA_INSTANCE_URL=http://server:3000` (apontando para o serviço `server` na mesma rede)
  - `GITEA_RUNNER_NAME` e `GITEA_RUNNER_REGISTRATION_TOKEN` definidos no `docker-compose.yml`
  - `CONFIG_FILE=/config.yaml` aponta para o arquivo montado `./runner-config.yaml`

> Segurança: o token do runner está incluído no `docker-compose.yml`. Para produção, mova segredos para variáveis de ambiente externas, `.env` ou um gerenciador de segredos, e nunca comite tokens públicos.

## Como subir o ambiente

1. Certifique-se de ter Docker e Docker Compose instalados no host.
2. Na raiz do projeto, rode:

```bash
docker compose up -d
```

3. Verifique os logs (exemplo para o Gitea):

```bash
docker compose logs -f server
```

4. Acesse a interface web do Gitea em `http://localhost:3000`.

5. Para acessar via SSH (git):

```bash
ssh -p 222 git@localhost
```

## Parar e remover containers

```bash
docker compose down
```

Se quiser remover volumes persistentes (atenção: isso exclui dados):

```bash
docker compose down -v
```

## Backup e restauração rápida

- Backup dos dados do Gitea:

```bash
tar -czvf gitea_data-backup-$(date +%F).tgz gitea_data/
```

- Backup do Postgres (dump):

```bash
docker compose exec db pg_dump -U gitea gitea > pg_dump_gitea_$(date +%F).sql
```

- Restaurar dados do Gitea (exemplo):

```bash
tar -xzvf gitea_data-backup-YYYY-MM-DD.tgz -C ./
```

## Observações e boas práticas

- Permissões: os volumes montados podem precisar que o usuário do host (UID/GID `1000`) possua permissão, conforme variáveis `USER_UID` e `USER_GID` definidas para o container do Gitea.
- Atualizações: para atualizar a imagem do Gitea, pare os containers e execute `docker compose pull server && docker compose up -d server`.
- TLS/HTTPS: para produção, coloque um proxy reverso (nginx/caddy) com TLS na frente do Gitea ou use um Load Balancer com certificados válidos.
- Segurança: extrair secrets do `docker-compose.yml` para `.env` ou um gerenciador de segredos antes de publicar o repositório.

## Onde procurar problemas

- Logs do Gitea: `docker compose logs server`.
- Logs do Postgres: `docker compose logs db`.
- Logs do runner: `docker compose logs runner`.

## Personalização

- Para alterar portas, edite a seção `ports` em `docker-compose.yml`.
- Para apontar o runner para um Gitea externo, ajuste `GITEA_INSTANCE_URL` e `GITEA_RUNNER_REGISTRATION_TOKEN` com os valores corretos.

## Contato / Informações adicionais

Este README é um ponto de partida. Se quiser, eu posso:

- adicionar instruções de migração/restore mais detalhadas;
- extrair configurações sensíveis para um `.env` e atualizar o `docker-compose.yml`;
- incluir exemplos de configuração do Nginx/Caddy para TLS.

---

Gerado automaticamente com base nos arquivos `docker-compose.yml` e `runner-config.yaml` presentes no projeto.
