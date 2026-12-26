# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **`ghcr.io/open-webui/open-webui:0.13.5` moved to `ghcr.io/open-webui/open-webui:0.14.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.36] - 2026-12-26

### Changed

- **`ollama/ollama:0.40.25` moved to `ollama/ollama:0.40.26`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.35] - 2026-12-20

### Changed

- **`ollama/ollama:0.40.24` moved to `ollama/ollama:0.40.25`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.34] - 2026-12-18

### Changed

- **`ollama/ollama:0.40.23` moved to `ollama/ollama:0.40.24`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.33] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:a1e9a176df27…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.32] - 2026-12-17

### Changed

- **`ollama/ollama:0.40.22` moved to `ollama/ollama:0.40.23`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.31] - 2026-12-16

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.30] - 2026-12-11

### Changed

- **`ollama/ollama:0.40.21` moved to `ollama/ollama:0.40.22`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.29] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.28] - 2026-12-09

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [2.0.27] - 2026-12-05

### Changed

- **`ollama/ollama:0.40.19` moved to `ollama/ollama:0.40.21`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

## [2.0.26] - 2026-11-28

### Changed

- **`ollama/ollama:0.40.18` moved to `ollama/ollama:0.40.19`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.25] - 2026-11-26

### Changed

- **`ghcr.io/open-webui/open-webui:0.13.4` moved to `ghcr.io/open-webui/open-webui:0.13.5`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.24] - 2026-11-25

### Changed

- **`ollama/ollama:0.40.17` moved to `ollama/ollama:0.40.18`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.23] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.22] - 2026-11-21

### Changed

- **`ollama/ollama:0.40.16` moved to `ollama/ollama:0.40.17`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.21] - 2026-11-18

### Changed

