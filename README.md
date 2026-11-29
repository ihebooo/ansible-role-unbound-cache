# ansible-role-unbound-cache

[![CI](https://github.com/ihebooo/ansible-role-unbound-cache/actions/workflows/ci.yml/badge.svg)](https://github.com/ihebooo/ansible-role-unbound-cache/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**An Ansible role that gives each server its own small DNS cache (Unbound), so busy
applications stop flooding the central DNS servers — and stop failing when those servers,
or the load balancer in front of them, are under pressure.**

Tested with Molecule on **Rocky Linux 9, Debian 12 and Ubuntu 24.04** (real systemd in each
container): install, idempotence, answers on 127.0.0.1, a forward zone, the host resolver going
through the cache, and a real cache hit.

## Why

Some applications resolve the same names thousands of times a minute. Every lookup goes to the
central DNS; behind a load balancer each one also takes a source-NAT port. At peak, ports run
out, queries are dropped, and batch jobs crash with "name or service not known".
A local cache answers repeated lookups from memory: only cache misses leave the host.
The full story is in [runbook 07](https://github.com/ihebooo/linux-ops-runbooks/blob/main/runbooks/07-dns-local-cache-unbound.md).

## Usage

```yaml
- hosts: app_servers
  become: true
  roles:
    - role: unbound_cache
      vars:
        unbound_cache_upstreams: [192.0.2.53, 192.0.2.54]
        unbound_cache_forward_zones:
          - name: corp.example.com
            servers: [192.0.2.10, 192.0.2.11]
```

Install from GitHub:

```yaml
# requirements.yml
roles:
  - name: unbound_cache
    src: https://github.com/ihebooo/ansible-role-unbound-cache
    version: v0.1.0
```

```bash
ansible-galaxy role install -r requirements.yml
```

## What it does

1. Installs `unbound`.
2. Writes `local-cache.conf` into the directory the distribution's `unbound.conf` already
   includes (`/etc/unbound/conf.d` on RHEL, `/etc/unbound/unbound.conf.d` on Debian/Ubuntu) —
   the packaged main file is not touched.
3. Runs `unbound-checkconf`, then enables and (re)starts Unbound.
4. Points the host at the cache, the right way for how the host manages DNS:

| Host uses | The role |
|---|---|
| systemd-resolved (Ubuntu default) | drop-in `/etc/systemd/resolved.conf.d/unbound-cache.conf` with `DNS=127.0.0.1`; the 127.0.0.53 stub keeps working |
| NetworkManager (RHEL default) | `dns=none` in `/etc/NetworkManager/conf.d/`, so it stops rewriting `/etc/resolv.conf`; then writes it |
| neither | writes `/etc/resolv.conf` |

Set `unbound_cache_manage_resolver: false` to leave name resolution alone and only run the cache.

## Variables

| Variable | Default | Meaning |
|---|---|---|
| `unbound_cache_upstreams` | `[]` (**required**) | DNS servers the cache forwards to |
| `unbound_cache_forward_zones` | `[]` | `{name, servers}` for domains that go elsewhere (internal zones) |
| `unbound_cache_listen` / `unbound_cache_allow` | `[127.0.0.1]` / `[127.0.0.0/8]` | where it listens, who may ask |
| `unbound_cache_min_ttl` / `unbound_cache_max_ttl` | `60` / `86400` | a minimum TTL absorbs the very short TTLs behind most repeat lookups |
| `unbound_cache_prefetch` | `true` | refresh popular records before they expire |
| `unbound_cache_serve_expired` | `true` | keep answering from cache for a while if the upstream is down |
| `unbound_cache_msg_size` / `unbound_cache_rrset_size` | `32m` / `64m` | cache sizes |
| `unbound_cache_dnssec` | `false` | DNSSEC validation; off because company forwarders often serve unsigned internal zones |
| `unbound_cache_manage_resolver` | `true` | point the host resolver at the cache (see above) |
| `unbound_cache_resolv_options` | `[timeout:1, attempts:3]` | `options` line in `/etc/resolv.conf` |
| `unbound_cache_search_domains` | `[]` | `search` line in `/etc/resolv.conf` |

## After applying it

Long-running services (databases, application servers, Java) read the resolver settings at
start-up. They keep asking the old servers until they are restarted — plan those restarts.

Check that it works and how much it saves:

```bash
dig @127.0.0.1 example.com +short
sudo unbound-control stats_noreset | grep -E 'total.num.(queries|cachehits|cachemiss)'
```

## Development

```bash
pip install ansible-core molecule "molecule-plugins[docker]"
ansible-galaxy collection install community.docker
molecule test          # needs Docker
```

## License

[MIT](LICENSE)
