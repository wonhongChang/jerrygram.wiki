# .NET Backend - Kafka + Kibana Integration Strategy

## Overview

This document provides a **production-ready implementation guide** for adding Kafka event streaming and Kibana analytics to Jerrygram's .NET backend. 

**Key Goals:**
- Track user search patterns and trending topics in real-time
- Enable data-driven content recommendation and search optimization  
- Implement comprehensive request tracing and performance monitoring
- Maintain zero impact on existing API response times through fire-and-forget event publishing

**Implementation Approach:**
- Leverage existing event models and services already implemented in the codebase
- Use file-based logging (Serilog → JSON → Logstash → Elasticsearch) for reliability
- Add minimal controller enhancements for event publishing
- Implement Index Lifecycle Management (ILM) for cost-effective data retention

## Current .NET Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   Current Stack                             │
├─────────────────────────────────────────────────────────────┤
│                 ASP.NET Core 8.0 Web API                    │
│                           ↓                                 │
│             Entity Framework Core + PostgreSQL              │
│                           ↓                                 │
│                   Elasticsearch (Search)                    │
│                           ↓                                 │
│                      Redis (Cache)                          │
│                           ↓                                 │
│                 Azure Blob Storage (Files)                  │
└─────────────────────────────────────────────────────────────┘
```

## Enhanced Architecture with Analytics

```
┌─────────────────────────────────────────────────────────────┐
│               Enhanced Analytics Stack                      │
├─────────────────────────────────────────────────────────────┤
│                          Kibana                             │
│            (Analytics + Popular Search Trends)              │
│                            ↑                                │
│                     Elasticsearch                           │
│            (Search + Logs + Events + Metrics)               │
│                       ↑         ↑                           │
│                  Logstash    Kafka Connect                  │
│               (File Input)   (Streaming)                    │
│                       ↑         ↑                           │
│   ┌─────────────────────────────────────────────────────┐   │
│   │                 Apache Kafka                        │   │
│   │    Topics: search-events, user-events, post-events  │   │
│   └─────────────────────────────────────────────────────┘   │
│                            ↑                                │
│   ┌─────────────────────────────────────────────────────┐   │
│   │              ASP.NET Core Backend                   │   │
│   │        Existing Controllers (Minimal Changes)       │   │
│   │         ↓ Event Publishing    ↓ File Logging        │   │
│   │    IEventService → Kafka   Serilog → JSON Files     │   │
│   └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## Implementation Strategy

### Phase 1: Infrastructure Setup

#### 1.1 Docker Compose Extension

```yaml
# docker-compose.kafka-elk.yml
version: '3.8'

services:
  # Kafka Infrastructure
  zookeeper:
    image: confluentinc/cp-zookeeper:7.6.0
    container_name: jg-zookeeper
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
    volumes:
      - zookeeper_data:/var/lib/zookeeper/data

  kafka:
    image: confluentinc/cp-kafka:7.6.0
    container_name: jg-kafka
    depends_on:
      - zookeeper
    ports:
      - "9092:9092"
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,PLAINTEXT_HOST:PLAINTEXT
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:29092,PLAINTEXT_HOST://localhost:9092
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_CONFLUENT_SUPPORT_METRICS_ENABLE: 'false'
    volumes:
      - kafka_data:/var/lib/kafka/data

  # ELK Stack
  kibana:
    image: docker.elastic.co/kibana/kibana:8.18.0
    container_name: jg-kibana
    depends_on:
      - elasticsearch
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
      - XPACK_SECURITY_ENABLED=false

  logstash:
    image: docker.elastic.co/logstash/logstash:8.18.0
    container_name: jg-logstash
    depends_on:
      - elasticsearch
      - kafka
    ports:
      - "5044:5044"
    volumes:
      - ./logstash/config:/usr/share/logstash/pipeline
      - ./logs:/var/log/apps:ro

  kafka-connect:
    image: confluentinc/cp-kafka-connect:7.6.0
    container_name: jg-kafka-connect
    depends_on:
      - kafka
      - elasticsearch
    ports:
      - "8083:8083"
    environment:
      CONNECT_BOOTSTRAP_SERVERS: kafka:29092
      CONNECT_REST_ADVERTISED_HOST_NAME: kafka-connect
      CONNECT_GROUP_ID: jerrygram-connect-group
      CONNECT_CONFIG_STORAGE_TOPIC: connect-configs
      CONNECT_OFFSET_STORAGE_TOPIC: connect-offsets
      CONNECT_STATUS_STORAGE_TOPIC: connect-status
      CONNECT_CONFIG_STORAGE_REPLICATION_FACTOR: 1
      CONNECT_OFFSET_STORAGE_REPLICATION_FACTOR: 1
      CONNECT_STATUS_STORAGE_REPLICATION_FACTOR: 1
      CONNECT_KEY_CONVERTER: org.apache.kafka.connect.json.JsonConverter
      CONNECT_VALUE_CONVERTER: org.apache.kafka.connect.json.JsonConverter
      CONNECT_KEY_CONVERTER_SCHEMAS_ENABLE: "false"
      CONNECT_VALUE_CONVERTER_SCHEMAS_ENABLE: "false"

volumes:
  kafka_data:
  zookeeper_data:
```

#### 1.2 Logstash Configuration

```ruby
# logstash/config/logstash.conf
input {
  # Kafka input for events
  kafka {
    bootstrap_servers => "kafka:29092"
    topics => ["search-events", "user-events", "post-events"]
    group_id => "logstash-events"
    consumer_threads => 3
    codec => "json"
  }
  
  # File input for application logs
  file {
    path => "/var/log/apps/dotnet-backend/*.log"
    start_position => "beginning"
    tags => ["dotnet-backend"]
    codec => "json"
  }
}

filter {
  # Add common fields
  mutate {
    add_field => { "environment" => "development" }
    add_field => { "platform" => "jerrygram" }
  }
  
  # Process events from Kafka
  if [@metadata][kafka] {
    mutate {
      add_field => { "event_source" => "kafka" }
      add_field => { "kafka_topic" => "%{[@metadata][kafka][topic]}" }
    }
  }
  
  # Process file logs
  if "dotnet-backend" in [tags] {
    mutate {
      add_field => { "service" => "dotnet-backend" }
      add_field => { "log_source" => "file" }
    }
  }
}

output {
  elasticsearch {
    hosts => ["elasticsearch:9200"]
    index => "jerrygram-%{service:events}-%{+YYYY.MM.dd}"
  }
}
```

### Phase 2: Event Models and Services

#### 2.1 Event Models (Already Implemented)