- **`ghcr.io/open-webui/open-webui:0.13.3` moved to `ghcr.io/open-webui/open-webui:0.13.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.20] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:180aa0fae8ca…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.19] - 2026-11-12

### Changed

- **`ghcr.io/open-webui/open-webui:0.12.5` moved to `ghcr.io/open-webui/open-webui:0.13.3`.** The freshness check reported the lag. Before this landed, the deploy job's upgrade drill started v2.0.18 on 0.12.5, then brought the same volumes up on 0.13.3, and the stack passed its checks.

### Before upgrading from Open WebUI 0.12

- **Have a backup from today.** Upstream 0.13.0 and 0.13.1 change the database schema and recommend a backup before upgrading. The newest set is listed by `docker compose -p ollama exec backups ls -la /srv/open-webui/backups/`. To go back, check out v2.0.18 and restore that set with `./open-webui-restore-data.sh`.
- **Preload files is off by default.** With native function calling, the default, attached files are no longer added to the conversation, and models read them with their file tools instead. A model without tool support, or without the Files built-in tool, no longer sees attached files until Preload files is turned on in that model's Capabilities.
- **Retrieval defaults changed.** Unless you saved your own values, `RAG_TOP_K` and `RAG_TOP_K_RERANKER` go from 3 to 10 and `CHUNK_SIZE` from 1000 to 1024, so each query retrieves more text and prompts with knowledge get longer. The new chunk size applies to files processed from now on; existing knowledge keeps its chunks until it is reindexed. This template sets none of the three.

## [2.0.18] - 2026-11-11

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:180aa0fae8ca…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.17] - 2026-11-10

### Changed

- **`ollama/ollama:0.40.15` moved to `ollama/ollama:0.40.16`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [2.0.16] - 2026-11-08

### Changed

- **`ghcr.io/open-webui/open-webui:0.12.0` moved to `ghcr.io/open-webui/open-webui:0.12.5`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Fixed

- The freshness check compares Open WebUI's full version when the pin is one. Since 2026-10-13 it cut the pin (0.12.0) to its minor line, so 0.12.1 to 0.12.5 were published while it reported the pin current, and once 0.13 was out it named only 0.13. A minor tag still compares as a line, as its digest moves with every patch.
- The commented examples in `.env.example` name the pinned versions (Ollama 0.40.15, Open WebUI 0.12.0) instead of 0.33.2 and 0.11.

## [2.0.15] - 2026-11-06

### Changed

- **`ollama/ollama:0.40.14` moved to `ollama/ollama:0.40.15`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:92627e6a99f7…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.14] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:92627e6a99f7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.13] - 2026-11-04

### Changed

- **`ollama/ollama:0.40.13` moved to `ollama/ollama:0.40.14`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.12] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.11] - 2026-10-29

### Changed

- **`ollama/ollama:0.40.12` moved to `ollama/ollama:0.40.13`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.10] - 2026-10-28

### Changed

- **`ollama/ollama:0.40.11` moved to `ollama/ollama:0.40.12`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.9] - 2026-10-27

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.8] - 2026-10-25

### Changed

- **`ollama/ollama:0.40.10` moved to `ollama/ollama:0.40.11`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.7] - 2026-10-24

### Changed

- **`ollama/ollama:0.40.9` moved to `ollama/ollama:0.40.10`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.6] - 2026-10-23

### Changed

- **`ollama/ollama:0.40.8` moved to `ollama/ollama:0.40.9`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.5] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.4] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.3] - 2026-10-22

### Changed

- **`ollama/ollama:0.40.7` moved to `ollama/ollama:0.40.8`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.2] - 2026-10-21

### Changed

- **`ollama/ollama:0.40.6` moved to `ollama/ollama:0.40.7`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.1] - 2026-10-20

### Fixed

- **The data archive is read back before it is called a backup.** The loop renamed the `.partial` archive after `gzip -t`, which tests the compression and nothing inside it: a tar stream tar cannot read, compressed without error, passes. It now lists the whole archive with `tar -tzf` first, and one that does not list is kept as `.failed`. The fleet's conformance rule asks for this read-back and had not been reading this repository's backup loop at all: it did not recognise `tar -C … -zcpf`.

## [2.0.0] - 2026-10-19

### Changed

- **Breaking: Ollama's API is no longer published on port 11434.** Ollama has no authentication of its own, and 1.x routed its API through a Traefik TCP entrypoint on the host's port 11434: anyone who could reach the port could run models, pull new ones and delete the ones there. The entrypoint and the port are gone, and the `ollama` service has left the shared `traefik-network`, where every other stack behind the same Traefik could call it. Open WebUI is unaffected; it reaches Ollama on `ollama-network`. To call the API from outside again: set `OLLAMA_API_ENABLED=true`, `OLLAMA_API_HOSTNAME` (with a DNS `A` record) and `OLLAMA_API_BASIC_AUTH` (htpasswd output, `$` doubled, commands in `.env.example`), recreate `ollama`, and point clients at `https://<OLLAMA_API_HOSTNAME>` with that user and password. A client that cannot send basic auth can have the port back through an override file shown in the README, on the loopback address behind an SSH tunnel, or on every address exactly as 1.x had it. Close 11434 on your firewall. CI now requires that nothing answers on 11434, that the route answers 401 without the password, that Ollama is unreachable from `traefik-network`, and that the switched-off route answers 404.

### Fixed

- **`OLLAMA_INSTALL_MODELS=` (set empty) pulls nothing.** The compose file read it with `:-`, which treats empty as unset, so an empty value pulled the default `llama3,codegemma,mistral` anyway. CI's own `.env` sets it empty to skip the download, and its container log shows `Installing/Updating model llama3...` and a 4.7 GB download on every run. Now `-`, and CI requires that no model is pulled.
- **`OLLAMA_MEMORY_LIMIT` no longer appears in `.env.example`.** The compose file never read it, so setting it limited nothing. The comment now says what works: a `deploy.resources.limits` block on the `ollama` service.
- **The README's backup commands use the stack's project name.** They ran `docker compose -p open-webui`; the stack runs as `-p ollama`.
- **What a restore sets aside stays inside the volume.** Here that is `cache`, which holds Open WebUI's models. Moved through the backups container's `/tmp`, it was copied into the container's own layer and out again; inside the volume a move is a rename and nothing is copied. `tests/e2e-backup-restore.sh` now puts a 400 MB file in the cache, more than the backups container's 256 MB, and requires it whole after the restore.
- **The restore no longer hands the data root to root.** `open-webui-restore-data.sh` put the paths it sets aside back with `cp -a /tmp/restore-keep/. <root>/`, which copies the directory's own owner and mode onto the data root, and the restored database was then given that owner. Open WebUI's image runs as root (`0:0`), so no restore of this template was broken. Kept paths now go back one by one, and nothing is copied over the root. Found by the AnythingLLM template's first restore test, where an application running as uid 1000 came back unable to write.

