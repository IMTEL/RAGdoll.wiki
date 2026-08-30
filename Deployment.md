# Production Deployment

Complete guide to deploying RAGdoll to production environments.

---

## Docker Deployment

### Building Docker Image

**Standard Build:**
```bash
cd RAGdoll
docker build -t ragdoll:latest -f Dockerfile .
```

**Multi-stage Build (Optimized):**
```dockerfile
# Dockerfile (optimized)
FROM python:3.11-slim as builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user -r requirements.txt

FROM python:3.11-slim
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY src/ ./src/
COPY config.py .
ENV PATH=/root/.local/bin:$PATH
CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Build and Tag:**
```bash
docker build -t ragdoll:1.0.0 .
docker tag ragdoll:1.0.0 ghcr.io/vr4vet/ragdoll:latest
docker tag ragdoll:1.0.0 ghcr.io/vr4vet/ragdoll:1.0.0
```

**Push to Registry:**
```bash
docker login ghcr.io
docker push ghcr.io/vr4vet/ragdoll:latest
docker push ghcr.io/vr4vet/ragdoll:1.0.0
```

### Docker Compose Deployment

**docker-compose.yml (Production):**
```yaml
version: '3.8'

services:
  ragdoll_backend:
    image: ghcr.io/vr4vet/ragdoll:latest
    container_name: ragdoll_backend
    restart: always
    ports:
      - "8000:8000"
    environment:
      MONGODB_URI: mongodb://mongodb:27017
      MONGODB_DATABASE: ragdoll
      JWT_TOKEN_SECRET: ${JWT_TOKEN_SECRET}
      FAISS_INDEX_PATH: /data/faiss_indices
      OPENAI_API_KEY: ${OPENAI_API_KEY}
      GEMINI_API_KEY: ${GEMINI_API_KEY}
      LOG_LEVEL: INFO
      DEBUG: "false"
    volumes:
      - /mnt/data/faiss_indices:/data/faiss_indices
      - /var/log/ragdoll:/app/logs
    depends_on:
      mongodb:
        condition: service_healthy
      keycloak:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  mongodb:
    image: mongo:4.11
    container_name: ragdoll_mongodb
    restart: always
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_PASSWORD}
      MONGO_INITDB_DATABASE: ragdoll
    volumes:
      - /mnt/data/mongodb:/data/db
      - ./mongo-init.js:/docker-entrypoint-initdb.d/mongo-init.js
    healthcheck:
      test: mongosh --eval "db.adminCommand('ping')"
      interval: 30s
      timeout: 10s
      retries: 3

  keycloak:
    image: keycloak/keycloak:latest
    container_name: ragdoll_keycloak
    restart: always
    ports:
      - "8080:8080"
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: ${KEYCLOAK_PASSWORD}
      KC_DB: mongodb
      KC_DB_URL: mongodb://admin:${MONGO_PASSWORD}@mongodb:27017/keycloak
    volumes:
      - ./keycloak/realm-ragdoll.json:/opt/keycloak/data/import/realm.json
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/auth/admin/"]
      interval: 30s
      timeout: 10s
      retries: 3

  nginx:
    image: nginx:alpine
    container_name: ragdoll_nginx
    restart: always
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - /etc/letsencrypt/live/ragdoll.example.com:/etc/nginx/certs
    depends_on:
      - ragdoll_backend
    healthcheck:
      test: ["CMD", "wget", "--quiet", "--tries=1", "--spider", "http://localhost/health"]
      interval: 30s
      timeout: 10s
      retries: 3

volumes:
  faiss_data:
    driver: local
    driver_opts:
      type: nfs
      o: addr=10.0.0.1,vers=4,soft,timeo=180,bg,tcp,rw
      device: ":/exports/faiss"
  mongodb_data:
    driver: local
```

**Start Services:**
```bash
docker-compose up -d

# View logs
docker-compose logs -f ragdoll_backend

# Stop services
docker-compose down
```

---

## Kubernetes Deployment

### Prerequisites

- Kubernetes cluster (1.20+)
- kubectl CLI
- Helm (optional, for templating)

### Manifests

**deployment.yaml:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ragdoll-backend
  namespace: default
spec:
  replicas: 3
  selector:
    matchLabels:
      app: ragdoll
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: ragdoll
        version: 1.0.0
    spec:
      containers:
      - name: ragdoll
        image: ghcr.io/vr4vet/ragdoll:1.0.0
        imagePullPolicy: Always
        ports:
        - containerPort: 8000
          name: http
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 2
        env:
        - name: MONGODB_URI
          valueFrom:
            secretKeyRef:
              name: ragdoll-secrets
              key: mongodb-uri
        - name: JWT_TOKEN_SECRET
          valueFrom:
            secretKeyRef:
              name: ragdoll-secrets
              key: jwt-secret
        - name: OPENAI_API_KEY
          valueFrom:
            secretKeyRef:
              name: ragdoll-secrets
              key: openai-api-key
        - name: FAISS_INDEX_PATH
          value: "/mnt/faiss_indices"
        volumeMounts:
        - name: faiss-volume
          mountPath: /mnt/faiss_indices
        - name: logs-volume
          mountPath: /app/logs
      volumes:
      - name: faiss-volume
        persistentVolumeClaim:
          claimName: faiss-pvc
      - name: logs-volume
        emptyDir: {}
```

