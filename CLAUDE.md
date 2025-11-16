# CLAUDE.md - AI Assistant Guide for IFC Pipeline

This document provides comprehensive guidance for AI assistants working on the IFC Pipeline project. Last updated: 2025-11-16

## Project Overview

**IFC Pipeline** is a FastAPI-based microservice architecture for processing Industry Foundation Classes (IFC) files. It integrates with n8n for workflow automation and provides a suite of IFC-related operations including conversion, clash detection, validation, and diff analysis.

### Core Technologies
- **Language**: Python 3.10
- **API Framework**: FastAPI
- **Task Queue**: Redis + RQ (Redis Queue)
- **Database**: PostgreSQL 14
- **Containerization**: Docker + Docker Compose
- **Workflow Automation**: n8n
- **IFC Libraries**: ifcopenshell, ifccsv, ifcclash, ifctester, ifcdiff

## Architecture

### System Architecture

The project follows a **microservices architecture** with the following components:

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   Client    │────▶│ API Gateway  │────▶│    Redis    │
│   / n8n     │     │  (FastAPI)   │     │   (Queue)   │
└─────────────┘     └──────────────┘     └─────────────┘
                            │                     │
                            ▼                     ▼
                    ┌──────────────┐     ┌─────────────┐
                    │  PostgreSQL  │     │   Workers   │
                    │  (Storage)   │◀────│  (RQ Tasks) │
                    └──────────────┘     └─────────────┘
