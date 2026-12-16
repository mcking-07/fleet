# Docker

## Dockerfile

Order a Dockerfile for the build cache. A change rebuilds only its own layer and the layers after it, so a source edit never reinstalls dependencies.

### Cache Order

- Order instructions from the ones that change least to the ones that change most: base image, system packages, users and folders, dependency manifests, dependency install, source, entrypoint.
- Copy only what a step needs, right before it. Never copy the whole source before installing dependencies.
- Declare an `ARG` right before the step that reads it. A changed value rebuilds every layer after its first use.
- Keep the build context small and stable with `.dockerignore`, so unrelated files do not change the copy layers.
- Run `apt-get update` and `apt-get install` in the same `RUN`, so a cached package index is never reused with a new package list.

### Base Images

- Pin the base image to an exact tag: `<image>:<version>`. Never use `latest` or an untagged image.
- Pull from the project's registry mirror when it has one: `<registry>/<image>:<version>`.
- Use the same base image in every stage.

### Application Images

- Build in two stages, `builder` and `runtime`, so build inputs and tools stay out of the runtime image.
- In the builder, copy only the manifests and the lockfile, then install from the lockfile. Copy the source in the runtime stage, after the dependencies from the builder.
- In the runtime stage, order the file: `LABEL`, `ENV`, the user, `WORKDIR`, `COPY`, the entrypoint, `USER`, `EXPOSE`, `ENTRYPOINT`, `CMD`.
- Write one `LABEL` per key.
- Keep the app folder in an `ENV`, and set `WORKDIR` from it: `ENV APP_HOME=<path>`, then `WORKDIR "${APP_HOME}"`.
- Create a non-root system user that owns the app folder, in one `RUN`.
- Copy with `COPY --chown=<user>:<user>`: the dependencies from the builder, then the source.
- Switch to `USER <user>` before `EXPOSE`.
- Start the runtime directly in exec form, not through a package manager: `CMD ["<runtime>", "<entry-file>"]`.

### Vendor Images

- Extend the vendor's image instead of building from scratch: `FROM <vendor-image>:<version>`.
- Switch to `USER root` for the install steps, and back to the vendor's user at the end.
- Install Python packages with `pip install --no-cache-dir`.
- Copy patched files over the vendor's files with `COPY`, from a folder beside the Dockerfile.

### Entrypoint

- Keep the entrypoint script in the repository, beside the Dockerfile or in a `docker/` folder. Copy it into the image, and set its executable bit in a `RUN` after the copy.
- Write `ENTRYPOINT` and `CMD` in exec form: `ENTRYPOINT ["<path>/entrypoint.sh"]`.
- The script prepares config, checks what the program needs, and ends with `exec`, so the program becomes the main process.

### Layout

- Write `ENV KEY=value`. Set related keys on one line: `ENV KEY_A=value KEY_B=value`.
- Leave one blank line between instruction groups.
- Break a long package list with `\`, and indent the continuation 2 spaces.

### Dockerignore

Ship a `.dockerignore` with an application image. Group the entries under lowercase headers, such as `# env files` and `# git files`, with one blank line between groups.

## Compose

A Compose file follows one structure across every stack, so each stack reads, starts, and connects the same way.

### Files and Layout

- Name the file `docker-compose.yml`.
- Start the file with `---`. Do not write a `version:` key.
- Give each stack its own folder: `<stack>/docker-compose.yml`. Keep its data folders, config files, and `.env` beside it.
- Order top-level keys: `name`, `include`, `services`, `configs`, `volumes`, `networks`. Use any other key when it makes the stack simpler, and place it next to the keys it relates to.
- To run several stacks together, write an aggregate file with `name:` and `include:` that lists each stack's file.
- Indent with 2 spaces. Leave one blank line between services and between top-level keys.

### Services

- Name a service after the component it runs, in kebab-case, one word where it reads well: `database`, `api`, `worker`.
- Always set `container_name`. Use the service name. When the service name is generic inside a larger stack, prefix it with the stack: `<stack>-<service>`.
- Use `image:`. Build a custom image separately and refer to it by tag: `image: <name>:<tag>`. Use `build:` only for a stack that exists to build one image.
- Order the keys inside a service like this: `image`, `platform`, `container_name`, `working_dir`, `command`, `restart`, `ports`, `configs`, `volumes`, `environment`, `depends_on`, `healthcheck`, `deploy`, `networks` or `network_mode`. Use any other key when it makes the service simpler, and place it next to the keys it relates to.

