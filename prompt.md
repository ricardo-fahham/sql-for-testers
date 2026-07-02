# Prompt

Você é um Engenheiro de Software Sênior, DBA PostgreSQL e Instrutor de QA com experiência em ensinar profissionais iniciantes.

Crie um **README.md completo, didático e profissional**, em português do Brasil, para um projeto chamado:

> **SQL para QA com PostgreSQL + Docker + Python + DBeaver**

O objetivo deste projeto é ensinar profissionais de QA que possuem pouca ou nenhuma experiência com Banco de Dados SQL.

O README deve seguir uma sequência de aprendizado, como se fosse um curso.

---

# Público

O conteúdo é destinado para:

* QA Manual
* QA Automation
* Test Engineers
* SDET
* Pessoas que nunca trabalharam com SQL

Explique todos os conceitos de forma simples antes de mostrar qualquer código.

---

# Estrutura desejada

## 1. Introdução

Explique:

* O objetivo do projeto
* O que será aprendido
* O que o aluno será capaz de fazer ao final

---

## 2. O que é um Banco de Dados?

Explique de forma simples:

* O que é um banco de dados
* Para que serve
* Exemplos do dia a dia

Exemplos:

* Netflix
* Amazon
* Uber
* Banco
* iFood

---

## 3. O que é um Banco Relacional?

Explicar:

* Tabelas
* Linhas
* Colunas
* Registros

Mostrar um exemplo visual em Markdown.

---

## 4. O que é SQL?

Explicar:

* Structured Query Language

Explicar que SQL serve para:

* Criar bancos
* Criar tabelas
* Inserir dados
* Buscar dados
* Atualizar dados
* Excluir dados

Explicar que SQL não é uma linguagem de programação.

---

## 5. O que é PostgreSQL?

Explicar:

* O que é
* Onde é utilizado
* Empresas que utilizam
* Vantagens

---

## 6. O que é Docker?

Explicar:

* Containers
* Imagens
* Docker Hub
* Porque utilizar Docker para bancos de dados

---

## 7. Pré-requisitos

Listar:

* Docker Desktop
* Python 3.12+
* DBeaver
* Git
* VS Code

---

## 8. Estrutura do Projeto

Mostrar uma árvore semelhante:

```text
sql-para-qa/
│
├── docker-compose.yml
├── README.md
├── requirements.txt
│
├── database/
│   ├── init.sql
│   └── inserts.sql
│
├── python/
│   ├── connection.py
│   ├── create_database.py
│   ├── create_tables.py
│   ├── insert_data.py
│   ├── select_data.py
│   ├── update_data.py
│   ├── delete_data.py
│   └── queries.py
│
└── images/
```

---

## 9. Criando o ambiente

Mostrar:

docker-compose.yml completo

Utilizando PostgreSQL.

Explicar linha por linha.

Explicar:

* image
* container_name
* environment
* ports
* volumes

---

## 10. Subindo o banco

Mostrar:

```bash
docker compose up -d
```

Depois explicar como verificar:

```bash
docker ps
```

Depois:

```bash
docker logs
```

---

## 11. Conectando no PostgreSQL

Explicar:

Host

Port

User

Password

Database

---

## 12. Criando o Banco

Mostrar SQL:

```sql
CREATE DATABASE empresa;
```

Explicar cada palavra.

---

## 13. Criando tabelas

Criar tabelas como:

Clientes

Produtos

Pedidos

Funcionários

Categorias

Cada tabela deve possuir:

PRIMARY KEY

FOREIGN KEY

NOT NULL

UNIQUE

CHECK

DEFAULT

SERIAL

Explicar todos esses conceitos.

---

## 14. Tipos de dados

Explicar:

INTEGER

BIGINT

VARCHAR

TEXT

BOOLEAN

DATE

TIMESTAMP

NUMERIC

DECIMAL

REAL

UUID

JSON

---

## 15. Inserindo dados

Explicar INSERT INTO.

Mostrar dezenas de exemplos.

Inserir bastante massa de testes.

---

## 16. SELECT

Explicar:

SELECT *

SELECT coluna

Alias

ORDER BY

LIMIT

OFFSET

DISTINCT

---

## 17. WHERE

Mostrar exemplos de:

=

<

>

> =

<=

<>

!=

LIKE

ILIKE

BETWEEN

IN

NOT IN

IS NULL

IS NOT NULL

---

## 18. Operadores

