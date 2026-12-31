# polinetwork-cd

PoliNetwork deployment source of truth for the production K3s cluster. Flux on
`k3s01` tracks `main` from [`clusters/k3s`](clusters/k3s) and applies
[`infrastructure/`](infrastructure) and [`apps/<namespace>`](apps). The host
bootstrap (disks, firewall, K3s, backups, Flux) is done with Ansible and
documented in [ansible/README.md](ansible/README.md).

## Layout

```
ansible/          host provisioning and verification
clusters/k3s/     Flux entry point and reconciliation order
infrastructure/   storage, Traefik, SSO gateway, External Secrets, cloudflared, image automation, Flux UI
apps/<ns>/        one folder per application namespace
tests/            manifest checks run in CI
bot-prod/ bot-rooms/ mariadb/   legacy AKS folders, disabled
```

## How it works

- **Traffic:** Cloudflare Tunnel → Traefik (`ClusterIP`) → Ingress. The NSG
  denies all inbound traffic except WireGuard on UDP 48726, which reaches the
  WireGuard Portal Pod through a hostPort; the tunnel cannot carry it.
  Auth uses `AUTH_CLIENT_IP_HEADER=cf-connecting-ip` for per-address rate limits.
  Cloudflare supplies that header. The `web` entrypoint trusts `X-Forwarded-*`
  from the pod network, where cloudflared runs, but Auth keeps reading
  `cf-connecting-ip`. Keep Auth behind the tunnel and ensure Cloudflare does
  not remove the header.
  Cluster-internal IdP calls carry no visitor address and share Auth's bounded
  token budget of 60 requests per minute.
- **SSO gateway:** apps without their own OIDC login sit behind oauth2-proxy
  ([`infrastructure/sso`](infrastructure/sso)), which Traefik calls through a
  `forwardAuth` Middleware. People sign in once at `auth.polinetwork.org`, and each
  app's Middleware requires one permission (`?allowed_groups=<permission>`).
- **Backend exposure:** the backend is in-cluster only except its declared
  `/public` prefix, routed on `api.polinetwork.org/public/...` by one
  IngressRoute with a path whitelist, body limit and rate limits
  (`apps/backend/public-route.yaml`; `tests/` enforces it). New public routes
  are added in the backend, never as new Ingresses here.
