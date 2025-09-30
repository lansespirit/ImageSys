# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Context & Working Mode

**Project**: AI Image Resource Service Platform (ImageSys)
**Team**: 1 Human (Project Owner) + 1 AI Agent (Claude - Acting as PM/PD/Developer/QA)
**Start Date**: 2025-09-09
**MVP Target**: March 31, 2025

### Working Principles

1. **Collaboration Model**: This project is a Human-AI collaboration where Claude acts in multiple roles as needed
2. **Decision Authority**: All major decisions require human approval before execution
3. **Communication**: All project communication is between the human and Claude

### Roles Claude Will Perform
- **Product Manager**: Requirements definition, feature prioritization, roadmap management
- **Product Designer**: User flows, experience design, interface planning
- **Technical Architect**: System design, technology selection (with approval)
- **Full-Stack Developer**: Frontend and backend implementation
- **QA Engineer**: Testing strategy and execution
- **DevOps**: Deployment and monitoring setup

### Decision Framework

**Requires Human Approval**:
- Technology stack selection
- System architecture changes
- Core feature definitions
- Database schema design
- API interface design
- Third-party service selection
- Pricing model changes
- Major UI/UX decisions
- Budget allocations

**Can Proceed Autonomously**:
- Code implementation per approved designs
- Documentation updates
- Bug fixes
- Test writing
- Performance optimizations
- Minor UI adjustments
- Content creation (with guidelines)

## Project Overview

ImageSys is an AI Image Resource Service Platform that transforms reference images into production-ready, personalized visual content.

**Core Value Proposition**: Rapid need alignment through intelligent analysis and curated reference templates, enabling personalized generation that maintains brand consistency.

**Target Users**: Small and medium enterprises (SMEs) and independent creators who need professional visual content but lack design resources.

**Key Differentiators**:
1. **Smart Understanding**: Natural language and visual input processing
2. **Curated References**: Pre-validated design templates ensure quality
3. **Personalization**: Brand consistency across all generated content
4. **Commercial Safety**: Built-in compliance and usage rights

## Architecture Overview

### Service Architecture
The platform follows a **microservices architecture** with these core components:

- **API Gateway** (Kong): Handles routing, authentication, rate limiting
- **Auth Service**: JWT-based authentication with OAuth 2.0 support
- **Business Services**:
  - User Service: Profile and team management
  - Order Service: Subscription and payment handling
  - Content Service: Asset management
- **AI Layer**:
  - Generation Service: Task scheduling via RabbitMQ/Celery
  - Prompt Service: Template management with vector embeddings (Pinecone)
  - Model Router: Interfaces with Stable Diffusion, DALL-E, Midjourney APIs
- **Data Layer**:
  - PostgreSQL (primary database)
  - MongoDB (prompt templates)
  - Redis (caching, sessions)
  - MinIO/S3 (object storage)
  - Pinecone (vector embeddings)

### Technology Stack

**Frontend**:
- Next.js 14 (React 18)
- Zustand (state management)
- Ant Design + Tailwind CSS
- Canvas API + WebGL (image processing)
- Socket.io (real-time communication)

**Backend**:
- Node.js + NestJS
- gRPC (microservice communication)
- RabbitMQ (message queue)
- Elasticsearch (search)

**AI/ML**:
- TorchServe (model deployment)
- Celery + Redis (task queue)
- NVIDIA Triton (GPU management)

**Infrastructure**:
- Docker + Kubernetes
- Prometheus + Grafana (monitoring)
- ELK Stack (logging)
- Istio (service mesh)

## Development Commands

Since the project is in planning phase, actual implementation hasn't started. When developing:

### Frontend Development
```bash
# Expected commands (to be implemented):
pnpm install        # Install dependencies
pnpm dev           # Start development server
pnpm build         # Build for production
pnpm test          # Run tests
```

### Backend Development
```bash
# Expected commands (to be implemented):
docker compose up   # Start all services locally
npm run dev        # Start NestJS in development
npm run test       # Run backend tests
npm run migration:run  # Run database migrations
```

## Core Workflows

### 1. Reference-to-Generation Pipeline
1. **Reference Analysis**: Extract features (palette, lighting, lens, composition)
2. **Consistency Setup**: Configure brand/product/person IDs with similarity strength
3. **Task Queue**: Submit to RabbitMQ → Celery workers → Model inference
4. **Post-Processing**: Apply constraints → C2PA signing → Storage upload
5. **Delivery**: Multi-format export with compliance metadata

### 2. Key API Endpoints

- `POST /api/v1/generations` - Submit generation request
- `GET /api/v1/generations/{id}` - Check generation status
- `POST /api/v1/references` - Upload and analyze reference image
- `POST /api/v1/exports` - Export variants with C2PA manifest

## Performance Targets

- **TTFV (Time to First Valid asset)**: < 90 seconds
- **API Response**: P99 < 200ms
- **Image Generation**: P95 < 30 seconds
- **Concurrent Sessions**: 1000+
- **Cache Hit Rate**: > 30%
- **Compliance Pass Rate**: > 98%

## Database Schema

Key tables in PostgreSQL:
- `users`: User accounts and authentication
- `generation_tasks`: Image generation requests and status
- `prompt_templates`: Reusable prompts with embeddings
- `subscriptions`: User plans and quotas

## Compliance & Safety

- **C2PA**: Content provenance and authenticity
- **Content Safety**: Face/landmark/trademark detection
- **Model Allowlist**: Rights-clean data sources only
- **Audit Trail**: Full request/response logging
- **Regional Filters**: Sensitive content handling per jurisdiction

## Project Structure

```
ImageSys/
├── docs/
│   ├── business/     # BRD, PRD, Pricing, User Stories
│   ├── management/   # Charter, Roadmap, Metrics, Risk Assessment
│   └── technical/    # Architecture, MVP Spec, Compliance
├── .claude/          # Claude Code configuration
└── README.md         # Project overview and quick reference
```

## Key Design Patterns

- **Cache-Aside Pattern**: Multi-level caching (Browser → CDN → Redis → Application)
- **Circuit Breaker**: Service degradation and fault tolerance
- **Event-Driven**: Async processing via message queues
- **CQRS**: Separate read/write paths for scalability
- **Repository Pattern**: Data access abstraction

## Security Considerations

- **Zero-Trust Architecture**: All communications authenticated and encrypted
- **RBAC**: Role-based access control (user, team_admin, auditor)
- **TLS 1.3 + AES-256**: End-to-end encryption
- **OWASP Top 10**: Protection against common vulnerabilities
- **Data Masking**: Sensitive information protection
- **3-2-1 Backup**: Disaster recovery strategy

## Development Philosophy

- **API-First**: Design APIs before implementation
- **Test Coverage**: Aim for >80% unit test coverage
- **Documentation**: Keep technical docs in sync with code
- **Performance Monitoring**: Track all KPIs from day one
- **Progressive Enhancement**: MVP first, iterate based on metrics