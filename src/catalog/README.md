# nithin-multidb-catalog

**Language:** Go
**Port:** 8080
**Image:** `nithingowdahm87/nithin-multidb:catalog-v1.0`

## Caching
Uses Redis for in-memory product listing cache.
Toggle via `catalog.redis.enabled: true/false` in values.yaml.
TTL is configurable via `catalog.redis.ttl` (default 300s).
