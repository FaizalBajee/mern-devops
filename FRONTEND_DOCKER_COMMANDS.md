# Docker Frontend Commands Reference

## Rebuild & Restart Container

### Complete Rebuild Command
```bash
cd "F:\LinkedIn\Dockerized MERN App with CICD Pipeline\mern-devops-showcase\frontend" ; docker rm -f react-frontend ; docker build -t my-react-frontend . ; docker run -d -p 3000:80 --name react-frontend my-react-frontend
```

### Broken Down Steps

#### 1. Navigate to Frontend Directory
```bash
cd "F:\LinkedIn\Dockerized MERN App with CICD Pipeline\mern-devops-showcase\frontend"
```
- Changes to the frontend folder where the Dockerfile is located

#### 2. Remove Old Container
```bash
docker rm -f react-frontend
```
- **Flags:**
  - `-f` = Force remove (stops and removes the container)
- **Purpose:** Clears out any existing container with the same name to avoid conflicts
- **Note:** If container doesn't exist, this command will error but that's okay

#### 3. Rebuild Docker Image
```bash
docker build -t my-react-frontend .
```
- **Flags:**
  - `-t` = Tag/name the image
- **Purpose:** 
  - Runs `npm install` to get dependencies
  - Runs `npm run build` to create optimized production build
  - Copies dist files to nginx container
- **Takes:** ~10-15 seconds on first run, ~2-3 seconds on subsequent runs (due to Docker caching)

#### 4. Start New Container
```bash
docker run -d -p 3000:80 --name react-frontend my-react-frontend
```
- **Flags:**
  - `-d` = Detached mode (runs in background)
  - `-p 3000:80` = Port mapping (host:container)
  - `--name` = Container name for reference
- **Purpose:** Launches the nginx server serving your React app
- **Access:** http://localhost:3000

---

## Individual Commands Reference

### Check Container Status
```bash
docker ps --filter "name=react-frontend"
```
Shows running containers matching the name "react-frontend"

### Stop Container
```bash
docker stop react-frontend
```
Gracefully stops the running container

### Start Existing Container
```bash
docker start react-frontend
```
Restarts a stopped container without rebuilding

### Restart Container
```bash
docker restart react-frontend
```
Stops and immediately restarts the container

### View Container Logs
```bash
docker logs react-frontend
```
Shows container output for debugging

### View Live Logs
```bash
docker logs -f react-frontend
```
- `-f` = Follow/tail logs in real-time
- Press `Ctrl+C` to exit

### Remove Container Permanently
```bash
docker rm -f react-frontend
```
Removes the container completely

### Remove Image
```bash
docker rmi my-react-frontend
```
Removes the Docker image (not the container)

### List All Images
```bash
docker images
```
Shows all Docker images on your system

---

## Common Workflows

### Development Workflow (Update Code)
```bash
# 1. Edit your code in src/App.jsx or other files
# 2. Rebuild and restart:
docker rm -f react-frontend
docker build -t my-react-frontend .
docker run -d -p 3000:80 --name react-frontend my-react-frontend

# 3. Hard refresh browser: Ctrl+F5 or Cmd+Shift+R
```

### Quick Restart (No Code Changes)
```bash
docker restart react-frontend
```

### Troubleshoot
```bash
# Check if running
docker ps --filter "name=react-frontend"

# View logs
docker logs react-frontend

# View live logs
docker logs -f react-frontend
```

---

## Dockerfile Build Stages

The current Dockerfile uses a **multi-stage build**:

1. **Build Stage** (node:22-alpine)
   - Installs dependencies: `npm install`
   - Compiles React app: `npm run build`
   - Creates `/app/dist` production files

2. **Production Stage** (nginx:alpine)
   - Copies dist files into nginx
   - Serves app on port 80 (mapped to host port 3000)
   - Lightweight final image

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Container name already in use | `docker rm -f react-frontend` |
| App shows old version | Clear browser cache + hard refresh (Ctrl+F5) |
| Port 3000 already in use | `docker run -d -p 3001:80 --name react-frontend my-react-frontend` (use 3001) |
| Build fails | Check logs: `docker logs react-frontend` |
| Container won't start | Verify image exists: `docker images` |

---

**Last Updated**: January 25, 2026
**Frontend Port**: 3000
**Container Name**: react-frontend
**Image Name**: my-react-frontend
