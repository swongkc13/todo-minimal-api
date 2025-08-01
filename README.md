# 📝 Todo Minimal API (.NET 9)

A lightweight and modern Web API for managing Todo items, built using **ASP.NET Core 9 Minimal APIs**. This project uses an **in-memory database**, provides full **CRUD functionality**, and comes with **Swagger UI** for easy testing.

---

## 🚀 Features

- ✅ Minimal API architecture (no controllers)
- ✅ CRUD operations (`GET`, `POST`, `PUT`, `DELETE`)
- ✅ Entity Framework Core with InMemory DB
- ✅ Interactive Swagger UI at `/swagger`
- ✅ Simple and extensible codebase

---

## 📦 Technologies Used

- [.NET 9](https://dotnet.microsoft.com/en-us/download/dotnet/9.0)
- ASP.NET Core Minimal APIs
- Entity Framework Core (InMemory)
- Swashbuckle (Swagger/OpenAPI)

---

## 📁 Project Structure
TodoApi/
├── Program.cs           # Main API entry point
├── Todo.cs              # Todo item model
├── TodoDb.cs            # EF Core DbContext
├── TodoApi.csproj       # Project configuration
├── Properties/
│   └── launchSettings.json
└── README.md