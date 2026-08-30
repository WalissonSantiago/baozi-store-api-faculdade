# 🥟 Baozi Store API

API REST desenvolvida como projeto acadêmico para gerenciamento de uma loja.

O sistema permite realizar operações básicas de cadastro e consulta de **clientes**, **produtos** e **pedidos**, utilizando Spring Boot e persistência de dados com JPA.

## 🚀 Tecnologias

- Java 17
- Spring Boot
- Spring Web
- Spring Data JPA
- H2 Database
- Maven

## 📦 Funcionalidades

A API permite:

- Cadastrar clientes
- Listar clientes
- Buscar cliente por ID
- Excluir clientes

- Cadastrar produtos
- Listar produtos
- Buscar produto por ID
- Excluir produtos

- Cadastrar pedidos
- Listar pedidos
- Buscar pedido por ID
- Excluir pedidos

## 🔗 Endpoints

### Clientes

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/clientes` | Cadastra um cliente |
| GET | `/clientes` | Lista todos os clientes |
| GET | `/clientes/{id}` | Busca um cliente |
| DELETE | `/clientes/{id}` | Exclui um cliente |

### Produtos

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/produtos` | Cadastra um produto |
| GET | `/produtos` | Lista todos os produtos |
| GET | `/produtos/{id}` | Busca um produto |
| DELETE | `/produtos/{id}` | Exclui um produto |

### Pedidos

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/pedidos` | Cadastra um pedido |
| GET | `/pedidos` | Lista todos os pedidos |
| GET | `/pedidos/{id}` | Busca um pedido |
| DELETE | `/pedidos/{id}` | Exclui um pedido |

## 🗃️ Banco de dados

O projeto utiliza o banco de dados **H2 em memória**.

Com a aplicação em execução, o console pode ser acessado em:

```text
http://localhost:8080/h2-console
```

Configuração:

```text
JDBC URL: jdbc:h2:mem:baozidb
User: sa
Password:
```

## ▶️ Executando o projeto

Clone o repositório:

```bash
git clone https://github.com/WalissonSantiago/baozi-store-api-faculdade.git
```

Entre na pasta:

```bash
cd baozi-store-api-faculdade
```

Execute:

### Linux / macOS

```bash
./mvnw spring-boot:run
```

### Windows

```bash
mvnw.cmd spring-boot:run
```

A API ficará disponível em:

```text
http://localhost:8080
```

## 👨‍💻 Autor

Desenvolvido por **Walisson Santiago**. walissonrp@proton.me
