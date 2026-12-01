# 7. Banco de dados

O banco é o MySQL 8, com o schema `classify`. As tabelas são definidas em `backend/src/main/resources/schema.sql`.

## Como o esquema é criado

O `schema.sql` é executado a cada subida do backend (`spring.sql.init.mode=always`, comandos separados por `$$`). Cada comando é um `CREATE TABLE IF NOT EXISTS`, então ele cria as tabelas que faltam e não mexe nas existentes. O Hibernate só valida o esquema (`ddl-auto=validate`) e interrompe a subida se uma entidade esperar uma coluna que o banco não tem.

Na prática:

- Para uma tabela nova, basta acrescentá-la ao `schema.sql`.
- Para uma coluna nova em uma tabela existente, atualize o `CREATE TABLE` (para bancos novos) e rode um `ALTER TABLE` nos bancos já criados.
- O `INSERT IGNORE` no final do arquivo cria a linha única de `theme_setting`.
- Para recomeçar do zero em desenvolvimento, use `just clear` e depois `just up`, o que apaga o volume do banco.

Se a equipe quiser versionar as mudanças de esquema, o caminho natural é adotar Flyway ou Liquibase e mover o `schema.sql` para a primeira migração.

## Diagrama

```mermaid
erDiagram
    ROLE ||--o{ USER : "role_id"
    USER |o--o| EMPLOYEE : "user_id"
    USER |o--o| STUDENT : "user_id"
    USER ||--o| USER_AVATAR : "user_id"
    USER ||--o{ AUDIT : "user_id"

    STUDENT }o--o{ GUARDIAN : "student_guardian"
    GUARDIAN }o--o| ADDRESS : "address_id"
    STUDENT }o--o{ CLASS : "student_class"

    TELEPHONE }o--o| STUDENT : "student_id"
    TELEPHONE }o--o| GUARDIAN : "guardian_id"
    TELEPHONE }o--o| EMPLOYEE : "employee_id"

    EMPLOYEE ||--o{ SUBJECT_TEACHER : "employee_id"
    SUBJECT ||--o{ SUBJECT_TEACHER : "subject_id"
    EMPLOYEE ||--o{ TEACHER_AVAILABILITY : "employee_id"

    SUBJECT_TEACHER ||--o{ CLASS_SESSION : "subject_teacher_id"
    CLASSROOM ||--o{ CLASS_SESSION : "classroom_id"
    CLASS ||--o{ CLASS_SESSION : "class_id"
    STUDENT ||--o{ CLASS_SESSION : "student_id"
    CLASS_SESSION ||--o{ ASSESSMENT : "class_session_id"
    CLASS_SESSION ||--o{ ATTENDANCE : "class_session_id"
    STUDENT ||--o{ ATTENDANCE : "student_id"

    EMPLOYEE ||--o{ FORM : "teacher_id"
    FORM ||--o{ FORM_QUESTION : "form_id"
    FORM_QUESTION ||--o{ FORM_QUESTION_OPTION : "question_id"
    FORM ||--o{ FORM_SUBMISSION : "form_id"
    STUDENT ||--o{ FORM_SUBMISSION : "student_id"
    FORM_SUBMISSION ||--o{ FORM_ANSWER : "submission_id"
    FORM_QUESTION ||--o{ FORM_ANSWER : "question_id"
    FORM_QUESTION_OPTION ||--o{ FORM_ANSWER : "option_id"
    FORM_ANSWER ||--o{ FORM_ANSWER_FILES : "answer_id"
```

A tabela `report` guarda o texto do relatório de uma aula e se liga a `class_session` por `report_id`. Na tabela `class_session`, as ligações com turma, aluno e relatório são mantidas pelo modelo JPA. A tabela `theme_setting` é independente e tem uma única linha.

## Tabelas