```csharp
// Application/Events/BaseEvent.cs
using System.Text.Json.Serialization;

namespace Application.Events
{
    public abstract class BaseEvent
    {
        [JsonPropertyName("eventId")]
        public string EventId { get; set; } = Guid.NewGuid().ToString();
        
        [JsonPropertyName("timestamp")]
        public DateTime Timestamp { get; set; } = DateTime.UtcNow;
        
        [JsonPropertyName("userId")]
        public string? UserId { get; set; }
        
        [JsonPropertyName("sessionId")]
        public string? SessionId { get; set; }
        
        [JsonPropertyName("ipAddress")]
        public string? IpAddress { get; set; }
        
        [JsonPropertyName("userAgent")]
        public string? UserAgent { get; set; }
        
        [JsonPropertyName("correlationId")]
        public string? CorrelationId { get; set; }
    }
}

// Application/Events/SearchEvent.cs
using System.Text.Json.Serialization;

namespace Application.Events
{
    public class SearchEvent : BaseEvent
    {
        [JsonPropertyName("searchTerm")]
        public string SearchTerm { get; set; } = string.Empty;
        
        [JsonPropertyName("searchType")]
        public string SearchType { get; set; } = "general"; // "posts", "users", "hashtags", "autocomplete", "general"
        
        [JsonPropertyName("resultCount")]
        public int ResultCount { get; set; }
        
        [JsonPropertyName("searchDurationMs")]
        public long SearchDurationMs { get; set; }
        
        [JsonPropertyName("metadata")]
        public Dictionary<string, object>? Metadata { get; set; }
    }
}

// Application/Events/UserEvent.cs
namespace Application.Events
{
    public class UserEvent : BaseEvent
    {
        [JsonPropertyName("eventType")]
        public string EventType { get; set; } = string.Empty; // "login", "register", "profile_view", "follow", "unfollow"
        
        [JsonPropertyName("targetUserId")]
        public string? TargetUserId { get; set; }
        
        [JsonPropertyName("metadata")]
        public Dictionary<string, object>? Metadata { get; set; }
    }
}

// Application/Events/PostEvent.cs
namespace Application.Events
{
    public class PostEvent : BaseEvent
    {
        [JsonPropertyName("postId")]
        public string PostId { get; set; } = string.Empty;
        
        [JsonPropertyName("eventType")]
        public string EventType { get; set; } = string.Empty; // "create", "like", "unlike", "comment", "view", "share", "delete"
        
        [JsonPropertyName("content")]
        public string? Content { get; set; }
        
        [JsonPropertyName("metadata")]
        public Dictionary<string, object>? Metadata { get; set; }
    }
}
```

#### 2.2 Event Service Interface and Implementation (Already Implemented)

```csharp
// Application/Interfaces/IEventService.cs
using Application.Events;

namespace Application.Interfaces
{
    public interface IEventService
    {
        Task PublishSearchEventAsync(SearchEvent searchEvent, CancellationToken cancellationToken = default);
        Task PublishUserEventAsync(UserEvent userEvent, CancellationToken cancellationToken = default);
        Task PublishPostEventAsync(PostEvent postEvent, CancellationToken cancellationToken = default);
        Task PublishEventAsync<T>(string topic, string key, T eventData, CancellationToken cancellationToken = default) where T : BaseEvent;
    }
}

// Infrastructure/Services/EventService.cs
using Application.Events;
using Application.Interfaces;
using Confluent.Kafka;
using System.Text;
using System.Text.Json;

namespace Infrastructure.Services
{
    public class EventService : IEventService, IDisposable
    {
        private readonly IProducer<string, string> _producer;
        private readonly ILogger<EventService> _logger;
        private readonly JsonSerializerOptions _jsonOptions;

        public EventService(IProducer<string, string> producer, ILogger<EventService> logger)
        {
            _producer = producer;
            _logger = logger;
            _jsonOptions = new JsonSerializerOptions
            {
                PropertyNamingPolicy = JsonNamingPolicy.CamelCase,
                WriteIndented = false,
                DefaultIgnoreCondition = System.Text.Json.Serialization.JsonIgnoreCondition.WhenWritingNull
            };
        }

        public async Task PublishSearchEventAsync(SearchEvent searchEvent, CancellationToken cancellationToken = default)
        {
            await PublishEventAsync("search-events", searchEvent.SearchTerm, searchEvent, cancellationToken);
        }

        public async Task PublishUserEventAsync(UserEvent userEvent, CancellationToken cancellationToken = default)
        {
            await PublishEventAsync("user-events", userEvent.UserId ?? "unknown", userEvent, cancellationToken);
        }

        public async Task PublishPostEventAsync(PostEvent postEvent, CancellationToken cancellationToken = default)
        {
            await PublishEventAsync("post-events", postEvent.PostId, postEvent, cancellationToken);
        }

        public async Task PublishEventAsync<T>(string topic, string key, T eventData, CancellationToken cancellationToken = default) 
            where T : BaseEvent
        {
            try
            {
                var json = JsonSerializer.Serialize(eventData, _jsonOptions);
                
                var message = new Message<string, string>
                {
                    Key = key,
                    Value = json,
                    Headers = new Headers
                    {
                        { "event-type", Encoding.UTF8.GetBytes(typeof(T).Name) },
                        { "content-type", Encoding.UTF8.GetBytes("application/json") },
                        { "timestamp", Encoding.UTF8.GetBytes(DateTimeOffset.UtcNow.ToUnixTimeMilliseconds().ToString()) },
                        { "source", Encoding.UTF8.GetBytes("jerrygram-dotnet-backend") }
                    }
                };

                var deliveryReport = await _producer.ProduceAsync(topic, message, cancellationToken);
                
                _logger.LogDebug("Event published to {Topic} with key {Key} at offset {Offset}", 
                    topic, key, deliveryReport.Offset);
            }
            catch (ProduceException<string, string> ex)
            {
                _logger.LogError(ex, "Failed to publish {EventType} event to topic {Topic} with key {Key}", 
                    typeof(T).Name, topic, key);
                // Don't rethrow to prevent breaking main application flow
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Unexpected error while publishing {EventType} event", typeof(T).Name);
                // Don't rethrow to prevent breaking main application flow
            }
        }

        public void Dispose()
        {
            try
            {
                _producer?.Flush(TimeSpan.FromSeconds(10));
                _producer?.Dispose();
            }
            catch (Exception ex)
            {
                _logger.LogWarning(ex, "Error disposing Kafka producer");
            }
        }
    }
}

// Infrastructure/Services/NoOpEventService.cs
using Application.Events;
using Application.Interfaces;

namespace Infrastructure.Services
{
    public class NoOpEventService : IEventService
    {
        private readonly ILogger<NoOpEventService> _logger;

        public NoOpEventService(ILogger<NoOpEventService> logger)
        {
            _logger = logger;
        }

        public Task PublishSearchEventAsync(SearchEvent searchEvent, CancellationToken cancellationToken = default)
        {
            _logger.LogDebug("Event publishing disabled - would publish search event: {SearchTerm}", searchEvent.SearchTerm);
            return Task.CompletedTask;
        }

        public Task PublishUserEventAsync(UserEvent userEvent, CancellationToken cancellationToken = default)
        {
            _logger.LogDebug("Event publishing disabled - would publish user event: {EventType}", userEvent.EventType);
            return Task.CompletedTask;
        }

        public Task PublishPostEventAsync(PostEvent postEvent, CancellationToken cancellationToken = default)
        {
            _logger.LogDebug("Event publishing disabled - would publish post event: {EventType} for post {PostId}", 
                postEvent.EventType, postEvent.PostId);
            return Task.CompletedTask;
        }

        public Task PublishEventAsync<T>(string topic, string key, T eventData, CancellationToken cancellationToken = default) where T : BaseEvent
        {
            _logger.LogDebug("Event publishing disabled - would publish {EventType} to topic {Topic}", 
                typeof(T).Name, topic);
            return Task.CompletedTask;
        }
    }
}
```

#### 2.3 Kafka Configuration (Already Implemented)

