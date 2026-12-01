# 6. Frontend

O frontend é uma SPA em React 19 e TypeScript, empacotada pelo Vite. O código fica em `frontend/src/`, e o alias `@` aponta para essa pasta.

## Scripts

| Comando | Função |
|---------|--------|
| `npm run dev` | Servidor de desenvolvimento (no Docker roda com `--host 0.0.0.0`) |
| `npm run build` | `tsc -b` seguido de `vite build` |
| `npm run lint` | ESLint |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run format` | Prettier |
| `npm run preview` | Serve o build gerado |

## Estrutura de `src/`

| Pasta | Conteúdo |
|-------|----------|
| `main.tsx` | Árvore de providers: `BrowserRouter`, `ThemeProvider`, `AuthProvider`, `CurrentUserProvider`, `TooltipProvider` e `AppRoutes`, mais `ThemeSync` e `ExceptionModal` |
| `routes/` | `routes.tsx`, `ProtectedRoute.tsx` e `HomeRedirect.tsx` |
| `pages/` | Uma pasta por módulo: `students`, `employees`, `subjects`, `classrooms`, `class-groups`, `schedule`, `attendance`, `forms`, `dashboard`, `audit`, `deleted-entities`, `profile`, `settings` e as telas públicas (`login`, `first-access`, `forgot-password`) |
| `components/ui/` | Componentes base do shadcn/ui, configurados em `components.json` |
| `components/common/` | Peças reutilizáveis simples, como `data-table`, `confirm-delete-dialog` e `form-field` |
| `components/features/` | Componentes de domínio: agenda, gráficos, filtros, cartões de métrica |
| `components/page-templates/` | Modelos de página: `RegistrationPage` (listagem com filtros e paginação), `NewEntityPage` (formulário de criação) e `EditEntityDialog` |
| `components/layout/` e `sidebar/` | `AppShell` e menu lateral |
| `context/` | `AuthContext` e `CurrentUserContext` |
| `hooks/` | `useFetch`, `useFetchList`, `useFetchOne`, `useApiAction`, `useAuth`, entre outros |
| `services/` | `api.ts` (axios), `silo.ts` (envio direto de arquivos) e `auditService.ts` |
| `shared/` | DTOs em TypeScript, enums, constantes e funções utilitárias |
| `validation/` | Esquemas Yup dos formulários |

## Rotas e permissões

Todas as rotas estão em `routes/routes.tsx`. As telas públicas são `/`, `/login`, `/first-access`, `/forgot-password` e `/reset-password`. As demais usam `<ProtectedRoute allowedRoles={[...]}>`: sem login o usuário vai para `/login`, e com um perfil não permitido aparece a tela `NoAllowedRole`. A página protegida já é renderizada dentro do `AppShell`.

A rota `/home` leva cada perfil à sua página inicial (`shared/utils/home-route.ts`): `/dashboard/admin`, `/dashboard/teacher` ou `/student-home-page`. As rotas `/classes` e `/new-class-session` usam a tela provisória `OnDevelopment`.

O controle de rotas do frontend serve à navegação. A autorização efetiva é a do backend, descrita em [Segurança e autenticação](08-seguranca-e-autenticacao.md). Ao liberar uma tela para um perfil, confira se os endpoints que ela chama também estão liberados para ele.

O menu lateral é definido em `components/sidebar/sidebar-items.ts`, com `allowedRoles` por item. Uma página nova só aparece no menu depois de ser incluída ali.

## Autenticação

O `AuthContext` cuida do login. Depois de `POST /auth/login`, os tokens ficam em memória e o cabeçalho `Authorization` é configurado no axios. O perfil e o e-mail do usuário são lidos do próprio JWT com `jwt-decode`. Se o usuário marcar "lembrar", o refresh token também é salvo em `sessionStorage`, e ao abrir a aplicação o contexto o usa em `POST /auth/refresh` para restaurar a sessão. O `logout()` limpa o estado local e o `sessionStorage`.

## Acesso à API

`services/api.ts` cria a instância do axios com `baseURL` igual a `VITE_API_URL`. Ela envia `Content-Type: application/json` quando o corpo não é `FormData` e tem um interceptor de resposta que abre o `ExceptionModal` para erros com `code` ou `message`. Para tratar o erro na própria tela, passe `{ skipExceptionModal: true }`.

Hooks de dados:

- `useFetch<T>(url, page?, size?, filters?)` busca com paginação e filtros e devolve `{ data, loading, error, refetch }`. Uma resposta 204 vira `data = null`. O objeto `filters` está nas dependências do hook, então deve ser estável entre renderizações (`useMemo` ou `useState`).
- `useFetchList<T>(url | null)` busca uma lista sem paginação. Com `url = null` a busca é adiada, e respostas antigas são descartadas se a URL mudar.
- `useFetchOne` busca um único registro.
- `useApiAction(onSuccess?)` padroniza a chamada à API com mensagem de erro amigável.

## Upload de arquivos de formulário

A tela `pages/forms/submission-form/FileAnswerField.tsx` segue três passos: pede uma URL com `POST /form/upload-url`, envia o arquivo com `PUT` direto para essa URL usando `siloApi`, e inclui o `fileUuid` retornado nas respostas ao enviar o formulário. O fluxo completo está em [API e fluxos](09-api-e-fluxos.md).

## Padrão das telas

A maioria dos cadastros segue o mesmo molde, e `pages/subjects/` é uma boa referência:

- A listagem (`SubjectRegistration`) usa `RegistrationPage`, com `columns`, `filters`, `EditEntityDialog` e `ConfirmDeleteDialog`.
- A criação (`NewSubject`) usa `NewEntityPage`, com a lista de campos e um esquema Yup de `validation/`.
- O detalhe (`SubjectDetail`) usa `EntityDetailLayout` e `LinkedEntitiesSection`.

## Como acrescentar uma página

1. Crie os DTOs em `shared/dtos/<assunto>/`, espelhando os do backend.
2. Se houver formulário, crie o esquema Yup em `validation/`.
3. Crie a página em `pages/<modulo>/`, reaproveitando `RegistrationPage` ou `NewEntityPage` quando for um cadastro.
4. Registre a rota em `routes/routes.tsx`, com `allowedRoles` coerente com o backend.
5. Inclua o item em `sidebar-items.ts`.
6. Rode `npm run lint` e `npm run typecheck`.

Para acrescentar um componente do shadcn/ui, use a CLI do shadcn dentro de `frontend/`. Os arquivos entram em `src/components/ui/`.

## Tema e idioma

`ThemeProvider` e `ThemeSync` aplicam o modo (claro, escuro ou sistema) e a cor de destaque. O padrão global fica no backend (`/user/default-theme`, editável apenas pelo administrador) e é carregado depois do login. Os textos das telas estão em português nos próprios componentes. A configuração do i18next em `shared/i18n/`, com `pt-br.ts` e `en-us.ts`, está disponível para quando a equipe quiser internacionalizar a interface.
