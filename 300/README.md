# 300 - Learning Our Subject

# Learning Cloud Native

A hands-on repository demonstrating the difference between traditional non-cloud native applications and modern cloud native applications, with a practical migration path between them.

## Repository Structure

```
learning-cloud-native/
├── 300/README.md
├── non-cloud-native-app/
│   ├── server.js
│   ├── package.json
│   └── README.md
├── cloud-native-app/
│   ├── server.js
│   ├── package.json
│   ├── Dockerfile
│   ├── .dockerignore
│   ├── kubernetes/
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   └── README.md
└── docs/
    ├── differences.md
    └── migration-guide.md
```

## What You’ll Learn

- **Core differences** between traditional and cloud native architectures
- **12-Factor App principles** in practice
- **Containerization** with Docker
- **Configuration management** and externalization
- **Health checks** and observability
- **Graceful shutdown** handling
- **Horizontal scalability** patterns
- **Kubernetes deployment** basics

## Demo Applications

Both applications are simple Task Management APIs that demonstrate the same functionality implemented in different architectural styles.

### Non-Cloud Native App

A traditional monolithic application with:

- In-memory state storage
- Hardcoded configuration
- No health checks
- No graceful shutdown
- Single instance design

### Cloud Native App

A modern cloud native application with:

- Stateless design with external database
- Environment-based configuration
- Health and readiness endpoints
- Graceful shutdown handling
- Container-ready
- Horizontally scalable
- Kubernetes manifests included

## Quick Start

### Non-Cloud Native App

```bash
cd non-cloud-native-app
npm install
npm start
```

### Cloud Native App

```bash
cd cloud-native-app
npm install
npm start

# Or with Docker
docker build -t task-api:cloud-native .
docker run -p 3000:3000 task-api:cloud-native

# Or with Kubernetes
kubectl apply -f kubernetes/
```

## API Endpoints

Both applications expose the same REST API:

- `GET /tasks` - List all tasks
- `POST /tasks` - Create a new task
- `GET /tasks/:id` - Get a specific task
- `PUT /tasks/:id` - Update a task
- `DELETE /tasks/:id` - Delete a task

Cloud native app additional endpoints:

- `GET /health` - Health check
- `GET /ready` - Readiness check
- `GET /metrics` - Basic metrics

## Learning Path

1. **Start with the docs**: Read `docs/differences.md` to understand key concepts
1. **Run both apps**: Experience the differences hands-on
1. **Follow the migration guide**: Learn how to transform an application in `docs/migration-guide.md`
1. **Experiment**: Try scaling, deploying, and modifying the applications

## Prerequisites

- Node.js 18+ (for running the applications)
- Docker (for containerization)
- Kubernetes cluster access (optional, for deployment)

## Contributing

This is an educational repository. Feel free to:

- Submit issues for clarifications
- Propose improvements
- Add examples in other languages
- Share your learning experiences

## License

MIT License - Feel free to use this for learning and teaching purposes.

## Additional Resources

- [The Twelve-Factor App](https://12factor.net/)
- [Cloud Native Computing Foundation](https://www.cncf.io/)
- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Docker Documentation](https://docs.docker.com/)
