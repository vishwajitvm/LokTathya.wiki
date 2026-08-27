<html><head></head><body><h1>Local Development</h1><h2>Prerequisites</h2><p>Recommended development environment:</p><ul><li><p>Git</p></li><li><p>Docker</p></li><li><p>Docker Compose</p></li><li><p>Node.js</p></li><li><p>Python</p></li><li><p>GitHub account</p></li></ul><p>The easiest project setup is Docker Compose because the repository already defines the application services and their dependencies.</p><hr><h2>Clone the Repository</h2><pre><code class="language-bash">git clone https://github.com/vishwajitvm/LokTathya.git
cd LokTathya
</code></pre><hr><h2>Environment Configuration</h2><p>Copy the example environment file:</p><pre><code class="language-bash">cp .env.example .env
</code></pre><p>Review the variables before starting the application.</p><p>Do not commit:</p><pre><code class="language-text">.env
</code></pre><p>to Git.</p><p>The repository also documents the requirement that secrets such as database credentials, API keys, OAuth secrets, MinIO credentials, and other sensitive material must never be committed.</p><hr><h2>Start the Stack</h2><pre><code class="language-bash">docker compose up --build
</code></pre><p>For background execution:</p><pre><code class="language-bash">docker compose up -d --build
</code></pre><hr><h2>Services</h2><p>The current compose configuration defines:</p>
Service | Purpose
-- | --
postgres | Main database
redis | Queue / broker
minio | Object storage
backend | FastAPI API
worker_discovery | Discovery tasks
worker_fetch | Fetch tasks
worker_parse | Parsing/processing tasks
scheduler | Scheduled Celery tasks
frontend | Next.js application

<hr><h2>Ports</h2><p>Current development mappings include:</p><pre><code class="language-text">Frontend   → http://localhost:3000
Backend    → http://localhost:8001
Postgres   → localhost:5433
MinIO API  → localhost:9000
MinIO UI   → localhost:9001
</code></pre><p>The backend internally listens on port 8000 but is mapped to host port 8001 in Docker Compose.</p><hr><h2>API Health Check</h2><p>Open:</p><pre><code class="language-text">http://localhost:8001/health
</code></pre><p>Expected response:</p><pre><code class="language-json">{
  "status": "healthy"
}
</code></pre><hr><h2>API Documentation</h2><p>FastAPI exposes OpenAPI at:</p><pre><code class="language-text">http://localhost:8001/api/v1/openapi.json
</code></pre><p>Depending on the FastAPI configuration, interactive documentation may also be available through the standard Swagger/ReDoc routes.</p><hr><h2>TraceNest</h2><p>The backend exposes the TraceNest UI at:</p><pre><code class="language-text">http://localhost:8001/tracenest
</code></pre><p>The FastAPI application registers TraceNest middleware to automatically record HTTP requests.</p><hr><h2>Database Migrations</h2><p>Alembic is used for schema migrations.</p><p>Typical development commands:</p><pre><code class="language-bash">cd backend

alembic upgrade head
</code></pre><p>To inspect migration status:</p><pre><code class="language-bash">alembic current
</code></pre><p>To list migrations:</p><pre><code class="language-bash">alembic history
</code></pre><p>Always review migration changes before applying them to production.</p><hr><h2>Backend Development</h2><p>For local non-Docker execution:</p><pre><code class="language-bash">cd backend

python -m venv .venv
source .venv/bin/activate
</code></pre><p>Install dependencies:</p><pre><code class="language-bash">pip install -r requirements.txt
</code></pre><p>Run the API:</p><pre><code class="language-bash">uvicorn main:app --reload --port 8000
</code></pre><hr><h2>Frontend Development</h2><pre><code class="language-bash">cd frontend

npm install
npm run dev
</code></pre><p>The frontend development server runs on:</p><pre><code class="language-text">http://localhost:3000
</code></pre><p>The current package configuration provides the standard <code inline="">dev</code>, <code inline="">build</code>, <code inline="">start</code>, and <code inline="">lint</code> scripts.</p><hr><h2>Docker Development</h2><p>The Docker Compose configuration mounts the source directories into the containers.</p><p>This allows development changes to be reflected without rebuilding every time.</p><p>The frontend also enables:</p><pre><code class="language-text">WATCHPACK_POLLING=true
</code></pre><p>for file-change detection in the containerized environment.</p><hr><h2>Useful Commands</h2><h3>Start</h3><pre><code class="language-bash">docker compose up
</code></pre><h3>Rebuild</h3><pre><code class="language-bash">docker compose up --build
</code></pre><h3>Stop</h3><pre><code class="language-bash">docker compose down
</code></pre><h3>Remove volumes</h3><pre><code class="language-bash">docker compose down -v
</code></pre><p>Use volume deletion carefully because it destroys local persistent data.</p><h3>View logs</h3><pre><code class="language-bash">docker compose logs -f
</code></pre><h3>Backend logs</h3><pre><code class="language-bash">docker compose logs -f backend
</code></pre><h3>Worker logs</h3><pre><code class="language-bash">docker compose logs -f worker_parse
</code></pre><h3>Restart a service</h3><pre><code class="language-bash">docker compose restart backend
</code></pre><hr><h2>Development Principle</h2><p>Do not change infrastructure blindly.</p><p>Before modifying:</p><ul><li><p>database schemas</p></li><li><p>migrations</p></li><li><p>queue names</p></li><li><p>environment variables</p></li><li><p>source-processing behavior</p></li><li><p>API contracts</p></li></ul><p>check the existing architecture and related modules first.</p><hr><h2>Troubleshooting</h2><h3>Backend cannot connect to PostgreSQL</h3><p>Check:</p><pre><code class="language-bash">docker compose ps
docker compose logs postgres
</code></pre><h3>Redis unavailable</h3><pre><code class="language-bash">docker compose logs redis
</code></pre><h3>MinIO unavailable</h3><pre><code class="language-bash">docker compose logs minio
</code></pre><h3>Frontend not updating</h3><p>Check:</p><pre><code class="language-text">WATCHPACK_POLLING=true
</code></pre><p>and confirm the frontend source directory is mounted.</p><h3>Migration errors</h3><p>Check:</p><pre><code class="language-bash">docker compose logs backend
</code></pre><p>and inspect:</p><pre><code class="language-text">backend/alembic/versions/
</code></pre></body></html>