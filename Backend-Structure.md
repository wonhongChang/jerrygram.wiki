# Backend Structure

## Overview
Jerrygram backend is built using **Clean Architecture** principles with **CQRS (Command Query Responsibility Segregation)** pattern, implemented in ASP.NET Core 8. The architecture emphasizes separation of concerns, testability, and maintainability while providing high-performance caching and scalable microservices integration.

## Architecture Overview

### Clean Architecture Layers
```
┌─────────────────────────────────────────────────────────────┐
│                      Presentation Layer                     │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                    WebApi                              │ │
│  │  - Controllers        - Middleware     - Extensions    │ │
│  │  - Validators         - Configurations - Program.cs    │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                     Application Layer                       │
│  ┌────────────────────────────────────────────────────────┐ │
│  │  Commands & Queries (CQRS)        │  Common            │ │
│  │  ┌──────────────┐ ┌──────────────┐│  - DTOs            │ │
│  │  │   Commands   │ │   Queries    ││  - Interfaces      │ │
│  │  │   - Auth     │ │   - Auth     ││  - Cache Settings  │ │
│  │  │   - Posts    │ │   - Posts    ││  - Mappings        │ │
│  │  │   - Users    │ │   - Users    ││                    │ │
│  │  │   - Comments │ │   - Comments ││                    │ │
│  │  └──────────────┘ └──────────────┘│                    │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                   Infrastructure Layer                      │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                     Services                           │ │
│  │  - CacheService        - ElasticService                │ │
│  │  - RedisCacheService   - SearchService                 │ │
│  │  - HybridCacheService  - BlobService                   │ │
│  │  - JwtService          - RecommendClient               │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                     Persistence Layer                       │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                   Repositories                         │ │
│  │  - UserRepository         - PostRepository             │ │
│  │  - PostLikeRepository     - CommentRepository          │ │
│  │  - TagRepository          - NotificationRepository     │ │
│  │  - UserFollowRepository   - PostTagRepository          │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                      Domain Layer                           │
│  ┌────────────────────────────────────────────────────────┐ │
│  │                    Entities                            │ │
│  │  - User              - Post           - Comment        │ │
│  │  - PostLike          - Tag            - Notification   │ │
│  │  - UserFollow        - PostTag                         │ │
│  │                                                        │ │
│  │                     Enums                              │ │
│  │  - PostVisibility    - NotificationType                │ │
│  └────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

## Project Structure

### Directory Layout
```
backend-dotnet/
├── WebApi/                     # Presentation Layer
│   ├── Controllers/            # API Controllers
│   ├── Middleware/             # Custom Middleware
│   ├── Extensions/             # Service Extensions & Configuration
│   ├── Configurations/         # Settings Classes
│   ├── Validators/             # FluentValidation Rules
│   └── Program.cs              # Application Entry Point
├── Application/                # Application Layer
│   ├── Commands/               # CQRS Commands
│   │   ├── Auth/              # Authentication Commands
│   │   ├── Posts/             # Post Management Commands
│   │   ├── Users/             # User Management Commands
│   │   └── Comments/          # Comment Management Commands
│   ├── Queries/               # CQRS Queries
│   │   ├── Auth/              # Authentication Queries
│   │   ├── Posts/             # Post Retrieval Queries
│   │   ├── Users/             # User Retrieval Queries
│   │   └── Notifications/     # Notification Queries
│   ├── DTOs/                  # Data Transfer Objects
│   ├── Interfaces/            # Service Interfaces
│   └── Common/                # Shared Components
├── Infrastructure/            # Infrastructure Layer
│   └── Services/              # External Service Implementations
├── Persistence/               # Persistence Layer
│   ├── Data/                  # DbContext & Configurations
│   └── Repositories/          # Repository Implementations
└── Domain/                    # Domain Layer
    ├── Entities/              # Domain Entities
    └── Enums/                 # Domain Enumerations
