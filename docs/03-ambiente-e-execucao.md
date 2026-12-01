# 3. Ambiente e execução

O projeto foi pensado para rodar em Docker. Não é necessário instalar Java, Node ou MySQL na máquina.

## Pré-requisitos

- Docker com o plugin Docker Compose.
- Bash para executar o `script.sh`: terminal Linux ou macOS, ou Git Bash no Windows.
- Opcional: [just](https://github.com/casey/just) para os atalhos do `justfile` e a extensão Dev Containers do VS Code.

## Primeira execução

1. Crie os Dockerfiles. `backend/Dockerfile` e `frontend/Dockerfile` não são versionados; copie o conteúdo de cada `Dockerfile.template`:

   ```bash
   cp backend/Dockerfile.template backend/Dockerfile
   cp frontend/Dockerfile.template frontend/Dockerfile
   ```

2. Na raiz do projeto, execute o assistente:

   ```bash
   bash script.sh
   ```

   Ele pergunta os dados abaixo, grava o arquivo `.env` e executa `docker compose up --build -d`.

   | Pergunta | Variável | Se ficar em branco |
   |----------|----------|--------------------|
   | Usuário do banco | `MYSQL_USER` | |
   | Senha do usuário | `MYSQL_PASSWORD` | |
   | Senha do root | `MYSQL_ROOT_PASSWORD` | |
   | Porta do banco | `MYSQL_PORT` | 3306 |
   | Usuário do Silo | `MINIO_USERNAME` | |
   | Senha do Silo | `MINIO_PASSWORD` | |
   | Porta da API do Silo | `MINIO_API_PORT` | 9000 |
   | Porta do painel do Silo | `MINIO_DASHBOARD_PORT` | 9001 |
   | Token de autenticação do Silo | `MINIO_WEBHOOK_TOKEN` | informe um valor |
   | Porta do backend | `BACK_PORT` | 8080 |
   | Segredo JWT | `JWT_SECRET` | o script gera um |
   | E-mail remetente | `MAIL_USERNAME` | |
   | Senha do e-mail | `MAIL_PASSWORD` | |
   | Porta do frontend | `FRONT_PORT` | 5173 |

   O `JWT_SECRET` precisa estar em Base64 e ter pelo menos 32 bytes depois de decodificado. O comando `openssl rand -base64 32` gera um valor adequado, e o mesmo serve para o token do Silo.

   O script não mostra a saída do `docker compose`. Se os contêineres não subirem, rode `docker compose up --build` diretamente para ver o motivo.

3. Confira se os contêineres estão ativos com `docker ps`.

## Endereços (portas padrão)

| Serviço | URL |
|---------|-----|
| Frontend | http://localhost:5173 |
| API | http://localhost:8080 |
| Swagger | http://localhost:8080/swagger-ui/index.html |
| Painel do Silo | http://localhost:9001 |
| MySQL | `localhost:3306` |
| Depurador Java | `localhost:5005` |

## Usuários iniciais

Na primeira subida, se não existir nenhum usuário, o `DataInitializer` cria:

| E-mail | Perfil | Senha |
|--------|--------|-------|
| `admin@gmail.com` | `ADMIN` | `123456aA` |
| `glauco@gmail.com` | `PROFESSOR` (leciona Matemática) | `123456aA` |

Em seguida o `DemoDataSeeder`, ligado por padrão, cria alunos, funcionários, disciplinas, turmas, salas, aulas e chamadas de demonstração, desde que ainda não exista nenhum aluno. Para desligá-lo, defina `CLASSIFY_SEED_DEMO=false`.

Ao cadastrar entidades com CPF, use um CPF válido (um gerador online resolve), porque o sistema valida os dígitos.

## Comandos do dia a dia

Sem o `just`, use o `docker compose` equivalente.

| Comando | Equivalente | O que faz |
|---------|-------------|-----------|
| `just up` | `docker compose up -d` | Sobe tudo |
| `just down` | `docker compose down` | Para tudo e mantém os dados |
| `just clear` | `docker compose down -v` | Para tudo e apaga os volumes (banco e arquivos) |
| `just build` | `docker compose up --build -d` | Reconstrói as imagens |
| `just front` | `docker compose up -d frontend` | Sobe só o frontend |
| `just db` | `docker compose up -d db` | Sobe só o banco |
| `just back` | `docker compose up -d db backend` | Sobe banco e backend |
| `just log-b` | `docker compose logs -f backend` | Acompanha o log do backend |
| `just ps` | `docker ps -a` | Lista os contêineres |
| `just doc` | | Mostra a URL do Swagger |
| `just script` | `bash script.sh` | Roda o assistente de novo e sobrescreve o `.env` |
| `just clear-all` | | Remove imagens e volumes de todo o Docker, não só os do projeto |

O `justfile` lê o `.env` automaticamente.

## Desenvolvimento com recarga automática

Em desenvolvimento o código é montado dentro dos contêineres. No frontend, `./frontend/src` é montado e o Vite atualiza o navegador ao salvar um arquivo. No backend, `./backend` é montado e o Spring DevTools reinicia a aplicação quando o código é recompilado, com o depurador na porta 5005.

Mudanças em `pom.xml`, `package.json` ou nos Dockerfiles exigem `just build`. Mudanças fora de `frontend/src` (como `vite.config.ts` ou `index.html`) também.

## Dev Containers

Permitem usar o JDK e o Node que já estão nas imagens, sem instalar nada localmente.

1. Abra o VS Code na raiz do projeto e instale a extensão Dev Containers.
2. Pressione `Ctrl+Shift+P` e escolha "Dev Containers: Reopen in Container".
3. Selecione backend ou frontend.

O contêiner do backend instala as extensões `vscjava.vscode-java-pack` e `vmware.vscode-spring-boot`. Para o frontend a extensão não é necessária, porque a recarga automática já funciona pelo volume.

## Acessando o banco

Em um cliente SQL (DBeaver, Workbench etc.), use host `localhost`, a porta definida em `MYSQL_PORT`, o usuário e a senha informados no script, e o banco `classify`. O banco é criado automaticamente pela URL de conexão (`createDatabaseIfNotExist=true`).

## Rodando sem Docker

Não há instruções oficiais para isso. Em resumo, o backend precisa de JDK 21, MySQL, um servidor S3 compatível e as variáveis de [Configuração](04-configuracao.md), e roda com `./mvnw spring-boot:run` dentro de `backend/`. O frontend usa `npm install` e `npm run dev` dentro de `frontend/`, com `VITE_API_URL` apontando para a API.

## Cliente HTTP

Para testar a API no Postman ou no Insomnia, faça `POST /auth/login` com `{"email": "...", "password": "..."}` e use o `accessToken` retornado como Bearer token. Nas requisições com corpo JSON, envie `Content-Type: application/json`; sem esse cabeçalho a API responde 415.
