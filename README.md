# Medusa 2.0 Boilerplate Backend 🛍️

A production-ready Medusa 2.0 backend with:
- PostgreSQL + Redis + MinIO
- Stripe + custom MedusaJS Payment
- Resend/SendGrid Email
- Meilisearch (optional)
- Docker Compose ready ✅

## 🚀 Quick Start - Docker (Production-Ready)

### 1. Environment Setup
```bash
cp .env.template .env
# Edit .env - REQUIRED:
# JWT_SECRET=your-super-secret-jwt-token
# COOKIE_SECRET=your-super-secret-cookie-token  
# STRIPE_API_KEY=pk_xxx (optional)
# RESEND_API_KEY=xxx (optional)
```

### 2. Start Everything
```bash
docker compose up --build -d
```

### 3. Access Services
| Service | URL | Credentials |
|---------|-----|-------------|
| **Admin** | http://localhost:9000/app | auto-created |
| **Store API** | http://localhost:9000/store | - |
| **MinIO** | http://localhost:9001 | minioadmin/minioadmin |
| **Postgres** | localhost:5432 | medusa/medusa |
| **Redis** | localhost:6379 | - |

### 4. Logs & Debug
```bash
docker compose logs -f medusa
docker compose logs postgres
```

## 🛠️ Local Development

```bash
# Install deps
pnpm i

# Copy env
cp .env.template .env

# Start dev (auto-migrates DB)
pnpm dev
```

## 🧪 Testing the Fix

The Docker setup **FIXES** both errors:
```
✅ "Cannot read properties of null (reading 'admin')" → .env present at build
✅ "Cannot find module '/app/src/scripts/postBuild.js'" → COPY . . includes src/
```

## 📁 File Structure
```
├── Dockerfile ← Multi-stage build
├── docker-compose.yml ← postgres/redis/minio/medusa  
├── .dockerignore ← Optimized context
├── .env.template ← Your secrets here
├── src/scripts/postBuild.js ← ✅ Copied + runs
└── medusa-config.js ← ✅ Env vars loaded
```

**Admin auto-creates on first run!** 🚀
