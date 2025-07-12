<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📘 Backend Project Structure (Jerrygram.Api)</h1>
<p>This page explains the folder structure and architectural decisions for the ASP.NET Core backend project of Jerrygram.</p>
<h2>📂 Folder Overview</h2>
<pre><code>Jerrygram.Api/
├── Controllers/       # API endpoints (UserController, PostController, etc)
├── Models/            # Database entities (User, Post, Comment, etc)
├── Dtos/              # Data Transfer Objects for requests and responses
├── Services/          # Business logic layer (interfaces and implementations)
├── Repositories/      # Data access layer (interfaces and implementations)
├── Data/              # EF Core DbContext, migrations, and seed configuration
├── Middleware/        # JWT authentication, exception handling, etc
├── Helpers/           # Utility classes (hashing, token helpers, etc)
└── appsettings.json   # Application configuration
</code></pre>
<h2>🧱 Layered Responsibility</h2>

Layer | Role
-- | --
Controllers | Handles HTTP requests and delegates to services
Services | Contains core business logic and coordinates repositories
Repositories | Handles database operations (EF Core)
Models | Represents DB schema (used in EF Core)
Dtos | Encapsulates request/response payloads sent over the wire
Data | Provides AppDbContext and migration entrypoints
Middleware | Handles cross-cutting concerns (auth, error handling)
Helpers | Contains reusable utility methods


<h2>✅ Notes</h2>
<ul>
<li>
<p>The backend currently follows a simplified MVC + layered architecture.</p>
</li>
<li>
<p>This structure is ready to be extracted into a Clean Architecture style if needed later.</p>
</li>
<li>
<p>The project is built using <strong>.NET 8.0</strong>, using <strong>Entity Framework Core</strong> with <strong>PostgreSQL</strong>.</p>
</li>
</ul>
<h2>📈 Future Expansion</h2>
<p>The current <code inline="">Jerrygram.Api</code> structure can later be separated into a multi-project solution:</p>
<pre><code>Jerrygram.sln
├── Jerrygram.Api            # Controllers, Middleware
├── Jerrygram.Application    # DTOs, Service interfaces/implementations
├── Jerrygram.Domain         # Entities, Enums, Interfaces
├── Jerrygram.Infrastructure # Repository implementations, DB, Azure integrations
</code></pre>
<p>This layout enables clear dependency management and testability.</p></body></html><!--EndFragment-->
</body>
</html>