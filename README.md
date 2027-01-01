# Bondinho da Leitura

Catálogo web responsivo desenvolvido como projeto acadêmico
da disciplina de Projeto de Software.

## Objetivo

Facilitar a descoberta de livros e o acesso a informações
sobre os serviços e as atividades culturais do Bondinho da
Leitura, biblioteca pública localizada em Curitiba (PR).

## Tecnologias

- Python 3.14
- Flask
- HTML5
- CSS3
- Jinja2
- PostgreSQL 18
- Psycopg 3

## Escopo do MVP

- Pesquisa de livros por título ou autor.
- Exibição de informações bibliográficas.
- Consulta aos serviços da biblioteca.
- Consulta à programação cultural.

O MVP não contempla contas de usuários, empréstimos,
reservas ou painel administrativo.

## Execução local

Pré-requisitos: Python 3.14 e PostgreSQL 18.

1. Crie e ative o ambiente virtual e instale as dependências:

   ```powershell
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```

   No Linux ou macOS, ative com `source .venv/bin/activate`.

2. Crie o banco com os dados de exemplo:

   ```bash
   createdb -U postgres bondinho_leitura
   psql -U postgres -d bondinho_leitura -f database/schema.sql
   psql -U postgres -d bondinho_leitura -f database/seed.sql
   psql -U postgres -d bondinho_leitura -f database/seed_conteudo.sql
   ```

3. Copie `.env.example` para `.env` e informe a senha do seu PostgreSQL.

4. Inicie a aplicação e abra http://127.0.0.1:5000:

   ```bash
   python app.py
   ```

## Testes

Com o banco criado, rode:

```bash
python -m pytest
```

O GitHub Actions executa os mesmos testes a cada envio para a `main` e a cada pull request.

## Estrutura

```text
app.py          criação da aplicação
config.py       configurações lidas do .env
controllers/    rotas das páginas
services/       consultas ao banco
database/       conexão, tabelas e dados de exemplo
templates/      páginas HTML
tests/          testes das rotas e do banco
```
