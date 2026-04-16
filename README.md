# Fintech 2.0 – API REST + Frontend React

Projeto fullstack completo do sistema Fintech, desenvolvido como atividade final de fase na FIAP. O backend é uma **API REST com Spring Boot** conectada ao Oracle Database, e o frontend é uma **Single Page Application (SPA) com React**.

## Tecnologias

### Backend
- Java 17
- Spring Boot 3.2.0
- Spring Data JPA
- Spring Web (REST)
- Spring Validation
- Oracle Database (produção) / H2 (desenvolvimento)
- Maven

### Frontend
- React 18
- React Router DOM
- JavaScript (ES6+)
- CSS customizado

## Arquitetura

```
fintech2.0/
├── src/main/java/com/fintech/
│   ├── FintechBackendApplication.java   # Ponto de entrada Spring Boot
│   ├── config/
│   │   └── CorsConfig.java              # Configuração de CORS
│   ├── controller/
│   │   ├── GastoController.java         # Endpoints REST de gastos
│   │   ├── TipoGastoController.java     # Endpoints REST de tipos de gasto
│   │   └── UsuarioController.java       # Endpoints REST de usuários
│   ├── model/
│   │   ├── Gasto.java                   # Entidade gasto (JPA)
│   │   ├── TipoGasto.java               # Entidade tipo de gasto (JPA)
│   │   └── Usuario.java                 # Entidade usuário (JPA)
│   ├── repository/
│   │   ├── GastoRepository.java         # JpaRepository de gastos
│   │   ├── TipoGastoRepository.java     # JpaRepository de tipos de gasto
│   │   └── UsuarioRepository.java       # JpaRepository de usuários
│   └── service/
│       ├── GastoService.java            # Regras de negócio de gastos
│       ├── TipoGastoService.java        # Regras de negócio de tipos de gasto
│       └── UsuarioService.java          # Regras de negócio de usuários
│
└── fintech-frontend/src/
    ├── App.js                           # Rotas principais da aplicação
    ├── api.js                           # Configuração do axios/fetch para API
    ├── components/
    │   └── Navbar.js                    # Barra de navegação
    └── pages/
        ├── Home.js                      # Página inicial
        ├── Login.js                     # Página de login
        ├── Usuario/                     # CRUD de usuários
        ├── Gasto/                       # CRUD de gastos
        └── TipoGasto/                   # CRUD de tipos de gasto
```

## Endpoints da API

| Método | Endpoint          | Descrição                  |
|--------|-------------------|----------------------------|
| GET    | /usuarios         | Listar todos os usuários   |
| POST   | /usuarios         | Criar usuário              |
| GET    | /gastos           | Listar todos os gastos     |
| POST   | /gastos           | Registrar gasto            |
| PUT    | /gastos/{id}      | Atualizar gasto            |
| DELETE | /gastos/{id}      | Remover gasto              |
| GET    | /tipos-gasto      | Listar tipos de gasto      |
| POST   | /tipos-gasto      | Criar tipo de gasto        |

## Como Executar

### Backend

```bash
# Na raiz do projeto (fintech2.0/)
./mvnw spring-boot:run
```

A API sobe em `http://localhost:8080`

> Para desenvolvimento, o perfil `dev` usa banco H2 em memória (sem necessidade de Oracle).

### Frontend

```bash
cd fintech-frontend
npm install
npm start
```

O frontend sobe em `http://localhost:3000`

## Conceitos Abordados

- Arquitetura REST com separação em camadas (Controller, Service, Repository)
- JPA/Hibernate para mapeamento objeto-relacional
- Validação de dados com Bean Validation (`@Valid`, `@NotNull`, etc.)
- Configuração de CORS para integração frontend-backend
- SPA com React e navegação com React Router
- Consumo de API REST via JavaScript (`fetch`)
- CRUD completo com formulários e listagens
