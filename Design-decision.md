To ensure a scalable and resilient distributed system, we made key technology choices:

## 1. FastAPI for API Gateway:

- **High Performance:** Built on ASGI (Asynchronous Server Gateway Interface), enabling efficient handling of concurrent requests.
- **REST to gRPC Translation:** Simplifies exposing gRPC microservices to REST clients with automatic OpenAPI documentation.
- **Async Support:** Seamlessly integrates with our async gRPC calls, improving throughput.
- **Easy Prototyping:** Rapid development with Python, reducing boilerplate code while maintaining robustness.

## 2. Redis as Storage:

Our system uses Redis as the backbone for storing pending tasks and responses in our Message-Oriented Middleware (MOM) service. We chose Redis to power our MOM service’s task queue because it delivers:

- **Speed:** Redis keeps data in RAM, allowing microsecond read/write speeds—critical for minimizing latency in task queuing and retrieval.
- **Optimized for Queue Operations:**
  - RPUSH/LPOP (for FIFO task processing)
  - SETEX (auto-expiring responses)
  - Atomic operations ensure no race conditions.
- **No Complex Broker Setup:** Unlike RabbitMQ/Kafka, Redis requires minimal configuration—just a running instance.
- **TTL-Based Cleanup:** Automatic key expiration (SETEX) prevents memory leaks from orphaned tasks.
- **Horizontal Scaling:** Redis Cluster distributes data across nodes, handling high throughput.