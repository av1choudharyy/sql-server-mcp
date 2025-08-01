# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is an MCP (Model Context Protocol) server for Microsoft SQL Server written in Node.js. It provides a standardized interface to interact with MSSQL databases through both MCP protocol (via STDIO) and HTTP API endpoints. The server supports both single-database and multi-database configurations and automatically detects which mode to use based on environment variables.

## Essential Commands

### Development and Testing
```bash
npm start                    # Start MCP server (STDIO mode)
npm run start:express        # Start Express HTTP server on port 3000
npm run dev                  # Start MCP server with nodemon
npm run dev:express          # Start Express server with nodemon
```

### Code Quality
```bash
npx eslint **/*.js           # Run ESLint on all JavaScript files
npx prettier --check .       # Check code formatting
npx prettier --write .       # Format code
```

## Architecture Overview

### MCP Protocol vs HTTP Modes
The application operates in two distinct modes:

1. **MCP Mode** (`src/index.js`): Uses STDIO transport for integration with Claude Desktop/VS Code
2. **HTTP Mode** (`src/express.js`): Provides REST API endpoints for testing and direct integration

### Configuration System
- **Auto-detection**: Automatically detects single vs multi-database mode from environment variables
- **Single-database**: Uses `MSSQL_*` environment variables
- **Multi-database**: Uses `MSSQL_<DBNAME>_*` pattern (e.g., `MSSQL_MAINDB_*`, `MSSQL_REPORTINGDB_*`)
- **Configuration validation**: Uses Zod schemas for robust input validation

### Core Modules

#### Configuration (`src/config/`)
- `index.js`: Main configuration loader with auto-detection logic
- `dbConfig.js`: Database connection management and validation

#### Resources and Tools (`src/modules/`)
- `resources.js`: Handles table listing and data reading (CSV format)
- `tools.js`: Implements SQL execution, schema retrieval, and database listing

#### Validation (`src/validation/`)
- `index.js`: Zod schemas for input validation (SQL queries, table names, URIs, etc.)

#### Server (`src/server/`)
- `index.js`: Express server setup for HTTP mode

### Security Features
- **SQL Injection Protection**: Parameterized queries throughout
- **Query Safety**: Blocks potentially dangerous operations (DROP, TRUNCATE, etc.)
- **Transaction Management**: READ COMMITTED isolation level for SELECT queries
- **Input Validation**: Comprehensive Zod schemas for all inputs
- **Credential Masking**: Passwords excluded from database listing responses

### Database Connection Management
- Connection pooling with configurable limits
- Transaction rollback on errors
- Proper connection cleanup
- Connection status tracking for monitoring

## Development Guidelines

### Adding New Tools
1. Define the tool schema in `listTools()` function in `src/modules/tools.js`
2. Implement the tool handler function with proper validation
3. Add the tool case in the `CallToolRequestSchema` handler in `src/index.js`

### Adding New Resources
- Resources are automatically discovered from database table schemas
- No additional configuration needed for standard tables

### Configuration Changes
- Use environment variables following the established patterns
- Validate new configurations with appropriate Zod schemas
- Test both single and multi-database modes

### Error Handling
- All functions return structured error responses
- Use proper transaction rollback for database operations
- Log errors appropriately while avoiding sensitive data exposure

## Testing and Validation

### Environment Setup
- Copy `.env.example` to `.env` and configure appropriately
- Use either single-database OR multi-database configuration, not both
- For development: `ENCRYPT=false`, `TRUST_SERVER_CERTIFICATE=true`
- For production: `ENCRYPT=true`, `TRUST_SERVER_CERTIFICATE=false`

### Testing the HTTP API
Use the provided Postman collection in `postman/` directory or curl commands:
```bash
# List resources
curl -X GET "http://localhost:3000/resources?dbKey=maindb"

# Execute SQL
curl -X POST "http://localhost:3000/execute-sql" \
  -H "Content-Type: application/json" \
  -d '{"query": "SELECT TOP 10 * FROM Users", "dbKey": "maindb"}'

# Get table schema
curl -X POST "http://localhost:3000/get-table-schema" \
  -H "Content-Type: application/json" \
  -d '{"table": "Users", "dbKey": "maindb"}'
```

### MCP Integration
Configure in VS Code or Claude Desktop using the environment variables in the MCP configuration JSON.

## Key Technical Details

### Transaction Handling
- SELECT queries use READ COMMITTED transactions
- Non-SELECT queries execute directly without explicit transactions
- Automatic rollback on errors

### Data Formats
- Resources return CSV format with database name header
- Tools return JSON format with database context
- Consistent error response structure across all endpoints

### Multi-Database Support
- Database keys are case-insensitive
- Defaults to first configured database when no dbKey specified
- Supports custom database naming (not limited to 'maindb', 'reportingdb')