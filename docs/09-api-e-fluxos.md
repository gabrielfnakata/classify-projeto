# 9. API e fluxos de negócio

O contrato detalhado de cada endpoint (corpos, parâmetros e respostas) está no Swagger gerado pelo springdoc, em `http://localhost:<BACK_PORT>/swagger-ui/index.html`, com o JSON em `/v3/api-docs`. Este documento é um mapa para se orientar na API e entender os fluxos principais.

## Convenções

- Corpo e resposta em JSON, exceto no envio de arquivos (`multipart/form-data`) e nos downloads de planilha e foto.
- Os recursos são identificados por `uuid` nas URLs. A exceção são as rotas `undo-delete/{id}`, que usam o id numérico.
- As listagens aceitam `page` (a partir de 0), `size` e `sort`, além de filtros específicos por query string. Sem `page` e `size`, a resposta não é paginada. A resposta paginada tem este formato:

  ```json
  { "content": [], "page": 0, "size": 10, "totalElements": 0, "totalPages": 0, "first": true, "last": true }
  ```

- Quando não há resultados, a listagem responde `204 No Content`, sem corpo.
- Os erros seguem o formato `{ "status": 400, "code": "VALIDATION_ERROR", "message": "..." }` (veja [Arquitetura](02-arquitetura.md#respostas-de-erro)).
- A criação responde `201` e a exclusão responde `204`.

## CRUD genérico

O `AbstractController` fornece as mesmas cinco operações para `/subject`, `/subjectteacher`, `/classroom`, `/class`, `/classsession`, `/student`, `/employee`, `/role` e `/attendance`:

| Método | Caminho | Ação |
|--------|---------|------|
| GET | `/{recurso}` | Lista paginada, com filtros |
| GET | `/{recurso}/{uuid}` | Detalhe |
| POST | `/{recurso}` | Cria |
| PUT | `/{recurso}/{uuid}` | Atualiza |
| DELETE | `/{recurso}/{uuid}` | Exclui (lógica para aluno e funcionário, definitiva para os demais) |

`RoleController` troca o detalhe por `GET /role/{id}`, com o nome do perfil. `/user` não é um CRUD: só existe `/user/me` e as rotas de avatar e tema.

## Endpoints específicos

### Autenticação (`/auth`)

`POST /login`, `/refresh`, `/first-access`, `/forgot-password` e `/reset-password`, todos públicos. Detalhes em [Segurança e autenticação](08-seguranca-e-autenticacao.md).

### Usuário atual (`/user`)

| Método | Caminho | Descrição |
|--------|---------|-----------|
| GET | `/user/me` | Dados do usuário logado |
| GET, PUT | `/user/default-theme` | Tema padrão global (o PUT é só do administrador) |
| GET | `/user/me/avatar` | Dados do avatar |
| GET | `/user/me/avatar/photo` | Foto do avatar |
| PUT | `/user/me/avatar/preset` | Escolhe um avatar predefinido |
| PUT | `/user/me/avatar/photo` | Envia a foto (`multipart`, campo `file`) |
| DELETE | `/user/me/avatar` | Remove o avatar |

### Funcionários (`/employee`)

| Método | Caminho | Descrição |
|--------|---------|-----------|
| GET, PUT | `/employee/me` | Perfil do próprio usuário (administrador e professor) |
| PUT | `/employee/me/password` | Troca de senha (todos os perfis) |
| GET, POST, DELETE | `/employee/me/availability[/{uuid}]` | Disponibilidade própria |
| GET, POST, DELETE | `/employee/{uuid}/availability[/{availabilityUuid}]` | Disponibilidade de um professor (leitura para todos, escrita do administrador) |
| GET | `/employee/template`, `/employee/export` | Planilha modelo e exportação |
| POST | `/employee/import/preview`, `/employee/import` | Importação por planilha |
| PUT | `/employee/undo-delete/{id}` | Restaura um funcionário excluído |

### Alunos (`/student`)

| Método | Caminho | Descrição |
|--------|---------|-----------|
| GET | `/student/me`, `/me/schedule`, `/me/attendance` | Dados, agenda e frequência do aluno logado |
| PUT | `/student/me/telephone` | Atualiza o próprio telefone |
| POST | `/student/me/schedule-requests` | Solicita uma aula (e-mail ao professor) |
| POST | `/student/me/messages` | Envia um recado ao professor (e-mail) |
| GET | `/student/options` | Lista resumida para seletores |
| GET | `/student/{uuid}/schedule`, `/attendance`, `/forms` | Agenda, frequência e formulários de um aluno |
| POST, PUT | `/student/{uuid}/guardians[/{guardianUuid}]` | Responsáveis |
| PUT | `/student/undo-delete/{id}` | Restaura um aluno excluído |
| GET, POST | `/student/template`, `/export`, `/import/preview`, `/import` | Planilhas |

### Turmas (`/class`)

`GET /class/options`, `GET /class/{uuid}/history` (evolução do número de alunos), `POST /class/{uuid}/students` e `DELETE /class/{uuid}/students/{studentUuid}`.

### Aulas (`/classsession`)

| Método | Caminho | Descrição |
|--------|---------|-----------|
| PUT | `/classsession/{uuid}/status` | Cancela ou reativa uma aula |
| PUT | `/classsession/status/batch` | Cancela ou reativa várias aulas, como uma recorrência inteira |
| POST | `/classsession/delete/batch` | Exclui várias aulas (POST porque DELETE com corpo tem suporte irregular) |
| GET | `/classsession/summary?groupBy=` | Resumo de aulas por agrupamento |
| GET | `/classsession/filter` | Filtros específicos (parâmetros no Swagger) |
| GET | `/classsession/requests/preview?token=` | Mostra uma solicitação recebida por e-mail |
| POST | `/classsession/requests/accept`, `/decline` | O professor responde à solicitação |

### Chamada (`/attendance`)

`GET /attendance/status` mostra a situação da chamada de todas as aulas, `GET /attendance/session/{sessionUuid}` lista os alunos de uma aula e `PUT /attendance/session/{sessionUuid}` grava a chamada inteira.

### Formulários (`/form`)

| Método | Caminho | Quem usa | Descrição |
|--------|---------|----------|-----------|
| POST | `/form` | professor | Cria um formulário com suas perguntas |
| GET | `/form` | professor e aluno | Lista os formulários do usuário (paginado) |
| GET | `/form/{uuid}` | todos | Estrutura do formulário |
| POST | `/form/send/students`, `/form/send/class` | professor | Envia a alunos ou a uma turma |
| GET | `/form/{formId}/submissions` | professor | Respostas recebidas, com filtro por nome do aluno |
| PUT | `/form/submission-start/{uuid}` | aluno | Marca o início do preenchimento |
| POST | `/form/upload-url` | aluno | Pede uma URL pré-assinada para enviar um arquivo |
| PUT | `/form/submit-form/{uuid}` | aluno | Envia as respostas |
| PUT | `/form/correct-form-question` | professor | Corrige uma resposta (certa ou errada, com comentário) |
| PUT | `/form/give-score` | professor | Conclui a correção com a nota |
| POST | `/form/form-correction` | professor | Registra a correção (`FormCorrectionCreateDTO`) |
| POST | `/form/finish-upload` | Silo | Webhook de upload concluído |

### Auditoria (`/audit`)

Restrita ao administrador. `GET /audit` aceita `tableName`, `registerId`, `operation`, `startDate`, `endDate`, `page` e `size`, e ordena por data decrescente. Também existem `GET /audit/{tableName}` e `GET /audit/{tableName}/{registerId}`.

## Fluxos de negócio

### Cadastro com acesso

Ao cadastrar um funcionário, ou um aluno com conta de acesso, o administrador pode deixar a senha em branco. Nesse caso o backend envia um e-mail de boas-vindas (`WelcomeMailService`) e a pessoa define a senha em `POST /auth/first-access`. A resposta do cadastro traz o campo `welcomeEmailSent`, que diz se o e-mail saiu. O frontend usa essa informação para avisar o administrador (`welcome-email-notice.ts`).

### Recuperação de senha

1. Na tela `/forgot-password`, o usuário informa o e-mail (`POST /auth/forgot-password`).
2. O backend gera um token e envia o link `APP_URL/reset-password?token=...`, válido por 30 minutos.
3. A tela `/reset-password` envia o token e a nova senha para `POST /auth/reset-password`. O backend confere o token, troca a senha e o link deixa de valer.

### Solicitação de aula pelo aluno

```mermaid
sequenceDiagram
    participant A as Aluno
    participant API as Backend
    participant P as Professor
    A->>API: POST /student/me/schedule-requests
    API->>API: valida horário e disponibilidade do professor
    API->>API: gera link assinado
    API-->>P: e-mail com botões Aceitar e Recusar
    P->>API: GET /classsession/requests/preview (logado)
    P->>API: POST /classsession/requests/accept ou /decline
    API->>API: accept cria a aula individual do aluno
    API-->>A: e-mail com a resposta
```

O horário precisa estar no futuro (considerando o fuso da escola), o início deve ser anterior ao fim, o recado tem até 1000 caracteres, e o professor precisa ter e-mail cadastrado e estar disponível naquele horário. O e-mail vai ao professor, com os administradores em cópia e o e-mail do aluno como resposta. Ao aceitar, o professor escolhe a sala, e a aula é criada com o relatório "Aula agendada a pedido do aluno.". O professor precisa estar logado para responder, e o link vale até o horário pedido. O fluxo depende do SMTP configurado.

### Aulas e recorrência

Cada aula pertence a uma turma ou a um aluno, e o banco garante isso. As aulas de uma recorrência compartilham o `recurrence_group_id`, usado pela tela `/attendance/series/:recurrenceUuid` e pelas operações em lote. Cancelar uma aula não a apaga: o `status` passa a `CANCELED`, com o motivo em `cancellation_reason`. A disponibilidade do professor é conferida por `TeacherAvailabilityService.assertAvailable`, e remover um bloco que deixaria aulas futuras fora da disponibilidade é bloqueado. Excluir um aluno ou funcionário cancela as aulas futuras dele.

### Chamada

`GET /attendance/session/{uuid}` devolve os alunos da aula com o status atual, e `PUT` grava a chamada inteira. A ausência aceita `justification_reason` e `justification_note`; a presença não.

### Formulários

```mermaid
stateDiagram-v2
    [*] --> PENDING: professor envia o formulário
    PENDING --> ANSWERED: aluno envia as respostas
    ANSWERED --> CORRECTED: professor corrige e dá a nota
```

O professor cria o formulário com perguntas dos tipos `TEXT`, `SELECT`, `MULTI_SELECT`, `FILE` e `IMAGE`, e o envia a alunos ou a uma turma. Cada aluno recebe uma `form_submission` com status `PENDING`. Nas perguntas de seleção, a resposta já registra se a opção escolhida é a correta. A data limite do formulário vira um `LocalDateTime` à meia-noite da data informada. Os arquivos têm limite de 1 MB para imagens e 5 MB para outros arquivos.

### Upload de arquivos de resposta

```mermaid
sequenceDiagram
    participant N as Navegador
    participant API as Backend
    participant S as Silo
    N->>API: POST /form/upload-url
    API->>S: gera URL pré-assinada (10 min)
    API-->>N: fileUuid e uploadUrl
    N->>S: PUT na uploadUrl com o arquivo
    N->>API: PUT /form/submit-form/{uuid}
    S-->>API: webhook POST /form/finish-upload
    API->>API: confere o tamanho e marca o arquivo como FINISHED ou FAILED
```

O navegador envia o arquivo direto ao Silo, e o backend só guarda os metadados. A chave do objeto é `uuid + "." + nome do arquivo`. Quando o webhook chega, o backend compara o tamanho com o limite do tipo de pergunta: se passar, remove o objeto do bucket e marca `FAILED`; se não, marca `FINISHED`. Como o fluxo envolve três componentes, vale validá-lo de ponta a ponta sempre que o ambiente mudar, em especial o endereço do Silo acessível pelo navegador e o endereço do webhook no `docker-compose.yml`.

### Planilhas

O usuário baixa o modelo (`/template`), envia o arquivo preenchido para a prévia (`/import/preview`), confere as linhas interpretadas e confirma em `/import`, que grava e devolve um resumo.

### Auditoria e restauração

Os services gravam o antes e o depois em `audit`. O administrador consulta em `/audit-logs`, que usa `GET /audit`. Nas exclusões de alunos e funcionários, a tela de registros apagados mostra o `restoreStatus` e chama `undo-delete` quando o registro é `RESTORABLE`.
