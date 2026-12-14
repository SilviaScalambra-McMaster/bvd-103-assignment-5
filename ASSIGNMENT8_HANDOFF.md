# Assignment 8 handoff / final checks

This project package is prepared from the supplied Assignment 7 ZIP. It contains Dockerfiles for the three APIs, Swagger, and the course-provided front-end image with the adapter copied into it; a production Compose file; and a GitHub Actions image-publishing workflow.

## Important verification status

The files were inspected and updated, but Docker images were NOT built or run in this environment. GitHub Actions was NOT executed, no images were pushed to GHCR, and no GitHub release was created. Do not claim these checks passed until you perform them.

## Local validation

1. Open the extracted project folder in VS Code.
2. Run `npm install`.
3. Run `npm run generate`.
4. Run `npm run typecheck`, `npm run lint`, and `npm run format:check`.
5. Run `docker compose up --build`.
6. Check the front-end at `http://localhost:8080`, APIs and docs, and review container logs.

## Publish and production test

1. Push the files to `main` in the existing repository.
2. In GitHub, open Actions and wait for all five image-publishing matrix jobs to succeed.
3. Confirm the five `assignment-8` images are published under Packages.
4. Copy `.env.example` to `.env` and set `IMAGE_TAG=assignment-8`.
5. Run `docker compose -f production.docker-compose.yaml pull`.
6. Run `docker compose -f production.docker-compose.yaml up -d`.
7. Test the front-end and API paths through Nginx.
8. Only after the image publishing and production test succeed, create/publish the GitHub release tagged `assignment-8`.

## Avenue submission file

Create `Assignment8_Submission.txt` containing:

Repository: https://github.com/SilviaScalambra-McMaster/bvd-103-assignment-5
Release tag: assignment-8
Release URL: https://github.com/SilviaScalambra-McMaster/bvd-103-assignment-5/releases/tag/assignment-8

Submit that one `.txt` file to the Assignment 8 folder in Avenue. Keep the ZIP as your backup.