**service.yaml:**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: ragdoll-service
  namespace: default
spec:
  type: LoadBalancer
  selector:
    app: ragdoll
  ports:
  - port: 80
    targetPort: 8000
    protocol: TCP
    name: http
```

**pvc.yaml (Persistent Volume for FAISS):**
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: faiss-pvc
spec:
  accessModes:
    - ReadWriteMany
  storageClassName: nfs-sc
  resources:
    requests:
      storage: 100Gi
```

**Deploy:**
```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f pvc.yaml

# Verify
kubectl get deployments
kubectl get pods
kubectl get services
```

**Check Logs:**
```bash
kubectl logs -f deployment/ragdoll-backend
kubectl logs -f pod/ragdoll-backend-xxxx
```

---

## Nginx Reverse Proxy Configuration

**nginx.conf:**
```nginx
upstream ragdoll_backend {
    server ragdoll_backend:8000;
}

server {
    listen 80;
    server_name ragdoll.example.com;
    
    # Redirect HTTP to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name ragdoll.example.com;
    
    # SSL certificates (Let's Encrypt)
    ssl_certificate /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;
    
    # SSL security headers
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    
    # HSTS
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    
    # Proxy settings
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header Connection "";
    proxy_http_version 1.1;
    
    # WebSocket support
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    
    # Timeouts
    proxy_connect_timeout 60s;
    proxy_send_timeout 60s;
    proxy_read_timeout 60s;
    
    # Health check
    location /health {
        access_log off;
        proxy_pass http://ragdoll_backend;
    }
    
    # API endpoints
    location /api/ {
        proxy_pass http://ragdoll_backend;
        client_max_body_size 50M;  # Max file upload
    }
    
    # WebSocket endpoints
    location /ws/ {
        proxy_pass http://ragdoll_backend;
        proxy_read_timeout 86400s;
    }
    
    # API documentation
    location /docs {
        proxy_pass http://ragdoll_backend;
    }
    
    location /openapi.json {
        proxy_pass http://ragdoll_backend;
    }
}
```

---

## Environment Configuration

### Production .env

```env
# Database
MONGODB_URI=mongodb+srv://admin:password@cluster.mongodb.net/ragdoll
MONGODB_DATABASE=ragdoll

# Authentication
JWT_TOKEN_SECRET=<long-random-secret-key-min-32-chars>
JWT_TOKEN_EXPIRY=900  # 15 minutes
KEYCLOAK_URL=https://keycloak.example.com

# LLM Providers
OPENAI_API_KEY=<your-key>
GEMINI_API_KEY=<your-key>
GPT_MODEL=gpt-4o-mini
EMBEDDING_MODEL=text-embedding-3-small
LLM_TEMPERATURE=0.7
LLM_MAX_TOKENS=2000

# RAG Service
FAISS_INDEX_PATH=/mnt/data/faiss_indices
FAISS_METRIC=L2
SIMILARITY_THRESHOLD=0.5
HYBRID_SEARCH_ALPHA=0.75  # 0.75 = 75% semantic, 25% keyword

# Transcription
WHISPER_MODEL=base
TRANSCRIPTION_DEVICE=cuda  # or cpu

# Application
DEBUG=false
LOG_LEVEL=INFO
ENVIRONMENT=production

# File Uploads
MAX_UPLOAD_SIZE_MB=50
ALLOWED_FILE_TYPES=pdf,docx,xlsx,txt,md

# CORS
FRONTEND_URL=https://ragdoll.example.com
ADMIN_URL=https://admin.ragdoll.example.com

# Security
ALLOWED_ORIGINS=https://ragdoll.example.com,https://admin.ragdoll.example.com
```

---

## Monitoring & Logging

### Application Metrics

**Enable Prometheus:**
```python
# src/main.py
from prometheus_client import Counter, Histogram, generate_latest
import time

REQUEST_COUNT = Counter('ragdoll_requests_total', 'Total requests')
REQUEST_LATENCY = Histogram('ragdoll_request_latency_seconds', 'Request latency')

@app.middleware("http")
async def add_metrics(request: Request, call_next):
    start = time.time()
    REQUEST_COUNT.inc()
    
    response = await call_next(request)
    
    duration = time.time() - start
    REQUEST_LATENCY.observe(duration)
    
    return response

@app.get("/metrics")
async def metrics():
    return generate_latest()
```

**Prometheus Config (prometheus.yml):**
```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'ragdoll'
    static_configs:
      - targets: ['localhost:8000']
    metrics_path: '/metrics'
```

### Structured Logging

