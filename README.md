# Banco de Dados (SQL)

## 🎯 1. Introdução

No desenvolvimento moderno de software, os testes de interface gráfica (UI) representam apenas a ponta do iceberg. Quando um bug ocorre ou quando precisamos validar se um cadastro foi efetuado com sucesso, a interface pode nos enganar. É na camada de persistência — o Banco de Dados — que a verdade reside.

### O Objetivo do Projeto
Este projeto visa desmistificar o uso de bancos de dados relacionais e da linguagem SQL para analistas e engenheiros de teste. Você aprenderá a criar ambientes isolados, interagir com dados estruturados de forma segura, automatizar validações via código e conduzir testes de caixa-cinza e caixa-preta com propriedade técnica.

### O que será aprendido
- O funcionamento e arquitetura de um banco de dados relacional (PostgreSQL).
- Criação de ambientes locais e portáteis utilizando containers Docker.
- Domínio completo da linguagem SQL (da consulta simples a junções complexas, agrupamentos, subqueries e views).
-  Manipulação, extração e validação de massa de dados via scripts Python.
- Utilização de ferramentas visuais profissionais de mercado (DBeaver).
- Estratégias avançadas de QA para caçar bugs diretamente na base de dados.

### Ao final deste projeto, você será capaz de:
1. Validar se os dados inseridos por uma API ou Front-end foram salvos corretamente e sem corrupção.
2. Criar e resetar sua própria massa de dados de teste de forma automatizada.
3. Identificar gargalos de performance e inconsistências nas regras de negócio simulando cenários reais.
4. Escrever scripts de automação em Python que validam o banco de dados como parte de suas pipelines de CI/CD.

## 📦 2. O que é um Banco de Dados?
Imagine uma biblioteca pública gigantesca. Se todos os livros fossem jogados no chão sem nenhuma ordem, encontrar uma informação específica seria uma tarefa impossível. Um Banco de Dados é, essencialmente, essa biblioteca, porém perfeitamente organizada, digitalizada e equipada com bibliotecários ultravelozes capazes de encontrar qualquer dado em milissegundos.

Em termos técnicos, um Banco de Dados é um sistema computacional estruturado cujo objetivo principal é armazenar, organizar, gerenciar e recuperar informações (dados) de forma persistente, ou seja, os dados não desaparecem quando o computador ou o servidor é desligado.

### Para que serve?
Os bancos de dados servem para garantir que as aplicações Web, Mobile e Desktop funcionem corretamente, mantendo o histórico de tudo o que acontece no sistema. Sem eles, as aplicações seriam "esquecidas": cada vez que você fechasse um app, suas preferências, histórico e dados de login seriam perdidos.

### Exemplos do dia a dia:
- `Netflix`: Armazena o catálogo de filmes, o histórico de episódios que você já assistiu, a minutagem exata onde você pausou o vídeo e a lista de produções recomendadas para o seu perfil.
- `Amazon / Mercado Livre`: Guarda milhões de produtos com seus respectivos preços, estoque atual, fotos, além do histórico de compras de cada cliente e rastreamento de entregas.
- `Uber`: Registra a localização em tempo real de motoristas e passageiros, o histórico de viagens realizadas, as formas de pagamento salvas e as avaliações de corridas.
- `Bancos Tradicionais e Digitais`: Controlam rigidamente o saldo da sua conta, cada centavo que entra via Pix, histórico de faturas do cartão de crédito e dados de segurança de acesso.
- `iFood`: Armazena os cardápios de milhares de restaurantes, cupons de desconto disponíveis, taxas de entrega variáveis por região e o andamento do preparo do seu pedido.

## 📊 3. O que é um Banco Relacional?
Os bancos de dados dividem-se em algumas categorias, sendo a mais consolidada e utilizada no mercado o Banco de Dados Relacional. Esse modelo baseia-se na premissa de que os dados possuem relações matemáticas e estruturais entre si.

Organizamos um Banco Relacional utilizando quatro conceitos fundamentais:
- `Tabela`: É a estrutura principal. Pense nela como uma planilha do Excel dedicada a um único assunto (ex: uma tabela apenas para `Clientes`, outra apenas para `Pedidos`).
- `Coluna` (Atributo): Define o tipo de dado que será armazenado na vertical. Representa as características do objeto (ex: na tabela de clientes, as colunas seriam `id`, `nome`, `email`, `data_nascimento`).
- `Linha (Registro ou Tupla)`: É a entrada real de dados na horizontal. Cada linha representa um item único e específico cadastrado no sistema.
- `Dado`: É a menor unidade de informação armazenada na intersecção de uma linha com uma coluna (ex: o e-mail "`joao@email.com`" dentro da linha do João).

### Exemplo Visual de uma Tabela (`clientes`)

| ID | Nome         | E-mail                                            | Data de Cadastro | Status  |
| -: | ------------ | ------------------------------------------------- | ---------------- | ------- |
|  1 | Ana Silva    | [ana.silva@email.com](mailto:ana.silva@email.com) | 2026-01-15       | Ativo   |
|  2 | Bruno Costa  | [bruno.c@email.com](mailto:bruno.c@email.com)     | 2026-02-20       | Inativo |
|  3 | Carlos Souza | [carlos.s@email.com](mailto:carlos.s@email.com)   | 2026-03-02       | Ativo   |


## 📝 4. O que é SQL?
`SQL` significa `Structured Query Language`, ou Linguagem de Consulta Estruturada. Trata-se da linguagem padrão mundial adotada por praticamente todos os bancos de dados relacionais para permitir a comunicação humana ou de sistemas com os dados armazenados.

### 💡 Importante para o QA: SQL NÃO é uma linguagem de programação!
Diferente de Python, Java ou JavaScript, o SQL não possui lógica de loop complexa ("for, while") ou criação de interfaces de forma nativa na sua aplicação do dia a dia. Ela é uma linguagem declarativa. Isso significa que você não diz ao banco como fazer algo passo a passo, mas sim o que você quer que ele faça.

O SQL serve primariamente para executar o ciclo de vida dos dados e das estruturas, dividido em ações como:
- `Criar bancos de dados e tabelas`: Definir a estrutura onde os dados vão morar.
- `Inserir dados`: Adicionar novas linhas de registros (Massa de teste).
- `Buscar dados`: Filtrar, ordenar e extrair informações específicas para validação de cenários.
- `Atualizar dados`: Modificar registros existentes (ex: alterar status de um pedido de "Pendente" para "Pago").
- `Excluir dados`: Remover registros ou limpar tabelas do ambiente de testes.

## 🐘 5. O que é PostgreSQL?
O PostgreSQL (frequentemente chamado de Postgres) é um dos Sistemas Gerenciadores de Banco de Dados Relacionais (SGBD) mais avançados, robustos e populares do planeta. Ele é de código aberto (gratuito) e conta com mais de 35 anos de desenvolvimento ativo pela comunidade mundial.

### Onde é utilizado e Empresas que utilizam:
O Postgres é a escolha padrão para arquiteturas modernas de microsserviços, sistemas financeiros e plataformas de alta escalabilidade. Grandes corporações mundiais confiam seus dados centrais ao PostgreSQL, incluindo Apple, Netflix, Instagram, Spotify, Uber, Reddit e a NASA.

### Vantagens de adotar o PostgreSQL:
- `Confiabilidade Extrema (ACID)`: Garante que nenhuma transação seja perdida ou gravada pela metade, mesmo se houver queda de energia ou travamento de hardware.
- `Extensibilidade`: Suporta nativamente dados complexos como JSON estruturado (permitindo comportamento não-relacional), coordenadas geográficas (PostGIS) e tipos customizados.
- `Alta Performance`: Processa consultas extremamente pesadas de forma eficiente através de otimizadores de busca inteligentes.
- `Comunidade Ativa`: Facilidade imensa de encontrar documentação, soluções de problemas em fóruns e bibliotecas de integração para qualquer linguagem de programação.

## 🐋 6. O que é Docker?
Para aprender banco de dados antigamente, você precisava baixar um instalador pesado de centenas de megabytes, configurar variáveis de ambiente no seu sistema operacional, gerenciar permissões locais de serviços e torcer para não quebrar nada no seu Windows, Mac ou Linux. O Docker resolveu esse problema para sempre.

O Docker é uma plataforma open-source que permite empacotar uma aplicação e todas as suas dependências dentro de uma estrutura isolada chamada Container.

### Conceitos Fundamentais:
- `Container`: Pense no container como um "computador minimalista virtualizado" hiperleve que roda dentro da sua máquina. Ele contém apenas o estritamente necessário para executar um software específico (neste caso, o PostgreSQL), operando de forma isolada do seu sistema operacional principal.
- `Imagem`: É o modelo/fórmula de fabricação do container. É um arquivo estático que contém o sistema operacional base, as configurações e o software instalado.
- `Docker Hub`: É a "App Store" ou biblioteca pública mundial de imagens prontas. Lá encontramos a imagem oficial do PostgreSQL configurada e pronta para uso.