```csharp
// WebApi/Configurations/KafkaSettings.cs
namespace WebApi.Configurations
{
    public class KafkaSettings
    {
        public const string SectionName = "Kafka";
        
        public string BootstrapServers { get; set; } = "kafka:29092";
        public string SchemaRegistryUrl { get; set; } = "http://kafka-connect:8083";
        public bool EnableIdempotence { get; set; } = true;
        public string SecurityProtocol { get; set; } = "PLAINTEXT";
        public int MessageTimeoutMs { get; set; } = 30000;
        public int RequestTimeoutMs { get; set; } = 30000;
        public string ClientId { get; set; } = "jerrygram-dotnet-backend";
        public bool EnableEventPublishing { get; set; } = true;
    }
}
```

#### 2.4 HTTP Context Extensions (Already Implemented)

```csharp
// WebApi/Extensions/HttpContextExtensions.cs
using Application.Events;
using System.Security.Claims;

namespace WebApi.Extensions
{
    public static class HttpContextExtensions
    {
        public static string GetUserId(this HttpContext context)
        {
            return context.User?.FindFirst(ClaimTypes.NameIdentifier)?.Value ?? "anonymous";
        }

        public static string GetSessionId(this HttpContext context)
        {
            return context.Session?.Id ?? context.TraceIdentifier;
        }

        public static string GetIpAddress(this HttpContext context)
        {
            // Check for forwarded IP first (for load balancer scenarios)
            var forwardedFor = context.Request.Headers["X-Forwarded-For"].FirstOrDefault();
            if (!string.IsNullOrEmpty(forwardedFor))
            {
                return forwardedFor.Split(',').FirstOrDefault()?.Trim() ?? "unknown";
            }
            
            return context.Connection?.RemoteIpAddress?.ToString() ?? "unknown";
        }

        public static string GetUserAgent(this HttpContext context)
        {
            return context.Request?.Headers["User-Agent"].FirstOrDefault() ?? "unknown";
        }

        public static string GetCorrelationId(this HttpContext context)
        {
            return context.Request?.Headers["X-Correlation-ID"].FirstOrDefault() ?? 
                   context.TraceIdentifier;
        }

        public static void EnrichEvent<T>(this HttpContext context, T eventData) where T : BaseEvent
        {
            eventData.UserId = context.GetUserId();
            eventData.SessionId = context.GetSessionId();
            eventData.IpAddress = context.GetIpAddress();
            eventData.UserAgent = context.GetUserAgent();
            eventData.CorrelationId = context.GetCorrelationId();
        }
    }
}
```

#### 2.5 ServiceExtensions Integration (Add to Existing)

```csharp
// WebApi/Extensions/ServiceExtensions.cs (Add Kafka configuration to existing ConfigureServices method)
public static void ConfigureServices(this IServiceCollection services, IConfiguration config)
{
    // ... existing services registration (Controllers, CORS, Swagger, DbContext, JWT, etc.) ...

    // ✅ ADD: Kafka Configuration (NEW SECTION)
    services.Configure<KafkaSettings>(config.GetSection(KafkaSettings.SectionName));
    
    var kafkaSettings = config.GetSection(KafkaSettings.SectionName).Get<KafkaSettings>();
    if (kafkaSettings?.EnableEventPublishing == true)
    {
        // Register Kafka Producer
        services.AddSingleton<IProducer<string, string>>(sp =>
        {
            var logger = sp.GetRequiredService<ILogger<IProducer<string, string>>>();
            
            var producerConfig = new ProducerConfig
            {
                BootstrapServers = kafkaSettings.BootstrapServers,
                ClientId = kafkaSettings.ClientId,
                EnableIdempotence = kafkaSettings.EnableIdempotence,
                Acks = Acks.All,
                MessageTimeoutMs = kafkaSettings.MessageTimeoutMs,
                RequestTimeoutMs = kafkaSettings.RequestTimeoutMs,
                SecurityProtocol = Enum.Parse<SecurityProtocol>(kafkaSettings.SecurityProtocol),
                // Resilience settings (timeout-based approach)
                SocketTimeoutMs = 60000,
                ReconnectBackoffMs = 100,
                ReconnectBackoffMaxMs = 10000,
                // EnableIdempotence=true automatically sets retries to max value
                // No need to explicitly set Retries when using timeout-based approach
            };
            
            var producer = new ProducerBuilder<string, string>(producerConfig)
                .SetValueSerializer(Serializers.Utf8)
                .SetKeySerializer(Serializers.Utf8)
                .SetErrorHandler((_, e) => logger.LogError("Kafka producer error: {Error}", e.Reason))
                .SetLogHandler((_, message) => logger.LogDebug("Kafka: {Message}", message.Message))
                .Build();
                
            logger.LogInformation("Kafka producer initialized with servers: {Servers}", kafkaSettings.BootstrapServers);
            return producer;
        });

        // Register Event Service
        services.AddScoped<IEventService, EventService>();
    }
    else
    {
        // Register no-op event service for disabled state
        services.AddScoped<IEventService, NoOpEventService>();
    }

    // ... rest of existing registrations (Infrastructure Services, Cache Services, Command/Query Handlers, Repositories) ...
}

// ✅ ADD: ConfigureMiddleware method enhancement
public static async Task ConfigureMiddleware(this WebApplication app)
{
    // Security headers (should be first)
    app.UseMiddleware<SecurityHeadersMiddleware>();
    
    // ✅ ADD: Request correlation (NEW)
    app.UseMiddleware<RequestCorrelationMiddleware>();
    
    // Request logging
    app.UseMiddleware<RequestLoggingMiddleware>();
    
    // Global exception handling
    app.UseMiddleware<GlobalExceptionMiddleware>();

    // ... rest of existing middleware configuration ...
}
```

#### 2.6 Program.cs Enhancements

```csharp
// WebApi/Program.cs (Enhanced with Serilog and Docker configuration)
using Serilog;
using Serilog.Events;
using Serilog.Formatting.Json;
using WebApi.Extensions;

var builder = WebApplication.CreateBuilder(args);

// ✅ ADD: Configure Serilog (NEW)
Log.Logger = new LoggerConfiguration()
    .MinimumLevel.Information()
    .MinimumLevel.Override("Microsoft", LogEventLevel.Warning) 
    .MinimumLevel.Override("Microsoft.Hosting.Lifetime", LogEventLevel.Information)
    .MinimumLevel.Override("System", LogEventLevel.Warning)
    .Enrich.FromLogContext()
    .Enrich.WithProperty("Application", "Jerrygram.DotNet.Backend")
    .Enrich.WithProperty("Environment", builder.Environment.EnvironmentName)
    .WriteTo.Console(new JsonFormatter())
    .WriteTo.File(
        new JsonFormatter(),
        "/var/log/apps/dotnet-backend/application-.log",
        rollingInterval: RollingInterval.Day,
        retainedFileCountLimit: 30,
        fileSizeLimitBytes: 100_000_000)
    .CreateLogger();

builder.Host.UseSerilog();

// ✅ ADD: Load Docker-specific configuration if in container (NEW)
if (Environment.GetEnvironmentVariable("DOTNET_RUNNING_IN_CONTAINER") == "true")
{
    builder.Configuration.AddJsonFile("appsettings.Docker.json", optional: true, reloadOnChange: true);
}

// Existing configuration
builder.Services.ConfigureServices(builder.Configuration);

var app = builder.Build();
await app.ConfigureMiddleware();
app.Run();
```

### Phase 3: Enhanced Controllers with Event Publishing

#### 3.1 Enhanced SearchController (Existing + Events)