```

### Components

1. **API Gateway** (`api-gateway/`)
   - FastAPI application on port 8000
   - Handles authentication (API keys + IP whitelisting)
   - Enqueues jobs to Redis queues
   - Manages file uploads/downloads
   - Provides health checks and job status endpoints

2. **Workers** (各 `*-worker/` directories)
   - **ifcconvert-worker**: IFC file format conversion
   - **ifccsv-worker**: IFC to CSV/XLSX/ODS export and import
   - **ifcclash-worker**: Clash detection between IFC models
   - **ifctester-worker**: IFC validation against IDS specifications
   - **ifcdiff-worker**: Diff analysis between IFC versions
   - **ifc2json-worker**: IFC to JSON conversion
   - **ifc5d-worker**: Quantity takeoff (QTO) calculations

3. **Redis**
   - Message broker for RQ
   - Separate queues per worker type
   - RQ Dashboard available on port 9181

4. **PostgreSQL**
   - Stores processing results (clash, diff, tester, conversion)
   - Web interface via pgweb on port 8081
   - Automated backups via `postgres/backup.sh`

5. **n8n**
   - Workflow automation tool on port 5678
   - Integrates with API gateway
   - Community node: `n8n-nodes-ifcpipeline`

6. **Shared Library** (`shared/`)
   - Common data models (Pydantic classes)
   - Database client (PostgreSQL integration)
   - Mounted across all workers

## Directory Structure

```
ifcpipeline/
├── api-gateway/              # FastAPI gateway service
│   ├── Dockerfile
│   ├── api-gateway.py        # Main API application
│   └── requirements.txt
├── *-worker/                 # Worker services (pattern)
│   ├── Dockerfile
│   ├── tasks.py              # RQ task functions
│   └── requirements.txt
├── shared/                   # Shared library
│   ├── __init__.py
│   ├── classes.py            # Pydantic models
│   ├── db_client.py          # PostgreSQL client
│   ├── setup.py              # Package configuration
│   ├── uploads/              # Uploaded IFC files
│   ├── output/               # Processing results
│   └── examples/             # Sample files
├── postgres/                 # Database utilities
│   ├── init/                 # Initialization scripts
│   │   └── 01-init.sql       # Table schemas
│   ├── backup.sh             # Backup script
│   ├── maintenance.sh        # Maintenance script
│   └── README.md
├── n8n-data/                 # n8n persistent data
├── docker-compose.yml        # Service orchestration
├── .env.example              # Environment template
├── test_workers.py           # Worker testing script
└── README.md
```

## Development Workflows

### Setting Up the Development Environment

1. **Prerequisites**
   ```bash
   # Required
   sudo apt install git docker-compose
   ```

2. **Initial Setup**
   ```bash
   git clone https://github.com/jonatanjacobsson/ifcpipeline.git
   cd ifcpipeline
   cp .env.example .env
   # Edit .env with appropriate values
   ```

3. **Start Services**
   ```bash
   docker-compose up --build -d
   ```

4. **Verify Health**
   - API Gateway: http://localhost:8000/docs
   - Health Check: http://localhost:8000/health
   - RQ Dashboard: http://localhost:9181
   - n8n: http://localhost:5678
   - pgweb: http://localhost:8081

### Adding a New Worker

When adding a new IFC processing capability:

1. **Create Worker Directory**
   ```bash
   mkdir {worker-name}-worker
   cd {worker-name}-worker
   ```

2. **Create Required Files**
   - `Dockerfile` - Base on existing workers (see `ifccsv-worker/Dockerfile`)
   - `tasks.py` - Implement task functions
   - `requirements.txt` - Python dependencies

3. **Dockerfile Pattern**
   ```dockerfile
   FROM python:3.10 as base
   WORKDIR /app

   # Install shared library
   COPY shared /app/shared
   RUN pip install -e /app/shared

   # Install worker dependencies
   COPY {worker-name}-worker/requirements.txt /app/
   RUN pip install --no-cache-dir -r /app/requirements.txt

   # Copy worker code
   COPY {worker-name}-worker/tasks.py /app/

   # Create output directories
   RUN mkdir -p /output/{subdir} /uploads
   RUN chmod -R 777 /output /uploads

   # Run RQ worker
   CMD ["rq", "worker", "{queue-name}", "--url", "redis://redis:6379/0"]
   ```

4. **tasks.py Pattern**
   ```python
   import logging
   from shared.classes import YourRequest
   from shared.db_client import db_client

   logging.basicConfig(level=logging.INFO)
   logger = logging.getLogger(__name__)

   def run_your_task(job_data: dict) -> dict:
       """Task function - must match this signature"""
       try:
           request = YourRequest(**job_data)
           # Process task
           result = {"success": True, "output_path": "/output/..."}

           # Optional: Save to database
           db_client.save_your_result(...)

           return result
       except Exception as e:
           logger.error(f"Error: {str(e)}", exc_info=True)
           raise
   ```

5. **Update docker-compose.yml**
   ```yaml
   your-worker:
     build:
       context: .
       dockerfile: {worker-name}-worker/Dockerfile
     volumes:
       - ./shared/uploads:/uploads
       - ./shared/output:/output
       - ./shared/examples:/examples
     environment:
       - PYTHONUNBUFFERED=1
       - LOG_LEVEL=DEBUG
       - REDIS_URL=redis://redis:6379/0
       # Add POSTGRES_* vars if DB access needed
     depends_on:
       - redis
     restart: unless-stopped
     deploy:
       resources:
         limits:
           cpus: '0.5'
           memory: 512M
   ```

6. **Update API Gateway**
   - Add request model to `shared/classes.py`
   - Create queue in `api-gateway/api-gateway.py`:
     ```python
     your_queue = Queue('your-queue-name', connection=redis_conn)
     ```
   - Add endpoint:
     ```python
     @app.post("/your-endpoint", tags=["Your Category"])
     async def your_endpoint(request: YourRequest, _: str = Depends(verify_access)):
         job = your_queue.enqueue(
             "tasks.run_your_task",
             request.dict(),
             job_timeout="1h"
         )
         return {"job_id": job.id}
     ```

7. **Add Database Support (Optional)**
   - Add table to `postgres/init/01-init.sql`
   - Add save method to `shared/db_client.py`

### Making Code Changes

1. **Edit Worker Code**
   - Modify `tasks.py` in the respective worker directory
   - Update requirements if adding dependencies

2. **Rebuild and Restart**
   ```bash
   docker-compose up --build -d {worker-name}
   ```

3. **View Logs**
   ```bash
   docker-compose logs -f {worker-name}
   ```

4. **Test Changes**
   ```bash
   # Use the test script
   python test_workers.py --test {worker-name}

   # Or use the API directly
   curl -X POST http://localhost:8000/your-endpoint \
     -H "X-API-Key: your-api-key" \
     -H "Content-Type: application/json" \
     -d '{"filename": "test.ifc", ...}'
   ```

### Testing

The project includes `test_workers.py` for integration testing:

```bash
# Install local dependencies
pip install redis rq psycopg2-binary

