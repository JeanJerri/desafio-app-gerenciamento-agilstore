# 🛒 AgilStore — Sistema de Gerenciamento de Produtos

<div align="center">

![Java](https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.1-brightgreen?style=for-the-badge&logo=spring&logoColor=white)
![Oracle DB](https://img.shields.io/badge/Oracle%20DB-F80000?style=for-the-badge&logo=oracle&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)
![Lombok](https://img.shields.io/badge/Lombok-pink?style=for-the-badge)

> **Aplicação CLI de gerenciamento de estoque** desenvolvida com Spring Boot e persistência em banco Oracle, operada inteiramente pelo terminal com menus interativos.

</div>

---

## 📋 Sobre o Projeto

O **AgilStore** é um sistema de gerenciamento de produtos desenvolvido como desafio técnico. A aplicação roda diretamente no terminal e permite realizar operações completas de **CRUD** sobre um catálogo de produtos eletrônicos, com persistência em banco de dados Oracle e exportação automática para JSON a cada alteração.

### ✨ Funcionalidades

| Funcionalidade | Descrição |
|---|---|
| ➕ **Adicionar Produto** | Cadastra um novo produto com nome, categoria, quantidade e preço |
| 📋 **Listar Produtos** | Lista todos os produtos, com opção de filtrar por categoria ou ordenar por nome/preço |
| ✏️ **Atualizar Produto** | Atualiza campos individuais de um produto existente (nome, categoria, quantidade e/ou preço) |
| 🗑️ **Excluir Produto** | Remove um produto com confirmação prévia |
| 🔍 **Buscar Produto** | Busca por ID ou por nome (busca parcial, sem distinção de maiúsculas) |
| 💾 **Exportação JSON** | Persiste automaticamente o estado do catálogo em `produtos.json` após cada operação |

### 🏷️ Categorias de Produtos

A aplicação suporta as seguintes categorias pré-definidas:

```
SMARTPHONE | NOTEBOOK | TABLET | CABO | FONE | CARREGADOR
```

---

## 🏗️ Arquitetura

A aplicação segue a arquitetura em camadas do Spring Boot, adaptada para uma interface de terminal (CLI):

```
┌─────────────────────────────────────┐
│          ProdutoTerminal (CLI)       │  ← Interface com o usuário via Scanner
├─────────────────────────────────────┤
│          ProdutoService              │  ← Regras de negócio e lógica de aplicação
├─────────────────────────────────────┤
│          ProdutoRepository           │  ← Acesso a dados via Spring Data JPA
├─────────────────────────────────────┤
│          Oracle Database             │  ← Persistência relacional
└─────────────────────────────────────┘
        ↕ (também persiste em)
      produtos.json                       ← Exportação JSON automática
```

### 📁 Estrutura do Projeto

```
desafio-app-gerenciamento-agilstore/
├── src/
│   └── main/
│       ├── java/com/pucrs/agilstore/
│       │   ├── AgilstoreApplication.java   # Ponto de entrada Spring Boot
│       │   ├── ProdutoRunner.java          # CommandLineRunner: inicializa o terminal
│       │   ├── ProdutoTerminal.java        # Interface CLI com menus interativos
│       │   ├── enums/
│       │   │   └── Categoria.java          # Enum de categorias de produtos
│       │   ├── model/
│       │   │   └── Produto.java            # Entidade JPA mapeada para Oracle
│       │   ├── repository/
│       │   │   └── ProdutoRepository.java  # Interface Spring Data JPA
│       │   └── service/
│       │       └── ProdutoService.java     # Camada de serviço
│       └── resources/
│           └── application.properties      # Configurações de conexão com o BD
├── produtos.json                           # Exportação JSON do catálogo
└── pom.xml                                 # Dependências Maven
```

---

## 🛠️ Tecnologias Utilizadas

- **Java 21** — Linguagem principal com suporte a recursos modernos
- **Spring Boot 3.4.1** — Framework para configuração e injeção de dependências
- **Spring Data JPA** — Abstração de acesso a dados e repositórios
- **Oracle Database (OJDBC 11)** — Banco de dados relacional para persistência
- **Lombok** — Redução de boilerplate com anotações
- **Jackson Databind 2.15.2** — Serialização/desserialização JSON
- **Spring DevTools** — Hot reload para desenvolvimento
- **Maven** — Gerenciador de dependências e build

---

## ⚙️ Configuração e Execução

### Pré-requisitos

- ☕ **JDK 21** ou superior instalado
- 🏛️ **Oracle Database** (local ou remoto) com acesso configurado
- 🔧 **Apache Maven** instalado (ou usar o `mvnw` incluso)
- 💡 **IntelliJ IDEA** (recomendado — IDE usada no desenvolvimento)

### 1. Clone o repositório

```bash
git clone https://github.com/JeanJerri/desafio-app-gerenciamento-agilstore.git
cd desafio-app-gerenciamento-agilstore
```

### 2. Configure o banco de dados Oracle

Execute o script SQL abaixo no seu banco Oracle para criar a tabela e a sequence necessárias:

```sql
CREATE TABLE PRODUTO
(
    CODIGO_PRODUTO NUMBER(9)    NOT NULL,
    NOME           VARCHAR(256) NOT NULL,
    CATEGORIA      VARCHAR2(50) NOT NULL,
    QUANTIDADE     NUMBER(9)    NOT NULL,
    PRECO          NUMBER(9)    NOT NULL,
    CONSTRAINT PRODUTO_PK PRIMARY KEY (CODIGO_PRODUTO) ENABLE
);

CREATE SEQUENCE SEQUENCE_PRODUTO
    INCREMENT BY 1
    START WITH 1
    MAXVALUE 999999999
    MINVALUE 1
    NOCACHE;
```

### 3. Configure o `application.properties`

Edite o arquivo `src/main/resources/application.properties` com suas credenciais:

```properties
spring.application.name=agilstore

spring.datasource.url=jdbc:oracle:thin:@//localhost:1521/XE
spring.datasource.username=SEU_USUARIO
spring.datasource.password=SUA_SENHA
spring.datasource.driver-class-name=oracle.jdbc.OracleDriver
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.OracleDialect
spring.jpa.hibernate.ddl-auto=update
```

### 4. Execute a aplicação

**Via IntelliJ IDEA:**
1. Abra o projeto (`File → Open` → selecione a pasta do projeto)
2. Aguarde o Maven baixar as dependências (`mvn clean install`)
3. Navegue até `AgilstoreApplication.java`
4. Clique com o botão direito → `Run 'AgilstoreApplication'`

**Via terminal (Maven Wrapper):**
```bash
./mvnw spring-boot:run    # Linux/macOS
mvnw.cmd spring-boot:run  # Windows
```

O menu interativo será exibido no terminal assim que a aplicação inicializar.

---

## 🖥️ Demonstração do Menu

```
Menu de opções:

1 - Adicionar Produto
2 - Listar Produtos
3 - Atualizar Produto
4 - Excluir Produto
5 - Buscar Produto
0 - Sair

Informe o número da opção desejada:
```

Ao listar produtos, a saída é formatada em colunas:

```
ID         Nome do Produto                Categoria       Quantidade em Estoque  Preço  
----------------------------------------------------------------------------------------------
1          iPhone 15 Pro                  SMARTPHONE      10                     R$ 7999.99
2          MacBook Air M2                 NOTEBOOK        5                      R$ 12999.99
```

---

## 💡 Destaques Técnicos

- **Validação de entrada robusta** — todos os inputs do usuário são validados em loop até que um valor válido seja fornecido
- **Busca flexível** — busca por nome suporta correspondências parciais e é case-insensitive
- **Ordenação dinâmica** — listagem com suporte a ordem ASC/DESC por nome ou preço via Spring Data Sort
- **Exportação automática** — após cada operação de escrita, o catálogo é exportado para `produtos.json` via Jackson
- **Confirmação de exclusão** — operações destrutivas exigem confirmação explícita do usuário

---

## 👤 Autor

**Jean Jerri** - Estudante de Sistemas de Informação — IFBA
- 📧 jeanjerry2015@gmail.com
- 🔗 [LinkedIn](https://www.linkedin.com/in/jean-jerri/)
- 🐙 [GitHub](https://github.com/JeanJerri)