## [1.6.15] - 2026-10-18

### Changed

- **`ollama/ollama:0.40.5` moved to `ollama/ollama:0.40.6`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.14] - 2026-10-16

### Changed

- **`ollama/ollama:0.40.4` moved to `ollama/ollama:0.40.5`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.6.13] - 2026-10-14

### Changed

- **`ollama/ollama:0.40.3` moved to `ollama/ollama:0.40.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.12] - 2026-10-13

### Fixed

- The freshness check compares Open WebUI's minor line on both sides. The pin is now a full version (0.12.0) and the check compared it as written against the latest minor (0.12), so it reported the pin behind every day while it was current. Each report made fleet triage record a refresh that changed nothing: v1.6.11 is one of those, a changelog line saying 0.12.0 moved to 0.12.0, with the same image as v1.6.10.

### Changed

- `open-webui-restore-data.sh` prints the exit status when the restore fails part-way, and the backup/restore test prints the kernel's kill messages when the restore fails. Twice in forty CI runs the restore's shell exited without a word, which is what a process the kernel kills looks like; the next occurrence will say so or rule it out.

## [1.6.11] - 2026-10-13

### Changed

- **`ghcr.io/open-webui/open-webui:0.12.0` moved to `ghcr.io/open-webui/open-webui:0.12.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.10] - 2026-10-13

### Changed

- **`ghcr.io/open-webui/open-webui:0.12.0` moved to `ghcr.io/open-webui/open-webui:0.12.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.9] - 2026-10-12

### Changed

- **`ghcr.io/open-webui/open-webui:0.12.0` moved to `ghcr.io/open-webui/open-webui:0.12.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.8] - 2026-10-11

### Changed

- **`ghcr.io/open-webui/open-webui:0.12.0` moved to `ghcr.io/open-webui/open-webui:0.12.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.7] - 2026-10-11

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

### Changed

- **`ghcr.io/open-webui/open-webui:0.11` moved to `ghcr.io/open-webui/open-webui:0.12.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`ollama/ollama:0.40.2` moved to `ollama/ollama:0.40.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.6] - 2026-10-09

### Changed

- **`ollama/ollama:0.40.1` moved to `ollama/ollama:0.40.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.5] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.6.4] - 2026-10-08

### Changed

- **`ollama/ollama:0.40.0` moved to `ollama/ollama:0.40.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.3] - 2026-10-07

### Changed

- **`ollama/ollama:0.35.1` moved to `ollama/ollama:0.40.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.6.2] - 2026-10-03

### Changed

- **`ollama/ollama:0.35.0` moved to `ollama/ollama:0.35.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.1] - 2026-09-30

### Changed

- **`ollama/ollama:0.34.4` moved to `ollama/ollama:0.35.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.6.0] - 2026-09-26

### Added

- **Traefik's timeouts on the HTTPS entry point can be set from `.env`.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT`
  default to Traefik's own values (60s, 0s, 180s), so nothing changes unless
  you set them. Traefik reads its static configuration from one source, here
  the command in the compose file, and an override file can only replace that
  command whole; a variable is the way to tune it and keep taking updates.
  The same change was asked for in the [Keycloak template](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose), and every template in the fleet gets it at once.

## [1.5.8] - 2026-09-25

### Changed

- **`ollama/ollama:0.34.3` moved to `ollama/ollama:0.34.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.5.7] - 2026-09-23

### Fixed

- **The restore merged instead of restoring, and CI never ran it.** It
  unpacked the archive over the live data, and tar does not delete, so files
  created after the backup survived the restore. The end-to-end test did the
  clearing itself, which is how it passed while the shipped script merged. The
  script also carried the compose project, the backup directory and both
  backup names as literals. It now takes every path and name from the running
  backups container, accepts the timestamp as an argument, stops every service
  that writes what it restores, clears what the archive holds while keeping
  what the archive leaves out on purpose, and starts the services again
  whatever happens. CI runs it.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.
- **`ollama/ollama:0.34.2` moved to `ollama/ollama:0.34.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.5.6] - 2026-09-22

### Security

