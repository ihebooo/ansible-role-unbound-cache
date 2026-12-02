# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/) · versions: [Semantic Versioning](https://semver.org/).

## [0.1.0] — 2026-12-02

First release.

### Added
- Installs Unbound as a local caching DNS resolver on 127.0.0.1, forwarding to `unbound_cache_upstreams`,
  with optional forward zones (`unbound_cache_forward_zones`).
- Cache tuning: min/max TTL, prefetch, serve-expired while the upstream is down, cache sizes;
  optional DNSSEC validation.
- Points the host resolver at the cache: a systemd-resolved drop-in, NetworkManager `dns=none`, or a
  plain `/etc/resolv.conf` (`unbound_cache_manage_resolver`).
- Every change is checked with `unbound-checkconf` before Unbound restarts.
- CI: yamllint, ansible-lint, and Molecule on Rocky Linux 9, Debian 12 and Ubuntu 24.04. Molecule
  checks that the cache answers, that the host resolver uses it, and that a second lookup is a cache hit.

[0.1.0]: https://github.com/ihebooo/ansible-role-unbound-cache/releases/tag/v0.1.0
