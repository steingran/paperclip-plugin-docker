# Paperclip Docker sandbox provider

`@paperclipai/docker-sandbox-provider` is a first-party Docker environment provider for [Paperclip](https://github.com/paperclipai/paperclip). It creates a fresh, least-privilege container for each lease and gives Paperclip a managed service lifecycle inside that container.

The plugin is intentionally optional: existing local and non-Docker sandbox providers retain their existing contracts.

## What it provides

- Plugin id: `paperclip.docker-sandbox-provider`
- Environment driver: `docker` (`sandbox_provider`)
- Validated Docker lease acquire, probe, resume, release, destroy, workspace realization, and bounded command execution
- A provider-managed start, health-check, and stop lifecycle for runtime services
- Container port `3107` published only to an allocated `127.0.0.1` host port; Paperclip receives that loopback URL as the managed service URL
- Reproducible Ubuntu 24.04 (Noble) QA image in [`Dockerfile.noble`](Dockerfile.noble)

## Security model

Each lease is a labeled container, not a host workspace. The provider never mounts a host repository, home directory, credentials, Docker socket, devices, or host namespaces into that lease. It uses argument arrays rather than a host shell, validates configuration and working-directory boundaries, and only cleans up containers whose ownership labels exactly match.

Workloads run as the unprivileged `paperclip` user with all Linux capabilities dropped and `no-new-privileges`. The Noble image includes `sudo` for tool compatibility, but grants no `NOPASSWD` sudoers rule: `sudo -n` cannot elevate a workload. Container command output is size-bounded and UTF-8-safe.

Live Docker behavior must be smoke-tested on a Docker-capable host before production use.

## Build the QA image

```sh
docker build -t paperclip-noble-qa:24.04 -f Dockerfile.noble .
```

## Install and configure

Install from npm or a reviewed packed artifact:

```sh
paperclipai plugin install @paperclipai/docker-sandbox-provider
# or: paperclipai plugin install --local ./paperclipai-docker-sandbox-provider-0.1.0.tgz
paperclipai plugin health paperclip.docker-sandbox-provider
```

Enable an environment with `driver: sandbox`, `provider: docker`, and an image such as `paperclip-noble-qa:24.04`. The provider exposes only container port `3107`, mapped to a dynamically allocated loopback port.

To roll back, disable the environment, uninstall the plugin, and remove only containers carrying the exact `com.paperclip.managed=true` label.

## Development

```sh
npm ci
npm run typecheck
npm test
npm run build
npm pack
```

## Releases

The release workflow runs on pushes to `main` that affect publishable files and can also be started manually. It checks whether the package version already exists on npm before publishing, so the initial release is published once and a later maintenance release is published after updating `version` in `package.json`.

Publishing uses npm provenance. Before the first release, configure npm trusted publishing for this GitHub repository (or set the repository's `NODE_AUTH_TOKEN` secret if an npm token is required by your registry policy).

## License

[MIT](LICENSE)
