# Architecture

## System Architecture

The GraphQL MCP server follows a modular architecture inspired by the gojq-mcp reference implementation:

### Core Components

1. **Server Layer** (`server/`)
   - MCP server setup and configuration
   - Transport management (stdio, HTTP, SSE)
   - Tool and resource registration

2. **GraphQL Layer** (`graphql/`)
   - Schema introspection client
   - Query execution client
   - Type validation and conversion

3. **Configuration Layer** (`config/`)
   - YAML-based configuration loading
   - Environment variable overrides
   - Validation and defaults

4. **Authentication Layer** (`auth/`)
   - Bearer token authentication
   - HTTP/SSE transport security
   - Authorization middleware

### Source Code Paths

```
├── main.go                 # Application entry point
├── server/
│   ├── server.go          # MCP server setup and tools
│   └── server_test.go     # Server unit tests
├── graphql/
│   ├── client.go          # GraphQL HTTP client
│   ├── schema.go          # Schema introspection
│   └── types.go           # GraphQL type definitions
├── config/
│   ├── config.go          # Configuration loading
│   └── config_test.go     # Configuration tests
├── auth/
│   ├── auth.go            # Authentication utilities
│   └── auth_test.go       # Authentication tests
└── cmd/
    └── cli.go             # CLI mode implementation
```

## Key Technical Decisions

### MCP Server Framework
- **Choice**: mcp-go library
- **Rationale**: Official Go implementation of MCP specification, active maintenance, comprehensive feature set
- **Alternatives Considered**: Custom MCP implementation (too complex), other MCP libraries (less mature)

### GraphQL Client
- **Choice**: go-graphql-client
- **Rationale**: Type-safe GraphQL client, good performance, active community
- **Alternatives Considered**: graphql-go (more basic), raw HTTP client (less type safety)

### Configuration Format
- **Choice**: YAML with CLI overrides
- **Rationale**: Human-readable, supports complex structures, consistent with gojq-mcp
- **Alternatives Considered**: JSON (less readable), TOML (similar but YAML more common)

### Transport Support
- **Primary**: HTTP with streaming (for push notifications)
- **Secondary**: stdio (for local development), SSE (legacy compatibility)
- **Rationale**: HTTP streaming enables real-time schema updates and notifications

## Component Relationships

```
[MCP Client] <---HTTP/SSE/stdio---> [MCP Server]
                                      |
                                      ├── [GraphQL Client] <---HTTP---> [GraphQL API]
                                      ├── [Schema Cache]
                                      ├── [Configuration]
                                      └── [Authentication]
```

## Critical Implementation Paths

### Schema Introspection Flow
1. Server startup → Load configuration
2. Initialize GraphQL client → Connect to endpoint
3. Execute introspection query → Parse schema
4. Build MCP tools from schema → Register with server
5. Cache schema for performance → Handle updates

### Query Execution Flow
1. MCP tool call → Validate parameters
2. Construct GraphQL query → Execute via client
3. Process response → Format for MCP
4. Handle errors → Return results

### Authentication Flow
1. Transport receives request → Extract auth token
2. Validate token format → Check against configured token
3. Allow/deny access → Log security events
