<div align="center">

# Lista de Tarefas em Elixir/Phoenix LiveView

Aplicação full-stack de lista de tarefas em tempo real,<br>
com backend em Elixir, interface reativa em Phoenix LiveView e persistência em SQLite.

![Elixir](https://img.shields.io/badge/ELIXIR-4B275F?style=for-the-badge&logo=elixir&logoColor=white)
![Erlang/OTP](https://img.shields.io/badge/ERLANG%2FOTP-A90533?style=for-the-badge&logo=erlang&logoColor=white)
![Phoenix LiveView](https://img.shields.io/badge/PHOENIX_LIVEVIEW-FD4F00?style=for-the-badge&logo=phoenixframework&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLITE-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/TAILWIND_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![daisyUI](https://img.shields.io/badge/DAISYUI-1AD1A5?style=for-the-badge&logo=daisyui&logoColor=white)
![Git](https://img.shields.io/badge/GIT-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GITHUB-181717?style=for-the-badge&logo=github&logoColor=white)

</div>

---

## Sobre o projeto

Trabalho da Unidade 3 da disciplina de **Programação Funcional (Clojure e Elixir)**. A aplicação adota o modelo de **estado no servidor** do Phoenix LiveView: a interface é atualizada instantaneamente via WebSocket, sem JavaScript escrito manualmente.

**Vídeo de apresentação:** [COLE_AQUI_O_LINK](COLE_AQUI_O_LINK)

## Integrantes

- André Moura Lima
- Arthur Sampaio Pereira

## Funcionalidades

- Criação de tarefas com validação (título obrigatório)
- Listagem das tarefas persistidas no banco de dados
- Marcação e desmarcação de tarefas concluídas
- Exclusão de tarefas com confirmação
- Contador de tarefas concluídas
- Mensagens de feedback (flash)
- Atualização em tempo real via WebSocket

## Tecnologias

| Tecnologia | Uso |
| --- | --- |
| Elixir / Erlang OTP | Linguagem e máquina virtual (BEAM) |
| Phoenix 1.8 + LiveView | Framework web e interface reativa |
| Ecto + ecto_sqlite3 | Schema, changesets, migrations e acesso ao banco |
| SQLite | Banco de dados em arquivo |
| Tailwind CSS v4 + daisyUI | Estilização e componentes |

## Arquitetura

```
lib/
├── elixir_todo_list/
│   ├── repo.ex            # Ecto.Repo (SQLite3)
│   └── task.ex            # Schema e changeset
└── elixir_todo_list_web/
    ├── live/todo_live.ex  # mount, handle_event e render
    └── router.ex          # live "/", TodoLive
```

| Função | Responsabilidade |
| --- | --- |
| `mount/3` | Carrega as tarefas com `Repo.all/1` e cria o formulário com `to_form/1` |
| `handle_event/3` | Trata os eventos `save_task`, `toggle_complete` e `delete` |
| `Task.changeset/2` | Aplica `cast` e `validate_required` |

## Como executar

### Pré-requisitos

- Erlang/OTP 26 ou superior
- Elixir 1.17 ou superior
- Git
- Node.js (opcional, pois os assets usam esbuild e Tailwind standalone)

### Instalação

```bash
git clone [URL_DO_REPOSITORIO]
cd elixir_todo_list
mix local.hex --force
mix deps.get
mix ecto.create
mix ecto.migrate
mix phx.server
```

Acesse <http://localhost:4000>.

> **Atalho:** o comando `mix setup` instala as dependências, prepara o banco de dados e os assets.

## Testes

```bash
mix test
```

## Principais dificuldades

- Compreender os nomes de módulos derivados do nome da pasta do projeto
- Trabalhar com formulários usando `to_form/1` e o formato `%{"task" => ...}`
- Instalar o Elixir no Windows e configurar o PATH
- Usar Ecto com SQLite e incluir os arquivos `.db-wal` no `.gitignore`

## Referência

- [Como Criar um App Todo List com Elixir e LiveView do Zero](https://lambdageo-edu.github.io/lambdageo-tutorials/elixir/)

## Licença

Projeto de uso acadêmico.