### Restart Policy

Pick the policy by role:

- `always` for shared data stores other stacks depend on, such as databases and caches.
- `unless-stopped` for long-running tools and services, such as CI, dashboards, and monitoring.
- `on-failure` for apps under development and app stacks that depend on a data store.
- `"no"` for stacks you start by hand. Quote it, because a bare `no` reads as a boolean in YAML 1.1.
- No `restart` key for one-shot jobs, such as migrations.

### Ports

- Publish as `host:container`, unquoted: `- <host-port>:<container-port>`.
- Give each stack its own host port range, and check that it does not clash with another stack.
- Omit `ports` for services that only talk to other containers.

### Environment and Secrets

- Write `environment` as a map, `KEY: value`, or as a list, `- KEY=value`. Prefer the map.
- Never write a password, token, or key in the compose file. Keep the value in a `.env` file beside the compose file, and read it in the compose file as `${VAR}`. Compose reads that file without an `env_file` key.
- Ignore `.env` in git, and commit a `.env.example` with every key and no values.
- Write variables with braces: `${DATABASE_PASSWORD}`. Inside a volume path, `$HOME` is allowed.

### Volumes

- Prefer a named volume. Back it with a folder beside the compose file, so the data stays visible on the host:

  ```yaml
  volumes:
    db:
      driver: local
      driver_opts:
        type: bind
        device: ./db
        o: bind
  ```

- Name a data volume by its role: `db` for a database, `data` for an application's state, `config`, and `logs`.
- Back `db`, `config`, and `logs` with a folder of the same name: `./db`. Back `data` with a folder named after the service: `./<service>`.
- Use a short bind only when a named volume does not work, such as mounting a single file: `./<path>:<container-path>`.
- Mount credentials and config files read-only with `:ro`: `./<file>:<container-file>:ro`.
- Mount a config file the container only reads through top-level `configs` when it makes the stack simpler. Otherwise, mount it read-only.

### Networks

- Give every stack a private `network` with `driver: bridge`.
- When a stack provides a service to other stacks, it also joins an external network named `with_<service>_network`. Every stack that uses the service joins the same external network.
- Create each external network once, by hand: `docker network create with_<service>_network`.
- Run a dev app on `network_mode: host` only when it must reach services on the host's localhost. Do not add `networks` or `ports` to that service.

### Dependencies and Health

- Write `depends_on` as a list of service names.
- When a service needs another one ready, not just started, add a `healthcheck` to the other service. Then write `depends_on` as a map: `<service>: { condition: service_healthy }`.
- Write health checks in exec form. Start from these timings, and change them when a service needs it: `interval: 30s`, `timeout: 10s`, `retries: 3`, `start_period: 10s`.

### Resource Limits

- Set `deploy.resources.limits` on every long-running service.
- Write `cpus` as an unquoted decimal: `0.25`, `0.5`, `1.0`. Write `memory` with a unit: `256M`, `512M`, `1.0G`.

### Images

- Pin third-party images to a major version tag at least: `<image>:<major>`. Never use `latest` or an untagged image.
- Pin dev runtime images to the major version the app needs, in the `-slim` variant: `<runtime>:<major>-slim`.
- Set `platform` only when an image has no build for the host's architecture: `platform: linux/amd64`.

### Compose Template

```yaml
---
services:
  <service>:
    image: <image>:<major>
    container_name: <service>
    restart: always
    ports:
      - <host-port>:<container-port>
    volumes:
      - data:<container-data-path>
    environment:
      <SETTING>: ${<SETTING>}
    deploy:
      resources:
        limits:
          cpus: 0.5
          memory: 512M
    networks:
      - network
      - with_<service>_network

volumes:
  data:
    driver: local
    driver_opts:
      type: bind
      device: ./data
      o: bind

networks:
  network:
    driver: bridge
  with_<service>_network:
    external: true
```