- **`ghcr.io/open-webui/open-webui:0.11` was rebuilt upstream**; the pin moved from `sha256:41daa0cf2561…` to `sha256:9591b13f1384…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.5.5] - 2026-09-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.5.4] - 2026-09-18

### Changed

- **`ollama/ollama:0.34.1` moved to `ollama/ollama:0.34.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.5.3] - 2026-09-16

### Changed

- **`ollama/ollama:0.34.0` moved to `ollama/ollama:0.34.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.5.2] - 2026-09-10

### Changed

- **`ollama/ollama:0.33.3` moved to `ollama/ollama:0.34.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.5.1] - 2026-09-07

### Changed

- **`update.sh` names any new required variable before it moves.** An update can add a required variable; `docker compose up` used to stop on it after the checkout, with the tree already on the new tag. The script now lists the variables that appeared in `.env.example` since your version and refuses, before anything has moved, when a required one is not in your `.env`. Names only, never values.

exactly what
  the restore script and the end-to-end test pick. Every backup is now written
  to `<name>.partial` and renamed only after the dump succeeds, so the real
  name never exists unless the file behind it is complete. Verified by killing
  a dump in flight: before, the restore path selected a file that failed
  `gzip -t`; after, it finds nothing to select.

## [1.4.1] - 2026-09-04

### Changed

- `ollama/ollama` 0.33.2 to 0.33.3. Found by the daily freshness check.

## [1.4.0] - 2026-09-03

### Added

- **Per-image version overrides.** Every pin in the `x-images` block is
  now `${<PREFIX>_IMAGE_TAG:-repo:${<PREFIX>_IMAGE_VERSION:-tag@sha256:digest}}`.
  Set `<PREFIX>_IMAGE_VERSION` in `.env` to run a different version of one
  image while every other pin stays as tested (Compose pulls that tag
  without a digest), or `<PREFIX>_IMAGE_TAG` to replace the whole
  reference as before. A deployment that sets neither is unchanged. The
  freshness job, the Trivy matrix and the fleet digest automation resolve
  the nested default before reading a pin. Needs Docker Compose v2.5 or
  newer (2022): v2.0 to v2.4 leave the inner `${...}` unexpanded and
  `docker compose up` fails with an invalid reference instead of
  deploying something unexpected.

## [1.3.0] - 2026-09-02

### Security

- **Container hardening.** Every service runs with
  `security_opt: no-new-privileges:true` (no privilege escalation via
  setuid binaries even if a process escapes its initial capability
  set). Infrastructure containers (the reverse proxy, databases,
  caches, backups) drop every Linux capability and add back only what
  their entrypoints need (bind :80/:443, chown a data directory, drop to
  the service user). Application containers keep the default capability
  set: upstream images assume it, and a wrong guess there is a boot loop
  in production, not a hardening win. CI boots the stack under these
  settings on every push.

### Added

- **`tests/e2e-backup-restore.sh`**: scenarios against the live stack,
  run by CI on every push: the required-variable guard fires, a backup
  set is produced, the archive is readable, the database copy passes `PRAGMA integrity_check`, a cycle that cannot
 write its archive is reported as `FAILED`, **restore 
  replaces the data** (the application is stopped, the baseline database copy is put back, and a row inserted after the baseline is gone), and pruning removes only old files.

## [1.2.0] - 2026-09-02

### Added

- **A `backups` service** for Open WebUI's users, chats and settings (models in ollama-data are re-downloadable and are not backed up): on a loop it takes a consistent copy of each SQLite database (`webui.db`) through Python's `sqlite3` backup API - no application stop - and a `tar.gz` of the rest of the data directory (live database files excluded), logs `OK` or `FAILED` per artefact (a failed archive is kept as `.failed`), and prunes only its own files. Schedule knobs (`OPEN_WEBUI_BACKUP_INIT_SLEEP`, `OPEN_WEBUI_BACKUP_INTERVAL`, `OPEN_WEBUI_BACKUP_PRUNE_DAYS`, path and names) have defaults listed in `.env.example`.
- **`open-webui-restore-data.sh`**: interactive restore of a backup set: stops open-webui, unpacks the data archive, restores each database copy, starts open-webui.
- CI waits for the first backup cycle and proves the archives are readable and the database copy passes `PRAGMA integrity_check`.

## [1.1.0] - 2026-09-02

### Added

