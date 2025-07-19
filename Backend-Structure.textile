<html>
  <body>
    <h1>📘 Backend Project Structure (Jerrygram.Api)</h1>
    <p>This page explains the updated folder structure and architectural decisions for the ASP.NET Core backend project of Jerrygram.</p>

    <h2>📂 Folder Overview</h2>
    <pre><code>Jerrygram.Api/
├── Controllers/          # API endpoints (UserController, PostController, etc)
├── Models/               # Database entities (User, Post, Comment, etc)
├── Dtos/                 # Request/response DTOs
├── Services/             # Business logic (BlobService, JwtService, etc)
├── Interfaces/           # Interface definitions for services
├── Data/                 # AppDbContext, EF Core migrations, seed logic
├── Configurations/       # Configuration models (e.g. JwtSettings)
├── Extensions/           # Startup extensions (DI, middleware pipeline)
├── Middleware/           # Custom middleware (JWT auth, error handling)
├── Helpers/              # Reusable utility functions (e.g. token generator)
└── appsettings.json      # Application configuration (dev/prod/env)
</code></pre>

    <h2>🧱 Layered Responsibility</h2>
    <table>
      <thead>
        <tr><th>Layer</th><th>Role</th></tr>
      </thead>
      <tbody>
        <tr><td>Controllers</td><td>Handles HTTP requests and delegates to services</td></tr>
        <tr><td>Services</td><td>Contains core business logic and coordinates data access</td></tr>
        <tr><td>Interfaces</td><td>Defines service contracts and abstraction boundaries</td></tr>
        <tr><td>Models</td><td>Entity definitions tied to EF Core (DB schema)</td></tr>
        <tr><td>Dtos</td><td>Encapsulates data transfer objects for input/output</td></tr>
        <tr><td>Data</td><td>Provides EF Core context, migrations, and seed logic</td></tr>
        <tr><td>Configurations</td><td>Typed appsettings models (e.g. JWT settings)</td></tr>
        <tr><td>Middleware</td><td>Cross-cutting logic: auth, error handling</td></tr>
        <tr><td>Extensions</td><td>Startup configuration for services & pipeline</td></tr>
        <tr><td>Helpers</td><td>Utility methods (e.g. hashing, token generation)</td></tr>
      </tbody>
    </table>

    <h2>✅ Notes</h2>
    <ul>
      <li>The backend uses ASP.NET Core 8 with Entity Framework Core and PostgreSQL.</li>
      <li>All service and middleware registrations are handled through <code>Extensions/ServiceExtensions.cs</code>.</li>
      <li>Startup logic is cleanly separated to make <code>Program.cs</code> minimal.</li>
      <li>The structure remains MVC + layered but allows future migration to Clean Architecture.</li>
    </ul>

    <h2>📈 Future Expansion</h2>
    <p>The current monolithic structure can be modularized as below:</p>
    <pre><code>Jerrygram.sln
├── Jerrygram.Api            # Entry point, controllers, middleware
├── Jerrygram.Application    # DTOs, interfaces, service logic
├── Jerrygram.Domain         # Entities, enums, business rules
├── Jerrygram.Infrastructure # DB context, repositories, external integrations
</code></pre>
    <p>This layout enables separation of concerns, testability, and clean architecture practices.</p>
  </body>
</html>