```csharp
// Controllers/SearchController.cs (Add events to existing methods)
[Authorize]
[ApiController]
[Route("api/[controller]")]
public class SearchController : ControllerBase
{
    private readonly ISearchService _searchService;
    private readonly IEventService _eventService; // ✅ Already injected
    private readonly ILogger<SearchController> _logger;

    public SearchController(
        ISearchService searchService,
        IEventService eventService,
        ILogger<SearchController> logger)
    {
        _searchService = searchService;
        _eventService = eventService;
        _logger = logger;
    }

    [HttpGet]
    [AllowAnonymous]
    public async Task<IActionResult> Search([FromQuery] string query)
    {
        if (string.IsNullOrWhiteSpace(query))
            return BadRequest(new { error = "Query is required." });

        var stopwatch = Stopwatch.StartNew();
        var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
        
        try
        {
            var result = await _searchService.SearchAsync(query, userId);
            stopwatch.Stop();

            // ✅ NEW: Publish search event for analytics
            var searchEvent = new SearchEvent
            {
                SearchTerm = query,
                SearchType = query.StartsWith('#') ? "hashtag" : "general",
                SearchDurationMs = stopwatch.ElapsedMilliseconds,
                ResultCount = GetResultCount(result), // Helper method
                Metadata = new Dictionary<string, object>
                {
                    { "hasResults", result != null },
                    { "queryLength", query.Length }
                }
            };

            HttpContext.EnrichEvent(searchEvent); // ✅ Already implemented

            // Fire and forget - don't wait for event publishing
            _ = Task.Run(async () =>
            {
                try
                {
                    await _eventService.PublishSearchEventAsync(searchEvent);
                }
                catch (Exception ex)
                {
                    _logger.LogWarning(ex, "Failed to publish search event for term: {SearchTerm}", query);
                }
            });

            return Ok(result);
        }
        catch (Exception ex)
        {
            stopwatch.Stop();
            _logger.LogError(ex, "Error performing search for term: {SearchTerm}", query);
            return StatusCode(500, "An error occurred while performing the search");
        }
    }

    [HttpGet("autocomplete")]
    [AllowAnonymous]
    public async Task<IActionResult> Autocomplete([FromQuery] string query)
    {
        if (string.IsNullOrWhiteSpace(query))
            return BadRequest("Query is required.");

        try
        {
            var result = await _searchService.AutocompleteAsync(query);

            // ✅ NEW: Publish autocomplete event
            var searchEvent = new SearchEvent
            {
                SearchTerm = query,
                SearchType = "autocomplete",
                ResultCount = GetAutocompleteCount(result),
                Metadata = new Dictionary<string, object>
                {
                    { "isPartialQuery", true },
                    { "queryLength", query.Length }
                }
            };

            HttpContext.EnrichEvent(searchEvent);

            _ = Task.Run(async () =>
            {
                try
                {
                    await _eventService.PublishSearchEventAsync(searchEvent);
                }
                catch (Exception ex)
                {
                    _logger.LogWarning(ex, "Failed to publish autocomplete event for query: {Query}", query);
                }
            });

            return Ok(result);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error getting autocomplete suggestions for query: {Query}", query);
            return StatusCode(500, "An error occurred while getting suggestions");
        }
    }

    private static int GetResultCount(object result)
    {
        if (result is { } obj)
        {
            // Use reflection to get posts array length
            var posts = obj.GetType().GetProperty("posts")?.GetValue(obj);
            if (posts is IEnumerable enumerable)
            {
                return enumerable.Cast<object>().Count();
            }
        }
        return 0;
    }

    private static int GetAutocompleteCount(object result)
    {
        if (result is { } obj)
        {
            var tags = obj.GetType().GetProperty("tags")?.GetValue(obj) as IEnumerable;
            var users = obj.GetType().GetProperty("users")?.GetValue(obj) as IEnumerable;
            
            var tagCount = tags?.Cast<object>().Count() ?? 0;
            var userCount = users?.Cast<object>().Count() ?? 0;
            
            return tagCount + userCount;
        }
        return 0;
    }
}
```

#### 2.2 Enhanced PostController (Add Events Only)

```csharp
// Controllers/PostController.cs (Add to existing methods)
public class PostController : ControllerBase
{
    private readonly IEventService _eventService; // ✅ Add this injection

    // ✅ In CreatePost method - add after successful creation:
    [HttpPost]
    public async Task<ActionResult<PostListItemDto>> CreatePost([FromForm] PostUploadDto postDto)
    {
        try
        {
            // ... existing code ...
            var result = await commandHandler.HandleAsync(command);
            
            // ✅ NEW: Publish post creation event
            var postEvent = new PostEvent
            {
                PostId = result.Id.ToString(),
                EventType = "create",
                Content = result.Caption?.Substring(0, Math.Min(result.Caption?.Length ?? 0, 100)),
                Metadata = new Dictionary<string, object>
                {
                    { "hasImage", !string.IsNullOrEmpty(result.ImageUrl) },
                    { "captionLength", result.Caption?.Length ?? 0 },
                    { "visibility", result.Visibility.ToString() }
                }
            };
            
            HttpContext.EnrichEvent(postEvent);
            _ = Task.Run(async () =>
            {
                try
                {
                    await _eventService.PublishPostEventAsync(postEvent);
                }
                catch (Exception ex)
                {
                    _logger.LogWarning(ex, "Failed to publish post creation event for post: {PostId}", result.Id);
                }
            });

            return Ok(result);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error creating post");
            return StatusCode(500, "An error occurred while creating the post");
        }
    }

    // ✅ In LikePost method - add after toggle:
    [HttpPost("{id}/like")]
    public async Task<IActionResult> LikePost(Guid id)
    {
        try
        {
            var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
            // ... existing like logic ...
            var isLiked = await commandHandler.HandleAsync(command); // Assume this returns bool

            // ✅ NEW: Publish like/unlike event
            var likeEvent = new PostEvent
            {
                PostId = id.ToString(),
                EventType = isLiked ? "like" : "unlike",
                Metadata = new Dictionary<string, object>
                {
                    { "action", isLiked ? "add" : "remove" }
                }
            };
            
            HttpContext.EnrichEvent(likeEvent);
            _ = Task.Run(async () =>
            {
                try
                {
                    await _eventService.PublishPostEventAsync(likeEvent);
                }
                catch (Exception ex)
                {
                    _logger.LogWarning(ex, "Failed to publish like event for post: {PostId}", id);
                }
            });

            return Ok(new { liked = isLiked });
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error toggling like for post: {PostId}", id);
            return StatusCode(500, "An error occurred while processing the like");
        }
    }

    // ✅ In DeletePost method - add after successful deletion:
    [HttpDelete("{id}")]
    public async Task<IActionResult> DeletePost(Guid id)
    {
        try
        {
            // ... existing delete logic ...
            await commandHandler.HandleAsync(command);

            // ✅ NEW: Publish post deletion event
            var deleteEvent = new PostEvent
            {
                PostId = id.ToString(),
                EventType = "delete"
            };
            
            HttpContext.EnrichEvent(deleteEvent);
            _ = Task.Run(async () =>
            {
                try
                {
                    await _eventService.PublishPostEventAsync(deleteEvent);
                }
                catch (Exception ex)
                {
                    _logger.LogWarning(ex, "Failed to publish delete event for post: {PostId}", id);
                }
            });

            return Ok();
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error deleting post: {PostId}", id);
            return StatusCode(500, "An error occurred while deleting the post");
        }
    }
}
```

#### 2.3 Enhanced UsersController (Add Events Only)