- **Group join links:** the backend keeps `polinet.cc/g/<code>` in sync with the
  groups' invite links. It calls the shortener in-cluster
  (`polinetcc-service.polinetcc.svc.cluster.local:6111`), so Cloudflare's rules
  on `polinet.cc` never apply to it; `apps/polinetcc/network-policy.yaml` admits
  only Traefik and the backend. Visitors go through the
  [Cloudflare rules below](#cloudflare-rules-for-polinetccg), then a per-address
  rate limit in Traefik (`apps/polinetcc/ingress.yaml`).
- **Blog short links:** the backend also keeps `polinet.cc/b/<code>` in sync with
  the blog's articles, in the same way and with a token of its own
  (`backend-polinetcc-blog-token`). `b` is a public namespace of polinet.cc:
  `/b/` has none of the Cloudflare rules or the Traefik rate limit of `/g/`, on
  purpose. These links must open without a challenge, or the apps that build link
  previews would show Cloudflare's page.
- **Blog draft previews:** the token in `polinetwork.org/blog/anteprima/<token>`
  is the key to the draft, and Traefik's access log keeps full paths. These paths
  have a route of their own without the access log (`apps/web/ingress.yaml`);
  `tests/` enforces it.
- **Regulations editor:** `regulations-collab` (backend image, `backend`
  namespace) publishes only its websocket on `collab.polinetwork.org`.
  `latex-worker` runs untrusted LaTeX with no egress, a read-only root and a
  namespace quota. Both wait for the `regulations-secrets` Kustomization,
  which is Ready only once the Key Vault entries `regulations-internal-secret`
  and `regulations-worker-secret` exist; the worker also waits for its image.
  Until then nothing of theirs runs; afterwards they start by themselves.
- **Secrets:** `ExternalSecret`s sync from Azure Key Vault (`kv-pn-apps`,
  `kv-pn-infra`). No secrets live in Git.
- **Images:** PoliNetwork apps run `ghcr.io/polinetworkorg/<app>:latest`. The
  Flux Operator resolves the digest and rolls out on the GitHub `package`
  webhook, with 6h polling as fallback.
- **Storage:** PVCs use the `fast` or `standard` local-path class on the node's
  data disks, with `Retain` and Flux pruning disabled.
- **Backups:** `age`-encrypted uploads to Azure Blob: control plane daily,
  application data every 6 hours.

## Cloudflare rules for `polinet.cc/g/*`

These live in the Cloudflare dashboard, in the `polinet.cc` zone, and nothing
applies them from Git: change them here and there together. They match `/g/` only.
Root short links, `/b/`, `/api`, `/admin` and `/auth` must stay out of them.

| Rule | Expression | Action |
| --- | --- | --- |
| Custom rule | `http.host eq "polinet.cc" and starts_with(http.request.uri.path, "/g/")` | Managed Challenge |
| Rate limiting rule, per IP | `starts_with(http.request.uri.path, "/g/")` | Block for 10 s after 10 requests in 10 s |
| Cache rule | `http.host eq "polinet.cc" and starts_with(http.request.uri.path, "/g/")` | Bypass cache |

- **Zone settings:** Challenge Passage at 4 hours, so that a person isn't checked
  again for every group. Normalize incoming URLs on, of type Cloudflare: Traefik
  serves `//g/<code>` as `/g/<code>`, so the rules must see it that way too.
- **Rate limit:** the values are what the Free plan allows (one rule, on the path
  only, 10-second windows). Traefik holds the longer limit: 30 requests a minute
  per address, with a burst of 60. On a paid plan, prefer 20 a minute with a
  10-minute block. Many people can share one address (the university's Wi-Fi), so
  look at real traffic before lowering any of them.
- **Before turning the challenge on**, the privacy policy must name its
  `cf_clearance` cookie.
- **Security only:** never use Cloudflare's analytics or security events, or
  Traefik's logs, to measure which groups people open. polinet.cc counts clicks
  anonymously.

To check them, `curl -i https://polinet.cc/g/00000` must answer 403 with
`cf-mitigated: challenge`, and so must `curl -i --path-as-is https://polinet.cc//g/00000`.
Without the challenge both answer 404. `curl -i https://polinet.cc/b/00000` must
answer 404, without `cf-mitigated`.

## Common tasks

- **New app version:** publish `:latest` to GHCR.
- **Config change:** edit `apps/<ns>/` and merge to `main`.
- **Secret change:** update it in Key Vault; it resyncs within 1h.
- **New app:** add `apps/<ns>/` and `clusters/k3s/apps/<ns>.yaml`, list it in
  `clusters/k3s/apps/kustomization.yaml`, and allow the namespace in
  `infrastructure/secret-stores/` if it needs secrets.
- **Put an app behind SSO:** create an `<app>:access` permission in Auth and grant
  it to a role. Add this Middleware to `apps/<ns>/`, changing only the permission:

  ```yaml
  apiVersion: traefik.io/v1alpha1
  kind: Middleware
  metadata:
    name: sso
  spec:
    forwardAuth:
      address: http://oauth2-proxy.sso.svc.cluster.local:4180/?allowed_groups=<app>:access
      trustForwardHeader: true
      authResponseHeaders: [X-Auth-Request-User, X-Auth-Request-Email, X-Auth-Request-Preferred-Username]
      # Auth rotates refresh tokens: without this, sessions break after 4 minutes.
      addAuthCookiesToResponse: [__Secure-pn_sso, __Secure-pn_sso_0, __Secure-pn_sso_1, __Secure-pn_sso_2]
      maxResponseBodySize: 1048576
  ```

  Reference it from the Ingress with
  `traefik.ingress.kubernetes.io/router.middlewares: <ns>-sso@kubernetescrd`, add
  `infrastructure-sso` to the app's `dependsOn`, and admit only Traefik with a
  NetworkPolicy. Public paths go in a separate Ingress without the Middleware.
- **Status:** Flux UI at `flux.polinetwork.org`.
- **Uptime:** Gatus (`apps/gatus/`) checks every service. IT (it-member) sees
  all of it at `uptime.polinetwork.org`; `status.polinetwork.org` is the public
  page, a separate instance that loads only `config/endpoints-public.yaml`.
  Add or change checks in `apps/gatus/config/`; Prometheus alerts on them in
  Telegram (`EndpointDown`).

CI (`.github/workflows/ansible.yml`) syntax-checks the playbooks, builds the
Kustomizations and runs `tests/`.
