# 5. Backend

O pacote raiz é `br.com.ifsp.classify`, em `backend/src/main/java/br/com/ifsp/classify/`.

## Build

```bash
cd backend
./mvnw clean package -DskipTests
./mvnw spring-boot:run          # precisa das variáveis de ambiente de Configuração
```

Dentro do Docker, o comando é `mvn spring-boot:run` com o depurador na porta 5005, definido no `Dockerfile`.

As Specifications usam classes de metamodelo como `Subject_`, geradas pelo `hibernate-jpamodelgen` durante a compilação. Se a IDE não encontrar essas classes, rode `./mvnw compile` uma vez.

## Pacotes

| Pacote | Conteúdo |
|--------|----------|
| `controllers` | Um controller por recurso. Os cadastros herdam `AbstractController`; fluxos específicos (`AuthController`, `FormController`, `AttendanceController`) declaram os próprios endpoints. |
| `services` | Regras de negócio. Os cadastros herdam `AbstractService`. Os formulários ficam em `services/form`. |
| `repositories` | Interfaces Spring Data. Estendem `AbstractRepository`. |
| `specifications` | Filtros dinâmicos de listagem, um por entidade. |
| `models` | Entidades JPA, com getters e setters escritos à mão (o projeto não usa Lombok). |
| `dtos` | `record`s organizados em `create`, `get`, `update`, `filter` e `auth`. |
| `security` | `JwtService`, `JwtAuthFilter`, `UserRole` e `AuthenticatedUser`. |
| `exceptions` | `DtoException` e `ExceptionCode`. |
| `utils` | `ApplicationClock`, `UuidUtils` e `Utils`. |

## Classes de apoio

`AbstractService` implementa `findAll` (aplica o filtro e a `accessSpecification()`), `getById`, `delete` e `getEntityById(uuid)`. Cada subclasse implementa `returnDTO`, `create`, `update` e `createSpecificationFromFilter`.

`AccessScopeService` responde quem está logado e o que essa pessoa pode alcançar. Administrador e rotinas internas, sem usuário autenticado, não têm restrição. Alguns de seus métodos: `isProfessor()`, `currentEmployee()`, `sessionVisibility()`, `requireOwnsSession()` e `requireCanViewStudent()`.

`AuditService` grava inclusões, alterações e exclusões na tabela `audit`, cada uma em transação própria.

`MailService` envia e-mails HTML a partir dos templates de `resources/mail/`, trocando os trechos `{{chave}}` pelos valores. Se o envio falha, devolve `false` em vez de lançar exceção.

`FileStorageService` gera URLs pré-assinadas do Silo, com validade de 10 minutos para upload e 60 minutos para download.

`ApplicationClock` fornece `now()`, `today()` e `toDate()` no fuso configurado.

## Módulos

| Módulo | Controller | Service |
|--------|-----------|---------|
| Login, primeiro acesso e recuperação de senha | `AuthController` | `UserService`, `PasswordResetService`, `JwtService` |
| Usuário atual e avatar | `UserController`, `UserAvatarController` | `UserService`, `UserAvatarService` |
| Tema padrão | `ThemeSettingController` | `ThemeSettingService` |
| Funcionários | `EmployeeController` | `EmployeeService` |
| Alunos | `StudentController`, `StudentProfileController` | `StudentService`, `StudentProfileService` |
| Disciplinas e vínculo professor × disciplina | `SubjectController`, `SubjectTeacherController` | `SubjectService`, `SubjectTeacherService` |
| Salas | `ClassroomController` | `ClassroomService` |
| Turmas | `ClassController` | `ClassService` |
| Aulas | `ClassSessionController` | `ClassSessionService` |
| Solicitação de aula e recado | `ClassSessionController`, `StudentController` | `ScheduleRequestService`, `TeacherMessageService` |
| Chamada | `AttendanceController` | `AttendanceService` |
| Disponibilidade do professor | `EmployeeController`, `MyAvailabilityController` | `TeacherAvailabilityService` |
| Formulários | `FormController` | `FormService`, `FormSubmissionService` |
| Auditoria | `AuditController` | `AuditService` |

## Como acrescentar uma entidade

