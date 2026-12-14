![Cloud Guard Go Backend](docs/cover.svg)

# Cloud Guard — Go Backend

Go/Fiber backend service that stores uploaded files through a Telegram MTProto client.

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Fiber](https://img.shields.io/badge/Fiber-00ACD7?style=for-the-badge&logo=go&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

## Overview

This service is the backend component of Cloud Guard. `main.go` starts a Fiber HTTP server (app name “Telegram Drive Worker (Go)”), initialises a Telegram client from the `tgclient` package, enables CORS, and registers upload, download, and delete route groups from the `api` package. A health-check route at `GET /` returns a JSON status response.

## Key features

- Chunked file uploads via `POST /api/upload-chunk`, with chunks assembled on disk before the completed file is sent to Telegram as a document.
- Upload management endpoints for cancellation (`POST /api/upload-cancel`), per-upload status (`GET /api/upload-status/:upload_id`), and active-upload statistics (`GET /api/upload-stats`).
- Thumbnail upload support via `POST /api/upload-thumbnail`.
- Download and delete route groups are registered at startup (`api.SetupDownloadRoutes`, `api.SetupDeleteRoutes`).
- A 2 GB maximum assembled-file size is enforced in the upload handler.
- Temporary upload cleanup after successful finalisation.
- Configurable port through the `PORT` environment variable (defaults to `8000`), with optional `.env` loading via godotenv.
- Multi-stage Docker build producing a small Alpine runtime image; the Dockerfile is written with Render deployment in mind.

## Tech stack

- **Language:** Go (module `backend-go`; `go.mod` declares Go 1.26.1)
- **HTTP framework:** Fiber v2
- **Telegram client:** gotd/td (MTProto)
- **Configuration:** godotenv (`.env`) and environment variables
- **Deployment:** Docker (Alpine-based images)

## Project structure

```text
.
├── main.go          # Server entry point: Telegram client, CORS, routes, health check
├── api/
│   ├── upload.go    # Chunked uploads, status/stats, cancellation, thumbnails
│   ├── download.go  # Download routes
│   └── delete.go    # Delete routes
├── tgclient/
│   └── client.go    # Telegram MTProto client setup
├── go.mod / go.sum
└── Dockerfile
```

## Getting started

You will need a Go toolchain matching `go.mod`, plus the Telegram credentials/session configuration expected by `tgclient/client.go` (check that file for the exact environment variable names before running).

```bash
git clone https://github.com/shouvikofficial/Cloud-Guard-Go-Backend.git
cd Cloud-Guard-Go-Backend
go mod download
go run .
```

The server listens on `PORT` if set, otherwise on port `8000`.

### Docker

```bash
docker build -t cloud-guard-go-backend .
docker run -p 8000:8000 cloud-guard-go-backend
```

Pass the required Telegram configuration as environment variables (and persist the session/temp-upload volume if your deployment needs it, as noted in the Dockerfile).

## Cloud Guard project

This repository is one part of the Cloud Guard project:

- Website: https://github.com/shouvikofficial/Cloud-Guard-Website
- Go backend: https://github.com/shouvikofficial/Cloud-Guard-Go-Backend
- Admin panel: https://github.com/shouvikofficial/Cloud-Guard-Admin

## Author

**Shouvik Dhali** — CSE graduate, research & development

- GitHub: https://github.com/shouvikofficial
- Portfolio: https://shouvikdhali.vercel.app/
- LinkedIn: https://www.linkedin.com/in/mehshouvik420
