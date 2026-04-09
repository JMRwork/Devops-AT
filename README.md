# UFOlogy DevOps Project

## Project Description

This repository contains a Kubernetes-based deployment for the UFO Tracker backend application. The project uses a Java backend service, PostgreSQL as the relational database, and Redis as an in-memory cache, all orchestrated as Kubernetes resources.

## Stack Overview

- Kubernetes
  - Namespace: `ufology`
  - Deployments: backend, postgres, redis
  - Services: backend-service (NodePort), postgres-service, redis-service
  - ConfigMap: `ufology-config`
  - Secret: `ufology-secret`

- Docker
  - Multi-stage Docker build in `docker/dockerfile`
  - Uses `alpine/git` to clone source from GitHub
  - Builds with `maven:3.9.9-eclipse-temurin-21-alpine`
  - Runs the final app with `eclipse-temurin:21-jre-alpine`

- Java / Spring Boot
  - Backend application packaged as a JAR
  - Runtime: Java 21 JRE
  - Maven build system

- Database
  - PostgreSQL container image: `leogloriainfnet/ufodb:1.0-win`
  - Database name: `ufology`
  - User: `postgres`
  - Password stored in Kubernetes secret

- Cache
  - Redis container image: `redis:alpine`
  - Used by the backend via `spring.redis.host=redis`

- Deployment / DevOps
  - Deployment orchestration via `kubectl apply -f ...`
  - `deploy_execute.cmd` applies all manifests in the correct order
  - `deploy_clear.cmd` is available for cleanup (remove deployed resources)

## Architecture

1. `ufology_backend_deploy.yml`: Backend Deployment and environment configuration
   - Uses image `zemenez/ufotracker:1.0.0`
   - Exposes port `8080`
   - Connects to PostgreSQL and Redis using environment variables and args

2. `ufology_backend_service.yml`: Backend Service
   - Exposes backend on NodePort `30080`

3. `ufology_postgres_deploy.yml`: PostgreSQL Deployment
   - Runs a single replica of PostgreSQL
   - Uses readiness probe with `pg_isready`

4. `ufology_postgres_service.yml`: PostgreSQL Service
   - Exposes PostgreSQL on port `5432`

5. `ufology_redis_deploy.yml`: Redis Deployment
   - Runs Redis on `redis:alpine`
   - Uses readiness probe with `redis-cli ping`

6. `ufology_redis_service.yml`: Redis Service
   - Exposes Redis on port `6379`

7. `ufology_configmap.yml`: Configuration map for database name
8. `ufology_secret.yml`: Secret for database password
9. `ufology_namespace.yml`: Namespace resource

## How to Deploy

Run the deployment script from this repository:

```cmd
deploy_execute.cmd
```

This script applies the namespace, configmap, secret, services, and deployments in the correct order.

## Notes

- The backend depends on the PostgreSQL and Redis services within the `ufology` namespace.
- The Docker build clones the source from `https://github.com/leoinfnet/devops2026-ufoTracker` and packages it with Maven.
- The backend is accessible externally via NodePort `30080`.