AND

OR

NOT

---

## 19. UPDATE

Mostrar exemplos.

Explicar boas práticas.

---

## 20. DELETE

Mostrar:

DELETE

TRUNCATE

DROP

Explicar diferenças.

---

## 21. JOIN

Explicar visualmente.

Mostrar:

INNER JOIN

LEFT JOIN

RIGHT JOIN

FULL JOIN

CROSS JOIN

SELF JOIN

---

## 22. GROUP BY

Mostrar exemplos.

---

## 23. HAVING

Mostrar exemplos.

---

## 24. Funções SQL

COUNT

SUM

AVG

MIN

MAX

ROUND

UPPER

LOWER

LENGTH

NOW

CURRENT_DATE

COALESCE

---

## 25. Subqueries

Mostrar vários exemplos.

---

## 26. Views

Explicar.

Criar uma View.

---

## 27. Índices

Explicar:

CREATE INDEX

Porque melhora performance.

---

## 28. Utilizando Python

Explicar:

psycopg2

Criar conexão.

Mostrar:

connection.py

---

## 29. Criando banco via Python

Mostrar código completo.

---

## 30. Criando tabelas via Python

Mostrar código completo.

---

## 31. Inserindo dados via Python

Mostrar código completo.

---

## 32. Fazendo SELECT via Python

Mostrar:

fetchone

fetchmany

fetchall

---

## 33. UPDATE via Python

Mostrar exemplo.

---

## 34. DELETE via Python

Mostrar exemplo.

---

## 35. Tratamento de erros

Mostrar:

try

except

finally

rollback

commit

cursor.close

connection.close

---

## 36. SQL Injection

Explicar.

Mostrar exemplo errado.

Mostrar exemplo correto usando parâmetros.

---

## 37. Conectando com DBeaver

Explicar instalação.

Criar conexão.

Host

Port

Database

User

Password

Mostrar como:

Executar SQL

Abrir tabela

Editar registros

Executar scripts

Visualizar relacionamentos

---

## 38. Exercícios

Criar pelo menos 30 exercícios.

Separar por dificuldade.

---

## 39. Desafios

Criar desafios reais para QA.

Exemplos:

Encontrar usuários duplicados.

Encontrar pedidos sem clientes.

Encontrar produtos sem categoria.

Encontrar clientes inativos.

Encontrar vendas do último mês.

---

## 40. Projeto Final

Criar um pequeno sistema contendo:

Clientes

Produtos

Pedidos

Itens do Pedido

Funcionários

Categorias

Fornecedores

Criar relacionamentos.

Inserir dados.

Fazer consultas.

---

## 41. Fluxo de aprendizado

Mostrar roadmap semelhante com Mermaid:

```text
Banco de Dados

↓

PostgreSQL

↓

Docker

↓

SQL Básico

↓

Consultas

↓

Relacionamentos

↓

Python

↓

DBeaver

↓

Exercícios

↓

Projeto Final
```

---

## 42. Boas práticas

Ensinar:

Nome de tabelas

Nome de colunas

Snake Case

PK

FK

Versionamento

Scripts SQL

Organização do projeto

---

## 43. Referências

Adicionar links oficiais para:

PostgreSQL

Docker

Python

DBeaver

psycopg2

SQL Style Guide

---

## 44. Conclusão

Finalizar incentivando o aluno a continuar estudando SQL.

---

# Requisitos de escrita

O README deve ser:

* Extremamente didático
* Muito detalhado
* Escrito em português
* Organizado em Markdown
* Possuir emojis apenas nos títulos principais para melhorar a leitura
* Conter diversos diagramas utilizando Mermaid para ilustrar:

  * Fluxo da aplicação
  * Relacionamentos entre tabelas (ERD)
  * Fluxo de conexão entre Docker, PostgreSQL, Python e DBeaver
* Conter blocos de código completos e comentados
* Explicar cada comando SQL antes de apresentá-lo
* Explicar os conceitos antes da prática
* Utilizar exemplos relacionados ao contexto de QA (clientes, pedidos, bugs, usuários, testes, produtos etc.)
* Incluir dicas de boas práticas, erros comuns e observações ao longo do conteúdo
* Ser estruturado como um curso progressivo, em que cada seção prepara o aluno para a próxima, permitindo que um iniciante consiga chegar ao final dominando os fundamentos de SQL, PostgreSQL, Docker, Python e DBeaver.