- **`update.sh`**: unattended updates to the newest tagged release,
  and nothing else: a tag is cut only after CI has booted the pinned
  images and passed the smoke tests, so "update to the latest tag" means
  "update to a combination a machine has already run". It refuses to
  cross a major version on its own (`--allow-major` after reading the
  notes), refuses a checkout with local modifications, and supports
  `--dry-run`. Put it on a cron timer for hands-off minor/patch updates.

## [1.0.0] - 2026-08-31

First semver release. Brings this template to the fleet standard established
in [keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose)
v1.2.0.

### Security

- **Ollama bumped 0.16.1 → 0.33.2**, Open WebUI v0.8.3 → 0.11 line,
  **Traefik 3.2 → 3.7**: Traefik 3.2's Docker client cannot talk to
  Docker Engine 29 (provider retry loop, silent 404s). This repo carried a
  `DOCKER_API_VERSION=1.47` workaround for exactly that problem; the real
  fix is the version bump, so the workaround is removed.
- **All three images pinned by `tag@sha256:digest`.**
- `.env` untracked and gitignored; `.env.example` documents every value.

### Changed

- **Image pins live in the compose file as interpolation defaults**
  (`x-images` block): `git pull` alone delivers the tested version
  combination; `.env` carries only hostnames, credentials, and deliberate
  overrides.

### Added

- **Deployment Verification workflow**: shellcheck + actionlint; Trivy
  scans of all three pinned images; weekly `check-pin-freshness` (digest
  drift + Ollama/Open WebUI/Traefik release lag); deploy-and-test that
  requires the Ollama API (`/api/version`) through the Traefik TCP
  entrypoint and the Open WebUI front page through HTTPS.

### Fixed

- Quoting in `entrypoint.sh` model-pull loop.

[Unreleased]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.36...HEAD
[2.0.36]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.35...v2.0.36
[2.0.35]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.34...v2.0.35
[2.0.34]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.33...v2.0.34
[2.0.33]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.32...v2.0.33
[2.0.32]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.31...v2.0.32
[2.0.31]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.30...v2.0.31
[2.0.30]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.29...v2.0.30
[2.0.29]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.28...v2.0.29
[2.0.28]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.27...v2.0.28
[2.0.27]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.26...v2.0.27
[2.0.26]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.25...v2.0.26
[2.0.25]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.24...v2.0.25
[2.0.24]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.23...v2.0.24
[2.0.23]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.22...v2.0.23
[2.0.22]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.21...v2.0.22
[2.0.21]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.20...v2.0.21
[2.0.20]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.19...v2.0.20
[2.0.19]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.18...v2.0.19
[2.0.18]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.17...v2.0.18
[2.0.17]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.16...v2.0.17
[2.0.16]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.15...v2.0.16
[2.0.15]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.14...v2.0.15
[2.0.14]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.13...v2.0.14
[2.0.13]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.12...v2.0.13
[2.0.12]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.11...v2.0.12
[2.0.11]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.10...v2.0.11
[2.0.10]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.9...v2.0.10
[2.0.9]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.8...v2.0.9
[2.0.8]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.7...v2.0.8
[2.0.7]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.6...v2.0.7
[2.0.6]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.5...v2.0.6
[2.0.5]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.4...v2.0.5
[2.0.4]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.3...v2.0.4
[2.0.3]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.6.15...v2.0.0
[1.6.15]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.6.14...v1.6.15
[1.6.14]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.6.13...v1.6.14
[1.6.13]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.6.12...v1.6.13
[1.6.12]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.6.11...v1.6.12
[1.6.11]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.6.10...v1.6.11
[1.6.10]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.6.9...v1.6.10
[1.6.9]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.6.8...v1.6.9
[1.6.8]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.6.7...v1.6.8
[1.6.7]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.6.6...v1.6.7
[1.6.6]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.6.5...v1.6.6
[1.6.5]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.6.4...v1.6.5
[1.6.4]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.6.3...v1.6.4
[1.6.3]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.6.2...v1.6.3
[1.6.2]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.5.8...v1.6.0
[1.5.6]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.5.5...v1.5.6
[1.5.5]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.5.4...v1.5.5
[1.5.4]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.5.3...v1.5.4
[1.5.3]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.5.2...v1.5.3
[1.5.2]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.5.1...v1.5.2
[1.5.1]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.4.1...v1.5.0
[1.4.1]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/ollama-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
