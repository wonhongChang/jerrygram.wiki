## Overview
Jerrygram implements a multi-layered caching strategy to optimize performance across both the ASP.NET Core backend and Node.js AI recommendation service. The caching system reduces database load, improves response times, and enhances user experience through intelligent data management.

## Architecture Overview

### Caching Layers
```
┌──────────────────────────────────────────────────────────────────┐
│                    Application Layer                             │
├──────────────────────────────────────────────────────────────────┤
│  ASP.NET Core Backend         │  Node.js Recommendation Service  │
│  ┌─────────────────────────┐  │  ┌────────────────────────────┐  │
│  │    IMemoryCache         │  │  │     In-Memory Cache        │  │
│  │   - Posts               │  │  │   - OpenAI Embeddings      │  │
│  │   - User Profiles       │  │  │   - Similarity Results     │  │
│  │   - Search Results      │  │  │   - Auto-cleanup           │  │
│  └─────────────────────────┘  │  └────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
                                │
                      ┌─────────▼─────────┐
                      │   PostgreSQL      │
                      │   (Persistent)    │
                      └───────────────────┘
```

## ASP.NET Core Backend Caching

### 1. Cache Service Implementation

#### Interface Definition (`ICacheService.cs`)
```csharp
public interface ICacheService
{
    Task<T?> GetAsync<T>(string key) where T : class;
    Task SetAsync<T>(string key, T value, TimeSpan? expiry = null) where T : class;
    Task RemoveAsync(string key);
    void RemoveByPattern(string pattern);
}
```

#### Key Features
- **Generic Type Support**: Handles any reference type with automatic serialization
- **Flexible Expiration**: Custom expiry times with sensible defaults
- **Pattern-based Removal**: Bulk cache invalidation using reflection
- **Error Handling**: Graceful fallback on cache failures

### 2. Cache Configuration

#### Default Settings
- **Absolute Expiration**: 30 minutes (default)
- **Sliding Expiration**: 5 minutes (extends on access)
- **Priority**: Normal priority for memory management
- **JSON Serialization**: Automatic handling of complex objects

#### Cache Entry Options
```csharp
var options = new MemoryCacheEntryOptions
{
    AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(30),
    SlidingExpiration = TimeSpan.FromMinutes(5),
    Priority = CacheItemPriority.Normal
};
```

### 3. Cache Keys Strategy

#### Predefined Cache Keys (`CacheKeys` class)
```csharp
public static class CacheKeys
{
    public const string UserFeed = "user_feed_{0}_page_{1}";
    public const string PublicPosts = "public_posts_page_{0}";
    public const string PostLikes = "post_likes_{0}_page_{1}";
    public const string UserProfile = "user_profile_{0}";
    public const string PostDetails = "post_details_{0}";
    public const string ExplorePosts = "explore_posts_{0}";
    public const string SearchResults = "search_{0}_page_{1}";
}
```

#### Key Naming Conventions
- **Descriptive Prefixes**: Clear indication of cached content type
- **Parameter Inclusion**: User ID, page numbers, and relevant identifiers
- **Consistent Format**: Underscore-separated, lowercase naming

### 4. Cache Usage Patterns

#### Query Handlers (Read Operations)
```csharp
// Example: GetPublicPostsQueryHandler
public async Task<PagedResult<PostListItemDto>> HandleAsync(GetPublicPostsQuery query)
{
    var cacheKey = $"public_posts_page_{query.Page}_{query.PageSize}_{query.CurrentUserId}";
    
    // 1. Try cache first
    var cached = await _cacheService.GetAsync<PagedResult<PostListItemDto>>(cacheKey);
    if (cached != null) return cached;
    
    // 2. Fetch from database
    var result = await _postRepository.GetPublicPostsAsync(query.CurrentUserId, query.Page, query.PageSize);
    
    // 3. Cache result with 15-minute expiry
    await _cacheService.SetAsync(cacheKey, result, TimeSpan.FromMinutes(15));
    
    return result;
}
```

#### Command Handlers (Write Operations)
```csharp
// Example: CreatePostCommandHandler
public async Task<PostListItemDto> HandleAsync(CreatePostCommand command)
{
    // ... post creation logic ...
    
    // Invalidate related caches
    _cacheService.RemoveByPattern("public_posts");
    _cacheService.RemoveByPattern($"user_feed_{command.UserId}");
    
    return postDto;
}
```

### 5. Cache Invalidation Strategy

#### Patterns Used
- **Write-Through**: Cache updates immediately after database writes
- **Cache-Aside**: Application manages cache population and invalidation
- **Pattern-Based Invalidation**: Bulk removal using string patterns

#### Invalidation Triggers
- **Post Creation**: Clears public posts and user feed caches
- **Like/Unlike**: Removes post-specific and user feed caches
- **Profile Updates**: Invalidates user profile caches
- **Follow/Unfollow**: Clears social graph related caches

## Node.js AI Recommendation Service Caching

### 1. Embedding Cache Implementation

#### Cache Class (`embeddingCache.js`)
```javascript
class EmbeddingCache {
  constructor() {
    this.cache = new Map();
    this.enabled = APP_CONFIG.enableCache;
    this.expiry = APP_CONFIG.cacheExpiry * 1000; // Convert to milliseconds
  }
}
```

#### Key Features
- **In-Memory Storage**: JavaScript Map for fast access
- **Automatic Expiration**: Time-based cache invalidation
- **Self-Cleaning**: Periodic cleanup of expired entries
- **Environment-Based**: Enable/disable based on NODE_ENV

### 2. Configuration

