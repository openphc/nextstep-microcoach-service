# nextstep-microcoach-service

`microcoach-service` of Next Step, the care-navigation app for the OpenPHC pilot (HRP and NCD, Ballabhgarh). Java 25 and Spring Boot.

**Status:** not started, no code yet. This repo has its structure, CI and Dockerfile ready; the first commit of code makes CI build and deploy it.

## What it does

* Link to the MicroCoach backend run by the Sahai team.

## What it owns (proposed, to confirm)

* no tables of its own yet

One writer per table: only the owner writes; other services may read the shared reference tables. Schemas group tables by subject. The database lives in `nextstep-database`.

## Talks to

* Sahai MicroCoach backend (direct API)

## Queues (RabbitMQ)

None. RabbitMQ delivers at least once, so every consumer is idempotent on the alertId or the CCE message ID.

## API

* to be defined with the Sahai team

## Notes

TBD: where it runs and whether it is a service at all.

## Jira

OPHC-28 (where it runs and how Next Step reaches it). Board: OPHC (mdtlabs.atlassian.net).

## Configuration

Read from environment variables, set by Kubernetes (see `nextstep-deploy`): `SPRING_PROFILES_ACTIVE`, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` (secret), `RABBITMQ_HOST`, `RABBITMQ_PORT`, `RABBITMQ_USER`, `RABBITMQ_PASSWORD` (secret). The database user's `search_path` is set on the user, so code uses plain table names. Health endpoints: `/actuator/health/liveness` and `/actuator/health/readiness` on port 8080.

## Build and run

```bash
mvn -B verify                      # tests
docker build -t nextstep-microcoach-service .      # image
```

## CI and deploy

`.github/workflows/ci.yml` runs the tests, and on `main` calls the reusable workflow in `nextstep-deploy` to build `ghcr.io/openphc/nextstep-microcoach-service` and point dev at it; Argo CD deploys it. Both jobs are skipped until the repo has a `pom.xml`. Needs the repository secret `DEPLOY_REPO_TOKEN`. To deploy the service, add its overlay in `nextstep-deploy` (see `templates/README.md` there).

## Rules

* The repo is public: never commit a secret, a token, a patient name or phone number, or real data. Use synthetic data in tests.
* Only IDs cross the CCE boundary (MPI ID, referral ID, step ID), never personal or medical data.
* Released SQL files are never edited; a database change goes through `nextstep-database`.

## Licence

Apache License 2.0: see `LICENSE`.
