# Docker Build Troubleshooting Guide

## Frontend Build Issues - Resolved

### Issues Encountered

#### 1. **Dockerfile Casing Warning**
- **Error**: `FromAsCasing: 'as' and 'FROM' keywords' casing do not match (line 3)`
- **Cause**: The `as` keyword in the multi-stage build was lowercase, while `FROM` was uppercase
- **Solution**: Changed `FROM node:18-alpine as build` to `FROM node:18-alpine AS build`
- **Best Practice**: Docker linter expects consistent casing - use uppercase for all Dockerfile keywords

#### 2. **Build Failure: npm run build Exit Code 1**
- **Error**: `process "/bin/sh -c npm run build" did not complete successfully: exit code: 1`
- **Root Cause**: Node.js version incompatibility
  - Docker image was using **Node 18.20.8**
  - Vite 7.3.1 requires **Node 20.19+ or 22.12+**
  - The build failed with: `crypto.hash is not a function` when Vite tried to process assets
- **Solution**: Updated base image from `node:18-alpine` to `node:22-alpine`
- **Why Node 22?**: 
  - Long-term support (LTS) version
  - Fully compatible with Vite 7.x
  - Provides better Node.js crypto APIs
  - Recommended for production builds

### Changes Made

**File**: `frontend/Dockerfile`

```dockerfile
# BEFORE
FROM node:18-alpine as build

# AFTER
FROM node:22-alpine AS build
```

### Verification

The build now completes successfully:
```
[+] Building 44.9s (14/14) FINISHED
=> exporting to docker.io/library/my-react-frontend:latest
```

### Prevention Tips

1. **Check Vite Version Requirements**: Always verify your Vite version's Node.js requirements
   - `npm list vite` to check installed version
   - Check package.json for version constraints

2. **Use LTS Node Versions**: Prefer stable Node versions for Docker builds
   - Node 22 LTS (current as of Jan 2026)
   - Node 20 LTS (previous)

3. **Enable Verbose Output**: For debugging, use `--verbose` flags:
   ```dockerfile
   RUN npm install --verbose
   RUN npm run build --verbose
   ```

4. **Test Locally First**: 
   - Verify `npm run build` works on your local machine before Dockerizing
   - Check that all assets in `public/` are referenced correctly

5. **Use .dockerignore**: Exclude unnecessary files to speed up builds:
   ```
   node_modules
   .git
   .gitignore
   README.md
   .env
   dist
   ```

### Current Frontend Dockerfile

```dockerfile
# Build stage
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install --verbose
COPY . .
RUN npm run build --verbose

# Production stage
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
```

### Related Files
- `frontend/package.json` - Build script: `"build": "vite build"`
- `frontend/vite.config.js` - Vite configuration
- `frontend/public/vite.svg` - Asset referenced in build

### Command to Build
```bash
cd frontend
docker build -t my-react-frontend .
```

---
**Last Updated**: January 25, 2026
**Status**: ✅ Resolved
