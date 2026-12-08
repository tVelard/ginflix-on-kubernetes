# GinFlix on Kubernetes (Kind)

Highly available deployment of GinFlix v2, a video-on-demand platform (frontends, gRPC backend, HLS streamer, MongoDB replica set), on a 3-node Kind cluster with Cilium and MetalLB.

Télécom Paris, Kubernetes project. Team: Thomas Velard, Maële Bedel.

All features were validated end to end: browsing the catalogue, admin login through Keycloak, video upload with HLS conversion, storage in S3, and playback through the streamer.

## Architecture

The cluster has 1 control-plane and 2 worker nodes, with Cilium as the CNI and MetalLB in L2 mode. Everything runs in the `ginflix2` namespace. An Nginx reverse proxy on the host VM is the only entry point from outside.

```mermaid
flowchart LR
    U["Browser"] -->|"HTTPS :443<br/>(HTTP :80 → redirect)"| NX["Nginx reverse proxy on the VM<br/>TLS termination, routing by host + path"]
    subgraph K["Kind cluster — namespace ginflix2"]
        FE["frontend ×2<br/>nginx, catalogue UI"]
        FA["frontend-admin ×2<br/>nginx, upload UI"]
        BE["backend ×2<br/>gRPC API :8080"]
        ST["streamer ×2<br/>nginx HLS :8080"]
        subgraph M["mongo StatefulSet — replica set rs0<br/>1 elected primary, 2 secondaries"]
            M0[("mongo-0")] -.-|replication| M1[("mongo-1")]
            M0 -.-|replication| M2[("mongo-2")]
        end
        BE -->|"MONGO_URI (replica set)<br/>NetworkPolicy: backend only, :27017"| M
    end
    NX -->|"app host: /"| FE
    NX -->|"admin host: /"| FA
    NX -->|"/api/"| BE
    NX -->|"/stream"| ST
    BE -->|"thumbnails, HLS chunks"| S3[("Garage S3<br/>external")]
    ST -->|"reads HLS chunks"| S3
    BE -->|"validates admin JWT"| KC["Keycloak IAM<br/>external"]
    FA -.->|"admin login → JWT"| KC
```

Each Service is a MetalLB `LoadBalancer` with its own address from the pool; the proxy targets those addresses, never a node IP. MongoDB is a headless Service, internal only.

| Component | Kind | Replicas | Exposure |
|---|---|---|---|
| frontend | Deployment | 2 | LoadBalancer :80 |
| frontend-admin | Deployment | 2 | LoadBalancer :80 |
| backend | Deployment | 2 | LoadBalancer :8080 (fixed address) |
| streamer | Deployment | 2 | LoadBalancer :80 → container :8080 |
| mongo | StatefulSet | 3 | Headless Service, internal only, :27017 |

The proxy routes by host name and path. The backend expects the `/api` prefix, so `proxy_pass` has no trailing slash.

| Host | `/` | `/api/` | `/stream` |
|---|---|---|---|
| app domain | frontend | backend | streamer |
| admin domain | frontend-admin | backend | streamer |

## Repository layout

```
cluster/
  kind-config.yaml          Kind cluster: 1 control-plane + 2 workers, default CNI disabled for Cilium
  metallb/                  MetalLB address pool + L2 advertisement
k8s/
  database/                 MongoDB: headless Service + StatefulSet (rs0) + init Job, NetworkPolicy
  backend/                  backend ConfigMap (Keycloak, S3, MONGO_URI) + Deployment + Service
  frontend/                 frontend ConfigMap + Deployment, Service
  frontend-admin/           frontend-admin ConfigMap + Deployment, Service
  streamer/                 streamer ConfigMap + Deployment, Service
proxy/ginflix.conf          Nginx site of the VM (no keys or certificates)
config.env.example          domains, registry and addresses to fill in
```

Domains, registry and IP addresses are not committed: manifests contain `${VARIABLES}` rendered from `config.env`. Secrets are never committed either; they are created by hand (see below).

## Deployment

Prerequisites: Docker, Kind, kubectl, `envsubst` (gettext).