# Ensure services are running
docker-compose up -d

# Run tests
python test_workers.py --test all
python test_workers.py --test ifcclash
python test_workers.py --test ifccsv
```

## Key Conventions

### Code Style

1. **Logging**
   - Always configure logging at module level
   - Use `logging.INFO` for normal operations
   - Log all errors with `exc_info=True` for stack traces
   ```python
   import logging
   logging.basicConfig(level=logging.INFO)
   logger = logging.getLogger(__name__)
   ```

2. **Error Handling**
   - Use try-except in task functions
   - Re-raise exceptions for RQ to mark job as failed
   - Return structured dictionaries with `success` boolean

3. **File Paths**
   - Input files: `/uploads/{filename}`
   - Output files: `/output/{format}/{filename}`
   - Examples: `/examples/{filename}`
   - All paths are Docker volume mounts to `./shared/`

4. **Request Models**
   - Define all API request models in `shared/classes.py`
   - Use Pydantic BaseModel
   - Include sensible defaults
   ```python
   class YourRequest(BaseModel):
       filename: str
       output_filename: str
       option: bool = True
   ```

5. **Response Format**
   - Endpoints return job ID: `{"job_id": "..."}`
   - Check status: `GET /jobs/{job_id}/status`
   - Task functions return dict with results
   ```python
   {
       "success": True,
       "message": "Operation completed",
       "output_path": "/output/..."
   }
   ```

### Database Conventions

1. **Connection Management**
   - Use `shared.db_client.DBClient()` singleton
   - Connections auto-close after operations
   - Gracefully handle missing database (optional feature)

2. **Result Storage**
   - Save results after successful processing
   - Store both metadata and full JSON data
   - Use JSONB for flexible querying
   ```python
   from shared.db_client import db_client
   db_client.save_your_result(metadata, json_data)
   ```

3. **Table Schema Pattern**
   ```sql
   CREATE TABLE IF NOT EXISTS {operation}_results (
       id SERIAL PRIMARY KEY,
       {metadata_fields} TEXT NOT NULL,
       {data_field} JSONB NOT NULL,
       created_at TIMESTAMP NOT NULL DEFAULT NOW()
   );
   ```

### Docker Conventions

1. **Resource Limits**
   - Lightweight workers: 0.5 CPU, 512MB RAM
   - Heavy workers (clash/diff): 4 CPU, 4-6GB RAM
   - Adjust based on processing needs

2. **Environment Variables**
   - `PYTHONUNBUFFERED=1` - Required for logging
   - `LOG_LEVEL=DEBUG` - Development setting
   - `REDIS_URL` - Queue connection
   - `POSTGRES_*` - Database connection (if needed)

3. **Volume Mounts**
   - Always mount `./shared/uploads:/uploads`
   - Always mount `./shared/output:/output`
   - Optional: `./shared/examples:/examples`

4. **Networking**
   - Use service names for inter-container communication
   - Redis: `redis://redis:6379/0`
   - PostgreSQL: `postgres:5432`
   - API Gateway: `http://api-gateway`

### Security Conventions

1. **Authentication**
   - API Gateway uses dual authentication:
     - IP whitelist (CIDR ranges in `.env`)
     - API key (header: `X-API-Key`)
   - Requests must pass either check

