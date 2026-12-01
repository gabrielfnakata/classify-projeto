# 2. Arquitetura

## Componentes

```mermaid
flowchart LR
    U[Navegador] -->|HTTP| FE[frontend<br/>Vite + React]
    U -->|REST + JWT| BE[backend<br/>Spring Boot :8080]
    U -->|upload com URL pré-assinada| SILO[silo<br/>S3 :9000]
    BE -->|JDBC| DB[(db<br/>MySQL 8)]
    BE -->|API S3| SILO
    SILO -.->|webhook de upload concluído| BE
    BE -->|SMTP| MAIL[Servidor de e-mail]
```

Os quatro serviços do Docker Compose compartilham a rede `private_network`. O navegador fala diretamente com o frontend, com o backend e, no envio de arquivos de formulário, com o Silo.

## Camadas do backend

```mermaid
flowchart TD
    C[Controller] --> S[Service]
    S --> R[Repository + Specification]
    R --> DB[(MySQL)]
    S --> A[AuditService]
    S --> AS[AccessScopeService]
    S --> M[MailService]
    S --> F[FileStorageService]
```

O controller recebe e devolve DTOs e delega ao service. A maior parte dos cadastros herda de `AbstractController`, que já expõe listagem paginada, busca por `uuid`, criação, atualização e exclusão. O service concentra as regras de negócio, chama a auditoria e aplica o escopo de acesso. Os cadastros herdam de `AbstractService`, e a conversão de entidade para DTO fica no método `returnDTO` de cada service, sem biblioteca de mapeamento. Os repositórios estendem `AbstractRepository` (`JpaRepository` mais `JpaSpecificationExecutor`) e os filtros de listagem ficam em classes `Specification`.

## Decisões de projeto

- **API sem sessão.** A autenticação usa JWT no cabeçalho `Authorization: Bearer`. Não há cookie nem estado no servidor.
- **Autorização em duas camadas.** O `SecurityConfig` decide por URL e perfil. O `AccessScopeService` restringe o que cada professor e cada aluno enxerga dentro de uma rota liberada. Ao abrir uma rota nova, as duas camadas precisam ser consideradas.
- **Identificador público.** A API usa `uuid` (`BINARY(16)` no banco, texto nas URLs e DTOs), convertido por `UuidUtils`.
- **Esquema do banco.** O `schema.sql` roda a cada subida com `CREATE TABLE IF NOT EXISTS` e o Hibernate apenas valida (`ddl-auto=validate`). Mais detalhes em [Banco de dados](07-banco-de-dados.md).
- **Exclusão lógica.** Alunos e funcionários usam a coluna `is_deleted` e podem ser restaurados. As demais entidades são apagadas de fato.
- **Auditoria explícita.** Cada service chama `AuditService` nas operações que devem ficar registradas.
- **Arquivos fora do backend.** Os arquivos de resposta dos formulários vão do navegador direto para o Silo por uma URL pré-assinada. O Silo avisa o backend por webhook quando o upload termina.
- **Relógio da escola.** O contêiner roda em UTC. `ApplicationClock` devolve a data e a hora no fuso `America/Sao_Paulo` e deve ser usado nas comparações com horários de aula. Os horários de aula são gravados como aparecem na tela, sem conversão de fuso.

## Frontend

```mermaid
flowchart TD
    M[main.tsx] --> TP[ThemeProvider]
    TP --> AP[AuthProvider]
    AP --> CU[CurrentUserProvider]
    CU --> R[AppRoutes]
    R --> PR[ProtectedRoute]
    PR --> SH[AppShell: sidebar e conteúdo]
    SH --> PG[pages]
    PG --> H[hooks useFetch e similares]
    H --> API[services/api.ts]
```

A aplicação é uma SPA servida pelo servidor de desenvolvimento do Vite, dentro do contêiner. As chamadas à API passam por uma instância do axios (`services/api.ts`). Quando a API devolve um erro com `code` ou `message`, um interceptor dispara o `ExceptionModal`; uma tela que queira tratar o erro por conta própria passa `skipExceptionModal: true`. O menu lateral é montado em `components/sidebar/sidebar-items.ts` e filtrado pelo perfil.

## Caminho de uma requisição

```mermaid
sequenceDiagram
    participant B as Navegador
    participant F as JwtAuthFilter
    participant S as SecurityConfig
    participant C as Controller
    participant V as Service
    participant D as MySQL
    B->>F: GET /student com Bearer token
    F->>F: valida o token e lê e-mail e perfil
    F->>S: contexto de segurança preenchido
    S->>C: autoriza (ADMIN ou PROFESSOR)
    C->>V: findAll(pageable, filtro)
    V->>D: consulta com filtro e escopo de acesso
    D-->>V: página
    V-->>C: PageResponseGetDTO
    C-->>B: 200 com JSON (204 se vazio)
```

A listagem genérica devolve `204 No Content` quando não há resultados, e o hook `useFetch` converte essa resposta em `null`.

## Respostas de erro

O `GlobalExceptionHandler` devolve sempre um `ExceptionDTO` com `status`, `code` e `message`.

| Exceção | HTTP | `code` |
|---------|------|--------|
| `DtoException` | 400 | definido no lançamento (`ExceptionCode`) |
| `MethodArgumentNotValidException` | 400 | `VALIDATION_ERROR` |
| `BadCredentialsException` | 401 | `INVALID_CREDENTIALS` |
| `AccessDeniedException` | 403 | `FORBIDDEN` |
| `DataIntegrityViolationException` | 409 | `DATA_INTEGRITY` |
| qualquer outra | 500 | `INTERNAL_ERROR` |
