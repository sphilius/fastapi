# CLAUDE.md - Repository Technical Documentation

## Repository Overview

**Project Name:** FastAPI AWS App Runner Demo
**Purpose:** Educational demonstration of FastAPI microservice deployment using Docker and AWS App Runner
**License:** CC0 1.0 Universal (Public Domain)
**Primary Language:** Python 3.8
**Framework:** FastAPI with Uvicorn ASGI server

## Project Synopsis

This repository serves as a minimal, pedagogical example of building and deploying a FastAPI web service. It's designed for educational purposes, particularly for students learning cloud-native application development, containerization, and serverless deployment patterns.

### Core Functionality

The application provides a simple REST API with two endpoints:
- `GET /` - Returns a greeting message
- `GET /add/{num1}/{num2}` - Performs addition of two integers and returns the result

### Educational Context

Part of Pragmatic AI Labs curriculum, this demo supports courses in:
- GenAI Engineering
- Professional Rust Development
- AWS AI & Analytics
- Production GenAI on AWS
- MLOps and Cloud Mastery

## Architecture

```
fastapi/
├── main.py              # FastAPI application entry point
├── requirements.txt     # Python dependencies
├── Dockerfile          # Container build specification
├── Makefile            # Development automation
├── README.md           # User-facing documentation
├── LICENSE             # CC0 1.0 license
└── .gitignore          # Git ignore patterns
```

### Technology Stack

**Runtime:**
- Python 3.8
- FastAPI (async web framework)
- Uvicorn (ASGI server)

**Development Tools:**
- Black (code formatting)
- Pylint (linting)
- Pytest (testing framework, though no tests currently exist)

**Containerization:**
- Docker using `public.ecr.aws/lambda/python:3.8` base image
- Exposed on port 8080

## Implementation Status

### What's Been Completed ✓

1. **Basic FastAPI Application** (main.py:1-19)
   - Root endpoint with greeting message
   - Mathematical operation endpoint (addition)
   - Proper async/await implementation
   - Type hints for request parameters
   - Integrated Swagger UI documentation

2. **Docker Containerization** (Dockerfile:1-10)
   - AWS Lambda Python 3.8 base image
   - Application deployment to `/app` directory
   - Port 8080 exposure
   - Proper entrypoint configuration

3. **Development Workflow** (Makefile:1-23)
   - Dependency installation automation
   - Code formatting with Black
   - Linting with Pylint
   - Multiple run configurations (direct Python, Uvicorn with reload)
   - Process management (killweb target)

