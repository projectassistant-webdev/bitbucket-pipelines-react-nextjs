# React/Next.js Bitbucket Pipeline Template

Production-ready Bitbucket Pipelines configuration for React and Next.js applications with comprehensive testing, security scanning, and deployment automation.

## 🚀 Features

### ✅ **Quality Assurance**
- **TypeScript** compilation checking
- **ESLint** with detailed error reporting
- **Prettier** code formatting validation
- **Unit & Integration Tests** with Jest/Vitest
- **E2E Testing** with Playwright (Chrome, Firefox, Safari)
- **Code Coverage** with 80% threshold enforcement

### 🔒 **Security & Compliance**  
- **Dependency vulnerability scanning** with npm/yarn/pnpm audit
- **Secret detection** (basic pattern matching)
- **Container security scanning** with Trivy
- **Branch protection** with quality gates

### 🐳 **Deployment & Infrastructure**
- **Multi-stage Docker builds** optimized for production
- **Multiple deployment targets**: Vercel, Netlify, SSH
- **Environment-specific deployments** (staging/production)
- **Health checks** and rollback capabilities

### ⚡ **Performance Optimization**
- **Parallel job execution** for faster builds
- **Intelligent caching** (Node.js, Yarn, pnpm, Playwright, Next.js)
- **Test sharding** for large test suites
- **Build size analysis** and monitoring

## 📋 Prerequisites

### Package Manager Support
This template automatically detects and supports:
- **npm** (package-lock.json)
- **Yarn** (yarn.lock) 
- **pnpm** (pnpm-lock.yaml)

### Required Scripts in package.json
```json
{
  "scripts": {
    "build": "next build",           // or "vite build"
    "start": "next start",           // or "vite preview"
    "dev": "next dev",              // or "vite dev"
    "test": "jest",                 // or "vitest run"
    "lint": "eslint . --ext .ts,.tsx,.js,.jsx",
    "format:check": "prettier --check **/*.{ts,tsx,js,jsx,json,css,md}"
  }
}
```

### Testing Framework Support
- **Jest** with React Testing Library
- **Vitest** (auto-detected via config file)
- **Playwright** for E2E testing

## 🛠️ Quick Setup

### 1. Copy Template Files
```bash
# Copy the main pipeline configuration  
cp bitbucket-pipelines.yml /path/to/your/project/

# Copy supporting configuration files
cp package.json /path/to/your/project/         # Example dependencies
cp jest.config.js /path/to/your/project/       # Jest configuration
cp playwright.config.ts /path/to/your/project/ # Playwright configuration
cp Dockerfile /path/to/your/project/           # Docker configuration
```

### 2. Configure Repository Variables
In your Bitbucket repository settings, add these variables:

#### **Deployment Variables (Optional)**
```bash
# Vercel Deployment
VERCEL_TOKEN=your_vercel_token

# Netlify Deployment  
NETLIFY_TOKEN=your_netlify_token

# SSH Deployment
STAGING_SSH_HOST=staging.yourapp.com
PRODUCTION_SSH_HOST=app.yourapp.com
PRODUCTION_URL=https://app.yourapp.com

# Docker Registry
DOCKER_REGISTRY=your-registry.com
DOCKER_USERNAME=your_username
DOCKER_PASSWORD=your_password
```

### 3. Update Configuration Files
Customize the template files for your specific project:

**`package.json`** - Add your project dependencies
**`jest.config.js`** - Configure test settings
**`playwright.config.ts`** - Set up E2E test configuration
**`Dockerfile`** - Customize container build

### 4. Commit and Push
```bash
git add bitbucket-pipelines.yml
git commit -m "Add Bitbucket Pipelines configuration"
git push origin main
```

## 📊 Pipeline Overview

### **Default Branch (main/develop)**
```mermaid
graph LR
    A[📦 Install] --> B{Parallel Jobs}
    B --> C[🔍 Quality Checks]
    B --> D[🔒 Security Audit]
    C --> E[🧪 Unit Tests]
    D --> E
    E --> F[🏗️ Build App]
    F --> G[🎭 E2E Tests]
    G --> H[🐳 Docker Build]
    H --> I[🚀 Deploy]
```

### **Pull Requests**
```mermaid
graph LR
    A[📦 Install] --> B{Parallel Jobs}
    B --> C[🔍 Quality Checks]
    B --> D[🔒 Security Audit]
    C --> E[🧪 Unit Tests]
    D --> E
    E --> F[🏗️ Build App]
    F --> G[🎭 Smoke Tests]
```

## 🔧 Customization Options

### **Environment-Specific Configuration**
The pipeline supports different behaviors based on branches:

- **`main`** → Production deployment (manual trigger)
- **`develop`** → Staging deployment (manual trigger) 
- **`hotfix/*`** → Emergency production deployment
- **`feature/*`** → Full testing without deployment
- **Pull Requests** → Reduced E2E testing for speed

### **Custom Pipeline Triggers**
```yaml
# Add to your bitbucket-pipelines.yml
custom:
  performance-audit:
    - step: # Performance testing with Lighthouse
  security-deep-scan:
    - step: # Enhanced security scanning
  database-migration:
    - step: # Database migration testing
```

### **Scaling Configuration**
Adjust job sizes based on your project needs:
```yaml
steps:
  - step:
      size: 2x  # Standard (4GB RAM, 2 CPU cores)
      # size: 4x  # Large (8GB RAM, 4 CPU cores) 
      # size: 8x  # Extra Large (16GB RAM, 8 CPU cores)
```

## 🚨 Troubleshooting

### **Common Issues**

**❌ "Module not found" errors**
```yaml
# Ensure artifacts are properly passed between steps
artifacts:
  - node_modules/**
  - .next/**
```

**❌ E2E tests failing**
```yaml 
# Increase wait time for app startup
script:
  - npm start &
  - sleep 30  # Increase from default 20s
  - curl -f http://localhost:3000
```

**❌ Coverage threshold failures**
```bash
# Adjust coverage thresholds in jest.config.js
coverageThreshold: {
  global: {
    lines: 70,        # Reduce from 80 if needed
    functions: 70,
    branches: 70,
    statements: 70
  }
}
```

**❌ Build timeout issues**
```yaml
# Increase step timeout
- step:
    name: Build Application
    max-time: 20      # Default is 120 minutes
```

### **Performance Optimization**

**🚀 Faster Builds**
- Enable all relevant caches
- Use `npm ci` instead of `npm install`
- Run tests in parallel when possible
- Use smaller Docker base images

**💾 Cache Optimization**
```yaml
caches:
  - node           # npm/yarn packages  
  - nextjs         # Next.js build cache
  - playwright     # Playwright browsers
```

## 📈 Monitoring & Metrics

The pipeline generates several artifacts for monitoring:
- **`eslint-report.json`** - Code quality metrics
- **`junit-results.xml`** - Test results
- **`coverage/lcov.info`** - Coverage reports
- **`lighthouse-report.json`** - Performance metrics
- **`playwright-report/`** - E2E test results

## 🔗 Related Templates

- **[WordPress VIP Template](../wordpress-vip/)** - WordPress development
- **[Node.js Docker Template](../nodejs-docker/)** - API development
- **[Python FastAPI Template](../python-fastapi/)** - Python web services

## 📄 License

MIT License - Use freely in your projects.

---

**Maintained by Project Assistant** • Last Updated: September 2025