2. **CORS**
   - Configured in `api-gateway.py`
   - Specific domain whitelist
   - Add domains as needed for integration

3. **File Uploads**
   - Validate file extensions
   - Configured in `ALLOWED_UPLOADS` dictionary
   - Separate directories by file type

4. **Secrets Management**
   - All secrets in `.env` file
   - Never commit `.env` (use `.env.example`)
   - Use environment variables in code

## API Structure

### Authentication

All endpoints (except `/health` and `/download/{token}`) require authentication:

```bash
# Via API key
curl -H "X-API-Key: your-key-here" http://localhost:8000/endpoint

# Or from allowed IP range (no key needed)
```

### Common Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/health` | GET | Health check for all services |
| `/jobs/{job_id}/status` | GET | Get job status and results |
| `/list_directories` | GET | List uploaded and output files |
| `/upload/{file_type}` | POST | Upload IFC/IDS/BCF files |
| `/create_download_link` | POST | Create temporary download link |
| `/download/{token}` | GET | Download file with token |
| `/download-from-url` | POST | Download file from external URL |

### Processing Endpoints

| Endpoint | Method | Purpose | Queue |
|----------|--------|---------|-------|
| `/ifcconvert` | POST | Convert IFC format | ifcconvert |
| `/ifccsv` | POST | Export to CSV/XLSX/ODS | ifccsv |
| `/ifccsv/import` | POST | Import from CSV/XLSX/ODS | ifccsv |
| `/ifcclash` | POST | Clash detection | ifcclash |
| `/ifctester` | POST | IDS validation | ifctester |
| `/ifcdiff` | POST | Diff analysis | ifcdiff |
| `/ifc2json` | POST | Convert to JSON | ifc2json |
| `/calculate-qtos` | POST | Quantity takeoffs | ifc5d |

### Async Job Pattern

All processing endpoints follow this pattern:

1. Submit job → Receive job ID
   ```json
   POST /endpoint
   Response: {"job_id": "abc-123"}
   ```

2. Poll for status
   ```json
   GET /jobs/abc-123/status
   Response: {
     "job_id": "abc-123",
     "status": "finished",
     "result": {...}
   }
   ```

3. Download result (if file output)
   ```json
   POST /create_download_link
   {"file_path": "/output/file.json"}
   Response: {"download_token": "xyz", "expiry": "..."}

   GET /download/xyz
   → File download
   ```

## Environment Variables

### Required Variables

```bash
# API Security
IFC_PIPELINE_API_KEY=your-secure-api-key-here
IFC_PIPELINE_ALLOWED_IP_RANGES=127.0.0.1/32,172.18.0.0/16

# Database
POSTGRES_USER=ifcpipeline
POSTGRES_PASSWORD=your-secure-password-here
POSTGRES_DB=ifcpipeline
POSTGRES_HOST=postgres
POSTGRES_PORT=5432

# n8n
N8N_WEBHOOK_URL=https://your-n8n-instance.example.com/
N8N_COMMUNITY_PACKAGES_ENABLED=true
```

### Optional Variables

```bash
# Redis (defaults usually sufficient)
REDIS_URL=redis://redis:6379/0

# Logging
LOG_LEVEL=DEBUG  # or INFO, WARNING, ERROR
PYTHONUNBUFFERED=1
```

## Common Tasks for AI Assistants

### 1. Debugging Worker Failures

```bash
# Check worker logs
docker-compose logs -f {worker-name}

# Check RQ dashboard
# Visit http://localhost:9181

# Check Redis queue
docker-compose exec redis redis-cli
> LLEN rq:queue:{queue-name}
> LRANGE rq:queue:{queue-name} 0 -1
```

### 2. Database Queries

```bash
# Connect to PostgreSQL
docker-compose exec postgres psql -U ifcpipeline -d ifcpipeline

# Or use pgweb UI
# Visit http://localhost:8081

# Common queries
SELECT * FROM clash_results ORDER BY created_at DESC LIMIT 10;
SELECT * FROM tester_results WHERE fail_count > 0;
```

