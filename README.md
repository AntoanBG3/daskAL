# daskAL

Role-based school management web application for administrators, teachers, and students. Manage classes, subjects, grades, absences, weekly timetables with conflict detection, and internal messaging from one Blazor app backed by SQLite.

![.NET 9.0](https://img.shields.io/badge/.NET-9.0-512bd4?style=flat&logo=dotnet)
![Blazor](https://img.shields.io/badge/Blazor-Server%20%2B%20WASM-512bd4?style=flat&logo=blazor)
![SQLite](https://img.shields.io/badge/SQLite-EF%20Core%209-003B57?style=flat&logo=sqlite)
![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

## Features

- **Role-based access (`Admin`, `Teacher`, `Student`)**: ASP.NET Core Identity with login attempt logging, lockout protection (5 failed attempts lock an account for 15 minutes), and admin approval for new teacher and student registrations.
- **Classes and subjects**: Curriculum management with many-to-many class-to-subject assignments.
- **Grades and absences**: Teachers record grades on a 2 to 6 scale and track excused or unexcused absences per subject.
- **Weekly timetable**: Interactive Blazor WebAssembly schedule grid backed by `/api/schedule` endpoints, with conflict detection across teachers, classes, and rooms.
- **Internal messaging**: Role-wide messaging with read and unread tracking.
- **Student portal**: Personal dashboard with grades, timetable, assigned teachers, and profile view.

## Prerequisites

- [.NET 9.0 SDK](https://dotnet.microsoft.com/download/dotnet/9.0) (for local runs and tests), or
- Docker and Docker Compose (for containerized runs)

## Quickstart (Local)

1. Clone the repository:

   ```bash
   git clone https://github.com/AntoanBG3/daskAL.git
   cd daskAL
   ```

2. Generate the initial EF Core migration (first run on a fresh clone):

   `Program.cs` calls `Database.Migrate()` on startup and no `Migrations/` folder is committed to the repository. Before running against a new SQLite database, restore the local `dotnet-ef` tool and create the initial migration:

   ```bash
   dotnet tool restore
   cd SchoolManagementSystem.Web/SchoolManagementSystem.Web
   dotnet ef migrations add InitialCreate
   ```

3. Start the application:

   ```bash
   dotnet run
   ```

   By default this uses the `http` launch profile at `http://localhost:5093`. To serve HTTPS as well (`https://localhost:7110` and `http://localhost:5093`):

   ```bash
   dotnet run --launch-profile https
   ```

## Default Admin Account

On first startup, `DbSeeder` creates a single administrator account (no sample teachers or students are seeded):

| Role | Email | Password |
|---|---|---|
| Admin | `admin@school.com` | `Admin123!` |

Override the seeded password with `AdminSettings__DefaultPassword` before exposing an instance. Passwords must be at least 8 characters and include uppercase, lowercase, a digit, and a special character. New teacher and student registrations remain pending until approved by an admin under **Approvals**.

## Configuration

Settings live in `SchoolManagementSystem.Web/SchoolManagementSystem.Web/appsettings.json` and can be overridden with environment variables:

| Variable | Default | Description |
|---|---|---|
| `ConnectionStrings__DefaultConnection` | `Data Source=school.db` | SQLite connection string (`Data Source=db/school.db` in Docker Compose). |
| `AdminSettings__DefaultPassword` | `Admin123!` | Password for the seeded `admin@school.com` account. |
| `AllowedHosts` | `localhost` | Host header allowlist. Set to `*` or your LAN IP when accessing from other devices. |
| `ASPNETCORE_ENVIRONMENT` | `Development` (local) / `Production` (Docker Compose) | In `Production`, auth cookies set `CookieSecurePolicy.Always` and require HTTPS. |
| `ASPNETCORE_HTTP_PORTS` | `8080` (container) | Listening port inside the Docker image. |

## Running with Docker

Make sure the initial EF Core migration has been generated before building the image, then start the stack from the repository root:

```bash
docker compose up --build
```

The compose file publishes port `8080` and persists `school.db` in the `sqldata` Docker volume. Because `docker-compose.yml` sets `ASPNETCORE_ENVIRONMENT=Production`, authentication cookies require HTTPS (for example behind a reverse proxy). For plain HTTP testing over a local network, set `ASPNETCORE_ENVIRONMENT=Development` and `AllowedHosts=*` as documented in [NETWORK_TESTING.md](NETWORK_TESTING.md).

## Running Tests

The unit test suite uses xUnit, Moq, and EF Core InMemory. Run it against the full solution under `SchoolManagementSystem.Web/` (the root `SchoolManagementSystem.sln` only references the server project):

```bash
dotnet test SchoolManagementSystem.Web/SchoolManagementSystem.Web.sln
```

## Project Structure

```text
daskAL/
├── SchoolManagementSystem.sln                     # Server-only solution file
├── Dockerfile                                     # Multi-stage .NET 9 build/runtime image
├── docker-compose.yml                             # Containerized stack with persistent SQLite volume
├── run-network.sh                                 # Helper to bind http://0.0.0.0:5093 for LAN testing
├── NETWORK_TESTING.md                             # Guide for accessing the app from other LAN devices
└── SchoolManagementSystem.Web/
    ├── SchoolManagementSystem.Web.sln             # Full solution (Server, Client, Tests)
    ├── SchoolManagementSystem.Web/                # ASP.NET Core Blazor Server host
    │   ├── Components/                            # Razor pages, layouts, and interactive components
    │   ├── Controllers/                           # REST API controllers (/api/schedule)
    │   ├── Data/                                  # ApplicationDbContext and DbSeeder
    │   ├── DTOs/                                  # Request/response DTOs
    │   ├── Mappers/                               # Entity-to-DTO mappers
    │   ├── Models/                                # Domain entities and ViewModels
    │   ├── Services/                              # Service interfaces and implementations
    │   └── wwwroot/                               # Static assets
    ├── SchoolManagementSystem.Web.Client/         # Blazor WebAssembly interactive client
    └── SchoolManagementSystem.Tests/              # xUnit + Moq service tests
```

## License

MIT License © 2026 AntoanBG3. See [LICENSE](LICENSE).
