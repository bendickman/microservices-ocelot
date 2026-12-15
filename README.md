# Microservices with an Ocelot API Gateway

Three small ASP.NET Core services behind a single [Ocelot](https://github.com/ThreeMammals/Ocelot) gateway. Clients talk to one address; the gateway handles routing, JWT authentication, per-route rate limiting and a combined Swagger UI, so the services behind it stay simple.

![.NET 10](https://img.shields.io/badge/.NET-10-512BD4) ![Ocelot 25](https://img.shields.io/badge/Ocelot-25-blue)

## Architecture

```mermaid
flowchart LR
    Client -->|HTTPS :7155| GW[ApiGateway<br/>Ocelot]
    GW -->|POST /api/auth| Auth[Authentication.Api<br/>:7123]
    GW -->|GET /api/customer<br/>JWT required| Cust[Customer.Api<br/>:7196]
    GW -->|GET /api/product<br/>5 requests / 10s| Prod[Product.Api<br/>:7258]
    Lib[[JwtAuthenticationManager<br/>shared library]] -.-> Auth
    Lib -.-> GW
    Lib -.-> Cust
```

| Project | Responsibility |
|---|---|
| `ApiGateway` | Ocelot gateway. Loads one route file per service from `Routes/`, validates JWTs, applies rate limiting and serves a single Swagger UI over every downstream API (via MMLib.SwaggerForOcelot). |
| `Authentication.Api` | Issues signed JWTs for known users. |
| `Customer.Api` | Returns customer data. Protected: the gateway rejects requests without a valid token. |
| `Product.Api` | Returns product data. Public, but rate limited at the gateway. |
| `JwtAuthenticationManager` | Shared class library: token generation and the `AddCustomJwtAuthentication()` extension used by the gateway and services, so signing and validation stay in one place. |

### Design decisions

- **Cross-cutting concerns live at the edge.** Authentication and rate limiting are configured per route in the gateway rather than reimplemented in each service.
- **One route file per service.** `Routes/ocelot.<service>.api.json` keeps each service's routing next to its Swagger key. Ocelot merges them into `ocelot.json` at startup (that generated file is git-ignored).
- **Aggregated API docs.** The gateway's Swagger UI pulls each service's OpenAPI document and rewrites the paths to the gateway's upstream routes, so consumers see the API they actually call.

## Tech stack

- .NET 10 / ASP.NET Core Web API
- Ocelot 25 (routing, authentication, rate limiting) with Ocelot.QualityOfService.Polly
- JWT bearer authentication (System.IdentityModel.Tokens.Jwt)
- Swashbuckle 11 and MMLib.SwaggerForOcelot

## Running locally

Prerequisites: the [.NET 10 SDK](https://dotnet.microsoft.com/download) and a trusted HTTPS development certificate:

```bash
dotnet dev-certs https --trust
```

Start the three services and the gateway, each in its own terminal:

```bash
dotnet run --project src/Authentication.Api --launch-profile https
dotnet run --project src/Customer.Api --launch-profile https
dotnet run --project src/Product.Api --launch-profile https
dotnet run --project src/ApiGateway --launch-profile https
```

In Visual Studio or Rider, set the solution to start all four projects together.

Open the combined Swagger UI at https://localhost:7155/swagger.

## Trying it out

Get a token through the gateway (demo users are defined in `JwtTokenService`: `admin` / `password123` and `user` / `password456`):

```bash
curl -k -X POST https://localhost:7155/api/auth \
  -H "Content-Type: application/json" \
  -d '{"userName":"admin","password":"password123"}'
```

Call the protected customer API with and without it:

```bash
curl -k https://localhost:7155/api/customer                                        # 401
curl -k https://localhost:7155/api/customer -H "Authorization: Bearer <token>"    # 200
```

The product route allows 5 requests per client every 10 seconds. Ocelot identifies the client from the `Oc-Client` header and answers `429 Too Many Requests` once the limit is reached:

```bash
for i in $(seq 1 7); do curl -k -s -o /dev/null -w "%{http_code} " https://localhost:7155/api/product -H "Oc-Client: demo"; done
# 200 200 200 200 200 429 429
```

### Endpoints

| Via gateway (https://localhost:7155) | Downstream service | Notes |
|---|---|---|
| `POST /api/auth` | Authentication.Api | Returns a JWT |
| `GET /api/customer` | Customer.Api | Requires `Authorization: Bearer <token>` |
| `GET /api/product` | Product.Api | Rate limited; send an `Oc-Client` header |

## What I'd do next

This is a focused demo of gateway patterns, so some production concerns are deliberately out of scope:

- Move the JWT signing key and demo users out of code into configuration and a secret store (Azure Key Vault, for example), and validate issuer and audience.
- Replace the static `localhost` downstream addresses with service discovery and add Docker Compose for one-command start-up.
- Add health checks, OpenTelemetry tracing across the gateway hop and integration tests for the routing rules.