```csharp
// Controllers/UsersController.cs (Add to existing methods)
public class UsersController : ControllerBase
{
    private readonly IEventService _eventService; // ✅ Add this injection

    // ✅ In GetUserProfile method - add after successful retrieval:
    [HttpGet("{username}")]
    public async Task<IActionResult> GetUserProfile(string username)
    {
        try
        {
            // ... existing profile retrieval logic ...
            var profile = await queryHandler.HandleAsync(query);
            
            if (profile == null) return NotFound();

            // ✅ NEW: Publish profile view event
            var userEvent = new UserEvent
            {
                EventType = "profile_view",
                TargetUserId = profile.Id.ToString(),
                Metadata = new Dictionary<string, object>
                {
                    { "targetUsername", username },
                    { "viewerIsAuthenticated", User.Identity?.IsAuthenticated ?? false }
                }
            };
            
            HttpContext.EnrichEvent(userEvent);
            _ = Task.Run(async () =>
            {
                try
                {
                    await _eventService.PublishUserEventAsync(userEvent);
                }
                catch (Exception ex)
                {
                    _logger.LogWarning(ex, "Failed to publish profile view event for user: {Username}", username);
                }
            });

            return Ok(profile);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error getting user profile: {Username}", username);
            return StatusCode(500, "An error occurred while retrieving the user profile");
        }
    }

    // ✅ In FollowUser method - add after successful follow:
    [HttpPost("{id}/follow")]
    public async Task<IActionResult> FollowUser(Guid id)
    {
        try
        {
            // ... existing follow logic ...
            await commandHandler.HandleAsync(command);

            // ✅ NEW: Publish follow event
            var followEvent = new UserEvent
            {
                EventType = "follow",
                TargetUserId = id.ToString()
            };
            
            HttpContext.EnrichEvent(followEvent);
            _ = Task.Run(async () =>
            {
                try
                {
                    await _eventService.PublishUserEventAsync(followEvent);
                }
                catch (Exception ex)
                {
                    _logger.LogWarning(ex, "Failed to publish follow event for user: {UserId}", id);
                }
            });

            return Ok();
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error following user: {UserId}", id);
            return StatusCode(500, "An error occurred while processing the follow request");
        }
    }

    // ✅ In UnfollowUser method - add after successful unfollow:
    [HttpDelete("{id}/follow")]
    public async Task<IActionResult> UnfollowUser(Guid id)
    {
        try
        {
            // ... existing unfollow logic ...
            await commandHandler.HandleAsync(command);

            // ✅ NEW: Publish unfollow event
            var unfollowEvent = new UserEvent
            {
                EventType = "unfollow",
                TargetUserId = id.ToString()
            };
            
            HttpContext.EnrichEvent(unfollowEvent);
            _ = Task.Run(async () =>
            {
                try
                {
                    await _eventService.PublishUserEventAsync(unfollowEvent);
                }
                catch (Exception ex)
                {
                    _logger.LogWarning(ex, "Failed to publish unfollow event for user: {UserId}", id);
                }
            });

            return Ok();
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error unfollowing user: {UserId}", id);
            return StatusCode(500, "An error occurred while processing the unfollow request");
        }
    }
}
```

#### 2.4 Enhanced AuthController (Add Events Only)

```csharp
// Controllers/AuthController.cs (Add to existing methods)
public class AuthController : ControllerBase
{
    private readonly IEventService _eventService; // ✅ Add this injection

    // ✅ In Register method - add after successful registration:
    [HttpPost("register")]
    public async Task<IActionResult> Register([FromBody] RegisterDto registerDto)
    {
        try
        {
            // ... existing registration logic ...
            var result = await commandHandler.HandleAsync(command);

            // ✅ NEW: Publish user registration event
            var userEvent = new UserEvent
            {
                EventType = "register",
                TargetUserId = result.user.Id.ToString(),
                Metadata = new Dictionary<string, object>
                {
                    { "username", result.user.Username },
                    { "email", result.user.Email },
                    { "registrationMethod", "email" }
                }
            };
            
            HttpContext.EnrichEvent(userEvent);
            _ = Task.Run(async () =>
            {
                try
                {
                    await _eventService.PublishUserEventAsync(userEvent);
                }
                catch (Exception ex)
                {
                    _logger.LogWarning(ex, "Failed to publish registration event for user: {UserId}", result.user.Id);
                }
            });

            return Ok(new { token = result.token, user = result.user });
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error during user registration");
            return StatusCode(500, "An error occurred during registration");
        }
    }

    // ✅ In Login method - add after successful login:
    [HttpPost("login")]
    public async Task<IActionResult> Login([FromBody] LoginDto loginDto)
    {
        try
        {
            // ... existing login logic ...
            var token = await queryHandler.HandleAsync(query);

            // ✅ NEW: Publish login event
            var loginEvent = new UserEvent
            {
                EventType = "login",
                Metadata = new Dictionary<string, object>
                {
                    { "loginMethod", "email" },
                    { "email", loginDto.Email }
                }
            };
            
            HttpContext.EnrichEvent(loginEvent);
            _ = Task.Run(async () =>
            {
                try
                {
                    await _eventService.PublishUserEventAsync(loginEvent);
                }
                catch (Exception ex)
                {
                    _logger.LogWarning(ex, "Failed to publish login event for email: {Email}", loginDto.Email);
                }
            });

            return Ok(new { token });
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error during user login");
            return StatusCode(500, "An error occurred during login");
        }
    }
}
```

#### 2.5 Enhanced CommentController (Add Events Only)

```csharp
// Controllers/CommentController.cs (Add to existing methods)
public class CommentController : ControllerBase
{
    private readonly IEventService _eventService; // ✅ Add this injection

    // ✅ In CreateComment method - add after successful creation:
    [HttpPost]
    public async Task<ActionResult<CommentResponseDto>> CreateComment([FromBody] CreateCommentDto createCommentDto)
    {
        try
        {
            // ... existing comment creation logic ...
            var result = await commandHandler.HandleAsync(command);

            // ✅ NEW: Publish comment creation event
            var commentEvent = new PostEvent // Using PostEvent as it relates to posts
            {
                PostId = createCommentDto.PostId.ToString(),
                EventType = "comment",
                Content = createCommentDto.Content?.Substring(0, Math.Min(createCommentDto.Content.Length, 100)),
                Metadata = new Dictionary<string, object>
                {
                    { "commentId", result.Id },
                    { "contentLength", createCommentDto.Content?.Length ?? 0 }
                }
            };
            
            HttpContext.EnrichEvent(commentEvent);
            _ = Task.Run(async () =>
            {
                try
                {
                    await _eventService.PublishPostEventAsync(commentEvent);
                }
                catch (Exception ex)
                {
                    _logger.LogWarning(ex, "Failed to publish comment event for post: {PostId}", createCommentDto.PostId);
                }
            });

            return Ok(result);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error creating comment");
            return StatusCode(500, "An error occurred while creating the comment");
        }
    }
}
```

### Phase 4: Popular Search Analytics

#### 4.1 Popular Search Service