```

## CQRS Implementation

### Command Pattern
Commands represent write operations that modify system state.

#### Command Structure
```csharp
// Command Definition
public record RegisterUserCommand(RegisterDto Dto);

// Command Handler
public class RegisterUserCommandHandler : ICommandHandler<RegisterUserCommand, (string token, User user)>
{
    private readonly IUserRepository _userRepository;
    private readonly IJwtService _jwtService;
    private readonly ICacheService _cacheService;

    public async Task<(string token, User user)> HandleAsync(RegisterUserCommand command)
    {
        // Business logic
        var user = new User { /* ... */ };
        _userRepository.Add(user);
        await _userRepository.SaveChangesAsync();

        // Cache invalidation
        await InvalidateUserAutocompleteCaches(user.Username);

        // Generate token
        var token = _jwtService.GenerateToken(user);
        return (token, user);
    }
}
```

#### Command Examples
- **Auth Commands**: `RegisterUserCommand`, `LoginUserCommand`
- **Post Commands**: `CreatePostCommand`, `UpdatePostCommand`, `DeletePostCommand`
- **Social Commands**: `LikePostCommand`, `FollowUserCommand`, `UnfollowUserCommand`
- **Comment Commands**: `CreateCommentCommand`, `DeleteCommentCommand`

### Query Pattern
Queries represent read operations that retrieve data without side effects.

#### Query Structure
```csharp
// Query Definition
public record GetPublicPostsQuery(Guid? CurrentUserId, int Page, int PageSize);

// Query Handler
public class GetPublicPostsQueryHandler : IQueryHandler<GetPublicPostsQuery, PagedResult<PostListItemDto>>
{
    private readonly IPostRepository _postRepository;
    private readonly ICacheService _cacheService;

    public async Task<PagedResult<PostListItemDto>> HandleAsync(GetPublicPostsQuery query)
    {
        var cacheKey = $"public_posts_page_{query.Page}_{query.PageSize}_{query.CurrentUserId}";
        
        // Try cache first
        var cached = await _cacheService.GetAsync<PagedResult<PostListItemDto>>(cacheKey);
        if (cached != null) return cached;
        
        // Fetch from database
        var result = await _postRepository.GetPublicPostsAsync(
            query.CurrentUserId, query.Page, query.PageSize);
        
        // Cache result
        await _cacheService.SetAsync(cacheKey, result, TimeSpan.FromMinutes(15));
        
        return result;
    }
}
```

#### Query Examples
- **Auth Queries**: `LoginQuery`, `GetCurrentUserQuery`
- **Post Queries**: `GetPublicPostsQuery`, `GetUserFeedQuery`, `GetPostByIdQuery`
- **User Queries**: `GetUserProfileQuery`, `GetFollowersQuery`, `GetFollowingsQuery`
- **Search Queries**: `SearchPostsQuery`, `AutocompleteQuery`

## Dependency Injection & Service Registration

### Service Configuration
```csharp
public static void ConfigureServices(this IServiceCollection services, IConfiguration config)
{
    // Database
    services.AddDbContext<AppDbContext>(options =>
        options.UseNpgsql(config.GetConnectionString("DefaultConnection")));

    // Redis Caching
    services.Configure<RedisCacheSettings>(config.GetSection("RedisCache"));
    services.Configure<CacheSettings>(config.GetSection("Cache"));
    
    // Cache Services (Hybrid Strategy)
    services.AddMemoryCache();
    services.AddScoped<CacheService>();
    services.AddScoped<RedisCacheService>();
    services.AddScoped<ICacheService, HybridCacheService>();

    // External Services
    services.AddSingleton<IElasticClient>(/* Elasticsearch configuration */);
    services.AddHttpClient<IRecommendClient, RecommendClient>();
    services.AddScoped<IJwtService, JwtService>();

    // CQRS Handlers
    RegisterCommandHandlers(services);
    RegisterQueryHandlers(services);
    
    // Repositories
    RegisterRepositories(services);
}
```

### Handler Registration
```csharp
// Command Handlers
services.AddScoped<ICommandHandler<RegisterUserCommand, (string token, User user)>, RegisterUserCommandHandler>();
services.AddScoped<ICommandHandler<CreatePostCommand, PostListItemDto>, CreatePostCommandHandler>();
services.AddScoped<ICommandHandler<LikePostCommand>, LikePostCommandHandler>();