**Use JSON logging:**
```python
import logging
import json
from pythonjsonlogger import jsonlogger

logger = logging.getLogger()
logHandler = logging.StreamHandler()
formatter = jsonlogger.JsonFormatter()
logHandler.setFormatter(formatter)
logger.addHandler(logHandler)
logger.setLevel(logging.INFO)

# Logs appear as JSON: {"message": "...", "level": "INFO", "timestamp": "..."}
```

### Log Aggregation (ELK Stack)

**Filebeat config (filebeat.yml):**
```yaml
filebeat.inputs:
- type: log
  enabled: true
  paths:
    - /var/log/ragdoll/*.log
  json.message_key: message
  json.keys_under_root: true

output.elasticsearch:
  hosts: ["elasticsearch:9200"]
  index: "ragdoll-%{+yyyy.MM.dd}"

setup.kibana:
  host: "kibana:5601"
```

---

## Scaling & Performance

### Horizontal Scaling (Kubernetes)

**Auto-scaling based on CPU:**
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: ragdoll-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: ragdoll-backend
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### Caching Strategy

```python
# src/cache.py
from functools import lru_cache
import time

@lru_cache(maxsize=1000)
def get_agent_cached(agent_id: str, ttl: int = 300):
    """Cache agent lookup (5 minutes TTL)."""
    return agent_dao.get_by_id(agent_id)

# Cache invalidation
def invalidate_agent_cache(agent_id: str):
    """Invalidate agent cache on update."""
    get_agent_cached.cache_clear()
```

### Connection Pooling

```python
# MongoDB connection pooling
client = MongoClient(
    MONGODB_URI,
    maxPoolSize=50,
    minPoolSize=10,
    maxIdleTimeMS=45000
)
```

---

## Backup & Recovery

### Database Backup

**MongoDB Backup:**
```bash
# Full backup
mongodump --uri="mongodb://admin:pass@localhost:27017/ragdoll" --out=/backups

# Incremental backup (point-in-time recovery)
mongod --replSet rs0  # Enable replica set

# Restore
mongorestore --uri="mongodb://admin:pass@localhost:27017" /backups
```

### FAISS Index Backup

```bash
# Backup indices
tar -czf /backups/faiss_indices_$(date +%Y%m%d).tar.gz /data/faiss_indices/

# Restore
tar -xzf /backups/faiss_indices_20240101.tar.gz -C /data/
```

### Automated Backups (Cron)

```bash
# /etc/cron.d/ragdoll-backup
0 2 * * * root /usr/local/bin/backup-ragdoll.sh
```

**backup-ragdoll.sh:**
```bash
#!/bin/bash
BACKUP_DIR=/backups/ragdoll
DATE=$(date +%Y%m%d_%H%M%S)

# Backup MongoDB
mongodump --uri="$MONGODB_URI" --out="$BACKUP_DIR/mongo_$DATE"

# Backup FAISS
tar -czf "$BACKUP_DIR/faiss_$DATE.tar.gz" /data/faiss_indices/

# Upload to S3
aws s3 sync "$BACKUP_DIR" "s3://ragdoll-backups/$(date +%Y/%m/%d)/"
```

---

## Security Hardening

### SSL/TLS Certificates

**Let's Encrypt (Certbot):**
```bash
certbot certonly --standalone -d ragdoll.example.com
# Certificates in: /etc/letsencrypt/live/ragdoll.example.com/

# Auto-renewal
echo "0 0 1 * * root certbot renew" | crontab -
```

### Secrets Management

**Kubernetes Secrets:**
```bash
# Create secret
kubectl create secret generic ragdoll-secrets \
  --from-literal=mongodb-uri="mongodb://..." \
  --from-literal=jwt-secret="..." \
  --from-literal=openai-api-key="..."

# Reference in deployment
valueFrom:
  secretKeyRef:
    name: ragdoll-secrets
    key: jwt-secret
```

### Network Security

**Network Policy (Kubernetes):**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: ragdoll-netpol
spec:
  podSelector:
    matchLabels:
      app: ragdoll
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: ingress-nginx
    ports:
    - protocol: TCP
      port: 8000
  egress:
  - to:
    - namespaceSelector: {}
    ports:
    - protocol: TCP
      port: 27017  # MongoDB
    - protocol: TCP
      port: 443    # HTTPS (LLM APIs)
```

---

## Troubleshooting

| Issue | Symptom | Solution |
|-------|---------|----------|
| High memory usage | OOMKilled pods | Increase pod memory limit or enable memory compression |
| Slow FAISS searches | Response latency > 5s | Index rebuild, disable RRF (Reciprocal Rank Fusion) |
| Database connection timeout | Connection refused | Check MongoDB replicas, increase timeout |
| SSL certificate error | 403 Forbidden | Renew certificate: `certbot renew` |
| WebSocket connection drops | Client disconnects | Increase nginx `proxy_read_timeout` to 86400s |

---

See [Development-Process.md](Development-Process) for local development. See [Config-py.md](Config-py) for environment variables. See [Architecture.md](Architecture) for system design.