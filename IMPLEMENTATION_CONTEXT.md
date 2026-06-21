# Implementation Context – {{PROJECT_NAME}}

> **Template usage:** substituir todos os valores entre `{{}}` pelo contexto do projeto real.

---

## 📌 Context

| Field | Value |
|---|---|
| **Project** | {{PROJECT_NAME}} |
| **Description** | {{PROJECT_DESCRIPTION}} |
| **Language** | C# |
| **Framework** | .NET {{DOTNET_VERSION}} |
| **Database** | {{DATABASE}} |
| **Architecture** | {{ARCHITECTURE}} |
| **Author / Team** | {{AUTHOR}} |
| **Date** | {{DATE}} |

---

### For this project

| Field | Value |
|---|---|
| **Project** | FootballAnalysis.Players |
| **Description** | Web API para CRUD de jogadores de futebol com operações em lote e análise de desempenho por temporada |
| **Language** | C# |
| **Framework** | .NET 10 |
| **Database** | PostgreSQL 17 |
| **Architecture** | Hexagonal (Ports & Adapters), separação por projetos |
| **Author / Team** | FootballAnalysis Team |
| **Date** | 2026-06-16 |

---

## 🎯 Task

### Goal
{{TASK_GOAL}}

> **For this project:** Criar uma Web API RESTful em .NET 10 que permita gerenciar jogadores de futebol, incluindo seus históricos de clubes e desempenho por temporada, com suporte a cadastro e atualização em lote.

### Acceptance Criteria
- [ ] {{CRITERION_1}}
- [ ] {{CRITERION_2}}

> **For this project:**
> - [x] CRUD completo de jogadores (Create, Read, Update, Delete)
> - [x] Cadastro em lote de jogadores (`POST /api/players/batch`)
> - [x] Atualização em lote de jogadores (`PUT /api/players/batch`)
> - [x] Gerenciamento de histórico de clubes por jogador
> - [x] Registro de desempenho por temporada vinculado a clube (xG, xA, Finalizações, Gols, Assistências, Desarmes, Minutos)
> - [x] Testes unitários para todos os casos de uso
> - [x] Dockerfile multi-stage + docker-compose com PostgreSQL

### Out of Scope
- Autenticação / Autorização
- Paginação avançada (cursor-based)
- Eventos de domínio / mensageria

---

## 🏗️ Architecture

```
{{ARCHITECTURE_DIAGRAM}}
```

> **For this project (Hexagonal):**

```
┌─────────────────────────────────────┐
│             WebAPI                  │  ← Adapter de Entrada (HTTP)
│  Controllers · DTOs · Middleware    │
└──────────────┬──────────────────────┘
               │ chama
┌──────────────▼──────────────────────┐
│           Application               │  ← Casos de Uso
│  UseCases · Ports (interfaces)      │
└──────────────┬──────────────────────┘
               │ depende de
┌──────────────▼──────────────────────┐
│             Domain                  │  ← Núcleo (zero dependências externas)
│  Entities · ValueObjects · Ports    │
└──────────────────────────────────── ┘
               ▲
               │ implementa
┌──────────────┴──────────────────────┐
│          Infrastructure             │  ← Adapter de Saída (DB)
│  EF Core · Repositories · Migrations│
└─────────────────────────────────────┘
```

### Project Structure
```
Backend/
└── {{SOLUTION_FOLDER}}/
    ├── {{SOLUTION_NAME}}.sln
    ├── Dockerfile
    ├── docker-compose.yml
    ├── src/
    │   ├── {{SOLUTION_NAME}}.Domain/
    │   ├── {{SOLUTION_NAME}}.Application/
    │   ├── {{SOLUTION_NAME}}.Infrastructure/
    │   └── {{SOLUTION_NAME}}.WebAPI/
    └── tests/
        └── {{SOLUTION_NAME}}.UnitTests/
```

> **For this project:** substituir `{{SOLUTION_NAME}}` por `FootballAnalysis.Players`.

---

## 📦 Library Versions

### Runtime & SDK

| Library | Version | Purpose |
|---|---|---|
| .NET SDK | **10.0** | Platform |
| ASP.NET Core | **10.0** | Web framework |
| C# | **14** | Language |

### Infrastructure

| Package | Version | Purpose |
|---|---|---|
| `Microsoft.EntityFrameworkCore` | **10.0.0** | ORM |
| `Microsoft.EntityFrameworkCore.Design` | **10.0.0** | EF Migrations tooling |
| `Npgsql.EntityFrameworkCore.PostgreSQL` | **10.0.0** | PostgreSQL driver for EF Core |