// Query Handlers
services.AddScoped<IQueryHandler<LoginQuery, string>, LoginQueryHandler>();
services.AddScoped<IQueryHandler<GetPublicPostsQuery, PagedResult<PostListItemDto>>, GetPublicPostsQueryHandler>();
services.AddScoped<IQueryHandler<GetUserFeedQuery, PagedResult<PostListItemDto>>, GetUserFeedQueryHandler>();
```

## Data Layer Architecture

### Entity Framework Core Setup
```csharp
public class AppDbContext : DbContext
{
    public DbSet<User> Users { get; set; }
    public DbSet<Post> Posts { get; set; }
    public DbSet<PostLike> PostLikes { get; set; }
    public DbSet<Comment> Comments { get; set; }
    public DbSet<Tag> Tags { get; set; }
    public DbSet<PostTag> PostTags { get; set; }
    public DbSet<UserFollow> UserFollows { get; set; }
    public DbSet<Notification> Notifications { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Entity configurations
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
    }
}
```

### Repository Pattern
```csharp
// Generic Repository Interface
public interface IRepository<T> where T : class
{
    Task<T?> GetByIdAsync(Guid id);
    Task<IEnumerable<T>> GetAllAsync();
    void Add(T entity);
    void Update(T entity);
    void Delete(T entity);
    Task SaveChangesAsync();
}

// Specific Repository Example
public interface IPostRepository : IRepository<Post>
{
    Task<PagedResult<Post>> GetPublicPostsAsync(Guid? currentUserId, int page, int pageSize);
    Task<PagedResult<Post>> GetUserFeedAsync(Guid userId, int page, int pageSize);
    Task<List<Post>> GetPostsByIdsAsync(List<Guid> postIds);
    Task<bool> ExistsAsync(Guid postId);
}
```

## Caching Strategy

### Hybrid Cache Implementation
```csharp
public class HybridCacheService : ICacheService
{
    private readonly RedisCacheService _redisCache;
    private readonly CacheService _memoryCache;
    private readonly CacheSettings _settings;

    public async Task<T?> GetAsync<T>(string key) where T : class
    {
        if (!_settings.EnableCaching) return null;

        // Try Redis first
        if (_settings.UseRedis)
        {
            try
            {
                var result = await _redisCache.GetAsync<T>(key);
                if (result != null) return result;
            }
            catch (Exception ex)
            {
                _logger.LogWarning(ex, "Redis cache failed, falling back to memory cache");
            }
        }

        // Fallback to memory cache
        return await _memoryCache.GetAsync<T>(key);
    }
}
```

### Cache Configuration
```json
{
  "Cache": {
    "UseRedis": true,
    "EnableCaching": true,
    "DefaultExpirationMinutes": 30,
    "SlidingExpirationMinutes": 5
  },
  "RedisCache": {
    "Password": "your-redis-password",
    "Database": 0,
    "KeyPrefix": "jg:",
    "DefaultExpirationMinutes": 30,
    "SlidingExpirationMinutes": 5,
    "MaxRetries": 3,
    "RetryDelayMs": 1000
  }
}
```

## API Controller Structure

### Controller Implementation
```csharp
[ApiController]
[Route("api/[controller]")]
public class PostsController : ControllerBase
{
    private readonly ICommandHandler<CreatePostCommand, PostListItemDto> _createPostHandler;
    private readonly IQueryHandler<GetPublicPostsQuery, PagedResult<PostListItemDto>> _getPostsHandler;

