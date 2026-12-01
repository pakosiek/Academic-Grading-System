# Academic Student Record System (WPF & .NET)

A desktop application designed for comprehensive management of student data and grades. The project demonstrates a robust architecture combining modern ORM techniques with advanced data handling.

## Key Features
- **Full Student & Grade Management:** Complete CRUD operations with data validation using Regex.
- **Multi-Format Data Persistence:** Advanced export and import system supporting JSON, XML, Binary, and Plain Text formats.
- **Advanced Data Presentation:** Custom Value Converters for formatting complex relationships in DataGrids.
- **Relational Database:** Integrated with SQL Server using Entity Framework Core (Migrations, Code-First approach).
- **Asynchronous Operations:** Usage of `Task.Run` and `async/await` for non-blocking UI during data-heavy import/export tasks.

## Technical Stack
- **Language:** C# (.NET 9)
- **Framework:** WPF (Windows Presentation Foundation)
- **ORM:** Entity Framework Core
- **Database:** MS SQL Server (LocalDB / SQL Server Express)
- **Tools:** LINQ (Advanced queries, Joins, Grouping), Serializers (`JsonSerializer`, `XmlSerializer`).

## Architectural Highlights
- **Separation of Concerns:** Distinct logic for UI management (`ArkuszOcen`), Data Models (`ArkuszOcen.Model`), and File Persistence Managers.
- **Data Integrity:** Implemented checks for duplicate index numbers and cascading deletes for related grades.
- **Reflection:** Usage of reflection for dynamic object retrieval from UI controls.

## Prerequisites
To run this project locally, you will need:
- **OS:** Windows 10 / Windows 11 (required for WPF)
- [.NET 9 SDK](https://dotnet.microsoft.com/download)
- **MS SQL Server** (e.g., SQL Server Express or LocalDB installed with Visual Studio)
- EF Core CLI tools (`dotnet tool install --global dotnet-ef`)

## How to Run

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/pakosiek/Academic-Grading-System.git](https://github.com/pakosiek/Academic-Grading-System.git)
   cd Academic-Grading-System
   ```

2. **Restore dependencies:**
   ```bash
   dotnet restore
   ```

3. **Navigate to the WPF project directory and apply database migrations:**
   *(Ensure your SQL Server / LocalDB instance matches the connection string configured in the project)*
   ```bash
   cd ArkuszOcen
   dotnet ef database update --project ..\ArkuszOcen.Model --startup-project .
   ```

4. **Run the application:**
   ```bash
   dotnet run
   ```
   *(Alternatively, open `ArkuszOcen.sln` in Visual Studio 2022, set `ArkuszOcen` as the startup project, and press `F5`.)*