```csharp
// Application/Interfaces/IPopularSearchService.cs
public interface IPopularSearchService
{
    Task<List<PopularSearchDto>> GetPopularSearchesAsync(int limit = 10, TimeSpan? timeWindow = null);
    Task<List<PopularSearchDto>> GetTrendingSearchesAsync(int limit = 5);
}

// Application/DTOs/PopularSearchDto.cs
public class PopularSearchDto
{
    public string SearchTerm { get; set; } = string.Empty;
    public long Count { get; set; }
    public int Rank { get; set; }
    public DateTime LastSearched { get; set; }
    public string Category { get; set; } = "stable"; // "rising", "stable", "declining"
}

// Infrastructure/Services/PopularSearchService.cs
public class PopularSearchService : IPopularSearchService
{
    private readonly IElasticClient _elasticsearchClient;
    private readonly ICacheService _cacheService;
    private readonly ILogger<PopularSearchService> _logger;

    public async Task<List<PopularSearchDto>> GetPopularSearchesAsync(int limit = 10, TimeSpan? timeWindow = null)
    {
        var window = timeWindow ?? TimeSpan.FromHours(24);
        var cacheKey = $"popular_searches_{limit}_{window.TotalMinutes}";

        var cached = await _cacheService.GetAsync<List<PopularSearchDto>>(cacheKey);
        if (cached != null) return cached;

        try
        {
            var endTime = DateTime.UtcNow;
            var startTime = endTime.Subtract(window);

            var searchRequest = new SearchRequest<object>("jerrygram-events-*")
            {
                Query = new BoolQuery
                {
                    Must = new Query[]
                    {
                        new TermQuery { Field = "kafka_topic", Value = "search-events" },
                        new RangeQuery
                        {
                            Field = "@timestamp",
                            GreaterThanOrEqualTo = startTime,
                            LessThanOrEqualTo = endTime
                        }
                    }
                },
                Aggregations = new AggregationContainer
                {
                    ["popular_terms"] = new TermsAggregation("popular_terms")
                    {
                        Field = "searchTerm.keyword",
                        Size = limit,
                        Order = new List<TermsOrder> { TermsOrder.CountDescending }
                    }
                },
                Size = 0
            };

            var response = await _elasticsearchClient.SearchAsync<object>(searchRequest);
            var popularSearches = new List<PopularSearchDto>();

            if (response.IsValid && response.Aggregations.TryGetValue("popular_terms", out var termsAgg))
            {
                if (termsAgg is TermsAggregate<object> terms)
                {
                    int rank = 1;
                    foreach (var bucket in terms.Buckets)
                    {
                        popularSearches.Add(new PopularSearchDto
                        {
                            SearchTerm = bucket.Key.ToString() ?? "",
                            Count = bucket.DocCount ?? 0,
                            Rank = rank++,
                            LastSearched = endTime,
                            Category = "stable"
                        });
                    }
                }
            }

            await _cacheService.SetAsync(cacheKey, popularSearches, TimeSpan.FromMinutes(5));
            return popularSearches;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error retrieving popular searches");
            return new List<PopularSearchDto>();
        }
    }

    public async Task<List<PopularSearchDto>> GetTrendingSearchesAsync(int limit = 5)
    {
        // Compare last 6 hours vs previous 6 hours
        var current = await GetPopularSearchesAsync(limit * 2, TimeSpan.FromHours(6));
        var previous = await GetPopularSearchesAsync(limit * 2, TimeSpan.FromHours(12));
        
        var trending = current.Where(c => 
            !previous.Any(p => p.SearchTerm == c.SearchTerm) || 
            c.Count > (previous.FirstOrDefault(p => p.SearchTerm == c.SearchTerm)?.Count ?? 0))
            .Take(limit)
            .ToList();

        trending.ForEach(t => t.Category = "rising");
        return trending;
    }
}
```

#### 4.2 Popular Search Controller

```csharp
// Controllers/PopularSearchController.cs
[ApiController]
[Route("api/search/popular")]
public class PopularSearchController : ControllerBase
{
    private readonly IPopularSearchService _popularSearchService;

    [HttpGet]
    public async Task<ActionResult<List<PopularSearchDto>>> GetPopularSearches(
        [FromQuery] int limit = 10,
        [FromQuery] int hours = 24)
    {
        if (limit <= 0 || limit > 50) return BadRequest("Limit must be between 1 and 50");
        if (hours <= 0 || hours > 168) return BadRequest("Hours must be between 1 and 168");

        var timeWindow = TimeSpan.FromHours(hours);
        var results = await _popularSearchService.GetPopularSearchesAsync(limit, timeWindow);
        return Ok(results);
    }

    [HttpGet("trending")]
    public async Task<ActionResult<List<PopularSearchDto>>> GetTrendingSearches([FromQuery] int limit = 5)
    {
        if (limit <= 0 || limit > 20) return BadRequest("Limit must be between 1 and 20");
        
        var results = await _popularSearchService.GetTrendingSearchesAsync(limit);
        return Ok(results);
    }
}
```

#### 4.3 ServiceExtensions Registration Updates

```csharp
// WebApi/Extensions/ServiceExtensions.cs (Add to existing ConfigureServices method)
public static void ConfigureServices(this IServiceCollection services, IConfiguration config)
{
    // ... existing services registration ...

    // ✅ ADD: Popular Search Service (NEW)
    services.AddScoped<IPopularSearchService, PopularSearchService>();

    // ✅ Note: Event Service registration is handled in the Kafka configuration section above
    
    // ... rest of existing registrations ...
}
```

### Phase 5: Enhanced Logging & Correlation

#### 5.1 Request Correlation Middleware

```csharp
// WebApi/Middleware/RequestCorrelationMiddleware.cs
public class RequestCorrelationMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestCorrelationMiddleware> _logger;

    public RequestCorrelationMiddleware(RequestDelegate next, ILogger<RequestCorrelationMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var correlationId = context.Request.Headers["X-Correlation-ID"].FirstOrDefault() 
                           ?? Guid.NewGuid().ToString();
        
        var userId = context.GetUserId();
        var sessionId = context.GetSessionId();
        var ipAddress = context.GetIpAddress();
        var userAgent = context.GetUserAgent();

        using (LogContext.PushProperty("CorrelationId", correlationId))
        using (LogContext.PushProperty("UserId", userId))
        using (LogContext.PushProperty("SessionId", sessionId))
        using (LogContext.PushProperty("RequestMethod", context.Request.Method))
        using (LogContext.PushProperty("RequestPath", context.Request.Path))
        using (LogContext.PushProperty("UserAgent", userAgent))
        using (LogContext.PushProperty("RemoteIpAddress", ipAddress))
        {
            context.Response.Headers["X-Correlation-ID"] = correlationId;
            
            var stopwatch = Stopwatch.StartNew();
            
            try
            {
                await _next(context);
            }
            finally
            {
                stopwatch.Stop();
                
                _logger.LogInformation("Request completed - {Method} {Path} - Status: {StatusCode} - Duration: {Duration}ms",
                    context.Request.Method,
                    context.Request.Path,
                    context.Response.StatusCode,
                    stopwatch.ElapsedMilliseconds);
            }
        }
    }
}

// Register in Program.cs or ServiceExtensions.cs
app.UseMiddleware<RequestCorrelationMiddleware>();
```

#### 5.2 Serilog Configuration

```csharp
// Program.cs (Enhanced Logging)
using Serilog;
using Serilog.Events;
using Serilog.Formatting.Json;

Log.Logger = new LoggerConfiguration()
    .MinimumLevel.Information()
    .MinimumLevel.Override("Microsoft", LogEventLevel.Warning)
    .Enrich.FromLogContext()
    .Enrich.WithProperty("Application", "Jerrygram.DotNet.Backend")
    .Enrich.WithProperty("Environment", builder.Environment.EnvironmentName)
    .WriteTo.Console(new JsonFormatter())
    .WriteTo.File(
        new JsonFormatter(),
        "/var/log/apps/dotnet-backend/application-.log",
        rollingInterval: RollingInterval.Day,
        retainedFileCountLimit: 30,
        fileSizeLimitBytes: 100_000_000)
    .CreateLogger();

builder.Host.UseSerilog();
```

