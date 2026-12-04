# Scrapbook

[![CI/CD](https://img.shields.io/badge/CI%2FCD-Jenkins-blue?logo=jenkins)](./Jenkinsfile)
[![Kubernetes](https://img.shields.io/badge/Orchestration-K3s-informational?logo=kubernetes)](./deployment)
[![IaC](https://img.shields.io/badge/IaC-Terraform-purple?logo=terraform)](./terraform)
[![Monitoring](https://img.shields.io/badge/Monitoring-Prometheus%20%2B%20Grafana-red?logo=prometheus)](./deployment/monitoring)

A cloud-native social memory platform for creating, organizing, and selectively sharing personal memories and time capsules. Powered by five Node.js/Express microservices on single-node **K3s** (`scrapbook` namespace), provisioned on AWS with **Terraform**, deployed via **Jenkins**, backed by **MongoDB 8.0** and **Amazon S3**, and monitored with **Prometheus** and **Grafana**.

**Live Website:** [http://scrapbook-frontend-883270655099.s3-website.ap-south-1.amazonaws.com](http://scrapbook-frontend-883270655099.s3-website.ap-south-1.amazonaws.com)

---

## Quick Access

| Service | Method | URL / Target | Notes |
| :--- | :--- | :--- | :--- |
| **Frontend** | Public Browser | [`scrapbook-frontend-...s3-website...`](http://scrapbook-frontend-883270655099.s3-website.ap-south-1.amazonaws.com) | Static site on S3 (`client/`) |
| **Public API** | HTTP `:80` | `http://scrapbook-alb-542489058.ap-south-1.elb.amazonaws.com` | ALB -> K3s NodePort `30090` |
| **Grafana** | SSM Port-Forward | `http://localhost:3000` (from `:30300`) | User: `admin` (pass in `grafana-secret`) |
| **Prometheus** | SSM Port-Forward | `http://localhost:9090` (from `:30091`) | Targets: `/targets`, Alerts: `/alerts` |
| **Jenkins** | SSM Port-Forward | `http://localhost:8080` (from `:8080`) | Pass: `/var/lib/jenkins/secrets/initialAdminPassword` |
| **MongoDB** | SSM Port-Forward | `localhost:27017` | `scrapbook` DB (Compass or `mongosh`) |
| **K3s Host** | SSM Shell | `i-060440cde9cca8f2a` | Private subnet (`ap-south-1`) |
| **MongoDB Host** | SSM Shell | `i-0d73cd1fd159b2ee8` | Private subnet (`ap-south-1`) |

---

## Architecture

```text
Users ─┬─> S3 Static Site (client/)
       └─> ALB (:80 -> :30090) ─> Gateway (:3090, JWT & Rate Limit)
                                      │
          ┌───────────────┬───────────┴───────────┬───────────────┐
          ▼               ▼                       ▼               ▼
    Auth (:3001)   Memories (:3002)        Social (:3003)  Sharing (:3004)
          │               │                       │               │
          └───────────────┴───────────┬───────────┴───────────────┘
                                      ├──> MongoDB 8.0 (EC2 + EBS)
                                      └──> Private S3 (Presigned Media)
```

### Microservices

| Service | Port | Scaling | Responsibility & Core DSA |
| :--- | :---: | :---: | :--- |
| **Gateway** | `3090` | 1 replica | API entrypoint, JWT verification, header sanitization, reverse proxy, windowed rate limiting (`/api/login`, `/api/signup`) |
| **Auth** | `3001` | HPA `1–3` | Signup, bcrypt login, JWT, profiles, dashboard — [A–Z Bucketed Hash Table](./auth-service/src/bucket_user_store.js) |
| **Memories** | `3002` | HPA `1–3` | Memory CRUD, S3 presigned media — [Chronological Sort & Pagination](./memories-service/src/memory_store.js) |
| **Social** | `3003` | HPA `1–3` | Friend requests, 2-hop suggestions — [Adjacency List Graph](./social-service/src/social_graph.js) & [Bounded BFS Queue](./social-service/src/social_queue.js) |
| **Sharing** | `3004` | 1 replica | Selective sharing, time capsules — [Binary Min-Heap](./sharing-service/src/min_heap.js) & [TimeStack](./sharing-service/src/time_stack.js) |

**Shared modules ([`shared/`](./shared)):** [`mongodb.js`](./shared/mongodb.js) (DB pool/indexes), [`service_common.js`](./shared/service_common.js) (auth middleware & `/health`), [`s3_storage.js`](./shared/s3_storage.js) (S3 uploads & presigning), and [`metrics.js`](./shared/metrics.js) (`/metrics` for Prometheus).

**Request Flow:** Jenkins injects the ALB URL and LocationIQ key into [`client/js/config.js`](./client/js/config.js) before syncing to S3. Browser calls hit the ALB with Bearer JWTs; Gateway verifies tokens, injects `x-user-email` and `x-gateway-secret`, and routes to internal services.

---

## AWS SSM Access

All EC2 instances live in private subnets (`ap-south-1`). Connect via AWS SSM:

```bash
# Shell access (K3s: i-060440cde9cca8f2a | MongoDB: i-0d73cd1fd159b2ee8 | Jenkins: via terraform output)
aws ssm start-session --target <instance_id> --region ap-south-1

# Port-forward (Grafana: 30300->3000 | Prometheus: 30091->9090 | Jenkins: 8080->8080 | MongoDB: 27017->27017)
aws ssm start-session \
  --target <instance_id> \
  --region ap-south-1 \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["<remote_port>"],"localPortNumber":["<local_port>"]}'
```

- **K3s:** Use `sudo kubectl ...` (get Grafana admin password with `sudo kubectl get secret -n scrapbook grafana-secret -o jsonpath="{.data.admin-password}" | base64 --decode && echo`).
- **MongoDB:** Connect locally via Compass (`mongodb://scrapbook_app:<password>@localhost:27017/scrapbook?authSource=scrapbook`) or on the EC2 host with `sudo mongosh -u scrapbook_app -p '<password>' --authenticationDatabase scrapbook scrapbook`.

---

## Monitoring

- **Grafana (`scrapbook-overview`):** 10-panel dashboard tracking pod health, firing alerts, HPA pod counts, CPU/memory usage, P95 latency, request/error rates, app activity (memories, shares, signups), and login/429 events.
- **Prometheus Alerts ([`configmap.yaml`](./deployment/monitoring/prometheus/configmap.yaml)):** `ServicePodDown`, `HighCpuUtilization` (>75% for 2m), `HighMemoryUsage` (>150MB for 3m), `HighHttpErrorRate` (>0.5/s), `RateLimitExceeded` (HTTP 429), `FrequentPodRestarts` (>2 in 15m), and `HighFailedLogins`.

---

## Provisioning & Deployment

1. **Provision AWS Infrastructure:**
   ```bash
   cd terraform && cp terraform.tfvars.example terraform.tfvars
   terraform init && terraform apply
   ```
2. **Initialize MongoDB (via SSM on `scrapbook-mongodb`):**
   ```bash
   export MONGODB_ADMIN_USER="<admin_user>" MONGODB_ADMIN_PASSWORD="<admin_pass>" \
          MONGODB_APP_USER="scrapbook_app" MONGODB_APP_PASSWORD="<app_pass>" MONGODB_DATABASE="scrapbook"
   bash scripts/init-mongodb.sh
   ```
3. **Configure & Run Jenkins (`scrapbook-pipeline`):**
   - Create `.env.jenkins` from `.env.jenkins.example` (`chmod 600 .env.jenkins`) and upload it as secret file `deployment-env`.
   - Upload restricted `jenkins-deployer` kubeconfig as secret file `k8s-kubeconfig`.
   - Set global properties `MEDIA_S3_BUCKET`, `FRONTEND_S3_BUCKET`, and `ALB_API_URL` from `terraform output`, then run the pipeline.

---

## Local Verification

Requires Node.js 20+, npm 10+, and Ruby:

```bash
# Lint microservices
for svc in auth gateway memories sharing social; do (cd "${svc}-service" && npm run lint); done

# Syntax-check shared & frontend JS
for f in shared/*.js; do node --check "$f"; done
find client -name '*.js' -print0 | xargs -0 -n1 node --check

# Validate Kubernetes YAML
ruby -ryaml -e 'Dir.glob("deployment/**/*.yaml").each { |f| YAML.load_file(f); puts "Valid: #{f}" }'
```
