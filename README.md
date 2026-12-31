# Careerly API

The start of an idea from January 2022: keep your career in a database and build a personal site from it.

This is the storage half, a web API. **It isn't finished.** The page that should use it, [Careerly_FE](https://github.com/asafyace/Careerly_FE), was never connected.

It is worth a look only as an example of controllers kept apart from the database by repositories.

## ✨ Technologies

- `C#`
- `ASP.NET Core 6`
- `Entity Framework Core`
- `SQL Server`
- `Swagger`

## 🚀 Features

- Experience, education, courses and awards, each at `/api/...`
- Read, add, change and delete for every list
- A controller and a repository behind an interface for every list

## 📍 The Process

I started with the storage part and stopped before the page used it. A smaller API with the same structure, on a current version and tested, is [Todo_BE](https://github.com/asafyace/Todo_BE).

## 🚦 Running the Project

You need the .NET 6 SDK and a SQL Server on `127.0.0.1:1433` with the user `SA`.

```bash
export CAREERLY_DB_PASSWORD='the password of your database'
dotnet run --project Careerly
```

`/swagger` shows the calls. There are no tests, and .NET 6 gets no more updates. A smaller API with the same structure, on a current version and tested, is [Todo_BE](https://github.com/asafyace/Todo_BE).

## What is here

Four lists with the same five calls each, to read, add, change and delete: `/api/experience`, `/api/education`, `/api/course` and `/api/award`. Every list has a controller and a repository behind an interface, so the controllers know nothing about the database.