#### 2.7 appsettings.json Updates

```json
// appsettings.json (Add Kafka and Serilog configuration)
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=15432;Database=jerrygram;Username=postgres;Password=test",
    "Redis": "localhost:6379"
  },
  "JwtSettings": {
    "Issuer": "Jerrygram",
    "Audience": "Jerrygram-users", 
    "SecretKey": "ThisIsAReallyLongSecretKey!1234567890",
    "ExpiresInMinutes": 180
  },
  "Elasticsearch": {
    "Url": "http://localhost:9200",
    "TimeoutSeconds": 30
  },
  "Recommendation": {
    "BaseUrl": "http://localhost:3001",
    "TimeoutSeconds": 3
  },
  "Kafka": {
    "BootstrapServers": "localhost:9092",
    "SchemaRegistryUrl": "http://localhost:8083", 
    "EnableIdempotence": true,
    "SecurityProtocol": "PLAINTEXT",
    "MessageTimeoutMs": 30000,
    "RequestTimeoutMs": 30000,
    "ClientId": "jerrygram-dotnet-backend",
    "EnableEventPublishing": true
  },
  "Cache": {
    "UseRedis": true,
    "DefaultExpirationMinutes": 30,
    "SlidingExpirationMinutes": 5,
    "EnableCaching": true
  },
  "AllowedOrigins": [
    "http://localhost:3000",
    "https://localhost:3000"
  ],
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore.Database.Command": "Warning"
    }
  },
  "AllowedHosts": "*"
}
```

#### 2.8 appsettings.Docker.json

```json
// appsettings.Docker.json (Container-specific configuration)
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=jg-postgres;Port=5432;Database=jerrygram;Username=postgres;Password=test",
    "Redis": "jg-redis:6379"
  },
  "Elasticsearch": {
    "Url": "http://es8:9200",
    "TimeoutSeconds": 30
  },
  "Recommendation": {
    "BaseUrl": "http://jg-recommend:3001",
    "TimeoutSeconds": 3
  },
  "Kafka": {
    "BootstrapServers": "jg-kafka:29092",
    "SchemaRegistryUrl": "http://jg-kafka-connect:8083",
    "EnableIdempotence": true,
    "SecurityProtocol": "PLAINTEXT", 
    "MessageTimeoutMs": 30000,
    "RequestTimeoutMs": 30000,
    "ClientId": "jerrygram-dotnet-backend",
    "EnableEventPublishing": true
  }
}
```

#### 5.3 Elasticsearch Index Lifecycle Management (ILM)

```bash
# elasticsearch-ilm-setup.sh
#!/bin/bash

echo "Setting up Elasticsearch ILM policies..."

# 1. Create ILM policy for application logs
curl -X PUT "localhost:9200/_ilm/policy/jerrygram-logs-policy" \
-H "Content-Type: application/json" \
-d '{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "rollover": {
            "max_size": "1GB",
            "max_age": "1d",
            "max_docs": 1000000
          },
          "set_priority": {
            "priority": 100
          }
        }
      },
      "warm": {
        "min_age": "7d",
        "actions": {
          "set_priority": {
            "priority": 50
          },
          "allocate": {
            "number_of_replicas": 0
          }
        }
      },
      "cold": {
        "min_age": "30d",
        "actions": {
          "set_priority": {
            "priority": 0
          },
          "allocate": {
            "number_of_replicas": 0
          }
        }
      },
      "delete": {
        "min_age": "90d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}'

# 2. Create ILM policy for event analytics (shorter retention)
curl -X PUT "localhost:9200/_ilm/policy/jerrygram-events-policy" \
-H "Content-Type: application/json" \
-d '{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "rollover": {
            "max_size": "500MB",
            "max_age": "1d",
            "max_docs": 500000
          },
          "set_priority": {
            "priority": 100
          }
        }
      },
      "warm": {
        "min_age": "3d",
        "actions": {
          "set_priority": {
            "priority": 50
          },
          "allocate": {
            "number_of_replicas": 0
          },
          "forcemerge": {
            "max_num_segments": 1
          }
        }
      },
      "delete": {
        "min_age": "30d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}'

# 3. Create index templates with ILM policies
curl -X PUT "localhost:9200/_index_template/jerrygram-logs-template" \
-H "Content-Type: application/json" \
-d '{
  "index_patterns": ["jerrygram-dotnet-backend-*"],
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 1,
      "index.lifecycle.name": "jerrygram-logs-policy",
      "index.lifecycle.rollover_alias": "jerrygram-logs",
      "refresh_interval": "30s"
    },
    "mappings": {
      "properties": {
        "@timestamp": {
          "type": "date"
        },
        "level": {
          "type": "keyword"
        },
        "message": {
          "type": "text",
          "analyzer": "standard"
        },
        "correlationId": {
          "type": "keyword"
        },
        "userId": {
          "type": "keyword"
        },
        "requestMethod": {
          "type": "keyword"
        },
        "requestPath": {
          "type": "keyword"
        },
        "responseStatusCode": {
          "type": "integer"
        },
        "duration": {
          "type": "long"
        },
        "service": {
          "type": "keyword"
        },
        "environment": {
          "type": "keyword"
        }
      }
    }
  }
}'

curl -X PUT "localhost:9200/_index_template/jerrygram-events-template" \
-H "Content-Type: application/json" \
-d '{
  "index_patterns": ["jerrygram-events-*"],
  "template": {
    "settings": {
      "number_of_shards": 2,
      "number_of_replicas": 0,
      "index.lifecycle.name": "jerrygram-events-policy",
      "index.lifecycle.rollover_alias": "jerrygram-events",
      "refresh_interval": "5s"
    },
    "mappings": {
      "properties": {
        "@timestamp": {
          "type": "date"
        },
        "kafka_topic": {
          "type": "keyword"
        },
        "eventId": {
          "type": "keyword"
        },
        "userId": {
          "type": "keyword"
        },
        "sessionId": {
          "type": "keyword"
        },
        "correlationId": {
          "type": "keyword"
        },
        "searchTerm": {
          "type": "text",
          "fields": {
            "keyword": {
              "type": "keyword"
            }
          }
        },
        "searchType": {
          "type": "keyword"
        },
        "resultCount": {
          "type": "integer"
        },
        "searchDurationMs": {
          "type": "long"
        },
        "postId": {
          "type": "keyword"
        },
        "eventType": {
          "type": "keyword"
        },
        "targetUserId": {
          "type": "keyword"
        },
        "ipAddress": {
          "type": "ip"
        },
        "userAgent": {
          "type": "text",
          "fields": {
            "keyword": {
              "type": "keyword"
            }
          }
        }
      }
    }
  }
}'

# 4. Create initial indices with write aliases
curl -X PUT "localhost:9200/jerrygram-logs-000001" \
-H "Content-Type: application/json" \
-d '{
  "aliases": {
    "jerrygram-logs": {
      "is_write_index": true
    }
  }
}'

curl -X PUT "localhost:9200/jerrygram-events-000001" \
-H "Content-Type: application/json" \
-d '{
  "aliases": {
    "jerrygram-events": {
      "is_write_index": true
    }
  }
}'

echo "Elasticsearch ILM setup completed!"
echo "Logs retention: 90 days with tiering"
echo "Events retention: 30 days with fast search"
```

