# Deferred Dockerfile Layer-Caching Optimization (2026-12-04)

Deferred on 2026-12-04 while `bookout-labs/tools` is taking over factory responsibilities. **Do this first if `jbookout/software-factory` is brought back into active use.**

## 1. `ci/capabilities/Dockerfile`
- **Fix layer ordering in `browser` and `app` stages:** Move `COPY ci/capabilities/ /opt/ci/`, `COPY ci/postgres/qualify.py /opt/ci/qualify.py`, and `COPY --chmod=755 ci/capabilities/chromium.py /usr/bin/chromium` **after** the heavy `COPY --from=python314`, `RUN ldconfig && python3 -m compileall`, `COPY --from=node22`/`node26`, and `COPY --from=rust` layers.
- **Stop copying `Dockerfile` into `/opt/ci/`:** Copy only the required helper files (or ignore `Dockerfile` via a scoped `.dockerignore`) so edits to an unrelated stage don't invalidate `browser` and `app`.
- **Add BuildKit cache mounts** on `apt-get` (`/var/cache/apt`, `/var/lib/apt/lists`) and `npm install` (`/root/.npm`), plus a Dockerfile-scoped `ci/capabilities/Dockerfile.dockerignore`.

## 2. `ci/postgres/Dockerfile`
- **Fix layer ordering in `base` vs `pg17` / `pg18` / `both`:** Move `COPY ci/postgres/qualify.py /opt/ci/qualify.py` and `COPY ci/capabilities/ /opt/ci/` **out of `base`** and place them **after** each target's `apt-get install postgresql-*` step (right before `RUN --network=none python /opt/ci/qualify.py`) so script edits never force PostgreSQL 17/18 PGDG reinstalls.
- **Add BuildKit apt cache mounts** and a scoped `ci/postgres/Dockerfile.dockerignore`.
