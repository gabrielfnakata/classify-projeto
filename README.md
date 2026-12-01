# Classify

Sistema de gerenciamento de aulas (agenda, chamada, turmas, formulários e auditoria).

> **Documentação técnica para manutenção do projeto: [`docs/`](docs/README.md).**
> Arquitetura, configuração, banco de dados, segurança, referência da API, problemas conhecidos e guia de operação.

# Passo a passo para executar o projeto

**Observação: para rodar o projeto é necessário ter o Docker e o _plugin_ Docker Compose instalados.**

1. Crie dois `Dockerfile`, um em `/backend` e outro em `/frontend`, e cole em cada um o conteúdo de seu respectivo `Dockerfile.template`.

2. Na raiz do projeto, abra um terminal (Linux) ou o Git Bash (Windows) e digite:
```bash
bash script.sh
```

2. Preencha as perguntas do _script_, e, caso tudo seja preenchido corretamente, os contêineres subirão automaticamente.

3. Para saber se todos os contêineres estão rodando corretamente, utilize:
```bash
docker ps
```

4. Se todos os serviços estiverem rodando, será possível acessá-los usando as portas escolhidas no _script_.

5. Enquanto os contêineres estiverem rodando, será possível alterar o conteúdo do _frontend_ e _backend_ apenas modificando e salvando o arquivo, utilizando qualquer IDE ou editor de texto.

## Acessando a Aplicação
Por padrão, ao iniciar um novo projeto, um usuário de administrador é criado para que você tenha livre acesso à aplicação. Suas credenciais são:

- **Email**: admin@gmail.com
- **Senha**: 123456aA

## Perfis de acesso

O sistema possui três perfis: `ADMIN`, `PROFESSOR` e `ESTUDANTE`.

- `ADMIN` administra cadastros e configurações.
- `PROFESSOR` gerencia turmas, aulas e chamadas, e pode consultar alunos.
- `ESTUDANTE` acessa somente o próprio perfil em `/student/me`.

Ao cadastrar um aluno, um administrador pode preencher e-mail e senha de acesso para criar uma conta `ESTUDANTE`. A autorização é aplicada pela API; esconder páginas no frontend não substitui as permissões do backend.

Na atualização de bancos existentes, o papel antigo `PROFE` é convertido para `PROFESSOR`. Contas antigas `SECRE` permanecem sem permissões até que um administrador as atualize para um dos novos papéis pelo cadastro do funcionário.

## Observações
- Na criação de entidades que exigem CPF, será necessário utilizar um gerador de CPF aleatório, pois ele só aceita sequências válidas.
- No frontend, não é necessário utilizar a extensão **Dev Containers** para utilizar a modificação em tempo real. Já para o backend, ela é necessária.
- **Just** é apenas um executador de comandos, não é necessário tê-lo instalado para rodar o projeto. É possível ver os seus comandos no arquivo `justfile` na raiz do projeto.
- Alterações em dependências ainda necessitam de _rebuild_. Faça-o, por meio do comando `just build`.

# Extensão Dev Containers

Caso não queira baixar as ferramentas como NodeJS ou JDK (Java), é possível utilizá-las diretamente do container Docker que está rodando. Para utilizá-la:

1. Abra o VSCode na raiz do projeto.
2. Baixe a extensão **Dev Containers** do VSCode.
3. Aperte `Ctrl + Shift + p`, digite e escolha a opção "**Dev Containers: Reopen in Container**". 
4. Duas opções aparecerão, uma para o _backend_ e outra para o _frontend_, escolha a que deseja utilizar.

# Acessando o Banco de Dados

Para conseguir acessar o banco de dados, entre na sua ferramenta de gerenciamento de banco de dados e crie uma nova conexão.

1. Caso haja a opção, conecte usando Host.
2. Servidor: `localhost`.
3. Porta: _**PORTA**_ escolhida no _script_.
4. Insira o mesmo usuário e senha informados no _script_.
5. Caso necessário, instale e configure o _driver_ do **MySQL**.

# Cliente HTTP
É necessário cadastrar um usuário para poder fazer requisições, crie-o em **POST** `/employee`. Em seguida, faça outra requisição para **POST** `/auth/login`
e utilize o recém-gerado `accessToken` em `Auth` > `Bearer token`.

Ao utilizar clientes HTTP, caso apareça o erro de _status_ 415 - "_Unsupported Media Type_", defina nos _headers_ da requisição:

|     Name     |      Value       |
|--------------|------------------|
| Content-Type | application/json |

# Documentação da API
Enquanto o container do backend estiver rodando, é possível acessar a documentação da API. Na raiz do projeto, digite o seguinte comando para descobrir sua URL:

```bash
just doc
```
