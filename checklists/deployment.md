# Deployment Checklist

Use this before deploying an application or infrastructure change.

## Build

- [ ] Build command is known and reproducible.
- [ ] Required environment variables are documented.
- [ ] Secrets are provided through secure runtime configuration.
- [ ] Migrations are identified.

## Runtime

- [ ] Health or startup behavior is understood.
- [ ] Logs are available.
- [ ] External services are reachable.
- [ ] Resource requirements are reasonable for the stage.

## Release Safety

- [ ] Rollback path is known.
- [ ] Deployment order is clear.
- [ ] Post-deploy verification is defined.
- [ ] Monitoring or manual checks are ready.