### 3. File Management

```bash
# List uploaded files
ls -la shared/uploads/

# List output files
ls -la shared/output/*/

# Clean output directory
rm -rf shared/output/*/*.ifc
```

### 4. Adding New API Endpoint

1. Define request model in `shared/classes.py`
2. Add endpoint in `api-gateway/api-gateway.py`
3. Add to worker or create new worker
4. Update health check if needed
5. Test with curl or test script
6. Update API documentation

### 5. Modifying Database Schema

1. Add migration to `postgres/init/01-init.sql`
2. Add save method to `shared/db_client.py`
3. Update worker to use new method
4. For existing databases, create migration script

## Troubleshooting

### Common Issues

1. **Worker not processing jobs**
   - Check if worker is running: `docker-compose ps`
   - Check Redis connection: `docker-compose logs redis`
   - Verify queue name matches between gateway and worker

2. **Database connection failed**
   - Verify PostgreSQL is running: `docker-compose ps postgres`
   - Check environment variables in worker
   - Verify `depends_on: postgres` in docker-compose.yml

3. **File not found errors**
   - Verify file exists in `shared/uploads/`
   - Check volume mounts in docker-compose.yml
   - Ensure permissions: `chmod -R 777 shared/uploads shared/output`

4. **Memory/CPU issues**
   - Check resource limits in docker-compose.yml
   - Monitor with: `docker stats`
   - Increase limits for heavy processing

5. **API authentication failures**
   - Verify API key matches `.env` file
   - Check IP ranges are correct CIDR format
   - Test from allowed IP or with valid key

## Best Practices for AI Assistants

### When Writing Code

1. **Follow Existing Patterns**: Study similar workers before implementing new features
2. **Use Shared Library**: Import from `shared.classes` and `shared.db_client`
3. **Handle Errors Gracefully**: Always use try-except and log errors
4. **Test Locally**: Use `test_workers.py` to verify changes
5. **Update Documentation**: Add comments for complex logic

### When Modifying Services

1. **Incremental Changes**: Make small, testable changes
2. **Rebuild Only Affected**: `docker-compose up --build {service-name}`
3. **Check Logs**: Always verify with `docker-compose logs`
4. **Test End-to-End**: Submit real jobs, not just unit tests

### When Debugging

1. **Start with Logs**: `docker-compose logs -f` is your friend
2. **Check Health Endpoint**: Verify all services are up
3. **Isolate the Issue**: Test each component separately
4. **Use RQ Dashboard**: Visual queue monitoring helps

### When Committing

1. **Test First**: Ensure all workers pass tests
2. **Clean Commits**: One logical change per commit
3. **Clear Messages**: Describe what and why
4. **Update .env.example**: If new variables added

## Additional Resources

### Internal Documentation
- Main README: `/README.md`
- PostgreSQL Guide: `/postgres/README.md`
- API Docs: http://localhost:8000/docs (when running)

### External Documentation
- [IfcOpenShell](http://ifcopenshell.org/docs)
- [FastAPI](https://fastapi.tiangolo.com/)
- [Redis Queue (RQ)](https://python-rq.org/)
- [n8n Docs](https://docs.n8n.io/)
- [Docker Compose](https://docs.docker.com/compose/)

### Project Repository
- GitHub: https://github.com/jonatanjacobsson/ifcpipeline

## Summary

This project is a well-structured microservices application for IFC file processing. Key points:

- **Microservices**: Each worker is independent and scalable
- **Async Processing**: RQ handles long-running tasks
- **Persistent Storage**: PostgreSQL stores results for querying
- **Docker-First**: All development and deployment via containers
- **API-Driven**: RESTful API for all operations
- **Extensible**: Easy to add new workers and endpoints

When working on this codebase, prioritize:
1. Following established patterns
2. Maintaining backward compatibility
3. Testing thoroughly with Docker
4. Documenting changes clearly

Good luck, and happy coding! 🚀
