# 4. Configuração

A configuração vem de variáveis de ambiente. O `script.sh` gera o `.env` na raiz, o `docker-compose.yml` lê esse arquivo e repassa as variáveis aos contêineres, e o `application.properties` do backend as consome por placeholders (`${VAR}`). O `.env` está no `.gitignore` e não deve ser versionado.

## Variáveis do `.env`

| Variável | Usada por | Descrição |
|----------|-----------|-----------|
| `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD` | db, backend | Credenciais do MySQL. O backend usa o usuário comum. |
| `MYSQL_PORT` | db | Porta publicada no host (a interna é 3306). |
| `JWT_SECRET` | backend | Segredo de assinatura dos tokens, em Base64 com pelo menos 32 bytes. |
| `BACK_PORT` | backend, justfile | Porta do backend no host (a interna é 8080). |
| `FRONT_PORT` | frontend, backend | Porta do frontend no host (a interna é 5173). O backend a usa para CORS e links de e-mail. |
| `VITE_API_URL` | frontend | URL da API vista pelo navegador, por exemplo `http://localhost:8080`. |
| `MAIL_USERNAME`, `MAIL_PASSWORD` | backend | Conta SMTP remetente. Sem `MAIL_USERNAME`, o envio de e-mail fica desativado. |
| `MINIO_USERNAME`, `MINIO_PASSWORD` | silo, backend | Usuário e senha raiz do Silo, usados também como chave de acesso do backend. |
| `MINIO_API_PORT`, `MINIO_DASHBOARD_PORT` | silo | Portas publicadas da API S3 e do painel. |
| `MINIO_WEBHOOK_TOKEN` | silo, backend | Token que o Silo envia ao avisar que um upload terminou. |

Depois de editar o `.env`, recrie os contêineres com `docker compose up -d`.

## Variáveis definidas no `docker-compose.yml`

O serviço `backend` recebe, além do `.env`, estas variáveis:

| Variável | Valor | Observação |
|----------|-------|------------|
| `SPRING_DATASOURCE_URL` | `jdbc:mysql://db:3306/classify?createDatabaseIfNotExist=true&characterEncoding=UTF-8&serverTimezone=America/Sao_Paulo&useSSL=false&allowPublicKeyRetrieval=true` | As opções `useSSL=false` e `allowPublicKeyRetrieval=true` servem à rede interna do Docker. |
| `SPRING_DATASOURCE_USERNAME` e `_PASSWORD` | `MYSQL_USER` e `MYSQL_PASSWORD` | |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:${FRONT_PORT}` | Aceita várias origens separadas por vírgula. |
| `MINIO_API_URL` | `http://silo:9000` | Endereço do Silo dentro da rede Docker. |
| `MINIO_ACCESS_KEY` e `MINIO_SECRET_KEY` | `MINIO_USERNAME` e `MINIO_PASSWORD` | |
| `MINIO_INITIALIZER_BUCKETS` | `form.answers` | Buckets criados na subida, separados por vírgula. |

O serviço `silo` recebe a configuração do webhook de notificação (variáveis `MINIO_NOTIFY_WEBHOOK_*`), que aponta para o endpoint de confirmação de upload do backend e usa `MINIO_WEBHOOK_TOKEN` como token.

## Propriedades do `application.properties`

| Propriedade | Variável | Padrão | Função |
|-------------|----------|--------|--------|
| `spring.datasource.*` | `SPRING_DATASOURCE_*` | obrigatória | Conexão com o MySQL |
| `spring.sql.init.mode` e `separator` | | `always` e `$$` | Executa o `schema.sql` a cada subida |
| `spring.jpa.hibernate.ddl-auto` | | `validate` | O Hibernate só valida o esquema |
| `spring.jpa.show-sql` | | `true` | Mostra o SQL no log (útil em desenvolvimento) |
| `spring.profiles.active` | | `dev` | Perfil ativo |
| `spring.devtools.*` | | ligado | Reinício automático (desenvolvimento) |
| `spring.jackson.time-zone` | | `America/Sao_Paulo` | Serialização de datas |
| `classify.timezone` | `CLASSIFY_TIMEZONE` | `America/Sao_Paulo` | Fuso usado pelo `ApplicationClock` |
| `classify.seed.demo` | `CLASSIFY_SEED_DEMO` | `true` | Liga o `DemoDataSeeder` |
| `security.jwt.secret` | `JWT_SECRET` | obrigatória | Chave de assinatura |
| `security.jwt.expiration` | `JWT_EXPIRATION` | 28800000 (8 h) | Validade do token de acesso, em ms |
| `security.jwt.refresh-expiration` | `JWT_REFRESH_EXPIRATION` | 604800000 (7 dias) | Validade do refresh token |
| `security.jwt.password-reset-expiration` | `JWT_PASSWORD_RESET_EXPIRATION` | 1800000 (30 min) | Validade do link de redefinição de senha |
| `security.cors.allowed-origins` | `CORS_ALLOWED_ORIGINS` | obrigatória | Origens permitidas |
| `classify.app-url` | `APP_URL` | `http://localhost:${FRONT_PORT:5173}` | URL do frontend usada nos links dos e-mails |
| `spring.mail.host` e `port` | `MAIL_HOST` e `MAIL_PORT` | `smtp.gmail.com` e `587` | SMTP com STARTTLS |
| `spring.mail.username` e `password` | `MAIL_USERNAME` e `MAIL_PASSWORD` | vazio | Credenciais SMTP |
| `minio.s3.*` | `MINIO_API_URL`, `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY` | obrigatórias | Cliente S3 |
| `minio.initializer.buckets` | `MINIO_INITIALIZER_BUCKETS` | obrigatória | Buckets a criar |
| `minio.webhook.token` | `MINIO_WEBHOOK_TOKEN` | obrigatória | Token do webhook |

As variáveis opcionais (`APP_URL`, `CLASSIFY_TIMEZONE`, `CLASSIFY_SEED_DEMO`, `JWT_*`, `MAIL_HOST`, `MAIL_PORT`) não estão listadas no `docker-compose.yml`, mas o backend carrega o `.env`, então basta acrescentá-las lá.

## E-mail

O servidor SMTP padrão é o do Gmail (`smtp.gmail.com:587`). Contas do Google costumam exigir uma senha de app, com verificação em duas etapas ativada. Para usar outro provedor, defina `MAIL_HOST` e `MAIL_PORT`.

Sem `MAIL_USERNAME`, o `MailService` registra um aviso e não envia nada. Os fluxos que dependem de e-mail (esqueci a senha, solicitação de aula, recado ao professor) respondem que o envio não está configurado, enquanto os cadastros continuam funcionando.

## Gerando o `JWT_SECRET`

```bash
openssl rand -base64 32
```

O backend decodifica o valor com Base64 padrão e exige pelo menos 256 bits. Trocar o segredo invalida todos os tokens já emitidos, inclusive links de redefinição de senha e de solicitação de aula enviados por e-mail.

## Frontend

O frontend lê apenas `VITE_API_URL` (em `services/api.ts`). Variáveis `VITE_*` ficam embutidas no código enviado ao navegador, então não devem guardar segredos.
