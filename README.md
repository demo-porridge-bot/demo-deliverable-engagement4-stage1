# 🚀 StreamAPI — RESTful API with Node.js & Express [Fake]

> A fictional REST API built with **Node.js**, **Express**, **TypeScript**, and **PostgreSQL** — demonstrating clean architecture, authentication, testing, and deployment best practices.

🧪 FAKE-DEMO NO-INDEX

![StreamAPI Banner](https://placehold.co/800x400/68A063/FFFFFF?text=StreamAPI+Backend)

---

## 📋 Overview

This API serves as the backend for a video streaming platform. It handles user authentication, content management, subscription tiers, and analytics — all while maintaining high performance, security, and scalability.

### Core Features

- 🔐 **JWT-based authentication** with refresh tokens
- 👤 **Role-based authorization** (Admin, Creator, Viewer)
- 📹 **Video content CRUD** with metadata and thumbnails
- 💳 **Subscription management** with Stripe integration
- 📊 **Analytics endpoints** for view counts and engagement
- 🔍 **Full-text search** with Elasticsearch
- ⚡ **Redis caching** for performance optimization
- 📝 **Request logging** with Winston

---

## 🛠 Tech Stack

| Category | Technology |
|----------|-----------|
| Runtime | Node.js 20+ |
| Framework | Express.js |
| Language | TypeScript |
| Database | PostgreSQL + Prisma ORM |
| Cache | Redis |
| Search | Elasticsearch |
| Testing | Jest + Supertest |
| Validation | Zod |
| Documentation | Swagger/OpenAPI |

---

## 🚀 Quick Start

```bash
# Clone repository
git clone https://github.com/yourusername/streamapi
cd streamapi

# Install dependencies
npm install

# Setup environment variables
cp .env.example .env

# Run database migrations
npx prisma migrate dev

# Seed database
npm run seed

# Start development server
npm run dev

# Run tests
npm test

# Build for production
npm run build
```

---

## 📐 Architecture

```
src/
├── config/           # Configuration files
│   ├── database.ts
│   └── redis.ts
├── controllers/      # Request handlers
│   ├── auth.controller.ts
│   ├── video.controller.ts
│   └── user.controller.ts
├── middleware/       # Express middleware
│   ├── auth.middleware.ts
│   ├── validation.middleware.ts
│   └── error.middleware.ts
├── models/           # Prisma models
├── routes/           # API routes
│   ├── auth.routes.ts
│   ├── video.routes.ts
│   └── user.routes.ts
├── services/         # Business logic
│   ├── auth.service.ts
│   ├── video.service.ts
│   └── cache.service.ts
├── utils/            # Helper functions
│   ├── jwt.utils.ts
│   └── logger.ts
├── validators/       # Zod schemas
│   └── user.schema.ts
└── app.ts            # Express app setup
```

---

## 💻 Code Examples

### Express Route with Middleware

```typescript
// routes/video.routes.ts
import { Router } from 'express'
import * as videoController from '../controllers/video.controller'
import { authenticate, authorize } from '../middleware/auth.middleware'
import { validate } from '../middleware/validation.middleware'
import { videoSchema } from '../validators/video.schema'

const router = Router()

// Public routes
router.get('/videos', videoController.getAll)
router.get('/videos/:id', videoController.getById)

// Protected routes - requires authentication
router.post(
  '/videos',
  authenticate,
  authorize(['CREATOR', 'ADMIN']),
  validate(videoSchema),
  videoController.create
)

router.put(
  '/videos/:id',
  authenticate,
  authorize(['CREATOR', 'ADMIN']),
  validate(videoSchema),
  videoController.update
)

router.delete(
  '/videos/:id',
  authenticate,
  authorize(['ADMIN']),
  videoController.remove
)

export default router
```

### Service Layer with Caching

```typescript
// services/video.service.ts
import { prisma } from '../config/database'
import { redis } from '../config/redis'
import type { Video, CreateVideoDto } from '../types'

export class VideoService {
  private static readonly CACHE_TTL = 3600 // 1 hour

  async findAll(page = 1, limit = 20): Promise<Video[]> {
    const cacheKey = `videos:page:${page}:limit:${limit}`

    // Check cache first
    const cached = await redis.get(cacheKey)
    if (cached) return JSON.parse(cached)

    // Fetch from database
    const videos = await prisma.video.findMany({
      skip: (page - 1) * limit,
      take: limit,
      orderBy: { createdAt: 'desc' },
      include: {
        creator: {
          select: { id: true, username: true, avatar: true }
        }
      }
    })

    // Cache the result
    await redis.setex(cacheKey, VideoService.CACHE_TTL, JSON.stringify(videos))

    return videos
  }

  async create(userId: string, data: CreateVideoDto): Promise<Video> {
    const video = await prisma.video.create({
      data: {
        ...data,
        creatorId: userId
      },
      include: { creator: true }
    })

    // Invalidate cache
    await this.invalidateCache()

    return video
  }

  private async invalidateCache() {
    const keys = await redis.keys('videos:*')
    if (keys.length > 0) {
      await redis.del(...keys)
    }
  }
}
```

### JWT Authentication Middleware

```typescript
// middleware/auth.middleware.ts
import { Request, Response, NextFunction } from 'express'
import jwt from 'jsonwebtoken'
import { prisma } from '../config/database'
import { UnauthorizedError } from '../utils/errors'

interface JwtPayload {
  userId: string
  role: string
}

export async function authenticate(
  req: Request,
  res: Response,
  next: NextFunction
) {
  try {
    const token = req.headers.authorization?.split(' ')[1]

    if (!token) {
      throw new UnauthorizedError('No token provided')
    }

    const decoded = jwt.verify(token, process.env.JWT_SECRET!) as JwtPayload

    const user = await prisma.user.findUnique({
      where: { id: decoded.userId },
      select: { id: true, role: true, email: true }
    })

    if (!user) {
      throw new UnauthorizedError('Invalid token')
    }

    req.user = user
    next()
  } catch (error) {
    next(new UnauthorizedError('Authentication failed'))
  }
}

export function authorize(roles: string[]) {
  return (req: Request, res: Response, next: NextFunction) => {
    if (!req.user || !roles.includes(req.user.role)) {
      return next(new UnauthorizedError('Insufficient permissions'))
    }
    next()
  }
}
```

### Integration Test Example

```typescript
// tests/video.test.ts
import request from 'supertest'
import app from '../src/app'
import { prisma } from '../src/config/database'

describe('Video API', () => {
  let authToken: string

  beforeAll(async () => {
    // Setup test user and get auth token
    const response = await request(app)
      .post('/api/auth/register')
      .send({
        email: 'test@example.com',
        password: 'Password123!',
        username: 'testuser'
      })
    authToken = response.body.token
  })

  afterAll(async () => {
    await prisma.$disconnect()
  })

  describe('GET /api/videos', () => {
    it('should return paginated videos', async () => {
      const response = await request(app)
        .get('/api/videos')
        .expect(200)

      expect(response.body).toHaveProperty('data')
      expect(Array.isArray(response.body.data)).toBe(true)
    })
  })

  describe('POST /api/videos', () => {
    it('should create a video with auth', async () => {
      const response = await request(app)
        .post('/api/videos')
        .set('Authorization', `Bearer ${authToken}`)
        .send({
          title: 'Test Video',
          description: 'Test description',
          url: 'https://example.com/video.mp4'
        })
        .expect(201)

      expect(response.body).toHaveProperty('id')
      expect(response.body.title).toBe('Test Video')
    })

    it('should fail without auth', async () => {
      await request(app)
        .post('/api/videos')
        .send({ title: 'Test' })
        .expect(401)
    })
  })
})
```

---

## 📊 API Endpoints

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | /api/auth/register | Register new user | ❌ |
| POST | /api/auth/login | Login user | ❌ |
| POST | /api/auth/refresh | Refresh access token | ❌ |
| GET | /api/videos | List all videos | ❌ |
| GET | /api/videos/:id | Get video by ID | ❌ |
| POST | /api/videos | Create new video | ✅ |
| PUT | /api/videos/:id | Update video | ✅ |
| DELETE | /api/videos/:id | Delete video | ✅ Admin |
| GET | /api/users/me | Get current user | ✅ |

---

## 🔒 Security Features

- ✅ **JWT authentication** with access & refresh tokens
- ✅ **Password hashing** with bcrypt
- ✅ **Rate limiting** to prevent abuse
- ✅ **Helmet.js** for security headers
- ✅ **CORS configuration** for allowed origins
- ✅ **Input validation** with Zod schemas
- ✅ **SQL injection protection** via Prisma ORM

---

## ⚡ Performance Optimizations

- Redis caching for frequently accessed data
- Database connection pooling
- Pagination on all list endpoints
- Gzip compression for responses
- Lazy loading of related entities

---

## 📝 API Documentation

Interactive API documentation is available via Swagger UI:

```bash
# Start server
npm run dev

# Visit http://localhost:3000/api-docs
```

---

## 🧪 Test Coverage

| Category | Coverage |
|----------|----------|
| Overall | 89% |
| Controllers | 92% |
| Services | 95% |
| Middleware | 88% |
| Utils | 100% |

---

## 🐳 Docker Support

```bash
# Build image
docker build -t streamapi .

# Run with docker-compose
docker-compose up -d

# Stop services
docker-compose down
```

---

## 🚀 Deployment

The API can be deployed to:

- **Railway** — One-click deployment with database provisioning
- **Render** — Auto-deployment from GitHub
- **AWS EC2** — Full control with custom configuration
- **DigitalOcean App Platform** — Managed deployment

---

## 💭 Design Decisions

Key architectural choices:

- **Layered architecture** — Clear separation between routes, controllers, services
- **Service layer pattern** — Business logic isolated from HTTP concerns
- **Repository pattern** — Database access abstracted via Prisma
- **Dependency injection** — Loose coupling for testability
- **Error handling** — Centralized error middleware with custom error classes

---

## 📈 Future Enhancements

- [ ] WebSocket support for real-time features
- [ ] Message queue (Bull/Redis) for background jobs
- [ ] GraphQL API alongside REST
- [ ] Monitoring with Prometheus & Grafana
- [ ] CI/CD pipeline with GitHub Actions

---

## 📄 License

MIT © 2025

---

> *"Clean architecture and solid testing create maintainable systems that scale."*
