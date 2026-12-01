# 8. Segurança e autenticação

A API não mantém sessão: toda requisição protegida leva `Authorization: Bearer <token>`. O CSRF fica desativado por isso, as senhas são guardadas com BCrypt (custo 12) e os tokens são JWT assinados com HMAC. A autorização acontece em duas camadas: as regras por URL do `SecurityConfig` e o escopo por registro do `AccessScopeService`.

## Tokens

O `JwtService` gera todos os tokens com a mesma chave. O campo `token_type` impede que um tipo seja usado no lugar de outro.

| Tipo | `token_type` | Conteúdo | Validade padrão | Uso |
|------|--------------|----------|-----------------|-----|
| Acesso | `access` | e-mail (`sub`) e perfil (`role`) | 8 h | Cabeçalho `Authorization` |
| Refresh | `refresh` | e-mail | 7 dias | `POST /auth/refresh` |
| Redefinição de senha | `password_reset` | e-mail e uma impressão digital do hash da senha | 30 min | Link do e-mail |
| Solicitação de aula | `schedule_request` | uuid do aluno, disciplina/professor e horário | até o horário pedido | Links de aceitar e recusar |

O token de redefinição leva uma impressão digital da senha atual (SHA-256 do hash BCrypt). Quando a senha muda, o hash muda e o link deixa de valer, o que o torna de uso único na prática.

O perfil vai dentro do token de acesso, então uma mudança de perfil vale a partir do próximo token. O `POST /auth/refresh` confere se o usuário continua ativo e devolve um novo token de acesso. Trocar o `JWT_SECRET` invalida todos os tokens existentes.

## Login e senhas

`POST /auth/login` procura o usuário pelo e-mail e responde 401, com mensagem em português, nos seguintes casos: conta que ainda não definiu senha, e-mail ou senha incorretos, funcionário ou aluno excluído, e perfil não reconhecido. Em caso de sucesso devolve `accessToken` e `refreshToken`.

| Endpoint | Público | Descrição |
|----------|---------|-----------|
| `POST /auth/login` | sim | Login |
| `POST /auth/refresh` | sim | Novo token de acesso a partir do refresh token |
| `POST /auth/first-access` | sim | Define a senha de uma conta que ainda não tem senha e devolve os tokens |
| `POST /auth/forgot-password` | sim | Envia o link de redefinição por e-mail. Responde 204 mesmo que o e-mail não exista |
| `POST /auth/reset-password` | sim | Troca a senha com o token do e-mail e devolve os tokens |

A senha deve ter pelo menos 8 caracteres, com letra maiúscula, minúscula e número (`UserService.validatePasswordRules`). A troca de senha de um usuário logado, em `PUT /employee/me/password`, exige a senha atual e uma nova diferente dela.

## Permissões por URL

As regras do `SecurityConfig` são avaliadas na ordem abaixo, e a primeira que casa vale. Legenda: A é administrador, P é professor e E é estudante.

| # | Método e caminho | Quem |
|---|------------------|------|
| 1 | `POST /auth/login`, `/auth/refresh`, `/auth/first-access`, `/auth/forgot-password`, `/auth/reset-password` | público |
| 2 | `GET /user/**` (inclui `/user/me` e `/user/default-theme`) | A, P, E |
| 3 | `/swagger-ui/**`, `/swagger-ui.html`, `/v3/api-docs/**` | público |
| 4 | `GET /student/me` e `/student/me/**` | E |
| 5 | `/user/me/avatar` e `/user/me/avatar/**` | A, P, E |
| 6 | `PUT /employee/me/password` | A, P, E |
| 7 | `PUT /student/me/telephone` | E |
| 8 | `/employee/me` e `/employee/me/**` | A, P |
| 9 | `POST /student/me/messages` e `/student/me/schedule-requests` | E |
| 10 | `/classsession/requests/**` | A, P |
| 11 | `GET /student/**` | A, P |
| 12 | demais `/student/**` | A |
| 13 | `/classsession/**` | A, P, E (o service restringe) |
| 14 | `/class/**` e `/attendance/**` | A, P |
| 15 | `GET /subjectteacher/**` e `GET /classroom/**` | A, P, E |
| 16 | `GET /subject/**` | A, P |
| 17 | `GET /employee/*/availability` | A, P, E |
| 18 | `/form/**` | A, P, E (o service restringe) |
| 19 | qualquer outra rota | A |

Na prática, o cadastro de funcionários, perfis, auditoria, a escrita em disciplinas, vínculos e salas, e a alteração do tema padrão são exclusivos do administrador. Uma rota nova só fica disponível a professores e alunos depois de ganhar uma regra antes da número 19.

## Escopo por registro

O `AccessScopeService` complementa as regras de URL:

| Perfil | Acesso |
|--------|--------|
| Administrador (e rotinas internas, sem usuário) | Tudo |
| Professor | Aulas dele, turmas dessas aulas, alunos dessas aulas e turmas, disciplinas que leciona e formulários dele |
| Estudante | Aulas individuais dele e aulas das turmas dele, o próprio perfil e frequência, e formulários enviados a ele |

Os principais métodos são `sessionVisibility()` e `sessionVisibilitySpec(...)` para listagens, e `requireOwnsSession`, `requireCanViewSession`, `requireCanViewStudent`, `requireCanViewClass` e `requireTeacherOrAdmin` para operações sobre um registro. Uma violação lança `AccessDeniedException`, que a API devolve como 403 com a mensagem em português. Ao criar um service novo, sobrescreva `accessSpecification()` para as listagens e chame os métodos `require*` nas operações por id.

## CORS

O `SecurityConfig` lê as origens de `CORS_ALLOWED_ORIGINS` (lista separada por vírgulas). Os métodos permitidos são GET, POST, PUT, DELETE e OPTIONS, e os cabeçalhos permitidos são `Authorization`, `Content-Type`, `Accept` e `X-Requested-With`. Cookies não são usados.

## Webhook do Silo

O endpoint `POST /form/finish-upload` recebe o aviso de upload concluído. Ele compara o cabeçalho `Authorization` com um token compartilhado com o Silo, definido por `MINIO_WEBHOOK_TOKEN`.

## Dados sensíveis

O `.env` não é versionado e contém as senhas do banco, do SMTP e do Silo e o segredo JWT. As senhas dos usuários ficam com BCrypt. O CPF é gravado como texto de 11 dígitos. As fotos de avatar ficam no banco e só são servidas ao próprio dono, por `/user/me/avatar/photo`.

## Antes de publicar em um servidor

- Gerar um novo `JWT_SECRET` e guardá-lo fora do repositório.
- Desligar o seed de demonstração (`CLASSIFY_SEED_DEMO=false`) e trocar ou remover os usuários iniciais.
- Ajustar `CORS_ALLOWED_ORIGINS`, `APP_URL` e `VITE_API_URL` para os endereços reais, com HTTPS.
- Decidir se o Swagger (`/swagger-ui/**` e `/v3/api-docs/**`) continuará público.
- Desativar o DevTools, o `show-sql` e a porta de depuração 5005.
- Rever as opções `useSSL=false` e `allowPublicKeyRetrieval=true` da URL do banco se ele ficar fora da rede interna.
- Considerar limites de tentativas para login e recuperação de senha.