#### 5.4 Updated Logstash Configuration with ILM

```ruby
# logstash/config/logstash.conf (Updated with ILM support)
input {
  # Kafka input for events
  kafka {
    bootstrap_servers => "kafka:29092"
    topics => ["search-events", "user-events", "post-events"]
    group_id => "logstash-events"
    consumer_threads => 3
    codec => "json"
  }
  
  # File input for application logs
  file {
    path => "/var/log/apps/dotnet-backend/*.log"
    start_position => "beginning"
    tags => ["dotnet-backend"]
    codec => "json"
  }
}

filter {
  # Add common fields
  mutate {
    add_field => { "environment" => "${ENVIRONMENT:development}" }
    add_field => { "platform" => "jerrygram" }
  }
  
  # Process events from Kafka
  if [@metadata][kafka] {
    mutate {
      add_field => { "event_source" => "kafka" }
      add_field => { "kafka_topic" => "%{[@metadata][kafka][topic]}" }
    }
    
    # Set service field based on topic
    if [@metadata][kafka][topic] == "search-events" {
      mutate { add_field => { "service" => "dotnet-backend" } }
    } else if [@metadata][kafka][topic] == "user-events" {
      mutate { add_field => { "service" => "dotnet-backend" } }
    } else if [@metadata][kafka][topic] == "post-events" {
      mutate { add_field => { "service" => "dotnet-backend" } }
    }
  }
  
  # Process file logs
  if "dotnet-backend" in [tags] {
    mutate {
      add_field => { "service" => "dotnet-backend" }
      add_field => { "log_source" => "file" }
    }
  }
  
  # Ensure @timestamp exists
  if ![timestamp] {
    mutate {
      add_field => { "@timestamp" => "%{timestamp}" }
    }
  }
  
  # Parse timestamp if needed
  date {
    match => [ "timestamp", "ISO8601" ]
    target => "@timestamp"
  }
}

output {
  # Route to different indices based on source
  if [event_source] == "kafka" {
    elasticsearch {
      hosts => ["elasticsearch:9200"]
      index => "jerrygram-events"
      template_name => "jerrygram-events-template"
      manage_template => false
    }
  } else {
    elasticsearch {
      hosts => ["elasticsearch:9200"]
      index => "jerrygram-logs"
      template_name => "jerrygram-logs-template"
      manage_template => false
    }
  }
  
  # Debug output (remove in production)
  stdout { 
    codec => rubydebug {
      metadata => true
    }
  }
}
```

### Phase 6: Deployment

#### 6.1 Quick Start Commands

```bash
# 1. Create required directories
mkdir -p logstash/config
mkdir -p logs/dotnet-backend

# 2. Start existing services
docker-compose up -d

# 3. Start Kafka and ELK stack
docker-compose -f docker-compose.kafka-elk.yml up -d

# 4. Wait for services to be ready (2-3 minutes)
echo "Waiting for Elasticsearch and Kafka to be ready..."
sleep 120

# 5. Create Kafka topics
docker exec jg-kafka kafka-topics --create --topic search-events --bootstrap-server localhost:9092 --partitions 3 --replication-factor 1
docker exec jg-kafka kafka-topics --create --topic user-events --bootstrap-server localhost:9092 --partitions 3 --replication-factor 1
docker exec jg-kafka kafka-topics --create --topic post-events --bootstrap-server localhost:9092 --partitions 3 --replication-factor 1

# 6. Setup Elasticsearch ILM policies
chmod +x elasticsearch-ilm-setup.sh
./elasticsearch-ilm-setup.sh

# 7. Verify setup
echo "Verifying setup..."
curl http://localhost:9200/_cluster/health?pretty
curl http://localhost:9200/_ilm/policy/jerrygram-logs-policy?pretty
curl http://localhost:9200/_ilm/policy/jerrygram-events-policy?pretty

# 8. Access UIs
echo "Setup completed! Access the following:"
echo "Kibana: http://localhost:5601"
echo "Elasticsearch: http://localhost:9200"
echo "Kafka UI: http://localhost:8081"
```

#### 5.2 Data Retention Summary

| Data Type | Retention Policy | Storage Optimization |
|-----------|------------------|---------------------|
| **Application Logs** | 90 days | Hot (7d) → Warm (30d) → Cold (90d) → Delete |
| **Event Analytics** | 30 days | Hot (3d) → Warm + Compress → Delete |
| **Index Rollover** | Daily or 1GB/500MB | Automatic with aliases |
| **Replicas** | 1 → 0 (warm phase) | Storage cost reduction |

#### 5.3 Monitoring Commands

```bash
# Check ILM status
curl "localhost:9200/_ilm/status?pretty"

# View index information
curl "localhost:9200/_cat/indices/jerrygram-*?v&s=index"

# Check ILM explain for specific index
curl "localhost:9200/jerrygram-logs-000001/_ilm/explain?pretty"

# Monitor disk usage
curl "localhost:9200/_cat/allocation?v"

# View alias mappings
curl "localhost:9200/_cat/aliases/jerrygram-*?v"
```

## Benefits

### 1. **Production-Ready Observability**
- **Complete request tracing** with CorrelationId across all services
- **Comprehensive event tracking** for all user interactions
- **Advanced log correlation** for debugging and monitoring
- **Request-response timing** with performance insights

### 2. **Intelligent Data Management**
- **Automated data lifecycle** with Elasticsearch ILM
- **Storage cost optimization** through data tiering (Hot → Warm → Cold)
- **Performance optimization** with automatic index rollover
- **Retention policies**: Logs (90d), Events (30d) with automatic cleanup

### 3. **Rich Analytics Capabilities**
- **Real-time search trends** with detailed popularity metrics
- **User behavior analytics** through comprehensive event correlation
- **Performance monitoring** with request duration and error tracking
- **Business intelligence** for feature development and optimization

### 4. **Minimal System Impact**
- **No breaking changes** to existing APIs or functionality
- **Optional event publishing** - application works without Kafka
- **Backward compatible** with current frontend implementations
- **Fire-and-forget events** don't block main application flow

### 5. **Scalable Architecture**
- **Event-driven foundation** ready for future microservices
- **Horizontal scaling** with Kafka partitioning and consumer groups
- **Load balancing** through multiple Logstash instances
- **Resource optimization** with separate indices for logs vs events

### 6. **Operational Excellence**
- **Infrastructure as Code** with Docker Compose
- **Automated setup scripts** for ILM policies and index templates
- **Health monitoring** with built-in Elasticsearch cluster health
- **Debugging tools** with correlation ID tracking across services

## Success Metrics

### Performance Targets
- **Event Publishing Latency**: < 50ms (99th percentile)
- **Popular Search API Response**: < 200ms (95th percentile)
- **System Stability**: 99.9% uptime with no impact on existing functionality
- **Analytics Coverage**: 95%+ of user events captured and processed

### Storage Efficiency
- **Index Rollover**: Daily or when reaching size limits (1GB logs, 500MB events)
- **Data Compression**: 60%+ storage reduction in warm phase
- **Query Performance**: < 100ms for analytics queries on 30-day data

### Monitoring KPIs
- **Kafka Lag**: < 1000 messages per consumer group
- **Elasticsearch Health**: Green cluster status 99%+ of time
- **Logstash Throughput**: > 1000 events/second processing capacity
- **Error Rate**: < 1% for event processing pipeline

This comprehensive strategy provides immediate analytics value while establishing a production-ready observability foundation with minimal changes to the existing .NET backend architecture.