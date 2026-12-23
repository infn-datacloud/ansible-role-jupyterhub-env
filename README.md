# ansible-role-jupyterhub-env

Ansible role to deploy a **single-node JupyterHub stack (LAB-only)** on
**Debian 13 (trixie)** with Docker Compose.

## Stack architecture

```
Internet ──443/80──> Traefik (TLS ingress)
                        │  ACME (letsencrypt) | file provider (self-signed)
                        ▼
                 configurable-http-proxy   (plain HTTP, internal network)
                        ▼
                   JupyterHub (DockerSpawner) ──> single-user container (jlab)
Inline monitoring: Prometheus + cAdvisor + node-exporter + Grafana
```

Main characteristics compared to the previous version:
- **Path** `/opt/infndatacloud` (`jupyterhub_base_dir`).
- **Secrets** as *Docker Compose secrets* (`*_FILE`).
- **TLS** terminated only by Traefik; `configurable-http-proxy` over internal HTTP.
- **Inline monitoring** in the same compose (no external role).
- **Docker** installed by the role (official repo, codename `trixie`).
- CVMFS not active yet; GPU variables are legacy, kept for compatibility.

## Requirements

- ansible-core ≥ 2.18
- Collections (see `requirements.yml`): `community.docker`, `community.crypto`
- Target: Debian 13, user with sudo privileges, public IP

```bash
ansible-galaxy collection install -r requirements.yml
```

## Main variables

| Variable | Default | Description |
|----------|---------|-------------|
| `jupyterhub_upgrade_os` | `true` | `apt dist-upgrade` at the start of the role |
| `jupyterhub_dns_name` | `""` | Public FQDN; if empty, derived as `<public_ip>.<base_dns_name>` |
| `jupyterhub_cert_manager_type` | `self-signed` | `self-signed` / `letsencrypt-staging` / `letsencrypt-prod` |
| `jupyterhub_contact_email` | `""` | ACME email (required for Let's Encrypt) |
| `jupyterhub_iam_url` | `https://iam.cloud.infn.it/` | IAM issuer |
| `jupyterhub_iam_client_id` / `_client_secret` | `""` | IAM client (required to run the stack) |
| `jupyterhub_iam_token` | `""` | registration access token: if set, the role registers the redirect_uris |
| `jupyterhub_iam_groups` / `_admin_groups` | `""` | allowed / admin groups; at least one is required |
| `jupyterhub_hub_image` | `…/jhub-singlenode:2.3.1` | Hub image |
| `jupyterhub_images` | `…/jlab-base:2.3.1` | single-user images (CSV) |
| `jupyterhub_ram_list` / `_cpu_list` | `""` | RAM / CPU sizes in the spawn form (CSV); if empty, powers of 2 up to the VM memory / vCPUs |
| `jupyterhub_monitoring` | `true` | enable Prometheus/Grafana |
| `jupyterhub_use_gpu` | `false` | legacy, kept for compatibility |
| `jupyterhub_with_cvmfs` | `false` | not active yet |

Full list and validation in `defaults/main.yml` and `meta/argument_specs.yml`.

## Example

```yaml
- hosts: jupyter_vm
  become: true
  roles:
    - role: ansible-role-jupyterhub-env
      vars:
        jupyterhub_dns_name: "xxx.xxx.xxx.xxx.myip.cloud.infn.it"
        jupyterhub_cert_manager_type: self-signed
        jupyterhub_contact_email: "admin@infn.it"
        jupyterhub_iam_client_id: "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
        jupyterhub_iam_client_secret: "xxx..."
        jupyterhub_iam_token: "xxx..."
        jupyterhub_iam_subject: "xxxxxxxx-xxxx-..."
        jupyterhub_iam_groups: "users/ai-infn"
        jupyterhub_iam_admin_groups: "admins/ai-infn"
```

## Operational notes

- **IAM groups**: INFN Cloud IAM does not return `groups` in the userinfo; the
  Hub reads them from the `wlcg.groups` claim of the access token
  (`WLCG_GROUPS_COMPAT=true`).
- **Grafana** is served behind Traefik at `/grafana` in every TLS variant.
- **S3 / FUSE**: single-user containers mount the S3 buckets via `rclone mount`
  (FUSE). The spawner grants `/dev/fuse` + `SYS_ADMIN`; the role installs `fuse3`
  on the host to ensure `/dev/fuse` is present.
- **Let's Encrypt — rate limit**: LE-prod allows max 5 issuances per exact set of
  domains every 168h. **Never destroy the `letsencrypt` volume** (it holds the
  ACME storage): preserve it across redeploys so LE *renews* instead of
  *re-issuing*. For testing use `self-signed` or `letsencrypt-staging`; switch
  to `letsencrypt-prod` only for the final deploy. Staging and prod use
  **separate storage files** (`acme-staging.json` / `acme-prod.json`), so
  switching staging↔prod is safe.

## Test

```bash
make lint     # yamllint + ansible-lint
make syntax   # --syntax-check
make test     # run on localhost: installs Docker, does not start the stack
```

## License

Apache-2.0