#### Environment Variables
```bash
ENABLE_CACHE=true                    # Enable caching in production
CACHE_EXPIRY=3600                   # Cache expiry in seconds (1 hour)
NODE_ENV=production                 # Auto-enables caching
```

#### Default Settings
- **Production**: Caching enabled by default
- **Development**: Configurable via environment variable
- **Expiry**: 1 hour default, minimum 1 minute
- **Cleanup Interval**: 5 minutes for expired entry removal

### 3. Usage in Embedding Service

#### Cache-First Pattern
```javascript
export async function getEmbedding(text) {
  // 1. Check cache first
  const cached = embeddingCache.get(text);
  if (cached) return cached;
  
  // 2. Call OpenAI API
  const response = await openai.embeddings.create({
    model: "text-embedding-ada-002",
    input: text
  });
  
  const embedding = response.data[0].embedding;
  
  // 3. Cache the result
  embeddingCache.set(text, embedding);
  
  return embedding;
}
```

#### Benefits
- **Cost Reduction**: Avoids duplicate OpenAI API calls
- **Performance**: Sub-millisecond cache hits vs. API latency
- **Rate Limit Management**: Reduces API usage against limits

## Performance Metrics and Monitoring

### 1. Cache Hit Rates

#### ASP.NET Core Monitoring
```csharp
_logger.LogDebug("Cache hit for key: {Key}", key);
_logger.LogDebug("Cache miss for key: {Key}", key);
```

#### Node.js Monitoring
```javascript
logger.info('Cache hit for embedding');
logger.info('Embedding cached');
```

### 2. Expected Performance Improvements

#### Database Load Reduction
- **Public Posts**: 70-80% cache hit rate
- **User Profiles**: 85-90% cache hit rate
- **Search Results**: 60-70% cache hit rate

#### Response Times
- **Cache Hit**: 1-5ms average response
- **Database Query**: 50-200ms average response
- **OpenAI Embedding**: 500-2000ms average response

### 3. Memory Usage Considerations

#### ASP.NET Core
- **Automatic Management**: IMemoryCache handles memory pressure
- **Priority-Based Eviction**: Normal priority allows system management
- **Sliding Expiration**: Keeps frequently accessed items longer

#### Node.js
- **Manual Management**: Map-based storage with cleanup routines
- **Size Monitoring**: Track cache size for memory usage
- **Periodic Cleanup**: Remove expired entries every 5 minutes

## Cache Invalidation Strategies

### 1. Time-Based Expiration

#### Use Cases
- **Static Content**: User profiles, post details
- **Semi-Static Content**: Public post lists, explore feeds
- **Dynamic Content**: Real-time notifications, live updates

#### Expiration Times
- **High-Frequency Data**: 5-15 minutes
- **Medium-Frequency Data**: 30-60 minutes  
- **Low-Frequency Data**: 2-24 hours
- **AI Embeddings**: 1 hour (cost optimization)

### 2. Event-Driven Invalidation

#### Cache Events
```csharp
// Post creation invalidates related feeds
_cacheService.RemoveByPattern("public_posts");
_cacheService.RemoveByPattern($"user_feed_{userId}");

// Profile update invalidates user caches
_cacheService.RemoveByPattern($"user_profile_{userId}");

// Like/unlike invalidates post and feed caches
await _cacheService.RemoveAsync($"post_details_{postId}");
_cacheService.RemoveByPattern($"user_feed_{userId}");
```

## Best Practices and Guidelines

### 1. Cache Key Design
- **Consistent Naming**: Use standardized prefixes and separators
- **Include Context**: User ID, pagination, filters in keys
- **Avoid Collisions**: Ensure uniqueness across different contexts
- **Length Considerations**: Keep keys reasonably short but descriptive

### 2. Data Selection for Caching
- **High-Read Operations**: Public feeds, user profiles, search results
- **Expensive Computations**: AI embeddings, similarity calculations
- **Frequently Accessed**: Popular posts, trending content
- **Avoid Caching**: Real-time data, user-specific sensitive information

### 3. Error Handling
- **Graceful Degradation**: Continue operation if cache fails
- **Logging**: Track cache performance and errors
- **Fallback Strategy**: Always have database as backup
- **Circuit Breaker**: Disable cache temporarily if consistently failing

### 4. Testing Strategies
- **Cache Warming**: Pre-populate cache with expected data
- **Invalidation Testing**: Verify cache clears correctly on updates
- **Performance Testing**: Measure cache hit rates and response times
- **Memory Testing**: Monitor memory usage under load

## Future Enhancements

### 1. Distributed Caching
- **Redis Integration**: Replace IMemoryCache with Redis for scalability
- **Cross-Service Caching**: Share cache between multiple service instances
- **Persistence**: Survive application restarts with Redis persistence

### 2. Advanced Features
- **Cache Warming**: Proactive cache population
- **Intelligent Prefetching**: ML-based cache prediction
- **A/B Testing**: Cache strategy experimentation
- **Real-time Invalidation**: WebSocket-based cache updates

### 3. Monitoring Improvements
- **Cache Analytics**: Detailed hit/miss ratios and patterns
- **Performance Dashboards**: Real-time cache performance metrics
- **Alerting**: Notifications for cache performance degradation
- **Cost Analysis**: Track caching ROI and OpenAI API savings

## Conclusion

Jerrygram's caching strategy provides significant performance improvements through:

1. **Multi-layered Approach**: Both application-level and service-specific caching
2. **Intelligent Invalidation**: Event-driven and time-based cache management
3. **Cost Optimization**: Reduced external API calls and database queries
4. **Scalable Design**: Ready for distributed caching migration

The current implementation balances simplicity with effectiveness, providing a solid foundation for future enhancements as the application scales.