# Technologies

## Core Technologies

### Go Language
- **Version**: 1.24.4
- **Rationale**: Excellent performance, strong concurrency support, type safety, and rich ecosystem for building reliable server applications

### MCP-Go Library
- **Library**: github.com/mark3labs/mcp-go
- **Purpose**: Official Go implementation of the Model Context Protocol specification
- **Features Used**:
  - Server framework with multiple transport support (stdio, HTTP, SSE)
  - Tool and resource registration
  - Type-safe parameter handling
  - Structured tool handlers with input/output schemas
  - Authentication middleware support

### GraphQL Client
- **Library**: github.com/hasura/go-graphql-client
- **Purpose**: Type-safe GraphQL client for executing queries and mutations
- **Features Used**:
  - Automatic query construction from Go structs
  - Response unmarshaling
  - Error handling
  - Support for variables and fragments

## Supporting Libraries

### Configuration Management
- **YAML**: gopkg.in/yaml.v3
- **Purpose**: Human-readable configuration files with complex structure support
- **Usage**: Loading server configuration, GraphQL endpoint settings, authentication tokens

### HTTP Transport
- **Standard Library**: net/http
- **Purpose**: HTTP client and server implementation for GraphQL API communication
- **Features**: Request/response handling, headers, timeouts, TLS support

### Authentication
- **Standard Library**: crypto/subtle
- **Purpose**: Secure token comparison for bearer authentication
- **Features**: Constant-time comparison to prevent timing attacks

### File System Operations
- **Standard Library**: os, path/filepath
- **Purpose**: Configuration file loading, data directory management
- **Features**: Cross-platform path handling, file permissions

### JSON Processing
- **Standard Library**: encoding/json
- **Purpose**: GraphQL response parsing, configuration validation
- **Features**: Marshal/unmarshal with struct tags

## Development Tools

### Testing Framework
- **Standard Library**: testing
- **Purpose**: Unit and integration tests
- **Coverage**: Server functionality, GraphQL client, configuration loading

### Build System
- **Go Modules**: go.mod/go.sum
- **Purpose**: Dependency management and reproducible builds
- **Features**: Semantic versioning, secure checksums

## Transport Protocols

### Primary Transport: HTTP with Streaming
- **Purpose**: Real-time communication with push notifications
- **Use Case**: Schema updates, subscription notifications
- **Implementation**: StreamableHTTPServer from mcp-go

### Secondary Transports
- **Stdio**: Local development and CLI integration
- **SSE**: Legacy compatibility and browser-based clients

## Security Considerations

### Authentication
- Bearer token authentication for HTTP/SSE transports
- Configurable token validation
- Secure token comparison using crypto/subtle

### Input Validation
- GraphQL query validation before execution
- Parameter type checking via MCP schemas
- Path traversal protection for file operations

### Network Security
- HTTPS support for encrypted communication
- Timeout configuration to prevent hanging requests
- Proper error handling to avoid information leakage