### WebAPI

| Package | Version | Purpose |
|---|---|---|
| `Microsoft.AspNetCore.OpenApi` | **10.0.0** | OpenAPI/Swagger spec generation (built-in .NET 10) |
| `Scalar.AspNetCore` | **2.5.2** | Swagger UI (substitui Swashbuckle no .NET 9+) |

### Testing

| Package | Version | Purpose |
|---|---|---|
| `xunit` | **2.9.3** | Test framework |
| `xunit.runner.visualstudio` | **3.1.0** | VS/CLI test runner |
| `Moq` | **4.20.72** | Mocking |
| `FluentAssertions` | **8.4.0** | Assertion fluent API |
| `coverlet.collector` | **6.0.4** | Code coverage |
| `Microsoft.NET.Test.Sdk` | **17.14.1** | Test SDK |

### Docker

| Image | Version | Purpose |
|---|---|---|
| `mcr.microsoft.com/dotnet/sdk` | **10.0** | Build stage |
| `mcr.microsoft.com/dotnet/aspnet` | **10.0** | Runtime stage |
| `postgres` | **17** | Database |

---

## 🗂️ Domain Model

```
Player (Aggregate Root)
├── Id              : Guid
├── Name            : string
├── BirthDate       : DateOnly
└── ClubHistories   : List<ClubHistory>

ClubHistory
├── Id              : Guid
├── PlayerId        : Guid
├── Club            : Club
├── StartDate       : DateOnly
├── EndDate         : DateOnly?
└── SeasonPerformances : List<SeasonPerformance>

Club
├── Id              : Guid
├── Name            : string
└── Country         : string

SeasonPerformance
├── Id              : Guid
├── ClubHistoryId   : Guid
├── Season          : string     (ex: "2024/2025")
├── Matches         : int
├── Minutes         : int
├── Goals           : int
├── Assists         : int
├── Shots           : int
├── xG              : decimal    (Expected Goals)
├── xA              : decimal    (Expected Assists)
└── Tackles         : int
```

---

## 🔌 API Endpoints

### Players

| Method | Route | Description |
|---|---|---|
| `GET` | `/api/players` | Listar jogadores |
| `GET` | `/api/players/{id}` | Obter jogador por ID |
| `POST` | `/api/players` | Criar jogador |
| `PUT` | `/api/players/{id}` | Atualizar jogador |
| `DELETE` | `/api/players/{id}` | Remover jogador |
| `POST` | `/api/players/batch` | Criar jogadores em lote |
| `PUT` | `/api/players/batch` | Atualizar jogadores em lote |

### Club Histories

| Method | Route | Description |
|---|---|---|
| `POST` | `/api/players/{id}/club-histories` | Adicionar histórico de clube |
| `PUT` | `/api/players/{id}/club-histories/{historyId}` | Atualizar histórico de clube |

### Season Performances

| Method | Route | Description |
|---|---|---|
| `POST` | `/api/players/{id}/club-histories/{historyId}/seasons` | Adicionar desempenho por temporada |
| `PUT` | `/api/players/{id}/club-histories/{historyId}/seasons/{seasonId}` | Atualizar desempenho por temporada |

---

## ✅ Implementation Order

```
1. solution-setup      → Solution + 5 projetos .NET
2. domain-layer        → Entidades, Value Objects, Ports, Exceptions
3. application-layer   → Casos de uso (depende: domain)
4. infrastructure-layer→ EF Core, Repositories (depende: domain)
5. webapi-layer        → Controllers, DTOs, Program.cs (depende: application + infrastructure)
6. unit-tests          → xUnit + Moq (depende: application)
7. dockerfile          → Dockerfile multi-stage + docker-compose
```

---

## 🔧 Environment Variables

| Variable | Example | Description |
|---|---|---|
| `ConnectionStrings__DefaultConnection` | `Host=db;Database=football_players;Username=postgres;Password=postgres` | PostgreSQL connection string |
| `ASPNETCORE_ENVIRONMENT` | `Development` | ASP.NET Core environment |
| `ASPNETCORE_URLS` | `http://+:8080` | API listening port |

---

## 📝 Notes

- Migrations devem ser geradas via `dotnet ef migrations add` a partir do projeto `Infrastructure` com startup no `WebAPI`
- O `UnitOfWork` encapsula o `SaveChangesAsync` do EF Core
- Operações em lote devem retornar resultado parcial com lista de sucessos e falhas
- `xG` e `xA` representam métricas estatísticas de futebol (Expected Goals / Expected Assists)