### Por que utilizar Docker para bancos de dados no contexto de QA?
1. `Portabilidade`: O mesmo banco de dados rodará exatamente igual no computador de qualquer membro do time de QA ou na esteira de Integração Contínua (CI).
2. `Isolamento de Ambiente`: Você pode subir, destruir e recriar o banco de dados em segundos sem deixar "sujeira" ou arquivos residuais no seu computador físico.
3. `Múltiplas Versões`: Caso precise testar o sistema no Postgres 13, Postgres 15 e Postgres 16, você pode rodar containers diferentes simultaneamente sem conflito de portas ou caminhos.

## 🛠️ 7. Pré-requisitos
Para acompanhar este projeto e executar os códigos em seu computador, você precisará instalar as seguintes ferramentas gratuitas:
- `Docker Desktop`: Ferramenta gráfica para gerenciar seus containers. [Download aqui](https://www.docker.com/products/docker-desktop/).
- `Python (versão 3.12 ou superior)`: Linguagem utilizada para nossos scripts de automação e manipulação de massa de dados. [Download aqui](https://www.python.org/downloads/).
- `DBeaver Community Edition`: Nosso cliente visual (GUI) para se conectar e visualizar graficamente o banco de dados. [Download aqui](https://dbeaver.io/download/).
- `Git`: Para controle de versão e clonagem de projetos. [Download aqui](https://git-scm.com/downloads).
- `Visual Studio Code (VS Code)`: Editor de código leve e prático para editarmos os arquivos SQL e Python. [Download aqui](https://code.visualstudio.com/).

## 📂 8. Estrutura do Projeto
O repositório do projeto deve seguir rigorosamente a organização de pastas abaixo para garantir o funcionamento correto de todos os scripts automatizados:

```bash
sql-para-qa/
│
├── docker-compose.yml       # Configuração para subir o container do PostgreSQL
├── README.md                # Este guia de estudo completo
├── requirements.txt         # Dependências Python (ex: psycopg2-binary)
│
├── database/                # Scripts puramente SQL estruturados
│   ├── init.sql             # Script de criação de tabelas (Schema)
│   └── inserts.sql          # Massa de dados de testes inicial
│
├── python/                  # Automação de banco de dados com Python
│   ├── connection.py        # Módulo de conexão com o banco de dados
│   ├── create_database.py   # Script Python para criar o banco de dados
│   ├── create_tables.py     # Script Python para criar a estrutura das tabelas
│   ├── insert_data.py       # Script Python para inserção de registros
│   ├── select_data.py       # Script Python para consultas e fetchs
│   ├── update_data.py       # Script Python para atualização controlada
│   ├── delete_data.py       # Script Python para deleção e limpeza
│   └── queries.py           # Armazém de strings SQL complexas
│
└── images/                  # Diagramas e documentação visual
```

## 🏗️ 9. Criando o Ambiente (Docker Compose)
O arquivo docker-compose.yml centraliza a configuração do nosso ambiente de banco de dados. Em vez de rodar linhas de comando gigantescas no terminal, definimos tudo em um arquivo estruturado no formato YAML.

Crie o arquivo docker-compose.yml na raiz do seu projeto com o seguinte conteúdo:

```yaml
services:
  postgres-qa:
    image: postgres:16-alpine
    container_name: postgres_banco_qa
    environment:
      POSTGRES_USER: admin_qa
      POSTGRES_PASSWORD: senha_secreta_qa
      POSTGRES_DB: postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres_qa_data:/var/lib/postgresql/data
    restart: always

volumes:
  postgres_qa_data:
    driver: local
```

### 🔍 Explicação Detalhada Linha por Linha:
- `services:`: Inicia a lista de serviços (containers) que queremos criar.
- `postgres-qa:`: Nome interno atribuído ao serviço dentro da rede do Docker.
- `image`: p`ostgres:16-alpine`: Baixa a imagem oficial do PostgreSQL na versão 16. A tag `-alpine` indica que o sistema operacional de base é o Alpine Linux, uma distribuição extremamente leve de apenas 5MB, garantindo performance e download rápido.
- `container_name`: postgres_banco_qa: Nome amigável que aparecerá listado no seu terminal e no Docker Desktop.
- `environment:`: Define as variáveis de ambiente necessárias para inicializar o Postgres:
    - `POSTGRES_USER`: Cria o usuário administrador padrão da base de dados (`admin_qa`).
    - `POSTGRES_PASSWORD`: Define a senha master para autenticação do usuário (`senha_secreta_qa`).
    - `POSTGRES_DB`: Nome do banco inicial padrão que o Postgres cria automaticamente na inicialização (`postgres`).
- `ports:` - "5432:5432": Mapeamento de portas. O primeiro número (5432) representa a porta exposta no seu computador real (Host). O segundo número (`5432`) é a porta nativa onde o Postgres escuta dentro do container isolado. Isso permite que ferramentas externas (como o DBeaver) conectem-se ao container acessando `localhost:5432`.
- v`olumes:`: Mapeia um volume nomeado (`postgres_qa_data`) apontando para a pasta interna `/var/lib/postgresql/data`(onde o Postgres salva os arquivos físicos de tabelas). Isso garante a persistência dos dados: se você derrubar ou deletar o container, seus dados criados não serão apagados.
- `restart`: always: Garante que, se o container cair por falta de memória ou se o computador for reiniciado, o Docker subirá o banco novamente de forma automática.

## 🚀 10. Subindo o Banco de Dados
Com o Docker Desktop aberto em sua máquina, abra o terminal do seu sistema operacional na pasta raiz do projeto (onde salvou o arquivo `docker-compose.yml`) e execute o seguinte comando:

```bash
docker compose up -d
```

`Nota de QA`: O parâmetro `d` significa detached mode (modo desanexado). Ele faz com que o container rode em segundo plano, liberando o terminal imediatamente para você continuar trabalhando.

### Verificando a Saúde do Container
Para validar se o container inicializou corretamente e está ativo, utilize o comando:

```bash
docker ps
```
Você verá uma tabela no terminal indicando o ID do container, imagem, portas e a coluna `STATUS` exibindo algo como `Up X minutes` (Ativo há X minutos).

### Analisando os Logs do Banco
Caso ocorra algum erro e o banco não suba, você pode auditar o comportamento interno do sistema usando:

```bash
docker logs postgres_banco_qa
```
Procure pela mensagem clássica de sucesso do Postgres nos logs: `database system is ready to accept connections`.

## 🔗 11. Conectando no PostgreSQL (Parâmetros de Rede)
Para conectar qualquer aplicação ou ferramenta visual (como DBeaver ou scripts Python) ao nosso banco de dados recém-criado, você precisará preencher um conjunto padrão de parâmetros de conexão conhecidos como credenciais de rede:
- `Host (Endereço/Servidor)`: `localhost` ou `127.0.0.1` (indica que o banco está rodando na sua própria máquina atual).
- `Port (Porta)`: `5432` (Porta padrão do PostgreSQL).
- `Database (Banco de dados inicial)`: `postgres` (O banco base configurado no Compose).
- `User (Usuário)`: `admin_qa`
- `Password (Senha)`: `senha_secreta_qa`

### 🗺️ Fluxo de Conexão entre Componentes
Abaixo ilustramos como as ferramentas interagem através da rede local com o container isolado:

```mermaid
graph LR
    subgraph Computador_Fisico["Seu Computador (Host)"]
        DBeaver["📊 DBeaver Client"] -->|Conecta via localhost:5432| Port5432["Porta Exposta: 5432"]
        Python["🐍 Scripts Python"] -->|Conecta via localhost:5432| Port5432
    end

    subgraph Docker_Engine["Ambiente Docker Isolado"]
        Port5432 --> Container["🐋 Container: postgres_banco_qa"]
        Container --> Postgres["🐘 Engine PostgreSQL 16"]
        Postgres --> Volume["💾 Volume: postgres_qa_data"]
    end
```

## 🛠️ 12. Criando o Banco de Dados via SQL
Por padrão, nos conectamos ao banco inicial `postgres. Contudo, a boa prática de engenharia dita que cada sistema/aplicação tenha seu próprio banco de dados isolado. Vamos criar um banco dedicado chamado `empresa`.

No console SQL do seu DBeaver, digite e execute o comando:

```SQL
CREATE DATABASE empresa;
```

### 🔍 Explicação de cada palavra:
- `CREATE`: Palavra reservada do SQL que instrui o SGBD a construir uma nova estrutura física ou lógica.
- `DATABASE`: Define o tipo de objeto de alto nível que desejamos criar (um banco de dados completo que conterá esquemas e tabelas).
- `empresa`: É o identificador (nome) escolhido por nós para o banco de dados. Deve ser único dentro do SGBD e preferencialmente não conter espaços ou caracteres especiais.

## 📐 13. Criando Tabelas com Constraints (Restrições)
Dentro do banco `empresa`, precisamos desenhar nossas tabelas. Para garantir que a aplicação não insira dados corrompidos ou inválidos, aplicamos travas de segurança chamadas Constraints (Restrições).

### 💡 Conceitos Fundamentais de Constraints para QA:
- `PRIMARY KEY` (Chave Primária / PK): Identificador exclusivo de uma linha na tabela. Não pode se repetir e nunca pode ser nula. (Ex: o número do seu CPF ou o ID sequencial de um usuário).
- `FOREIGN KEY` (Chave Estrangeira / FK): Cria um vínculo de relacionamento entre duas tabelas. Garante a Integridade Referencial (Ex: um registro na tabela `pedidos` só pode ser inserido se contiver o ID de um cliente que realmente exista na tabela `clientes`).
- `NOT NULL`: Obriga o preenchimento da coluna. O banco rejeitará qualquer tentativa de salvar um dado vazio/nulo nessa posição (Ex: campo `senha` ou `email`).
- `UNIQUE`: Impede que valores se repitam na mesma coluna, mas permite valores nulos caso não acompanhado de NOT NULL (Ex: não podem existir dois clientes cadastrados com o mesmo `email`).
- `CHECK`: Uma validação lógica personalizada executada diretamente no banco. O dado só entra se passar no teste da regra (Ex: `CHECK (preco > 0`) impede preços negativos ou zerados.
- `DEFAULT`: Define um valor padrão automático caso a aplicação esqueça de enviar a informação durante a inserção (Ex: `status DEFAULT "Ativo"`).
- `SERIAL`: Um gerador sequencial automático de números inteiros (1, 2, 3, 4...). É ideal para criação automática de IDs de chaves primárias sem que a aplicação precise calcular o próximo número.

### Script SQL de Criação do Schema (`database/init.sql`)

```SQL
-- 1. Tabela de Categorias de Produtos
CREATE TABLE categorias (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL UNIQUE
);

-- 2. Tabela de Clientes
CREATE TABLE clientes (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(150) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    telefone VARCHAR(20),
    data_cadastro DATE DEFAULT CURRENT_DATE,
    status VARCHAR(20) DEFAULT 'Ativo' CHECK (status IN ('Ativo', 'Inativo', 'Bloqueado'))
);

-- 3. Tabela de Funcionários
CREATE TABLE funcionarios (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(150) NOT NULL,
    cargo VARCHAR(100) NOT NULL,
    salario NUMERIC(10, 2) CHECK (salario > 0),
    data_admissao DATE NOT NULL
);

-- 4. Tabela de Produtos
CREATE TABLE produtos (
    id SERIAL PRIMARY KEY,
    categoria_id INTEGER NOT NULL,
    nome VARCHAR(150) NOT NULL,
    preco NUMERIC(10, 2) NOT NULL CHECK (preco >= 0),
    estoque_atual INTEGER NOT NULL DEFAULT 0 CHECK (estoque_atual >= 0),
    CONSTRAINT fk_categoria FOREIGN KEY (categoria_id) REFERENCES categorias(id) ON DELETE CASCADE
);

-- 5. Tabela de Pedidos
CREATE TABLE pedidos (
    id SERIAL PRIMARY KEY,
    cliente_id INTEGER NOT NULL,
    funcionario_id INTEGER,
    data_pedido TIMESTAMP DEFAULT NOW(),
    valor_total NUMERIC(10, 2) DEFAULT 0.00,
    status_pedido VARCHAR(30) DEFAULT 'Pendente' CHECK (status_pedido IN ('Pendente', 'Pago', 'Enviado', 'Cancelado')),
    CONSTRAINT fk_cliente FOREIGN KEY (cliente_id) REFERENCES clientes(id),
    CONSTRAINT fk_funcionario FOREIGN KEY (funcionario_id) REFERENCES funcionarios(id)
);
```

### 🗺️ Diagrama de Relacionamento de Entidades (ERD)
O relacionamento lógico configurado pelas chaves estrangeiras (`FOREIGN KEY`) estrutura o banco da seguinte forma:

```mermaid
erDiagram
    clientes ||--o{ pedidos : "faz"
    funcionarios ||--o{ pedidos : "processa"
    categorias ||--o{ produtos : "contém"
    produtos ||--o{ pedidos : "adicionado em (simplificado)"
```

### 🔤 14. Tipos de Dados no PostgreSQL
Definir o tipo de dado correto de uma coluna é crucial para a integridade do sistema e economia de armazenamento. Como QA, encontrar campos salvos com o tipo errado (ex: salvar datas ou números como texto) é um indicador clássico de falha de arquitetura.

### Os principais tipos de dados que você encontrará no Postgres são:
- `INTEGER`: Armazena números inteiros positivos ou negativos de tamanho padrão (de -2 bilhões até +2 bilhões). Ideal para IDs comuns, quantidades em estoque e contadores.
- `BIGINT`: Números inteiros massivos (8 bytes). Utilizado em sistemas globais onde o número de registros ultrapassa a escala de bilhões (ex: transações bancárias mundiais ou visualizações no YouTube).
- `VARCHAR(N)`: Texto de tamanho variável com um limite máximo definido por N. Se definir VARCHAR(100), você pode armazenar strings de 1 a 100 caracteres. Espaços não utilizados não gastam memória física. Ideal para nomes, e-mails e senhas criptografadas.
- `TEXT`: Texto de tamanho ilimitado. Utilizado para descrições longas de produtos, corpos de posts em blogs ou logs de erro do sistema.
- `BOOLEAN`: Tipo lógico puro. Aceita apenas três estados: `TRUE` (verdadeiro), `FALSE` (falso) ou `NULL` (desconhecido/vazio). Muito usado para flags como ativo, pago, notificado.
- `DATE`: Armazena apenas uma data de calendário (Ano, Mês, Dia), sem fuso horário ou hora (Ex: 2026-07-02). Perfeito para datas de nascimento ou admissão.
- `TIMESTAMP`: Armazena data completa e hora exata (Ano, Mês, Dia, Hora, Minuto, Segundo, Milissegundos). Se configurado como TIMESTAMP WITH TIME ZONE (TIMESTAMPTZ), ele computa o fuso horário local, crucial para auditorias e logs de criação de registros.
- `NUMERIC` / `DECIMAL`: Tipo numérico de precisão exata fixa. Você define o número total de dígitos (precision) e quantos deles ficam após a vírgula (scale). Exemplo: NUMERIC(10,2) aceita um número de até 10 dígitos, sendo 2 decimais (ex: 99999999.99). Obrigatório para valores financeiros/monetários, pois impede erros de arredondamento de ponto flutuante.
- `REAL` / `DOUBLE PRECISION`: Números de ponto flutuante de precisão variável. São processados muito rápido pela CPU, mas podem apresentar micro-diferenças matemáticas de arredondamento. Usados em coordenadas geográficas, medições científicas ou pesos de balança.
- `UUID`: Universally Unique Identifier. Um identificador alfanumérico aleatório mundialmente único de 128 bits (Ex: `a1b2c3d4-e5f6-7a8b-9c0d-e1f2a3b4c5d6`). Muito usado em arquiteturas de microsserviços para evitar que IDs sequenciais óbvios (1, 2, 3...) fiquem visíveis nas URLs expondo dados sensíveis (Vulnerabilidade de IDOR).
- `JSON` / `JSONB`: Armazena estruturas de dados no formato NoSQL JSON dentro de uma coluna do banco relacional. O tipo JSONB salva o dado em um formato binário decomposto e indexável, permitindo consultas ultravelozes dentro do objeto JSON, ideal para payloads de APIs dinâmicas e integrações de terceiros.

## 📥 15. Inserindo Dados (Massa de Testes Semeadora)
O comando `INSERT INTO` serve para popular nossas tabelas com registros reais. Como profissionais de teste, criar uma massa rica e com dados variados (incluindo cenários de borda) é vital para o sucesso das validações de software.

Abaixo está o script completo (`database/inserts.sql`) com bastante massa de dados cobrindo múltiplos cenários:

```SQL
-- Inserindo Categorias
INSERT INTO categorias (nome) VALUES 
('Eletrônicos'), ('Vestuário'), ('Alimentos'), ('Livros'), ('Casa e Decoração');

-- Inserindo Clientes (Ativos, Inativos e Bloqueados para testes de filtros)
INSERT INTO clientes (nome, email, telefone, data_cadastro, status) VALUES 
('Ana Silva', 'ana.silva@email.com', '11999998888', '2026-01-10', 'Ativo'),
('Bruno Costa', 'bruno.c@email.com', '21988887777', '2026-01-15', 'Inativo'),
('Carlos Souza', 'carlos.s@email.com', '31977776666', '2026-02-01', 'Ativo'),
('Daniela Lima', 'daniela.l@email.com', '11966665555', '2026-02-20', 'Bloqueado'),
('Eduardo Rocha', 'eduardo.r@email.com', NULL, '2026-03-01', 'Ativo'),
('Fernanda Alves', 'fernanda.a@email.com', '11955554444', '2026-03-15', 'Ativo'),
('Gabriel Santos', 'gabriel.s@email.com', '21944443333', '2026-04-10', 'Inativo'),
('Helena Oliveira', 'helena.o@email.com', NULL, '2026-05-01', 'Ativo');

-- Inserindo Funcionários (Faixas salariais distintas)
INSERT INTO funcionarios (nome, cargo, salario, data_admissao) VALUES 
('Alice Rodrigues', 'Gerente de Vendas', 7500.00, '2024-05-12'),
('Rodrigo Melo', 'Analista de Suporte', 3200.00, '2025-01-10'),
('Beatriz Nunes', 'Vendedor Sênior', 4500.00, '2024-11-01'),
('Marcos Prado', 'Vendedor Júnior', 2500.00, '2025-06-15');

-- Inserindo Produtos vinculados às Categorias
INSERT INTO produtos (categoria_id, nome, preco, estoque_atual) VALUES 
(1, 'Smartphone Galaxy S24', 4500.00, 25),
(1, 'Notebook Dell Inspiron', 3800.00, 12),
(1, 'Fone de Ouvido Bluetooth', 250.00, 150),
(2, 'Camiseta Algodão Premium', 89.90, 200),
(2, 'Calça Jeans Slim', 149.90, 85),
(3, 'Café Espresso Gourmet 500g', 34.90, 40),
(3, 'Chocolate Amargo 70%', 12.50, 0), -- Produto esgotado (Cenário de Teste!)
(4, 'Livro: Código Limpo (Clean Code)', 95.00, 18),
(4, 'Livro: O Codificador Limpo', 85.00, 5),
(5, 'Luminária de Mesa LED', 120.00, 30);

-- Inserindo Pedidos com múltiplos status e valores para testes de relatórios e Joins
INSERT INTO pedidos (cliente_id, funcionario_id, data_pedido, valor_total, status_pedido) VALUES 
(1, 3, '2026-05-10 14:30:00', 4750.00, 'Pago'),
(3, 3, '2026-05-12 10:15:00', 250.00, 'Enviado'),
(5, 4, '2026-06-01 16:45:00', 124.80, 'Pago'),
(1, 4, '2026-06-15 09:00:00', 3800.00, 'Pendente'),
(6, 3, '2026-06-20 11:30:00', 95.00, 'Pago'),
(2, NULL, '2026-06-25 18:00:00', 149.90, 'Pendente'), -- Pedido feito via e-commerce sem atendente fixo
(3, 4, '2026-06-28 15:20:00', 120.00, 'Cancelado'); -- Cenário de pedido desfeito
```

## 🔍 16. O Comando SELECT (Consultas Básicas)
O comando SELECT é a ferramenta mais utilizada pelo QA no dia a dia. Ele serve para extrair e inspecionar informações armazenadas nas tabelas.

Estrutura e Modificadores:
- `SELECT * FROM tabela;`: O asterisco (*) funciona como um curinga que significa "me traga todas as colunas existentes nesta tabela". É ótimo para exploração inicial de dados.
- `SELECT coluna1, coluna2 FROM tabela;`: Especifica quais colunas você quer exibir, economizando memória no tráfego de rede e deixando o resultado limpo.
- `Alias (AS)`: Permite renomear temporariamente o cabeçalho de uma coluna na exibição do resultado para torná-lo mais legível.
- `ORDER BY`: Ordena os resultados com base em uma coluna. Use `ASC` para ordem crescente (padrão) e `DESC` para ordem decrescente.
- `LIMIT`: Restringe a quantidade máxima de linhas retornadas pela consulta. Crucial para paginação de dados e testes de performance.
- `OFFSET`: Pula uma quantidade de linhas determinada antes de começar a retornar os dados. Combinado com o LIMIT, forma a lógica por trás da paginação de resultados de qualquer tela Web.
- `DISTINCT`: Elimina linhas duplicadas do resultado visualizado, exibindo apenas ocorrências únicas.

Exemplos Práticos:

```SQL
-- Buscar todos os dados dos clientes cadastrados
SELECT * FROM clientes;

-- Buscar apenas nome e e-mail dos clientes, renomeando as colunas no resultado (Alias)
SELECT nome AS nome_do_cliente, email AS email_de_contato FROM clientes;

-- Listar produtos do mais caro para o mais barato (Ordem Decrescente)
SELECT nome, preco FROM produtos ORDER BY preco DESC;

-- Paginação: Buscar os 3 produtos mais baratos pulando o primeiro registro
SELECT nome, preco FROM produtos ORDER BY preco ASC LIMIT 3 OFFSET 1;

-- Descobrir quais status diferentes existem na tabela de clientes sem repetições
SELECT DISTINCT status FROM clientes;
```

## 🎛️ 17. Filtrando Dados com a Cláusula `WHERE`
Para refinar as buscas e encontrar registros específicos (ex: rastrear um bug que ocorre somente com clientes inativos), adicionamos a cláusula `WHERE` atuando como um filtro de linhas.

### Operadores Disponíveis para Filtros:
- `=, <, >, >=, <=`: Operadores matemáticos e lógicos padrão de comparação.
- `<>, !=`: Duas formas válidas no Postgres para representar a desigualdade ("diferente de").
- `LIKE`: Busca por correspondência de texto parcial. Usa o caractere % como curinga. É case-sensitive (diferencia maiúsculas de minúsculas).
- `ILIKE`: Exclusivo e extremamente útil no PostgreSQL. Funciona igual ao LIKE, porém é case-insensitive (ignora se o texto está em maiúsculo ou minúsculo).
- `BETWEEN`: Filtra valores dentro de uma faixa inclusiva (ex: entre um valor X e um valor Y).
- `IN / NOT IN`: Verifica se o valor da coluna está (ou não está) contido em uma lista específica de opções fornecida entre parênteses.
- `IS NULL / IS NOT NULL`: Verifica se o campo está completamente vazio (nulo) ou preenchido. Lembre-se: no SQL, NULL não é igual a zero ou string vazia, é a ausência total de dado, portanto nunca use = NULL, use sempre IS NULL.

Exemplos Práticos para QA:

```SQL
-- Encontrar produtos com preço exatamente igual a 120.00
SELECT * FROM produtos WHERE preco = 120.00;

-- Encontrar produtos esgotados (Massa de teste para validação de comportamento de estoque zerado)
SELECT * FROM produtos WHERE estoque_atual = 0;

-- Buscar clientes cujo e-mail termine estritamente com '@email.com' (Case-sensitive)
SELECT * FROM clientes WHERE email LIKE '%@email.com';

-- Buscar produtos cujo nome contenha a palavra 'galaxy' em qualquer formato (Ex: Galaxy, GALAXY, galaxy)
SELECT * FROM produtos WHERE nome ILIKE '%galaxy%';

-- Filtrar funcionários que ganham salários na faixa entre 3000 e 5000 reais
SELECT nome, salario FROM funcionarios WHERE salario BETWEEN 3000.00 AND 5000.00;

-- Buscar pedidos cujo status atual seja 'Pago' ou 'Enviado'
SELECT * FROM pedidos WHERE status_pedido IN ('Pago', 'Enviado');

-- Identificar clientes que esqueceram ou optaram por não cadastrar o número de telefone
SELECT * FROM clientes WHERE telefone IS NULL;
```

## 🔀 18. Operadores Lógicos (`AND, OR, NOT`)
Quando precisamos combinar múltiplos filtros na cláusula WHERE para criar regras de validação complexas, utilizamos os operadores lógicos:

- `AND`: Exige que todas as condições encadeadas sejam obrigatoriamente verdadeiras para que o registro seja exibido.
- `OR`: Exibe o registro se pelo menos uma das condições especificadas for verdadeira.
- `NOT`: Inverte o sentido lógico da expressão vindo logo a seguir.

Exemplos Práticos:

```SQL
-- Buscar clientes que estão com status 'Ativo' E nasceram/cadastraram no estado de São Paulo (DDD 11)
SELECT * FROM clientes WHERE status = 'Ativo' AND telefone LIKE '11%';

-- Buscar produtos que estão com estoque baixo (menos de 10) OU que custem mais de 4000 reais
SELECT * FROM produtos WHERE estoque_atual < 10 OR preco > 4000.00;

-- Buscar todos os clientes, EXCETO aqueles que possuem status 'Bloqueado'
SELECT * FROM clientes WHERE NOT status = 'Bloqueado';
```

## 📝 19. Modificando Dados com UPDATE
O comando UPDATE altera valores de registros que já existem nas tabelas do banco de dados.

> [!WARNING]
> 🛑 ATENÇÃO MÁXIMA DE QA: O Perigo do `UPDATE sem WHERE`!
Se você executar o comando UPDATE tabela SET coluna = valor; sem especificar a cláusula WHERE, o banco de dados atualizará TODAS AS LINHAS DA TABELA indiscriminadamente com aquele valor. Em produção, isso causa desastres catastróficos. Em ambientes de homologação, destrói sua massa de testes. Sempre revise seu WHERE antes de rodar um UPDATE.

Exemplos Práticos e Boas Práticas:

```SQL
-- BOA PRÁTICA: Primeiro faça um SELECT usando o filtro para certificar-se de que está pegando a linha certa
SELECT id, nome, status FROM clientes WHERE id = 2;

-- Agora execute a alteração controlada utilizando a Chave Primária (ID) como filtro de segurança
UPDATE clientes 
SET status = 'Ativo', telefone = '21911112222' 
WHERE id = 2;

-- Aplicar reajuste em massa controlado: Aumentar em 10% o preço de todos os produtos da categoria 1
UPDATE produtos 
SET preco = preco * 1.10 
WHERE categoria_id = 1;
```

## 🗑️ 20. Removendo Dados (DELETE, TRUNCATE e DROP)
Existem três formas distintas de remover estruturas ou dados no SQL. Compreender a diferença cirúrgica entre elas evita a destruição acidental do ambiente de testes.

- `DELETE FROM tabela WHERE ...;`: Remove linhas específicas baseando-se em um filtro. É uma operação cirúrgica linha por linha. Se rodar sem WHERE, limpa todos os dados, mas mantém a estrutura da tabela intacta (e consome mais recursos computacionais por registrar logs de deleção linha por linha).
- `TRUNCATE TABLE tabela;`: Esvazia completamente os dados de uma tabela de forma ultraveloz. Ele não deleta linha por linha; ele joga fora o armazenamento interno de dados e o recria zerado. Não aceita cláusula WHERE. É excelente para resetar bases de massa de teste rapidamente entre execuções de testes automatizados. Mantém a estrutura física da tabela pronta.
- `DROP TABLE tabela;`: Destrói completamente a tabela. Apaga todos os registros de dados E remove a própria estrutura, colunas e definições do banco de dados. A tabela deixa de existir.

### 🔍 Resumo de Diferenças:

| Comando    | Remove Dados? | Remove Estrutura? | Aceita `WHERE`? | Velocidade                  |
| ---------- | ------------- | ----------------- | --------------- | --------------------------- |
| `DELETE`   | Sim           | Não               | Sim             | Lenta (logada)              |
| `TRUNCATE` | Sim           | Não               | Não             | Ultra rápida                |
| `DROP`     | Sim           | Sim               | Não             | Remove a estrutura (tabela) |


Exemplos Práticos:

```SQL
-- Deletar um cliente específico que cancelou a conta via LGPD
DELETE FROM clientes WHERE id = 4;

-- Resetar a tabela de pedidos para reiniciar uma suite de testes de automação
TRUNCATE TABLE pedidos CASCADE;

-- Eliminar por completo do sistema uma tabela antiga descontinuada
DROP TABLE funcionarios;
```

> [!IMPORTANT]
> O comando CASCADE no TRUNCATE avisa ao Postgres para limpar também as tabelas filhas que possuem chaves estrangeiras apontando para ela, evitando erros de violação de integridade.

## 🔗 21. Cruzando Dados com JOINS (Junções)
Em bancos relacionais, os dados ficam espalhados em diferentes tabelas para evitar redundâncias. Quando precisamos consolidar uma informação completa (ex: um relatório de pedidos mostrando o nome real do cliente em vez de apenas o número do cliente_id), unimos as tabelas através dos operadores de `JOIN`.

Os Tipos de Joins Explicados Visualmente:
- `INNER JOIN`: Retorna registros somente se houver uma correspondência exata em ambas as tabelas. Se um pedido não tiver cliente, ou um cliente não tiver pedido, eles ficam de fora.
- `LEFT JOIN (ou LEFT OUTER JOIN)`: Traz todos os registros da tabela da esquerda (declarada primeiro), junto com os dados correspondentes da tabela da direita. Se não houver par na direita, os campos dela vêm preenchidos como NULL.
- `RIGHT JOIN`: O inverso do Left. Traz todos da tabela da direita e os correspondentes da esquerda. (Pouco usado na prática, pois podemos obter o mesmo efeito invertendo a ordem das tabelas no Left Join).
- `FULL JOIN`: Retorna todos os registros de ambas as tabelas. Quando não há correspondência de um lado ou de outro, preenche com NULL.
- `CROSS JOIN`: Executa um produto cartesiano. Multiplica cada linha da primeira tabela por todas as linhas da segunda tabela. (Útil em QA para gerar combinações maciças de matrizes de testes de combinações de dados).
- `SELF JOIN`: É quando uma tabela faz um JOIN com ela mesma. Usado quando a tabela possui um relacionamento interno hierárquico (Ex: uma coluna gerente_id dentro da tabela de funcionarios apontando para o ID de outro funcionário).

Scripts Práticos de Junção:

```SQL
-- 1. INNER JOIN: Listar pedidos mostrando o nome do cliente e o nome do funcionário que atendeu
SELECT 
    p.id AS numero_pedido,
    c.nome AS nome_cliente,
    f.nome AS nome_atendente,
    p.valor_total
FROM pedidos p
INNER JOIN clientes c ON p.cliente_id = c.id
INNER JOIN funcionarios f ON p.funcionario_id = f.id;

-- 2. LEFT JOIN: Listar TODOS os clientes e os números de pedidos que eles fizeram
-- Excelente para QA identificar clientes "Inativos" que nunca compraram nada (retornam id do pedido como NULL)
SELECT 
    c.id AS codigo_cliente,
    c.nome AS nome_cliente,
    p.id AS numero_pedido
FROM clientes c
LEFT JOIN pedidos p ON c.id = p.cliente_id;

-- 3. CROSS JOIN: Gerar matriz de testes combinando todas as categorias com todos os status de clientes
SELECT cat.nome AS categoria, cli.status AS status_cliente
FROM categorias cat
CROSS JOIN (SELECT DISTINCT status FROM clientes) cli;
```

## 📊 22. Agrupando Dados com GROUP BY
O comando GROUP BY agrupa linhas que possuem os mesmos valores em colunas específicas. Ele transforma um conjunto detalhado de dados em um resumo estatístico consolidado.

Sempre que utilizamos GROUP BY, as colunas selecionadas no SELECT devem ser aquelas que constam no agrupamento ou estarem encapsuladas dentro de funções agregadoras.

```SQL
-- Descobrir a quantidade de produtos cadastrados em cada categoria do sistema
SELECT categoria_id, COUNT(id) AS total_produtos
FROM produtos
GROUP BY categoria_id;

-- Calcular o faturamento total acumulado por cliente em pedidos já realizados
SELECT cliente_id, SUM(valor_total) AS total_gasto
FROM pedidos
GROUP BY cliente_id;
```

## 🧪 23. Filtrando Agrupamentos com HAVING
Muitos iniciantes confundem o uso do WHERE com o HAVING. A regra cirúrgica é:
- `WHERE`: Filtra linhas antes que o agrupamento aconteça. Ele não funciona com funções agregadoras (ex: WHERE SUM(valor) > 10 é inválido).
- `HAVING`: Filtra os grupos já consolidados depois que o GROUP BY realizou o seu papel.

```SQL
-- Buscar apenas as categorias de produtos que possuem mais de 2 itens em estoque cadastrados
SELECT categoria_id, COUNT(id) AS total_produtos
FROM produtos
GROUP BY categoria_id
HAVING COUNT(id) > 2;

-- Identificar funcionários cujas somas de vendas processadas ultrapassam 4000 reais
SELECT funcionario_id, SUM(valor_total) AS vendas_totais
FROM pedidos
WHERE funcionario_id IS NOT NULL
GROUP BY funcionario_id
HAVING SUM(valor_total) > 4000.00;
```

## 🧮 24. Funções SQL Nativas Essenciais
O PostgreSQL oferece uma ampla biblioteca de funções embutidas. Abaixo estão listadas as principais divididas por categoria, fundamentais para a criação de asserções em automações de testes:

### Funções de Agregação Matemáticas:
- `COUNT()`: Conta o número total de registros ou ocorrências não-nulas.
- `SUM()`: Soma todos os valores numéricos de uma coluna específica.
- `AVG()`: Calcula a média aritmética simples dos valores da coluna.
- `MIN()`: Encontra o menor valor contido naquela coluna.
- `MAX()`: Encontra o maior valor contido naquela coluna.
- `ROUND(valor, casas)`: Arredonda um número decimal para o número de casas configurado.

### Funções de Manipulação de Strings (Texto):
- `UPPER()`: Converte todo o texto para letras maiúsculas.
- `LOWER()`: Converte todo o texto para letras minúsculas (Ótimo para normalizar e-mails em testes).
- `LENGTH()`: Conta e retorna a quantidade de caracteres contidos em uma string.

### Funções de Data e Tempo:
- `NOW()`: Retorna a data, hora, minutos e segundos atuais do sistema de forma exata.
- `CURRENT_DATE`: Retorna estritamente o dia/mês/ano atual do servidor.

### Função de Tratamento de Nulos:
COALESCE(coluna, valor_alternativo): Avalia os argumentos em ordem e retorna o primeiro valor não-nulo encontrado. É espetacular para evitar exibir termos em branco em relatórios, substituindo o temido NULL por um texto legível.

```SQL
-- Praticando as funções nativas em uma única query de auditoria
SELECT 
    COUNT(*) AS total_produtos_cadastrados,
    SUM(estoque_atual) AS volume_total_estoque,
    ROUND(AVG(preco), 2) AS preco_medio_produtos,
    MIN(preco) AS produto_mais_barato,
    MAX(preco) AS produto_mais_caro
FROM produtos;

-- Exemplo do COALESCE substituindo telefones não cadastrados
SELECT nome, COALESCE(telefone, 'Telefone não informado') AS contato FROM clientes;
```

## 🔄 25. Subqueries (Subconsultas)
Uma Subquery é, essencialmente, uma consulta SELECT aninhada dentro de outra consulta principal. O resultado retornado pela subquery interna é repassado e utilizado pela query externa como critério de filtro ou computação de dados.

```SQL
-- Cenário 1: Encontrar todos os produtos cujo preço seja superior à média de preço de TODOS os produtos
SELECT nome, preco 
FROM produtos 
WHERE preco > (SELECT AVG(preco) FROM produtos);

-- Cenário 2: Localizar dados dos clientes que realizaram compras de alto valor (acima de 3000 reais)
SELECT nome, email 
FROM clientes 
WHERE id IN (SELECT cliente_id FROM pedidos WHERE valor_total > 3000.00);
```

## 👓 26. O que são Views (Visões)?
Pense em uma View como uma "tabela virtual" ou um atalho inteligente. Ela não armazena dados fisicamente em disco de forma duplicada; em vez disso, ela guarda uma query de consulta complexa (como um relatório cheio de JOINs e filtros) sob um nome simples. Quando você faz um SELECT na View, o banco executa a query mapeada por baixo dos panos em tempo real.

### Vantagens:
- Simplifica buscas repetitivas para o time de desenvolvimento e QA.
- Centraliza regras de negócio complexas.
- Protege a segurança permitindo que usuários vejam resultados de cálculos sem dar acesso direto às tabelas originais.

```SQL
-- Criando uma View que consolida o relatório financeiro de pedidos de forma limpa
CREATE VIEW vw_resumo_pedidos AS
SELECT 
    p.id AS pedido_id,
    c.nome AS cliente,
    p.valor_total,
    p.status_pedido,
    p.data_pedido
FROM pedidos p
INNER JOIN clientes c ON p.cliente_id = c.id;

-- Como o QA consulta o relatório agora? De forma ultra simplificada:
SELECT * FROM vw_resumo_pedidos WHERE status_pedido = 'Pago';
```

## ⚡ 27. Índices (Performance em Consultas)
Quando uma tabela possui poucos registros, o PostgreSQL faz um escaneamento linear completo nela (Sequential Scan) para encontrar uma linha, o que é instantâneo. Mas imagine uma tabela com 50 milhões de clientes. Procurar um cliente por e-mail sem otimização exigiria que o banco lesse os 50 milhões de registros, travando o disco rígido da aplicação.

Um Índice (Index) funciona exatamente como o índice remissivo nas últimas páginas de um livro técnico pesado. Em vez de ler o livro todo para achar a palavra "Docker", você vai no índice, descobre as páginas exatas e vai direto ao ponto.

As Chaves Primárias (PRIMARY KEY) e campos com restrição UNIQUE criam índices automaticamente. Para outras colunas muito buscadas no WHERE, criamos manualmente.

```SQL
-- Criar um índice para otimizar a busca por nomes de clientes (Campo muito usado em filtros de busca de telas)
CREATE INDEX idx_clientes_nome ON clientes(nome);
```

Dica de QA para Testes de Performance: Índices aceleram drasticamente leituras (SELECT), porém, deixam inserções (INSERT) e atualizações (UPDATE) sutilmente mais lentas, pois toda vez que um dado entra, o índice também precisa ser reordenado em disco. O segredo é indexar apenas colunas críticas de busca.

## 🐍 28. Utilizando Python com Banco de Dados (psycopg2)
Para os Engenheiros de Teste Automatizado (QA Automation/SDET), interagir com o banco via código é fundamental para criar asserções robustas nos frameworks de testes (como PyTest ou Behave). No ecossistema Python, o driver padrão de mercado mais robusto e performático para o PostgreSQL é o psycopg2.

Insira a dependência do driver no arquivo requirements.txt:

psycopg2-binary==2.9.9

Instale a dependência via terminal utilizando o gerenciador de pacotes pip:

```Bash
pip install -r requirements.txt
```

Arquivo Central de Conexão (python/connection.py)
Este módulo estabelece o canal de comunicação seguro com o nosso banco rodando no Docker, implementando o padrão de tratamento de contextos do Python:

```python
import psycopg2
from psycopg2 import OperationalError

def obter_conexao():
    """Estabelece e retorna uma conexão ativa com o banco de dados PostgreSQL empresa."""
    try:
        conexao = psycopg2.connect(
            host="localhost",
            port="5432",
            database="empresa",
            user="admin_qa",
            password="senha_secreta_qa"
        )
        return conexao
    except OperationalError as erro:
        print(f"❌ Falha crítica de rede ao tentar conectar ao PostgreSQL: {erro}")
        return None
```

## 🐍 29. Criando o Banco de Dados via Python

```python
# python/create_database.py
import psycopg2
from psycopg2.extensions import ISOLATION_LEVEL_AUTOCOMMIT

def criar_banco_dados_automatizado():
    # Conectamos inicialmente ao banco 'postgres' padrão para ter permissão de criação
    conexao = psycopg2.connect(
        host="localhost", port="5432", user="admin_qa", password="senha_secreta_qa", database="postgres"
    )
    conexao.set_isolation_level(ISOLATION_LEVEL_AUTOCOMMIT) # Necessário para criar DB no Postgres
    cursor = conexao.cursor()
    
    try:
        cursor.execute("CREATE DATABASE empresa;")
        print("🎉 Banco de dados 'empresa' criado com absoluto sucesso via Python!")
    except psycopg2.errors.DuplicateDatabase:
        print("⚠️ O banco de dados 'empresa' já existe. Avançando para os próximos passos.")
    finally:
        cursor.close()
        conexao.close()

if __name__ == "__main__":
    criar_banco_dados_automatizado()

```
## 🐍 30. Criando Tabelas via Python

```python
# python/create_tables.py
from connection import obter_conexao

def criar_esquema_tabelas():
    conexao = obter_conexao()
    if not conexao:
        return

    cursor = conexao.cursor()
    
    sql_criar_tabelas = """
    CREATE TABLE IF NOT EXISTS categorias (
        id SERIAL PRIMARY KEY,
        nome VARCHAR(100) NOT NULL UNIQUE
    );
    
    CREATE TABLE IF NOT EXISTS produtos (
        id SERIAL PRIMARY KEY,
        categoria_id INTEGER NOT NULL REFERENCES categorias(id),
        nome VARCHAR(150) NOT NULL,
        preco NUMERIC(10,2) NOT NULL CHECK (preco >= 0),
        estoque_atual INTEGER NOT NULL DEFAULT 0,
        CONSTRAINT fk_categoria FOREIGN KEY (categoria_id) REFERENCES categorias(id)
    );
    """
    
    try:
        cursor.execute(sql_criar_tabelas)
        conexao.commit() # Salva as alterações de forma permanente no banco
        print("📐 Estrutura de tabelas mapeada e criada com sucesso!")
    except Exception as e:
        conexao.rollback() # Cancela em caso de erro estrutural
        print(f"❌ Erro ao criar tabelas: {e}")
    finally:
        cursor.close()
        conexao.close()

if __name__ == "__main__":
    criar_esquema_tabelas()
```

## 🐍 31. Inserindo Dados via Python (Massa Dinâmica)

```python
# python/insert_data.py
from connection import obter_conexao

def inserir_nova_categoria(nome_categoria):
    conexao = obter_conexao()
    if not conexao: return

    cursor = conexao.cursor()
    sql = "INSERT INTO categorias (nome) VALUES (%s) RETURNING id;"
    
    try:
        cursor.execute(sql, (nome_categoria,))
        id_gerado = cursor.fetchone()[0]
        conexao.commit()
        print(f"📥 Categoria '{nome_categoria}' inserida via Python. ID gerado no Banco: {id_gerado}")
        return id_gerado
    except Exception as e:
        conexao.rollback()
        print(f"❌ Falha ao inserir categoria via código: {e}")
    finally:
        cursor.close()
        conexao.close()

if __name__ == "__main__":
    inserir_nova_categoria("Automotivo")
    inserir_nova_categoria("Brinquedos")

```

## 🐍 32. Fazendo SELECT via Python (Métodos Fetch)
Para capturar e processar os registros de um SELECT dentro do código Python, utilizamos os métodos de busca do cursor:
- `fetchone()`: Retorna estritamente uma única linha (tupla) do resultado. Se a consulta trouxer mais linhas, ele pega a primeira e ignora o resto. Retorna None se nada for achado. Perfeito para buscas por Chave Primária (ID).
- `fetchmany(size)`: Retorna uma lista contendo a quantidade exata de linhas solicitadas no parâmetro size. Ótimo para processamento de lotes parciais (Batches).
- `fetchall()`: Captura todos os registros retornados pela query de uma única vez, estruturando-os como uma lista de tuplas em memória. Cuidado ao usar em tabelas gigantescas para não estourar a memória RAM da automação.

```python
# python/select_data.py
from connection import obter_conexao

def demonstrar_metodos_fetch():
    conexao = obter_conexao()
    if not conexao: return
    cursor = conexao.cursor()

    # Exemplo 1: fetchall() buscando todos os produtos
    cursor.execute("SELECT id, nome, preco FROM produtos;")
    todos_produtos = cursor.fetchall()
    print("\\n--- 📋 EXIBINDO TODOS OS PRODUTOS (fetchall) ---")
    for produto in todos_produtos:
        print(f"ID: {produto[0]} | Produto: {produto[1]} | Preço: R$ {produto[2]}")

    # Exemplo 2: fetchone() buscando um registro específico
    cursor.execute("SELECT nome FROM produtos WHERE id = 1;")
    produto_unico = cursor.fetchone()
    print("\\n--- 🔍 EXIBINDO PRODUTO ÚNICO (fetchone) ---")
    if produto_unico:
        print(f"Nome do produto com ID 1: {produto_unico[0]}")

    cursor.close()
    conexao.close()

if __name__ == "__main__":
    demonstrar_metodos_fetch()


🐍 33. UPDATE via Python

# python/update_data.py
from connection import obter_conexao

def atualizar_preco_produto_automatizado(produto_id, novo_preco):
    conexao = obter_conexao()
    if not conexao: return
    cursor = conexao.cursor()

    sql = "UPDATE produtos SET preco = %s WHERE id = %s;"
    
    try:
        cursor.execute(sql, (novo_preco, produto_id))
        linhas_afetadas = cursor.rowcount # Retorna quantas linhas o banco alterou de fato
        conexao.commit()
        if i := linhas_afetadas > 0:
            print(f"✅ Preço do produto ID {produto_id} atualizado com sucesso para R$ {novo_preco}!")
        else:
            print(f"⚠️ Atenção: Nenhum produto foi encontrado com o ID {produto_id}. Zero linhas alteradas.")
    except Exception as e:
        conexao.rollback()
        print(f"❌ Erro na execução do update via código: {e}")
    finally:
        cursor.close()
        conexao.close()

if __name__ == "__main__":
    atualizar_preco_produto_automatizado(1, 4899.90)
```

## 🐍 34. DELETE via Python

```python
# python/delete_data.py
from connection import obter_conexao

def limpar_produto_teste(produto_id):
    conexao = obter_conexao()
    if not conexao: return
    cursor = conexao.cursor()

    sql = "DELETE FROM produtos WHERE id = %s;"
    
    try:
        cursor.execute(sql, (produto_id,))
        conexao.commit()
        print(f"🗑️ Registro de teste ID {produto_id} limpo da base com sucesso.")
    except Exception as e:
        conexao.rollback()
        print(f"❌ Falha ao tentar deletar o registro: {e}")
    finally:
        cursor.close()
        conexao.close()

if __name__ == "__main__":
    limpar_produto_teste(99) # Simulando limpeza de ID inexistente ou de teste
```

## 🛡️ 35. Tratamento de Erros e Controle de Transações
Ao programar interações com bancos de dados, a robustez do código depende de um tratamento de erros impecável utilizando blocos try / except / finally.

### 💡 Arquitetura de Transações (Commit vs Rollback):
Um banco de dados relacional funciona sob o princípio de transações. Quando você executa comandos de escrita (INSERT, UPDATE, DELETE), as alterações ficam em um estado temporário de "rascunho" isolado.
- `commit()`: É o comando que consolida as escritas. Ele diz ao banco: "Tudo ocorreu bem, salve estas alterações permanentemente em disco de forma definitiva".
- `rollback()`: É o botão de emergência. Se qualquer erro ocorrer no meio de uma sequência de inserções, o rollback descarta tudo o que foi feito naquela sessão de rascunho, retornando o banco ao estado original seguro de antes do bloco iniciar.

Sempre feche os recursos abertos (cursor.close() e connection.close()) no bloco finally para evitar vazamentos de memória (Connection Leaks) no servidor.

```python
# Exemplo conceitual completo de estrutura robusta para automações de testes
try:
    conexao = obter_conexao()
    cursor = conexao.cursor()
    
    # Operações de teste aqui...
    cursor.execute("INSERT INTO categorias (nome) VALUES ('Teste Erro');")
    
    conexao.commit() # Confirmação se tudo correr perfeitamente
except Exception as erro:
    conexao.rollback() # Desfaz tudo imediatamente em caso de qualquer falha
    print(f"🚨 Transação abortada. Rollback executado devido ao erro: {erro}")
finally:
    if cursor: cursor.close()
    if conexao: conexao.close()
```

## ⚔️ 36. SQL Injection (Segurança em Testes e Código)
A Injeção de SQL (SQL Injection) é uma das vulnerabilidades de segurança mais críticas e antigas da história do desenvolvimento de software. Ela ocorre quando strings de consultas SQL são construídas através de concatenação direta de textos digitados pelo usuário final, sem sanitização.

❌ Exemplo ERRADO (Vulnerável a Injeção de Código Malicioso)
Imagine um campo de busca em uma tela web onde o usuário digita um nome. Se o código for escrito assim:

```python
# NÃO FAÇA ISSO! CONCATENAÇÃO DIRETA É UM CRIME DE SEGURANÇA!
usuario_input = "QualquerCoisa' OR '1'='1"
query_vulneravel = f"SELECT * FROM clientes WHERE nome = '{usuario_input}';"
# O banco executará: SELECT * FROM clientes WHERE nome = 'QualquerCoisa' OR '1'='1';
# Como '1'='1' é sempre verdadeiro, o hacker burlará a busca e terá acesso a TODOS os dados do sistema.
```

✅ Exemplo CORRETO (Uso Seguro de Parâmetros / Prepared Statements)
O driver psycopg2 resolve isso usando substituição parametrizada por tuplas. O driver envia o comando SQL separado do dado puro. O banco trata o dado estritamente como texto/valor, neutralizando qualquer comando SQL malicioso embutido.

```python
# Forma 100% Segura e Profissional Adotada por QA e Devs
usuario_input_seguro = "Ana Silva"
sql_seguro = "SELECT * FROM clientes WHERE nome = %s;"

# O caractere %s não é uma concatenação de string do Python, é um placeholder para o driver
cursor.execute(sql_seguro, (usuario_input_seguro,)) # O dado entra envelopado em uma tupla
```

## 📊 37. Conectando e Operando com DBeaver
O DBeaver é uma ferramenta de interface gráfica de usuário (GUI) universal para gerenciamento de bancos de dados. Ele permite visualizar tabelas, diagramas e executar scripts sem precisar usar a linha de comando do terminal.

### Configurando a Conexão Passo a Passo:
1. Abra o DBeaver em seu computador.
2. Clique no ícone de tomada com o símbolo de mais no canto superior esquerdo (Nova Conexão).
3. Selecione o banco PostgreSQL na lista e clique em Avançar.
4. Preencha as credenciais com base nos nossos parâmetros de rede definidos na Seção 11:
    - Host: localhost
    - Database: empresa
    - Username: admin_qa
    - Password: senha_secreta_qa
5. Clique no botão Testar Conexão no canto inferior esquerdo. (Se o DBeaver solicitar o download dos drivers de rede do Postgres, aceite e aguarde a conclusão automática).
6. Clique em Concluir. O banco de dados estará listado na barra lateral esquerda.

### Recursos Essenciais para o dia a dia do QA no DBeaver:
- `Executar SQL`: Abra um novo editor SQL pressionando F4 ou clicando no botão "SQL". Digite sua consulta e pressione Ctrl + Enter para rodar a linha selecionada.
- `Abrir Tabela Visivelmente`: Dê um duplo clique sobre o nome da tabela na barra lateral. O DBeaver abrirá uma aba com uma visualização idêntica a uma planilha do Excel com os dados reais.
- `Editar Registros Diretamente pela Tela`: Na aba de visualização de dados da tabela, você pode clicar duas vezes em qualquer célula de dado, alterar o valor manualmente e clicar no botão Save (ou clicar em Ctrl + S) na barra inferior para persistir a alteração diretamente no banco. Excelente para forçar cenários rápidos de teste manualmente.
- `Visualizar Relacionamentos (ERD Automático)`: Clique duas vezes sobre o nome do Banco ou do Schema (public) e acesse a aba Diagrama ER. O DBeaver desenhará automaticamente o fluxograma de relacionamentos de chaves estrangeiras entre as tabelas do seu projeto.

## 🏋️ 38. Exercícios Práticos Prontos para Treinamento
Pratique a escrita de queries resolvendo os seguintes exercícios baseados na estrutura do nosso projeto. Tente escrever o SQL antes de consultar gabaritos de terceiros.

### Nível: Iniciante (Filtros e Seleções Básicas)
- Escreva uma consulta que retorne todos os campos de todos os funcionários da empresa.
- Busque apenas o nome e o cargo de todos os funcionários cadastrados.
- Filtre todos os produtos que possuem preço estritamente maior que R$ 500,00.
- Liste todos os clientes que estão atualmente com o status de `Inativo`.
- Busque os dados cadastrais da cliente chamada `Ana Silva`.
- Selecione todos os pedidos que foram realizados no mês de maio de 2026.
- Liste os nomes das categorias cadastradas em ordem alfabética crescente.
- Traga os 3 produtos que possuem a maior quantidade de estoque atual.
- Busque todos os clientes que não possuem número de telefone preenchido no sistema.
- Descubra quais cargos diferentes existem na tabela de funcionários (sem repetições).

### Nível: Intermediário (Agrupamentos e Junções Simples)
- Exiba o nome do produto juntamente com o nome da sua respectiva categoria (Use Inner Join).
- Liste todos os pedidos feitos mostrando: ID do pedido, Data do Pedido e o Nome do Cliente que comprou.
- Calcule a média salarial de todos os funcionários trabalhando na empresa.
- Descubra qual é o maior preço de produto cadastrado na base de dados.
- Descubra qual é o menor salário pago entre os funcionários contratados.
- Conte quantos clientes estão cadastrados com o status de `Ativo`.
- Agrupe e conte a quantidade de pedidos realizados por cada status de pedido (Pendente, Pago, etc).
- Calcule o valor total gasto por cada cliente na tabela de pedidos usando GROUP BY.
- Mostre o nome do funcionário e o valor total acumulado de pedidos que ele atendeu/processou.
- Selecione todos os produtos cujo nome comece com a letra `C` (ignore maiúsculas/minúsculas).

### Nível: Avançado (Subqueries, Having e Combinações Complexas)
- Liste os nomes dos clientes que fizeram pedidos com status igual a `Pendente`.
- Mostre o ID do pedido e o valor total de todas as vendas cujo valor seja superior à média geral de vendas de toda a história da empresa.
- Liste as categorias que possuem um faturamento total somado acima de R$ 1.000,00.
- Exiba todos os funcionários que ganham mais do que o funcionário de ID número 3.
- Crie uma query usando Left Join que liste todos os clientes e identifique quais deles nunca realizaram nenhum pedido (o ID do pedido retornará NULL).
- Escreva um comando que reajuste em 5% o salário de todos os funcionários do cargo `Vendedor Júnior`.
- Busque os pedidos cancelados exibindo o nome do cliente e o nome do atendente que estava alocado nele.
- Selecione os produtos pertencentes às categorias `Eletrônicos` ou `Livros` usando filtros com subqueries de identificação.
- Conte quantos caracteres possui o nome do produto mais longo cadastrado na tabela de produtos.
- Crie uma consulta consolidada que exiba a data atual do servidor formatada ao lado do total geral de faturamento de pedidos aprovados (`Pago` ou `Enviado`).

## 🏆 39. Desafios Reais de Engenharia de QA
No dia a dia de um QA profissional, o time de desenvolvimento ou de negócios não vai pedir para você simplesmente "`fazer um join`". Eles vão relatar um comportamento estranho ou pedir uma validação de conformidade de regras. Use seus conhecimentos em SQL para resolver estes desafios reais de caça a bugs e inconsistências:

### Desafio 1: Detectar Usuários Duplicados na Base
Cenário de Bug: A equipe de suporte relatou que há clientes recebendo notificações em duplicidade. Há uma suspeita de que a validação do front-end falhou e permitiu o cadastro de e-mails duplicados na base.

Sua Missão SQL: Escreva uma consulta que vasculhe a tabela de clientes e retorne quais e-mails aparecem mais de uma vez cadastrados no banco de dados, indicando a quantidade de repetições de cada um.

### Desafio 2: Encontrar Pedidos Órfãos (Sem Clientes Válidos)
Cenário de Bug: O relatório financeiro quebrou. Há uma suspeita de erro de integridade referencial em que pedidos foram criados sem estar amarrados a um cliente real cadastrado.

Sua Missão SQL: Escreva uma busca utilizando Left Join que localize se existe algum registro na tabela de pedidos cujo ID de cliente associado não encontre par correspondente na tabela de clientes.

### Desafio 3: Localizar Produtos Sem Categoria Atribuída
Cenário de Bug: Na página inicial do e-commerce, alguns produtos desapareceram das vitrines de navegação por categorias.

Sua Missão SQL: Rastreie na tabela de produtos se existem itens cujo categoria_id esteja nulo, ou aponte para um ID de categoria que foi deletado do sistema anteriormente.

### Desafio 4: Identificar Clientes Inativos para Campanhas de Churn
Cenário de Negócio: O time de Marketing quer disparar um cupom de desconto exclusivo apenas para clientes que possuem cadastro ativo no sistema, mas que nunca realizaram nenhuma compra na história do app.

Sua Missão SQL: Extraia uma lista contendo o nome e o e-mail exclusivamente de clientes com status `Ativo` que não possuem nenhum registro de pedido associado ao seu ID.

### Desafio 5: Auditar Vendas e Faturamento do Último Mês
Cenário de Conformidade: No fechamento contábil, o QA precisa auditar se o somatório total de vendas com status `Pago` ocorridas estritamente no último mês bate com os dados consolidados exibidos no dashboard da gerência.

Sua Missão SQL: Escreva a query que filtre as vendas do último mês e retorne a soma exata (SUM) do faturamento líquido aprovado.

## 🎓 40. Projeto Final Integrador
Para consolidar todos os conhecimentos deste curso prático, você criará e auditará um pequeno ecossistema de banco de dados do zero. O projeto simula o núcleo de um ERP de Vendas integrado por canais de fornecimento.

Mapeamento do Cenário
Você criará um banco contendo 7 tabelas com relacionamentos complexos, cobrindo: Clientes, Produtos, Categorias, Funcionários, Pedidos, Itens do Pedido (tabela de ligação NxM) e uma nova tabela chamada Fornecedores.

erDiagram
    fornecedores ||--o{ produtos : "fornece"
    categorias ||--o{ produtos : "classifica"
    produtos ||--o{ itens_pedido : "incluido em"
    pedidos ||--o{ itens_pedido : "contém"
    clientes ||--o{ pedidos : "compra"
    funcionarios ||--o{ pedidos : "atende"

Instruções de Execução:
- Abra o DBeaver e crie um arquivo de script chamado projeto_final.sql.
- Escreva o comando para apagar tabelas antigas caso existam (DROP TABLE IF EXISTS...) respeitando a ordem reversa de chaves estrangeiras.
- Crie a tabela de fornecedores contendo campos como CNPJ, Nome Fantasia e Estado de origem.
- Crie a tabela itens_pedido que conterá: id, pedido_id, produto_id, quantidade e preco_unitario.
- Insira pelo menos 3 fornecedores na nova tabela.
- Atualize a tabela de produtos para incluir uma nova coluna fornecedor_id (Chave Estrangeira apontando para fornecedores) e popule os dados.
- Escreva uma consulta analítica final mestre que retorne o seguinte relatório consolidado para a diretoria:
- Número do Pedido, Nome do Cliente, Nome do Produto Comprado, Quantidade, Nome do Fornecedor daquele produto e o Valor Total do Item (Quantidade x Preço Unitário).

## 🏆 42. Boas Práticas de Engenharia e Banco de Dados
Seguir padrões de escrita limpa em banco de dados diferencia um QA júnior de um profissional sênior de alta performance. Adote estas regras em seus projetos de automação e scripts:
- `Padrão de Nomenclatura (Snake Case)`: Use sempre letras minúsculas separadas por underline para nomear tabelas e colunas (Ex: data_cadastro, status_pedido). Evite camelCase (dataCadastro) ou espaços em branco ("Data Cadastro").
- `Pluralização Consistente`: Adote um padrão único para dar nomes às tabelas. A convenção de mercado mais utilizada em arquiteturas modernas é nomear as tabelas no plural representando coleções de entidades (Ex: clientes, produtos, pedidos).
- `Sufixos de Chaves Claros`: Identifique Chaves Primárias simplesmente como id ou id_tabela. Nomeie as Chaves Estrangeiras obrigatoriamente usando o nome da tabela pai no singular seguido de _id (Ex: cliente_id, categoria_id), tornando o relacionamento óbvio à primeira vista na escrita dos Joins.
- `Versionamento de Scripts`: Nunca execute comandos estruturais diretamente em produção sem testar antes. Guarde todos os scripts de criação (init.sql) e sementes de inserção (inserts.sql) versionados no repositório Git do projeto, permitindo a reconstrução do ambiente do zero a qualquer momento na pipeline.
- `Documentação Estruturada`: Sempre organize e documente as queries principais em arquivos organizados, evitando códigos ocultos dentro dos scripts de teste Python.

## 📚 43. Referências Oficiais e Links Úteis
Aprofunde seus estudos consultando os portais oficiais das ferramentas utilizadas neste projeto:
- Documentação Oficial do PostgreSQL
- Guia de Uso do Docker & Containers
- Documentação do Driver Psycopg2 para Python
- Portal e Suporte do DBeaver Community
- Documentação da Linguagem Python 3
- SQL Style Guide - Guia de Estilo de Escrita SQL

## 🎯 44. Conclusão
Parabéns por chegar ao final desta jornada de aprendizado! O domínio da linguagem SQL, da arquitetura de containers com Docker e da automação de dados com Python eleva consideravelmente o nível técnico do profissional de Engenharia de Qualidade de Software.

Com estas habilidades, você deixa de ser um testador que valida apenas telas e interfaces superficiais e passa a atuar como um engenheiro completo capaz de auditar dados, arquitetar massas complexas e garantir a qualidade do software em sua camada mais vital e profunda. Continue praticando os exercícios, explore novos cenários e aplique o SQL no seu dia a dia de testes! 🚀

## 45. Contribuição

