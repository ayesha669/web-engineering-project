# Student Event Management System – ASP.NET Core Web API (Clean Architecture)

A complete backend solution that supports:
- CRUD for Events
- Student registration (users)
- Many-to-many **Registrations** (Student–Event)
- **Feedback** (rating + comment) restricted to *after* event date
- Search/filter/sort + pagination
- Swagger documentation
- SQL Server via EF Core 8

## Quick Start

### Prerequisites
- .NET SDK 9.0+
- SQL Server (local or remote)

### Setup
```bash
git clone <your-repo-url>
cd StudentEventApi

# Create initial migration (adjust name if you like)
dotnet ef migrations add InitialCreate

# Apply migrations
dotnet ef database update

# Run
dotnet run
```

Open Swagger UI at: `https://localhost:5001/swagger` (or the port shown in console).

### Connection String
Edit `appsettings.json`:
```json
"ConnectionStrings": {
  "DefaultConnection": "Server=localhost;Database=StudentEventDb;Trusted_Connection=True;TrustServerCertificate=True;"
}
```

## API Summary

- `GET /api/events` – Upcoming events (query, sort, pagination)
- `POST /api/events` – Create event
- `PUT /api/events/{id}` – Update event
- `DELETE /api/events/{id}` – Delete event
- `GET /api/events/{id}` – Get single event
- `GET /api/events/search?query=xyz` – Search by name/venue
- `GET /api/events/filter?sort=date|venue` – Filter by sort key
- `POST /api/students` – **User registration** (create student)
- `POST /api/registrations` – Register student for an event
- `POST /api/feedback` – Submit feedback (after event date)

### Validation & Errors
- Duplicate student email → `409 Conflict`
- Duplicate registration / past event registration → `400 Bad Request`
- Feedback before event date or duplicate feedback → `400 Bad Request`
- Missing entities → `404 Not Found`

## Optional Enhancements
- JWT auth (not included by default)
- Azure/Render deployment scripts
- Advanced filtering
