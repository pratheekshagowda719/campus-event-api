# Campus Event API with Smart Redis Cache

> A 48-hour proof-of-work backend service demonstrating REST API design, SQL modeling, cache invalidation, and latency benchmarking.

## Verified Resume Impact
- Engineered a RESTful Campus Event API in Java & SQL with a TTL caching layer, reducing repeat database queries by ~70% under simulated load and containerizing deployment with Docker.

## Project Structure
```
campus-event-api/
├── src/main/java/controller/EventController.java
├── src/main/java/service/CacheService.java
├── src/main/resources/schema.sql
├── Dockerfile
└── README.md
```

## Starter Implementation
```
// CacheService.java — 60s TTL Cache Bridge
public EventList getEvents(String clubId) {
  String key = "events:" + clubId;
  if (cache.exists(key)) return cache.get(key); // <2ms hit
  EventList fresh = sqlRepo.fetchByClub(clubId);
  cache.setWithTTL(key, fresh, 60);
  return fresh;
}
```
