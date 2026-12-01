# Documentação técnica do Classify

Esta pasta reúne a documentação técnica do Classify, um sistema de gerenciamento de aulas desenvolvido como projeto de extensão no IFSP. O texto foi escrito para quem vai manter o projeto depois: como ele está organizado, como rodar, onde mexer para mudar cada coisa.

A documentação foi montada a partir do código-fonte, dos arquivos de configuração e do histórico do repositório. Ela complementa o documento de descrição do projeto, que trata de requisitos e escopo. Variáveis de ambiente aparecem só pelo nome, nunca com valores.

## Conteúdo

1. [Visão geral](01-visao-geral.md): o que o sistema faz, perfis de usuário, tecnologias e estrutura de pastas.
2. [Arquitetura](02-arquitetura.md): componentes, camadas e decisões de projeto.
3. [Ambiente e execução](03-ambiente-e-execucao.md): como subir o projeto e os comandos do dia a dia.
4. [Configuração](04-configuracao.md): variáveis de ambiente e propriedades da aplicação.
5. [Backend](05-backend.md): organização do código Java e como acrescentar uma entidade.
6. [Frontend](06-frontend.md): organização do código React, rotas e autenticação.
7. [Banco de dados](07-banco-de-dados.md): modelo de dados, exclusão lógica e auditoria.
8. [Segurança e autenticação](08-seguranca-e-autenticacao.md): JWT, perfis e permissões.
9. [API e fluxos](09-api-e-fluxos.md): endpoints e fluxos de negócio.
10. [Operação e manutenção](10-operacao-e-manutencao.md): logs, diagnóstico, testes, backup e caminho para produção.

## Por onde começar

- Para rodar o projeto: documentos 3 e 4.
- Para corrigir algo ou criar uma funcionalidade: 2, depois 5 ou 6, e 7 e 8 conforme o caso.
- Para publicar em um servidor: 4, 8 e 10.

## Convenções dos textos

Os caminhos são relativos à raiz do repositório. "Backend" é a pasta `backend/` (Spring Boot) e "frontend" é a pasta `frontend/` (React). A API identifica os registros por `uuid`; o `id` numérico do banco fica interno, com as exceções indicadas.