```bash
# 1. Configuration: render the templates into rendered/ (git-ignored)
cp config.env.example config.env        # fill in domains, registry, subnets, MetalLB range and IPs
set -a; . ./config.env; set +a
VARS=$(grep -oE '^[A-Z0-9_]+' config.env.example | sed 's/^/$/' | tr '\n' ' ')
for f in cluster/*.yaml cluster/metallb/*.yaml k8s/*/*.yaml proxy/*.conf; do
  mkdir -p rendered/$(dirname $f); envsubst "$VARS" < $f > rendered/$f
done
cd rendered

# 2. Cluster: Kind, then Cilium and MetalLB (installed from their official docs), then the address pool
kind create cluster --config cluster/kind-config.yaml
kubectl apply -f cluster/metallb/

# 3. Secrets (never committed)
kubectl create namespace ginflix2
kubectl -n ginflix2 create secret docker-registry regcred \
  --docker-server=$REGISTRY --docker-username=<user> --docker-password=<password>
kubectl -n ginflix2 create secret generic garage-credentials \
  --from-env-file=garage.env            # GARAGE_ACCESS_KEY=... / GARAGE_SECRET_KEY=...

# 4. Database first: the init Job must finish before the NetworkPolicy,
#    because the Job does not carry the app=mongo label
kubectl apply -f k8s/database/mongo.yaml
kubectl -n ginflix2 wait --for=condition=complete job/mongo-init-rs --timeout=300s
kubectl apply -f k8s/database/netpol-mongo.yaml

# 5. Application
kubectl apply -f k8s/backend/ -f k8s/frontend/ -f k8s/streamer/ -f k8s/frontend-admin/

# 6. Reverse proxy on the VM (TLS certificate and key expected in /etc/certs/)
sudo cp proxy/ginflix.conf /etc/nginx/sites-available/ginflix
sudo ln -sf /etc/nginx/sites-available/ginflix /etc/nginx/sites-enabled/ginflix
sudo nginx -t && sudo systemctl reload nginx
```

Checks:

```bash
kubectl -n ginflix2 get pods -o wide        # pods spread across nodes
kubectl -n ginflix2 exec mongo-0 -- mongosh --quiet \
  --eval 'rs.status().members.map(m => m.name + " " + m.stateStr)'   # 1 PRIMARY, 2 SECONDARY
curl https://$APP_DOMAIN/api/videos
```

## Reliability

- **No single replica:** every stateless service runs 2 replicas with pod anti-affinity on `kubernetes.io/hostname`, so pods are spread across both workers.
- **Zero-downtime updates:** the frontends and the streamer use a RollingUpdate with `maxUnavailable: 0`.
- **Health checks:** HTTP probes on the frontends, TCP probes on the streamer and backend, `mongosh ping` on MongoDB. Unhealthy pods are restarted or removed from the Service.
- **Database replica set:** MongoDB runs as a 3-member replica set, one member per node (strict anti-affinity; the third member tolerates the control-plane taint). If a worker fails, the two remaining members keep the majority and elect a new primary. The backend connects with a replica-set URI, so it follows the primary.
- **Stable addresses:** MetalLB L2 addresses move to another node if the announcing node fails.
- **Resource requests and limits** on every container.

## Security

- **Workload hardening:** no service-account token mounted in any pod; privilege escalation disabled everywhere; all Linux capabilities dropped on the backend, streamer and MongoDB; seccomp `RuntimeDefault` on the frontends and streamer; MongoDB runs as a non-root user (UID 999).
- **Secrets:** S3 keys and registry credentials live in Kubernetes Secrets, never in ConfigMaps or in this repository.
- **Network isolation:** MongoDB has no external address, and the NetworkPolicy `mongo-allow-backend-only` (enforced by Cilium) only lets the backend and the replica-set members reach port 27017.
- **Single public entry point:** only Nginx on the VM is reachable from outside, with Let's Encrypt certificates, TLS 1.2/1.3 and an HTTP-to-HTTPS redirect.
- **Authentication:** the admin interface goes through Keycloak; the backend validates the JWT for the admin API.

## Limitations and next steps

- Some bugs appeared during feature testing; they were traced to the application code, not to the deployment.
- Fixed MetalLB address for the backend only: the other three Services should also get the `metallb.io/loadBalancerIPs` annotation, since the proxy configuration depends on their addresses.
- No PodDisruptionBudget and no HPA yet.
- MongoDB without authentication; backend container still running as its image's default user without `runAsNonRoot`.
- No default-deny NetworkPolicy for the rest of the namespace.
- Images use the `latest` tag.
- MongoDB volumes use `local-path`, so a member is tied to its node; the replica set provides the redundancy. The control-plane hosts one member and remains a single point of failure for the cluster itself.
