# LLM Chat Backend

A clean, minimal backend service for LLM chat applications built in Go.

## 🎯 Overview

This is a learning project that demonstrates how to build a production-ready backend service for AI chat applications. The project showcases clean architecture, proper error handling, and Go best practices.

## ✨ Features

- 🚀 RESTful API for chat interactions
- 🔌 Pluggable LLM provider support (OpenAI, Anthropic)
- 🛡️ Proper error handling and validation
- 🌐 CORS support for frontend integration
- 📝 Request logging middleware
- ⚙️ Environment-based configuration
- 🧪 Clean, testable architecture

## 🏗️ Architecture

```
sth-simple/
├── cmd/
│   └── chat/           # Application entry point
│       ├── main.go     # Server setup and startup
│       └── handlers.go # HTTP handlers
├── internal/
│   ├── config/         # Configuration loading
│   │   └── config.go
│   └── llm/            # LLM client implementations
│       ├── client.go   # Interface definition
│       └── openai.go   # OpenAI implementation
└── pkg/
    └── models/         # Shared data models
        └── chat.go
```

### Design Principles

- **Clean Architecture**: Separation of concerns with clear boundaries
- **Interface-Based Design**: Easy to swap LLM providers
- **Dependency Injection**: No global state, testable components
- **12-Factor App**: Configuration through environment variables

## 🚀 Quick Start

### Prerequisites

- Go 1.25.2 or higher
- An OpenAI or Anthropic API key

### Installation

1. Clone the repository:
```bash
cd sth-simple
```

2. Copy the environment template:
```bash
cp .env.example .env
```

3. Edit `.env` and add your API key:
```bash
LLM_API_KEY=your-actual-api-key-here
```

4. Run the server:
```bash
go run cmd/chat/*.go
```

The server will start on `http://localhost:8080`

## 📡 API Endpoints

### Health Check
```bash
GET /api/health
```

**Response:**
```json
{
  "status": "healthy"
}
```

### Chat
```bash
POST /api/chat
Content-Type: application/json

{
  "message": "Hello! How are you?",
  "conversation_id": "optional-session-id"
}
```

**Response:**
```json
{
  "response": "I'm doing well, thank you for asking!",
  "conversation_id": "session-123",
  "model": "gpt-4"
}
```

### Example with curl

```bash
# Health check
curl http://localhost:8080/api/health

# Send a chat message
curl -X POST http://localhost:8080/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message": "Tell me a joke about programming"}'
```

## ⚙️ Configuration

Configuration is handled through environment variables:

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `PORT` | Server port | `8080` | No |
| `LLM_PROVIDER` | LLM provider (`openai` or `anthropic`) | `openai` | No |
| `LLM_API_KEY` | API key for the LLM provider | - | **Yes** |
| `MODEL` | Model to use | `gpt-4` | No |

## 🧪 Testing

### Run tests
```bash
go test ./...
```

### Run with coverage
```bash
go test -cover ./...
```

### Manual testing
See the API endpoints section above for curl examples.

## 🏗️ Building

### Build binary
```bash
go build -o chat-server ./cmd/chat
```

### Run binary
```bash
./chat-server
```

## 📚 Learning Resources

This project demonstrates several key Go concepts:

- **HTTP Server**: Using `net/http` for building APIs
- **Context**: Proper context propagation for cancellation
- **Interfaces**: Abstract dependencies for flexibility
- **Error Handling**: Wrapping errors with context
- **Middleware**: Composable request/response processing
- **JSON**: Marshaling and unmarshaling with struct tags

### Key Files to Study

1. `internal/config/config.go` - Configuration pattern
2. `internal/llm/client.go` - Interface design
3. `internal/llm/openai.go` - HTTP client usage
4. `cmd/chat/handlers.go` - HTTP handler patterns
5. `cmd/chat/main.go` - Application composition

## 🔧 Development

### Project Structure Explained

- **`cmd/`**: Application entry points (main packages)
- **`internal/`**: Private application code (not importable by other projects)
- **`pkg/`**: Public libraries (can be imported by other projects)

### Adding a New LLM Provider

1. Create a new file in `internal/llm/` (e.g., `anthropic.go`)
2. Implement the `Client` interface
3. Add the provider to the factory in `client.go`

Example:
```go
case "anthropic":
    return newAnthropicClient(apiKey, model), nil
```

## 🚀 Deployment

### Docker (Coming Soon)
```bash
docker build -t llm-chat-backend .
docker run -p 8080:8080 --env-file .env llm-chat-backend
```

### Environment Variables in Production
Never commit `.env` files! Use your platform's secret management:
- **Heroku**: Config Vars
- **AWS**: Parameter Store or Secrets Manager
- **Kubernetes**: Secrets
- **Docker**: Environment variables or secrets

## 🐛 Troubleshooting

### Server won't start
- Check that port 8080 isn't already in use
- Verify your `.env` file exists and has valid values
- Ensure `LLM_API_KEY` is set

### API returns errors
- Verify your API key is valid
- Check you have credits/quota remaining
- Review server logs for detailed error messages

### CORS issues
- The server allows all origins by default (`*`)
- For production, update `corsMiddleware()` in `main.go`

## 📖 Next Steps

Looking to enhance your learning? Try implementing:

1. **Conversation History**: Store messages in memory or a database
2. **Streaming Responses**: Use Server-Sent Events (SSE)
3. **Authentication**: Add API key or JWT authentication
4. **Rate Limiting**: Prevent abuse
5. **Structured Logging**: JSON logs for better observability
6. **Tests**: Add comprehensive unit and integration tests

See `TODO.md` for a complete roadmap!

## 📄 License

This is a learning project - feel free to use and modify as you wish!

## 🙏 Acknowledgments

Built as a learning exercise to understand:
- Go backend development
- RESTful API design
- Clean architecture principles
- LLM API integration

---

**Happy Learning! 🚀**
