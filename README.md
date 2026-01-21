# Sample Node.js Application with Docker

A simple Express.js application demonstrating Docker containerization with best practices.

## Features

- ✅ Express.js REST API
- ✅ Health check endpoint
- ✅ Multi-stage Docker build
- ✅ Docker Compose configuration
- ✅ Non-root user security
- ✅ Health monitoring

## Project Structure

```
.
├── src/
│   └── index.js          # Main application file
├── Dockerfile            # Docker image configuration
├── docker-compose.yml    # Docker Compose configuration
├── package.json          # Node.js dependencies
├── .dockerignore        # Docker ignore rules
└── README.md            # This file
```

## API Endpoints

- `GET /` - Welcome message
- `GET /health` - Health check endpoint
- `GET /api/users` - Sample users list
- `POST /api/echo` - Echo back request body

## Running Locally (without Docker)

1. Install dependencies:
```bash
npm install
```

2. Start the application:
```bash
npm start
```

3. For development with auto-reload:
```bash
npm run dev
```

The application will be available at `http://localhost:3000`

## Running with Docker

### Using Docker Compose (Recommended)

1. Build and start the container:
```bash
docker-compose up -d
```

2. View logs:
```bash
docker-compose logs -f
```

3. Stop the container:
```bash
docker-compose down
```

### Using Docker CLI

1. Build the image:
```bash
docker build -t sample-nodejs-app .
```

2. Run the container:
```bash
docker run -d -p 3000:3000 --name sample-nodejs-app sample-nodejs-app
```

3. View logs:
```bash
docker logs -f sample-nodejs-app
```

4. Stop and remove the container:
```bash
docker stop sample-nodejs-app
docker rm sample-nodejs-app
```

## Testing the Application

Once running, test the endpoints:

```bash
# Welcome endpoint
curl http://localhost:3000/

# Health check
curl http://localhost:3000/health

# Get users
curl http://localhost:3000/api/users

# Echo endpoint
curl -X POST http://localhost:3000/api/echo \
  -H "Content-Type: application/json" \
  -d '{"message": "Hello, Docker!"}'
```

## Docker Features

### Multi-stage Build
The Dockerfile uses a multi-stage build to minimize the final image size by separating build dependencies from runtime dependencies.

### Security
- Runs as non-root user (`nodejs`)
- Uses Alpine Linux for smaller attack surface
- Only production dependencies in final image

### Health Check
Built-in health check that monitors the `/health` endpoint every 30 seconds.

## Environment Variables

- `PORT` - Server port (default: 3000)
- `NODE_ENV` - Environment mode (default: production)

## Requirements

- Node.js 20+ (for local development)
- Docker 20.10+
- Docker Compose 2.0+

## License

ISC