| Tabela | Finalidade |
|--------|-----------|
| `role` | Perfis. O `id` é o próprio nome (`ADMIN`, `PROFESSOR`, `ESTUDANTE`). |
| `user` | Login: e-mail, senha (BCrypt) e perfil. |
| `employee` | Funcionário (administrador ou professor). CPF obrigatório e único. Tem `is_deleted`. |
| `student` | Aluno. CPF e e-mail únicos e opcionais. Tem `user_id` quando o aluno possui acesso, e `is_deleted`. |
| `guardian` | Responsável do aluno. Tem `is_deleted`. |
| `student_guardian`, `student_class` | Ligações muitos-para-muitos entre aluno e responsável, e entre aluno e turma. |
| `class` | Turma, com nome único de até 25 caracteres. A entidade Java se chama `Class` (`models/Class.java`). |
| `subject` | Disciplina, com descrição única. |
| `subject_teacher` | Quem leciona qual disciplina, com par `employee_id` + `subject_id` único. |
| `classroom` | Sala, com capacidade maior que zero e indicador `is_disabled`. |
| `class_session` | Aula. O início deve ser anterior ao fim, e o `status` é `SCHEDULED` ou `CANCELED`. Cada aula tem uma turma ou um aluno, nunca os dois. O campo `recurrence_group_id` agrupa as aulas de uma recorrência. |
| `attendance` | Chamada, única por aula e aluno. O `status` é `PRESENTE` ou `AUSENTE`, e a justificativa só vale para ausência (`ATESTADO_MEDICO`, `PROBLEMA_FAMILIAR`, `TRANSPORTE` ou `OUTRO`). |
| `assessment`, `report` | Avaliação e relatório de uma aula. |
| `telephone` | Telefone de exatamente um dono (responsável, aluno ou funcionário). O número é único em toda a tabela. |
| `address` | Endereço, usado pelos responsáveis. |
| `teacher_availability` | Blocos semanais de disponibilidade do professor. A sobreposição de blocos é verificada pelo service. |
| `user_avatar` | Avatar predefinido ou foto (`LONGBLOB`), um por usuário. |
| `theme_setting` | Tema padrão global, com `id = 1` garantido por `CHECK`. |
| `audit` | Trilha de auditoria, com os dados anteriores e novos em JSON. |
| `form`, `form_question`, `form_question_option` | Formulário, perguntas e opções. Os tipos de pergunta são `TEXT`, `SELECT`, `MULTI_SELECT`, `FILE` e `IMAGE`. |
| `form_submission` | Formulário enviado a um aluno, único por aluno e formulário. O `status` é `PENDING`, `ANSWERED` ou `CORRECTED`, e há a `score` (nota). |
| `form_answer` | Resposta a uma pergunta. |
| `form_answer_files` | Arquivos de uma resposta, com `status` `PENDING`, `FINISHED` ou `FAILED` e o tamanho. |

## Convenções

As chaves primárias são `id BIGINT UNSIGNED AUTO_INCREMENT`, exceto em `role`, `subject`, `classroom` e `theme_setting`. A maior parte das tabelas de negócio tem uma coluna `uuid BINARY(16)` única, que é o identificador usado pela API. As constraints são nomeadas no formato `tabela_coluna_tipo`, com sufixos `_pk`, `_uk`, `_fk` e `_ck`. Ao executar o `schema.sql` à mão em um cliente SQL, configure o delimitador `$$`.

## Exclusão lógica

Alunos e funcionários não são apagados: a exclusão marca `is_deleted = true`.

- Ao excluir um aluno, o sistema cancela as aulas futuras dele e o remove das turmas. Ao excluir um funcionário, cancela as aulas futuras dele.
- Alunos e funcionários excluídos não conseguem entrar no sistema.
- A restauração é feita por `PUT /student/undo-delete/{id}` ou `PUT /employee/undo-delete/{id}`, apenas para administradores, e usa o `id` numérico, obtido pela tela de registros apagados. Ela reativa o registro, mas não recoloca o aluno nas turmas nem reativa as aulas canceladas.
- A auditoria calcula um `restoreStatus` para cada exclusão: `RESTORABLE` (ainda excluído e é o último registro de exclusão), `RESTORED` ou `UNAVAILABLE`.
- As listagens filtram por exclusão com `getByDeleted(...)` nas Specifications. Consultas novas que usem o repositório diretamente precisam aplicar esse filtro.

As demais entidades (disciplina, sala, turma, usuário) são apagadas de fato, e as chaves estrangeiras impedem a exclusão de registros em uso.

## Auditoria

O `AuditService` grava na tabela `audit` os dados antes e depois de cada alteração, em uma transação separada da operação principal. Hoje isso é feito para usuários, funcionários, alunos, disciplinas, salas e turmas.

A consulta é `GET /audit`, restrita a administradores, com os filtros `tableName`, `registerId`, `operation`, `startDate`, `endDate`, `page` e `size`. As datas são gravadas no fuso `America/Sao_Paulo`.

## Consultas úteis

```sql
-- Usuários e perfis
SELECT email, role_id FROM user ORDER BY id;

-- Registros excluídos logicamente
SELECT id, name FROM employee WHERE is_deleted = 1;
SELECT id, name FROM student  WHERE is_deleted = 1;

-- Últimas operações auditadas
SELECT id, table_name, register_id, operation, date FROM audit ORDER BY id DESC LIMIT 50;

-- Arquivos de formulário ainda não concluídos
SELECT uuid, file_name, status FROM form_answer_files WHERE status <> 'FINISHED';
```

Para exibir um `uuid` em formato legível:

```sql
LOWER(INSERT(INSERT(INSERT(INSERT(HEX(uuid),9,0,'-'),14,0,'-'),19,0,'-'),24,0,'-'))
```

## Backup

O banco fica no volume Docker `db_data` e os arquivos enviados ficam em `silo_data`. O repositório não inclui rotina de backup; veja a seção de backup em [Operação e manutenção](10-operacao-e-manutencao.md). Os comandos `just clear` e `just clear-all` apagam esses volumes.
