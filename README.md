# S13 Training Camps

A self-contained student training website that runs as one Docker container.

## Single-container architecture

The `app` container provides everything:

- Responsive HTML, CSS, and JavaScript website
- Course catalog API
- Student registration and login API
- Enrollment API
- File-based demo persistence through the `s13-training-camps-data` Docker volume

The application uses only the Node.js standard library and has no package dependencies. The container listens internally on port `8080` (as the non-root `node` user) and is published on host port `80` (`-p 80:8080`), serving the site at <http://localhost>. CI builds the image on every branch push and tags it with the full Git commit SHA; pushes to `develop` also publish `latest` to `pusebastine/s13-training-camps`.

## Tools used

- HTML5, CSS3, and vanilla JavaScript
- Node.js 22
- Docker
- GitHub Actions
- Git and curl

## Run

```bash
docker build -t s13-training-camps:latest .
docker volume create s13-training-camps-data
docker run -d --name s13-training-camps --restart unless-stopped -p 80:8080 -v s13-training-camps-data:/data s13-training-camps:latest
```

Open <http://localhost>.

## Verify

```bash
docker ps --filter name=s13-training-camps
curl http://localhost/health
curl http://localhost/api/courses
```

## Stop

```bash
docker rm -f s13-training-camps
```

Use `docker volume rm s13-training-camps-data` only when you intentionally want to delete saved demo users and enrollments.

## CI/CD

`.github/workflows/docker-build.yml` builds the image on every branch push using GitHub's hosted `ubuntu-latest` runner. Each run displays the tag, image ID, size, and creation time in the job log and run summary. Pushes to `develop` publish both the full commit SHA tag and `latest` to `pusebastine/s13-training-camps`. The workflow authenticates as `pusebastine` using a Docker Hub Read & Write access token stored in the `DOCKERHUB_TOKEN` repository Actions secret. GitHub Actions usage may be subject to account-specific included minutes and limits.