    [HttpPost]
    [Authorize]
    public async Task<IActionResult> CreatePost([FromBody] CreatePostDto dto)
    {
        var userId = User.GetUserId();
        var command = new CreatePostCommand(dto, userId);
        var result = await _createPostHandler.HandleAsync(command);
        return Ok(result);
    }

    [HttpGet("public")]
    public async Task<IActionResult> GetPublicPosts([FromQuery] int page = 1, [FromQuery] int pageSize = 10)
    {
        var userId = User.GetUserIdOrNull();
        var query = new GetPublicPostsQuery(userId, page, pageSize);
        var result = await _getPostsHandler.HandleAsync(query);
        return Ok(result);
    }
}
```

### Authentication Integration
```csharp
public static class ClaimsPrincipalExtensions
{
    public static Guid GetUserId(this ClaimsPrincipal user)
    {
        var userIdClaim = user.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        return Guid.Parse(userIdClaim ?? throw new UnauthorizedAccessException());
    }

    public static Guid? GetUserIdOrNull(this ClaimsPrincipal user)
    {
        var userIdClaim = user.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        return userIdClaim != null ? Guid.Parse(userIdClaim) : null;
    }
}
```

## External Service Integration

### Elasticsearch Integration
```csharp
public class ElasticService : IElasticService
{
    private readonly IElasticClient _client;

    public async Task<List<UserIndex>> SearchUsersAsync(string query, int size = 10)
    {
        var response = await _client.SearchAsync<UserIndex>(s => s
            .Size(size)
            .Query(q => q
                .Prefix(p => p
                    .Field("username.keyword")
                    .Value(query.ToLower())
                )
            )
        );

        return response.Documents.ToList();
    }
}
```

### AI Recommendation Service
```csharp
public class RecommendClient : IRecommendClient
{
    private readonly HttpClient _httpClient;

    public async Task<List<PostListItemDto>> GetRecommendationsAsync(Guid userId, int count = 10)
    {
        var response = await _httpClient.GetAsync($"/api/recommend/{userId}?count={count}");
        response.EnsureSuccessStatusCode();
        
        var json = await response.Content.ReadAsStringAsync();
        return JsonSerializer.Deserialize<List<PostListItemDto>>(json) ?? new List<PostListItemDto>();
    }
}
```

## Middleware Pipeline

### Custom Middleware
```csharp
public class RequestLoggingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestLoggingMiddleware> _logger;

    public async Task InvokeAsync(HttpContext context)
    {
        var stopwatch = Stopwatch.StartNew();
        
        await _next(context);
        
        stopwatch.Stop();
        _logger.LogInformation(
            "Request {Method} {Path} responded {StatusCode} in {ElapsedMs}ms",
            context.Request.Method,
            context.Request.Path,
            context.Response.StatusCode,
            stopwatch.ElapsedMilliseconds);
    }
}
```

### Middleware Registration
```csharp
public static async Task ConfigureMiddleware(this WebApplication app)
{
    // Security headers
    app.UseMiddleware<SecurityHeadersMiddleware>();
    
    // Request logging
    app.UseMiddleware<RequestLoggingMiddleware>();
    
    // Global exception handling
    app.UseMiddleware<GlobalExceptionMiddleware>();

    // Standard middleware
    app.UseHttpsRedirection();
    app.UseCors();
    app.UseAuthentication();
    app.UseAuthorization();
    app.MapControllers();
}
```

## Configuration Management

### Application Settings Structure
```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=15432;Database=jerrygram;Username=postgres;Password=your-password",
    "Redis": "localhost:6379"
  },
  "JwtSettings": {
    "Issuer": "Jerrygram",
    "Audience": "Jerrygram-users",
    "SecretKey": "your-secret-key",
    "ExpiresInMinutes": 180
  },
  "Elasticsearch": {
    "Url": "http://localhost:9200",
    "TimeoutSeconds": 30
  },
  "Recommendation": {
    "BaseUrl": "http://localhost:3001",
    "TimeoutSeconds": 3
  }
}
```

### Environment-Specific Configuration
- **Development**: `appsettings.Development.json`
- **Production**: `appsettings.Production.json`
- **Docker**: Environment variables and secrets

## Performance Characteristics

### Response Time Metrics
| Operation | Cold Start | Cached (Redis) | Cached (Memory) |
|-----------|------------|----------------|-----------------|
| Autocomplete Search | 370ms | 11-40ms | 7ms |
| User Profile | 150ms | 8-15ms | 3ms |
| Public Posts | 200ms | 12-25ms | 5ms |
| User Feed | 250ms | 15-30ms | 8ms |

### Database Query Optimization
- **Entity Framework Core 8**: Latest performance improvements
- **Compiled Queries**: Pre-compiled LINQ expressions
- **Index Strategy**: Optimized database indexes
- **Lazy Loading**: Disabled to prevent N+1 queries
- **Projection**: Select only required fields

## Testing Strategy

### Unit Testing Structure
```csharp
public class CreatePostCommandHandlerTests
{
    private readonly Mock<IPostRepository> _mockPostRepository;
    private readonly Mock<ICacheService> _mockCacheService;
    private readonly CreatePostCommandHandler _handler;

