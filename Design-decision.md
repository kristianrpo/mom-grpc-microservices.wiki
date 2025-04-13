To ensure a scalable and resilient distributed system, we made key technology choices:

## 1. FastAPI for API Gateway:

- **High Performance:** Built on ASGI (Asynchronous Server Gateway Interface), enabling efficient handling of concurrent requests.
- **REST to gRPC Translation:** Simplifies exposing gRPC microservices to REST clients with automatic OpenAPI documentation.
- **Async Support:** Seamlessly integrates with our async gRPC calls, improving throughput.
- **Easy Prototyping:** Rapid development with Python, reducing boilerplate code while maintaining robustness.