`Subject` é o exemplo mais simples (`Subject`, `SubjectRepository`, `SubjectSpecification`, `SubjectService` e `SubjectController`). Os passos são:

1. Acrescente o `CREATE TABLE IF NOT EXISTS` no final de `schema.sql`, terminado por `$$`, com `id`, `uuid BINARY(16)` único e constraints nomeadas. Em um banco já existente, tabelas novas são criadas na subida seguinte, mas alterações em tabelas existentes não.
2. Crie a entidade em `models/` com `@Entity`, `@Table`, `id` e `uuid` (`byte[]` com `@JdbcTypeCode(SqlTypes.BINARY)`).
3. Crie o repositório, estendendo `AbstractRepository<X, Long>`.
4. Crie os DTOs de criação, leitura, atualização e filtro.
5. Crie a Specification com `getByUUID` e os filtros desejados.
6. Crie o service, estendendo `AbstractService`. Sobrescreva `accessSpecification()` se professor ou aluno só puderem ver parte dos registros, e chame `auditService.logInsert`, `logUpdate` e `logDelete`.
7. Crie o controller, estendendo `AbstractController` e passando o service ao construtor.
8. Libere a rota no `SecurityConfig`. A última regra da cadeia é `anyRequest().hasRole(ADMIN)`, então uma rota nova fica restrita ao administrador até que se acrescente um `requestMatchers` antes dela.
9. Crie as telas correspondentes no frontend, como descrito em [Frontend](06-frontend.md).

Alguns detalhes a considerar:

- A coluna `table_name` da tabela `audit` tem um `CHECK` com a lista de nomes aceitos (`ADDRESS`, `GUARDIAN`, `STUDENT`, `USER`, `EMPLOYEE`, `SUBJECT`, `SUBJECT_TEACHER`, `CLASSROOM`, `REPORT`, `CLASS`, `CLASS_SESSION`, `ASSESSMENT` e `TELEPHONE`). Para auditar uma tabela nova, é preciso incluí-la ali, e em bancos já criados isso exige um `ALTER TABLE` manual.
- `AbstractService.delete` apaga o registro de fato. Quando existem chaves estrangeiras apontando para ele, o MySQL recusa e a API responde 409. Sobrescreva `delete` quando for preciso tratar os vínculos antes, como faz o `ClassService`.
- Os ids de `subject` e `classroom` são `TINYINT UNSIGNED`, o que limita cada tabela a 255 registros.
- No `AbstractController`, a rota `DELETE /{id}` recebe o `uuid`, como as demais.

## Padrões de código

- As mensagens ao usuário são escritas em português e lançadas com `DtoException` (opcionalmente com um `ExceptionCode`). O frontend as exibe como chegam.
- Textos de cadastro costumam ser normalizados com `trim().toUpperCase()`.
- As listagens paginadas usam `@PageableDefault(size = 10, sort = "id")` e devolvem `PageResponseGetDTO`. Sem `page` e `size` na requisição, a resposta não é paginada.
- Os filtros chegam por query string e são ligados ao `FilterDTO`, por exemplo `GET /subject?description=mat`.
- Os componentes recebem dependências pelo construtor, e os DTOs são `record`s.

## Inicializadores

Ao subir, o backend executa nesta ordem:

1. `BucketInitializer` cria os buckets que ainda não existem.
2. `DataInitializer` garante os três perfis em `role` e, se a tabela `user` estiver vazia, cria o administrador, o professor e a disciplina Matemática.
3. `DemoDataSeeder`, se `classify.seed.demo` estiver ligado, popula os dados de demonstração quando ainda não existe nenhum aluno.

## Importação e exportação

`StudentController` e `EmployeeController` oferecem, com Apache POI:

- `GET /{recurso}/template`: baixa a planilha modelo (`.xlsx`).
- `POST /{recurso}/import/preview`: lê o arquivo e mostra a prévia, sem gravar.
- `POST /{recurso}/import`: grava e devolve um resumo.
- `GET /{recurso}/export`: exporta a lista, respeitando os filtros da query string.

O envio usa `multipart/form-data`, com o arquivo no campo `file`.
