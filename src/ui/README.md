# nithin-multidb-ui

**Language:** Java (Spring Boot + React frontend)
**Port:** 8080
**Image:** `nithingowdahm87/nithin-multidb:ui-v1.0`

## Service Communication
Communicates with all downstream services over internal Kubernetes cluster DNS:

| Downstream Service | Internal DNS                       |
|--------------------|------------------------------------|
| Catalog            | http://nithin-multidb-catalog      |
| Cart               | http://nithin-multidb-cart         |
| Checkout           | http://nithin-multidb-checkout     |
