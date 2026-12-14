# McMasterful Books — BDV 103 Assignment 8

This project builds on the Assignment 7 microservices and packages the services as Docker images.

## Services and images

| Service | Dockerfile | Published image |
| --- | --- | --- |
| Catalogue API | `services/catalogue/Dockerfile` | `ghcr.io/silviascalambra-mcmaster/bvd-103-assignment-5/catalogue` |
| Warehouse API | `services/warehouse/Dockerfile` | `ghcr.io/silviascalambra-mcmaster/bvd-103-assignment-5/warehouse` |
| Orders API | `services/orders/Dockerfile` | `ghcr.io/silviascalambra-mcmaster/bvd-103-assignment-5/orders` |
| Swagger docs | `services/swagger/Dockerfile` | `ghcr.io/silviascalambra-mcmaster/bvd-103-assignment-5/swagger` |
| McMasterful Books UI + adapter | `frontend/Dockerfile` | `ghcr.io/silviascalambra-mcmaster/bvd-103-assignment-5/frontend` |

The frontend Dockerfile extends the course-provided public McMasterful Books image and adds this repository's `adapter/` directory. Nginx routes `/` to the UI and routes `/books`, `/warehouse`, `/orders`, and `/docs` to their corresponding services.

## Build and run locally

Prerequisites: Docker Desktop with Docker Compose.

```bash
docker compose up --build
```

Open `http://localhost:8080` for the website and `http://localhost:8080/docs` for Swagger. RabbitMQ management is available at `http://localhost:15672`.

The adapter uses `window.location.origin` so browser requests use the same host and port as the website instead of a hard-coded localhost address.

## Publish images

The GitHub Actions workflow `.github/workflows/publish-images.yml` builds and publishes all five images to GitHub Container Registry on every branch push and on pushes of tags matching `assignment-8*`. It uses the repository's `GITHUB_TOKEN` with `packages: write`; no personal access token is required.

Each image receives branch/tag metadata and a commit-SHA tag. When the `assignment-8` tag is pushed, the images receive the matching `assignment-8` tag.

## Run the published production images

After the workflow has successfully published the images, copy `.env.example` to `.env` and set `IMAGE_TAG` to the tag you want to run (for example `assignment-8`).

```bash
docker compose -f production.docker-compose.yaml pull
docker compose -f production.docker-compose.yaml up -d
```

Then open `http://localhost:8080`. To stop:

```bash
docker compose -f production.docker-compose.yaml down
```

## Environment configuration

The API containers read connection settings from environment variables:
- `MONGO_URI` — service-specific MongoDB connection string.
- `RABBITMQ_URL` — RabbitMQ connection string.
- `CATALOGUE_URL` — catalogue API URL used for the permitted startup synchronization.
- `PORT` — service listening port.

The Compose files supply container-network values. Do not use `localhost` for service-to-service container connections.

## Quality checks

```bash
npm install
npm run generate
npm run typecheck
npm run lint
npm run format:check
```

## Submission checklist

1. Push the completed project to the existing GitHub repository.
2. Confirm the `Build and publish Docker images` workflow succeeds.
3. Confirm all five images are visible in GitHub Packages.
4. Pull and run the production Compose file using the published `assignment-8` images.
5. Test the website, `/books`, `/warehouse`, `/orders`, and `/docs`.
6. Create a GitHub release with tag `assignment-8`.
7. Put the repository URL and release URL in one `.txt` file and submit that single file to Avenue to Learn.

The production Compose file uses the lowercase GitHub Container Registry namespace matching the existing repository. If the GitHub repository owner or repository name changes, update the image names in both the workflow and production Compose file.
