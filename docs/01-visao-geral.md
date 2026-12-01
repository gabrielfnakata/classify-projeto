# 1. Visão geral

O Classify é um sistema web para uma escola organizar suas aulas e seus alunos. O `pom.xml` o descreve como "Gerenciador de aulas" e o pacote Java é `br.com.ifsp.classify`.

## Funcionalidades

- Cadastro de alunos (com responsáveis, telefones e endereço), funcionários, disciplinas, salas e turmas.
- Vínculo entre professor e disciplina e disponibilidade semanal do professor.
- Agendamento de aulas para uma turma ou para um aluno individual, com recorrência, cancelamento e reativação, inclusive em lote.
- Chamada por aula, com justificativa de ausência.
- Formulários criados pelos professores, enviados a alunos ou turmas, respondidos com texto, seleção ou arquivos e corrigidos com nota e comentário.
- Solicitação de aula e recado ao professor feitos pelo aluno. Ambos seguem por e-mail e o professor responde por um link.
- Dashboards para administrador, professor e aluno.
- Auditoria de inclusões, alterações e exclusões, e uma tela de registros apagados que permite restaurar alunos e funcionários.
- Importação e exportação de alunos e funcionários em planilha Excel.
- Perfil do usuário (avatar ou foto, troca de senha), tema claro/escuro e cor de destaque padrão.
- Primeiro acesso e recuperação de senha por e-mail.

## Perfis de usuário

Os perfis estão em `UserRole.java` (backend) e `roles.ts` (frontend).

| Perfil | O que faz |
|--------|-----------|
| `ADMIN` | Administra cadastros, auditoria e configurações. |
| `PROFESSOR` | Consulta alunos, disciplinas e turmas ligados a ele. Gerencia as próprias aulas, chamadas e formulários e informa a própria disponibilidade. |
| `ESTUDANTE` | Vê o próprio perfil, agenda e frequência, responde formulários e solicita aulas. |

A tabela completa de permissões está em [Segurança e autenticação](08-seguranca-e-autenticacao.md).

## Tecnologias

Backend: Java 21, Spring Boot 3.5.7 (Web, Data JPA, Security, Mail), MySQL 8, JWT com jjwt 0.12.6, BCrypt, cliente MinIO 8.5.17 para o armazenamento de arquivos, springdoc-openapi 2.8.16 para o Swagger e Apache POI 5.2.3 para planilhas. O build usa Maven, com o wrapper `mvnw` em `backend/`.

Frontend: TypeScript 5.9, React 19, Vite 7, Tailwind CSS 4, componentes shadcn/ui (Radix e Base UI), react-router 7, Formik com Yup, axios, recharts e date-fns.

Infraestrutura: Docker Compose com quatro serviços (`db`, `backend`, `frontend` e `silo`, o servidor de armazenamento de objetos compatível com S3). Um `justfile` e o `script.sh` automatizam o uso.

## Estrutura do repositório

```text
.
├── backend/                  API Spring Boot
│   ├── pom.xml
│   ├── Dockerfile.template   copiar para Dockerfile (o Dockerfile não é versionado)
│   └── src/
│       ├── main/java/br/com/ifsp/classify/
│       │   ├── controllers/      camada HTTP
│       │   ├── services/         regras de negócio (services/form para formulários)
│       │   ├── repositories/     Spring Data JPA
│       │   ├── specifications/   filtros dinâmicos
│       │   ├── models/           entidades JPA
│       │   ├── dtos/             create, get, update, filter e auth
│       │   ├── security/         JWT, filtro e perfis
│       │   ├── exceptions/       DtoException e ExceptionCode
│       │   └── utils/            ApplicationClock, UuidUtils, Utils
│       ├── main/resources/
│       │   ├── application.properties
│       │   ├── schema.sql        criação das tabelas
│       │   └── mail/             templates HTML dos e-mails
│       └── test/
├── frontend/                 SPA React
│   ├── Dockerfile.template
│   ├── vite.config.ts        alias "@" aponta para src
│   └── src/
│       ├── main.tsx          providers e ponto de entrada
│       ├── routes/           rotas e proteção por perfil
│       ├── pages/            telas, uma pasta por módulo
│       ├── components/       ui (shadcn), common, features, layout, sidebar
│       ├── context/          AuthContext e CurrentUserContext
│       ├── hooks/            useFetch, useAuth e outros
│       ├── services/         api.ts (axios), silo.ts, auditService.ts
│       ├── shared/           dtos, enums, i18n e utilitários
│       └── validation/       esquemas Yup
├── .devcontainer/            Dev Containers (backend e frontend)
├── docker-compose.yml
├── justfile                  atalhos de comandos
├── script.sh                 gera o .env e sobe os contêineres
├── LICENSE                   MIT
└── docs/                     esta documentação
```

No pacote raiz do backend ficam as classes de configuração e inicialização:

| Classe | Função |
|--------|--------|
| `ClassifyApplication` | Classe `main`. |
| `SecurityConfig` | Regras de autorização por URL, CORS, BCrypt e filtro JWT. |
| `GlobalExceptionHandler` | Converte exceções em respostas JSON padronizadas. |
| `SiloConfig` | Cria o cliente do armazenamento de arquivos. |
| `BucketInitializer` | Cria os buckets configurados quando o backend sobe. |
| `DataInitializer` | Cria os perfis e, se não houver usuários, o administrador, um professor e a disciplina Matemática. |
| `DemoDataSeeder` | Popula dados de demonstração na primeira subida. Pode ser desligado por propriedade. |

## Histórico

O Git registra a contribuição de várias pessoas. Os commits seguem o formato `tipo: descrição` (`feat`, `fix`, `docs`), muitas vezes com o código do ticket na frente, como `CLA-128`. O projeto é distribuído sob a licença MIT.