4. **Documentation**
   - Comprehensive README with visual guides
   - Docker build and run instructions
   - References to video tutorials (YouTube, O'Reilly)
   - Screenshots of working application and Swagger UI

### What's Working Well ✓

1. **Container Build Process**
   - Successfully builds Docker images
   - Runs on port 8080 with proper networking
   - Compatible with AWS App Runner deployment model

2. **API Functionality**
   - Both endpoints operational
   - Swagger documentation auto-generated at `/docs`
   - Proper JSON response formatting
   - Type validation on integer parameters

3. **Development Experience**
   - Makefile provides convenient commands
   - Hot-reload available via `make run-uvicorn`
   - Code formatting and linting integrated

### Known Issues and Gaps ⚠️

1. **Missing Test Coverage**
   - Makefile references `test_main.py` (line 6) but file doesn't exist
   - Pytest installed but no tests written
   - `make test` target will fail
   - Commit `444d84f` mentions "remove test" and removed test from `all` target
   - No unit tests, integration tests, or API tests

2. **Incomplete Production Readiness**
   - No error handling or input validation beyond type hints
   - No logging or monitoring instrumentation
   - No health check endpoint for container orchestration
   - No rate limiting or security middleware
   - No CORS configuration
   - No environment-based configuration

3. **Limited Functionality**
   - Only two endpoints implemented
   - No database integration
   - No authentication or authorization
   - No business logic beyond simple addition
   - No API versioning strategy

4. **Documentation Gaps**
   - No actual AWS App Runner deployment guide
   - Missing local development setup instructions
   - No API documentation beyond Swagger
   - No troubleshooting guide

5. **Code Quality Concerns**
   - Dockerfile copies entire directory (line 4: `COPY . main.py /app/`)
   - No .dockerignore to exclude unnecessary files
   - Hardcoded greeting message ("Hello Duke")
   - No configuration management

## Development History

Key commits in chronological order:

1. `712a617` - Initial commit
2. `f531725` - Added hello world FastAPI implementation
3. `bccb36a` - Added Docker support
4. `1dc0013`, `35a8363` - Updated main.py
5. `732886c` through `4d0c811` - Multiple README updates
6. `444d84f` - Removed test from `all` target in Makefile
7. `83d5037` through `6936ec3` - Further README and Dockerfile updates

The commit history shows iterative refinement of documentation and configuration, but the core functionality has remained minimal since initial implementation.

## What's Next: Recommended Roadmap

### Immediate Priorities (P0)

1. **Restore Test Coverage**
   - Create `test_main.py` with basic endpoint tests
   - Test root endpoint response
   - Test add endpoint with valid inputs
   - Test add endpoint with invalid inputs (strings, floats, negative numbers)
   - Add CI/CD integration to run tests automatically

2. **Add Production Essentials**
   - Implement structured logging (use Python logging or structlog)
   - Add `/health` endpoint for container health checks
   - Add basic error handling middleware
   - Create proper exception handlers

3. **Fix Docker Configuration**
   - Add `.dockerignore` file
   - Fix Dockerfile COPY command to be more explicit
   - Reduce image size where possible
   - Add multi-stage build if needed

### Short-term Enhancements (P1)

4. **Expand API Functionality**
   - Add more mathematical operations (subtract, multiply, divide)
   - Implement proper error responses for division by zero
   - Add request/response validation with Pydantic models
   - Add API versioning (e.g., `/v1/add/`)

5. **Documentation Improvements**
   - Add actual AWS App Runner deployment guide
   - Create local development setup instructions
   - Add architecture diagram
   - Document environment variables and configuration

6. **Code Quality**
   - Add type checking with mypy
   - Increase pylint strictness (currently disables R and C categories)
   - Add pre-commit hooks
   - Configure Black with project standards

### Medium-term Goals (P2)

7. **Observability**
   - Add Prometheus metrics endpoint
   - Implement distributed tracing (OpenTelemetry)
   - Add request ID tracking
   - Create CloudWatch Logs integration guide

8. **Security Hardening**
   - Add CORS middleware with configurable origins
   - Implement rate limiting
   - Add input sanitization
   - Security headers (helmet equivalent)
   - Dependency vulnerability scanning

9. **CI/CD Pipeline**
   - GitHub Actions workflow for testing
   - Automated Docker builds
   - AWS App Runner deployment automation
   - Branch protection rules

### Long-term Enhancements (P3)

10. **Database Integration**
    - Add calculation history storage
    - Implement PostgreSQL or DynamoDB integration
    - Add database migrations (Alembic)

11. **Advanced Features**
    - User authentication (OAuth2/JWT)
    - API key management
    - Request caching
    - Background task processing

12. **Scalability**
    - Load testing and optimization
    - Connection pooling
    - Response compression
    - Static file serving optimization

## Quick Start Guide

### Local Development

```bash
# Install dependencies
make install

# Run with hot-reload
make run-uvicorn

# Format code
make format

# Lint code
make lint

# Run tests (currently broken - needs test_main.py)
make test
```

### Docker Deployment

```bash
# Build container
docker build -t fastapi-demo .

# Find image ID
docker image ls

# Run container
docker run -p 127.0.0.1:8080:8080 <image-id>

# Access application
# Web: http://127.0.0.1:8080
# Swagger UI: http://127.0.0.1:8080/docs
```

### API Endpoints

**Root Endpoint**
```bash
curl http://127.0.0.1:8080/
# Response: {"message": "Hello Duke"}
```

**Addition Endpoint**
```bash
curl http://127.0.0.1:8080/add/5/3
# Response: {"total": 8}
```

## Technical Decisions and Rationale

### Why FastAPI?
- Modern async Python framework
- Automatic OpenAPI (Swagger) documentation
- Type hint validation
- High performance comparable to Node.js and Go
- Excellent for microservices and ML model serving

### Why AWS Lambda Python Base Image?
- Optimized for AWS services
- Smaller attack surface
- Pre-configured for serverless environments
- Easy migration to Lambda if needed

### Why Uvicorn?
- Lightning-fast ASGI server
- Full async/await support
- Production-ready with proper configuration
- Active development and maintenance

## Performance Considerations

**Current State:**
- Single-threaded Uvicorn process
- No connection pooling (no database)
- No caching layer
- Synchronous computation for addition

**Expected Performance:**
- Can handle 1000s of requests/second for simple operations
- Sub-millisecond latency for addition endpoint
- Limited by single worker configuration

**Scaling Recommendations:**
- Use multiple Uvicorn workers in production
- Deploy to AWS App Runner with auto-scaling
- Add CloudFront CDN for static content
- Implement caching for expensive operations

## Contributing Guidelines

This is an educational repository. When extending:

1. Maintain simplicity for learning purposes
2. Add tests for all new endpoints
3. Update this CLAUDE.md file
4. Follow existing code style (Black formatting)
5. Keep dependencies minimal
6. Document all changes in commit messages

## Support and Resources

**Documentation:**
- [FastAPI Official Docs](https://fastapi.tiangolo.com/)
- [Uvicorn Documentation](https://www.uvicorn.org/)
- [AWS App Runner Guide](https://docs.aws.amazon.com/apprunner/)

**Video Tutorials:**
- [YouTube Tutorial](https://youtu.be/XBBDqLf23Og)
- [O'Reilly Learning Platform](https://learning.oreilly.com/search/?query=author%3A%22Noah%20Gift%22)

**Community:**
- Pragmatic AI Labs: https://paiml.com
- Course Platform: https://ds500.paiml.com

## License

This project is dedicated to the public domain under CC0 1.0 Universal. You can copy, modify, distribute and perform the work, even for commercial purposes, all without asking permission.

---

**Last Updated:** 2025-11-16
**Maintained By:** Pragmatic AI Labs
**Status:** Active Educational Demo
