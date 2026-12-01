# 10. Operação e manutenção

## Logs

| O que | Como ver |
|-------|----------|
| Backend | `just log-b` ou `docker compose logs -f backend` |
| Frontend (Vite) | `docker compose logs -f frontend` |
| Banco | `docker compose logs -f db` |
| Silo | `docker compose logs -f silo` |

O backend registra em nível `INFO` e imprime o SQL executado, porque `spring.jpa.show-sql` está ligado. Para investigar um erro 500, que a API devolve com uma mensagem genérica, use o depurador na porta 5005 ou acrescente um `log.error` ao `GlobalExceptionHandler`. O pacote da aplicação é `br.com.ifsp.classify`, e é com ele que o nível de log do projeto deve ser configurado.

## Diagnóstico

| Sintoma | Causa provável | O que fazer |
|---------|----------------|-------------|
| O backend cai logo depois de subir | `JWT_SECRET` fora do formato (não é Base64 ou tem menos de 32 bytes) | Gere um novo com `openssl rand -base64 32`, atualize o `.env` e rode `docker compose up -d` |
| `Could not resolve placeholder 'X'` no log | Variável de ambiente obrigatória ausente | Confira o `.env` e o `docker-compose.yml` |
| `Schema-validation: missing column` | A entidade espera uma coluna que o banco não tem | Rode o `ALTER TABLE` correspondente (veja [Banco de dados](07-banco-de-dados.md)) |
| O backend não conecta no MySQL | Banco ainda iniciando, ou credencial errada | Aguarde um pouco (o backend reinicia sozinho) e confira as variáveis `MYSQL_*` |
| Troquei a senha do banco no `.env` e a conexão falhou | O MySQL só lê a senha ao criar o volume | Altere a senha dentro do MySQL ou recrie o volume com `just clear` (apaga os dados) |
| Erro de CORS no navegador | `CORS_ALLOWED_ORIGINS` não coincide com a URL do frontend | Ajuste a variável para a origem exata, com protocolo e porta |
| O frontend chama a URL errada | `VITE_API_URL` incorreta | Corrija no `.env` e reinicie o contêiner do frontend |
| `415 Unsupported Media Type` | Falta o cabeçalho `Content-Type: application/json` | Inclua o cabeçalho |
| Uma listagem volta sem corpo | A API responde 204 quando não há resultados | Trate o 204 como lista vazia |
| Erro 403 em uma tela | O perfil não tem acesso à rota ou ao registro | Confira a tabela de permissões em [Segurança e autenticação](08-seguranca-e-autenticacao.md) |
| Aba aberta há muitas horas passa a falhar | O token de acesso (8 h) expirou | Recarregue a página ou entre de novo |
| Os e-mails não chegam | `MAIL_USERNAME` vazio ou credencial SMTP recusada | Veja [Configuração](04-configuracao.md#e-mail) e procure `E-mail ... não enviado` ou `Falha ao enviar` no log |
| O link do e-mail aponta para a porta errada | `APP_URL` não definida e `FRONT_PORT` diferente do padrão | Defina `APP_URL` no `.env` |
| A alteração no frontend não aparece | Só `frontend/src` é montado no contêiner | Mudanças fora dessa pasta pedem `just build` |
| `script.sh` falha com `\r` ou `command not found` | Fim de linha CRLF (Windows) | Salve o arquivo com LF |
| Porta já em uso | Outro programa usa a porta escolhida | Rode o script de novo com outras portas ou edite o `.env` |

## Testes

O backend tem o teste `CllassifyApplicationTests.contextLoads`, que sobe o contexto do Spring. Por isso ele precisa de MySQL e Silo acessíveis e das variáveis de ambiente, e é mais simples executá-lo dentro do contêiner. No frontend, a verificação é feita por `lint`, `typecheck` e `build`.

```bash
# Backend
cd backend && ./mvnw test

# Frontend
cd frontend
npm run lint
npm run typecheck
npm run build
```

Sugestões para ampliar a cobertura, em ordem de retorno:

1. Testes com `MockMvc` do `SecurityConfig`, com um usuário de cada perfil contra a tabela de [permissões](08-seguranca-e-autenticacao.md).
2. Testes do `AccessScopeService`: o professor vê só o que é dele, e o aluno só o dele.
3. Testes do `JwtService` e do `PasswordResetService` (expiração, tipo de token e link de uso único).
4. Regras de aula: disponibilidade, recorrência, cancelamento em lote e efeito da exclusão de alunos e funcionários.
5. Testes do `FormSubmissionService`, incluindo a confirmação de upload.
6. No frontend, as funções puras de `shared/utils` (`recurrence`, `schedule-blocks`, `session-analytics`, `performance-metrics`, `cpf-formatter`).

Para os testes de integração, um MySQL descartável (por exemplo com Testcontainers) é o mais fiel, porque o esquema usa `CHECK`, `BINARY(16)` e `JSON`.

## Rotina de manutenção

A cada mudança, rode `npm run lint`, `npm run typecheck` e `./mvnw test`, e confira o Swagger se a API mudou. Uma vez por mês vale consultar atualizações das dependências do Maven e do npm e os avisos de segurança. A cada semestre, revise os cadastros de turmas e salas e confira se os backups do banco e do Silo estão sendo gerados.

## Atualização de dependências

No backend, ajuste a versão do `spring-boot-starter-parent` no `pom.xml`, rode `./mvnw clean verify` e teste manualmente o login, o agendamento, a chamada e os formulários. Revise também as versões declaradas à parte: `springdoc-openapi`, `minio`, `jjwt`, `poi-ooxml` e `hibernate-jpamodelgen`. No frontend, use `npm outdated` e `npm update`, e depois `lint`, `typecheck` e `build`. Os componentes de `components/ui/` vêm do shadcn e são atualizados pela CLI, com revisão do diff. Depois de mudar `pom.xml`, `package.json` ou um Dockerfile, rode `just build`.

Antes de publicar o sistema, confira se as versões em uso (Spring Boot 3.5, Node 20 na imagem do frontend, MySQL 8 e a imagem do Silo) ainda recebem correções de segurança. Os projetos publicam seus calendários de suporte, e vale planejar a atualização para as versões vigentes.

## Backup

O repositório não traz rotina de backup. Um mínimo para o banco:

```bash
# Gerar o dump
docker exec db sh -c 'mysqldump -u root -p"$MYSQL_ROOT_PASSWORD" classify' > classify-$(date +%F).sql

# Restaurar
docker exec -i db sh -c 'mysql -u root -p"$MYSQL_ROOT_PASSWORD" classify' < classify-AAAA-MM-DD.sql
```

A variável `$MYSQL_ROOT_PASSWORD` é resolvida dentro do contêiner, que a recebe pelo `env_file`. As fotos de perfil ficam no banco e entram no dump. Os arquivos de resposta dos formulários ficam no volume `silo_data`, no bucket `form.answers`, e podem ser copiados com o volume ou exportados por um cliente S3 como o `mc`.

## Caminho para produção

O repositório entrega um ambiente de desenvolvimento. Para publicar o sistema, a equipe precisa de:

1. Imagens de produção: o backend com `mvn package` e `java -jar`, sem DevTools nem depurador, e o frontend com `npm run build` servido por Nginx ou similar.
2. HTTPS com um proxy reverso, ajustando `APP_URL`, `CORS_ALLOWED_ORIGINS` e `VITE_API_URL` para os domínios reais.
3. Segredos fora do `.env` em texto, em um cofre ou nas variáveis do orquestrador, com um `JWT_SECRET` novo.
4. Um usuário do banco com privilégios mínimos, TLS e backups, e migrações versionadas (Flyway ou Liquibase) no lugar do `schema.sql`.
5. Um endereço público para o Silo, usado nas URLs pré-assinadas, e o webhook apontando para o backend.
6. `CLASSIFY_SEED_DEMO=false` e a troca ou remoção dos usuários iniciais.
7. Observabilidade: log do erro no handler global, um health check (por exemplo, Spring Boot Actuator, que o projeto não inclui hoje) e monitoramento.
8. Os itens da lista de [Segurança e autenticação](08-seguranca-e-autenticacao.md#antes-de-publicar-em-um-servidor).
9. Um pipeline de CI com build, lint e testes a cada pull request.

## Convenções do projeto

As branches levam o nome do ticket (por exemplo `CLA-128`), e a `main` é mesclada na branch de trabalho antes do merge. As mensagens de commit seguem `tipo: descrição` (`feat`, `fix`, `docs`), em português, com o ticket na frente quando existe. O código e as mensagens da interface estão em português, e os identificadores em inglês. Não são versionados `.env`, `Dockerfile` (cópia do template), `node_modules` e `target`.

## Mantendo esta documentação

Atualize o documento correspondente na mesma alteração de código que mudar o comportamento: uma nova variável vai para [Configuração](04-configuracao.md), uma nova rota para [Segurança e autenticação](08-seguranca-e-autenticacao.md) e [API e fluxos](09-api-e-fluxos.md), uma nova tabela para [Banco de dados](07-banco-de-dados.md).