    [Test]
    public async Task HandleAsync_ValidCommand_ReturnsPostDto()
    {
        // Arrange
        var command = new CreatePostCommand(/* test data */);
        
        // Act
        var result = await _handler.HandleAsync(command);
        
        // Assert
        Assert.That(result, Is.Not.Null);
        _mockPostRepository.Verify(x => x.Add(It.IsAny<Post>()), Times.Once);
    }
}
```

### Integration Testing
- **WebApplicationFactory**: In-memory testing
- **Test Containers**: Database integration tests
- **Cache Testing**: Redis integration validation
- **API Testing**: End-to-end controller tests

## Deployment & DevOps

### Docker Configuration
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["WebApi/WebApi.csproj", "WebApi/"]
RUN dotnet restore "WebApi/WebApi.csproj"
```

### Environment Dependencies
- **PostgreSQL 17**: Primary database
- **Redis 7.2**: Distributed caching
- **Elasticsearch 8.18**: Search and autocomplete
- **Node.js Service**: AI recommendations

## Security Implementation

### JWT Authentication
```csharp
services.AddAuthentication("Bearer")
    .AddJwtBearer("Bearer", options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = jwtSettings.Issuer,
            ValidateAudience = true,
            ValidAudience = jwtSettings.Audience,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(key)
        };
    });
```

### Security Headers
- **CORS Configuration**: Restricted origins
- **HTTPS Redirection**: Force secure connections
- **Security Headers**: HSTS, XSS protection, content type options
- **Input Validation**: FluentValidation rules
- **Authorization**: Role-based access control

## Best Practices

### Code Organization
- **Single Responsibility**: Each class has one responsibility
- **Dependency Inversion**: Depend on abstractions, not concretions
- **Interface Segregation**: Small, focused interfaces
- **Command Query Separation**: Clear distinction between reads and writes

### Error Handling
- **Global Exception Handling**: Centralized error processing
- **Logging**: Structured logging with Serilog
- **Graceful Degradation**: Fallback strategies for external services
- **Circuit Breaker**: Prevent cascade failures

### Performance Optimization
- **Async/Await**: Non-blocking operations throughout
- **Connection Pooling**: Efficient database connections
- **Memory Management**: Proper disposal patterns
- **Caching Strategy**: Multi-layer caching for optimal performance

This Clean Architecture implementation provides a robust, scalable, and maintainable foundation for the Jerrygram backend, with clear separation of concerns and excellent performance characteristics.