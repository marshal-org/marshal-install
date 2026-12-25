# aws-eks

Installs Marshal onto EKS, backed by a managed **RDS** Postgres 16 instance
(external, or provisioned for you) + **bundled** (in-cluster) Redis, fronted
by an **ALB**.

Two postures via `deploy_cluster`, mirroring `gcp-gke`:

- `deploy_cluster = false` (default) — reuse an **existing** EKS cluster (BYO).
- `deploy_cluster = true` — provision a new cluster: VPC + two node groups
  (spaces + control-plane, same split as `gcp-gke`) + an OIDC provider for
  IRSA + the EBS CSI driver addon + the metrics-server addon + the AWS Load
  Balancer Controller (Helm-installed with its own IRSA role — see **What
  provisioning sets up** below).

## AWS credentials for Terraform

Terraform's AWS provider reads credentials from environment variables, a shared
credentials profile, SSO, or a `credential_process`. Some provider versions do
not read a session created by `aws login`
(`No valid credential sources found`). If you hit that, export the session as
environment variables:

```bash
eval "$(aws configure export-credentials --format env)"
export AWS_REGION=<your region>
```

**These credentials can expire in about 15 minutes**, whatever the session's
nominal length, and a full install plus its first apply can take longer than
that. When they expire in the middle of an apply it stops with
`ExpiredTokenException`, with the cluster half built (see
[If an apply is interrupted](#if-an-apply-is-interrupted)). Prefer a profile that
refreshes on demand, in `~/.aws/config`:

```ini
[profile marshal-install]
credential_process = aws configure export-credentials --profile <your-login-profile> --format process
region = <your region>
```

```bash
export AWS_PROFILE=marshal-install AWS_REGION=<your region>
```

Keep `AWS_PROFILE` exported for every command after that, `kubectl` and `helm`
too: the kubeconfig that `aws eks update-kubeconfig` writes calls
`aws eks get-token`, which reads the same variable, and without it kubectl
stops authenticating when the exported snapshot does.

## Prerequisites the REUSE path does NOT set up for you

If you're pointing at a cluster you already run (`deploy_cluster = false`),
these must already exist — the provisioning path below sets all of them up
for you automatically:

1. **The cluster itself**, reachable with your AWS credentials
   (`eks:DescribeCluster`) and with this identity mapped to enough Kubernetes
   RBAC to create namespaces/secrets/a Helm release (via an
   [EKS access entry](https://docs.aws.amazon.com/eks/latest/userguide/access-entries.html)
   or the legacy `aws-auth` ConfigMap).
2. **The AWS Load Balancer Controller**, already installed and running. Without
   it, `terraform apply` succeeds but no load balancer is ever created for the
   Ingress.
3. **The EBS CSI driver**, already installed as an EKS addon. Unlike GKE (whose
   PD CSI driver ships enabled by default), EKS does **not** enable this out of
   the box — without it, the bundled Redis PVC never binds.
4. **metrics-server**, already installed as an EKS addon. Also not enabled by
   default on EKS — without it there's no `metrics.k8s.io` APIService, so
   `kubectl top` and any CPU/memory-based HPA have nothing to read from.
5. **A managed Postgres 16 instance (RDS)** reachable from the cluster's VPC,
   unless you also set `create_rds = true` (provisioning path only).

## What provisioning (`deploy_cluster = true`) sets up

- **Networking** — a dedicated VPC (`vpc_cidr`, default `10.60.0.0/16`),
  public + private subnets per AZ (`availability_zones`), one NAT gateway by
  default (`single_nat_gateway = true` — a deliberate cost tradeoff over an
  HA one-per-AZ setup), optionally with both node groups pinned into a single
  AZ (`node_availability_zone`, default unset) to drop cross-AZ transfer
  between nodes, ALB and RDS: the cluster still spans every AZ because EKS
  requires at least two, so this only decides where nodes land, and changing it
  replaces both node groups. Subnets are tagged for the Load Balancer
  Controller's subnet
  auto-discovery (`kubernetes.io/role/elb` / `internal-elb` +
  `kubernetes.io/cluster/<name>=shared` — the AWS-specific analog of GKE's
  proxy-only-subnet requirement; forgetting these tags is the same
  silent-failure shape as GKE's missing `http_load_balancing` addon: the
  Ingress just never gets an address, with zero events).
- **Or your own network** (`create_network = false`): set `vpc_id` +
  `private_subnet_ids` (+ `public_subnet_ids` only for an internet-facing load
  balancer) and nothing above is created; the cluster, both node groups, the
  bastion and RDS all land in subnets you already run. The same three subnet
  tags are added to them by `aws_ec2_tag` (`tag_existing_subnets`, default
  true), one tag at a time so the rest of your tags are untouched, and **only
  where the tag is missing**: a tag your subnet already carries is skipped
  entirely, so this installer never takes ownership of it and a `destroy`
  cannot remove it. `terraform output subnet_tags_left_as_yours` lists the ones
  it skipped, and read it **before** a destroy, because afterwards the state is
  empty and the command prints `No outputs found`.

  Telling the two apart needs a record, so the installer writes **a fourth tag**,
  `marshal.codes/installer-owned-tags`, whose value is the list of keys it
  manages on that subnet. `destroy` removes it along with the tags it describes,
  so a teardown leaves the subnet as it was found. Without that record the filter
  is unstable: it cannot tell "already yours" from "mine, added last apply", so
  apply 2 reads its own tag back as pre-existing and **destroys** it, which
  strips the cluster tag on a routine `chart_version` upgrade. Verified against
  live subnets: three consecutive applies converge (`No changes` on 2 and 3) and
  a destroy leaves a pre-existing `kubernetes.io/role/internal-elb` in place.

  Set `tag_existing_subnets = false` when your own IaC owns those
  tags, and add them yourself. Validated at plan
  time by preconditions in `main.tf`: the subnets have to belong to `vpc_id`
  and cover at least two AZs, because EKS refuses a cluster otherwise. Egress
  is NOT validated here: `data.aws_route_table` given only a `subnet_id` errors
  with "no matching Route Table found" when the subnet has no explicit
  association rather than resolving the VPC's main table (verified live), and
  reimplementing association resolution is more machinery than the check is
  worth. `scripts/preflight-aws.sh` checks egress per subnet instead,
  read-only, before tfvars exist.
- **The EKS cluster** — `cluster_endpoint_private_access = true` always;
  `cluster_endpoint_public_access` **defaults to `false`**, matching GKE's
  private-only posture: Marshal runs on your internal network, not exposed to
  the internet. Reach a private-only cluster via the bastion below rather
  than a public endpoint. Set `cluster_endpoint_public_access = true` (with
  `cluster_endpoint_public_access_cidrs` locked to your real admin/CI ranges —
  enforced by an output precondition, which actually halts `plan`; a `check`
  block would only warn) only if you deliberately want a public,
  CIDR-restricted endpoint instead.
- **A bastion** (`create_bastion`, default `false`) — a
  small EC2 instance with **no public IP and no open inbound ports at all**,
  reachable only via AWS Systems Manager Session Manager
  (`aws ssm start-session --target <instance-id>`, IAM-authenticated, no SSH
  key to manage). It is a fallback, not the normal path: the installer opens the
  Kubernetes API endpoint to the VPC's own CIDR (`cluster_private_access_cidrs`),
  so the whole install runs as one `terraform apply` from anywhere that can
  already route into the VPC — a VPN, a zero-trust connector, a jump host. Build
  a bastion only if your policy allows none of those, and then run the whole
  install on it: it has git and NAT egress, so it clones this installer itself
  and nothing is shipped between machines.
- **Two node groups** — `spaces` (session/space workloads, default
  `m5.2xlarge`, 200 GB disk) and `control_plane` (api/gateway/web/marketplace/redis only,
  default `m5.2xlarge` — **not smaller**: the chart's own baseline already
  needs ~4.4 vCPU of requests before any HPA scale-out, a lesson learned the
  hard way on the GCP side with an undersized default). `taint_control_plane_pool`
  (default `true`) taints the control-plane group AND sets the matching chart
  toleration atomically, same toggle shape as `gcp-gke`. It needs chart
  **0.9.0 or newer**; `terraform plan` warns when `chart_version` is older.
  Without the taint, control-plane pods (about 4.4 vCPU of requests) can land
  on the spaces nodes and leave room for only a couple of sessions. **With the
  bundled Redis or Postgres on an install that ran without the taint**, set
  `pin_bundled_datastores = false` when you turn the taint on (not on one
  already running it, whose datastores are on the control-plane node): their EBS volume
  is in the zone they were created in, and moved to a control-plane node in
  another zone the pod cannot start (Redis down, the api crash-looping). Not
  needed with `node_availability_zone`, or with RDS and ElastiCache.
  **Upgrading an existing install:** the next apply adds the taint and the chart
  `nodeSelector` together, and the helm upgrade moves the control-plane pods.
  The new `spaces` defaults (`m5.2xlarge`, 200 GB; were `m5.xlarge`, 100 GB)
  **replace the node group** on an install that never set them, because
  `instance_types` and `disk_size` cannot change in place, and a replacement stops
  every running space on it. Pin your current values in `terraform.tfvars` before
  you upgrade. To move to a different size without that, add a second node
  group in `spaces_node_groups` beside the old one, cordon the old nodes
  (`kubectl cordon -l eks.amazonaws.com/nodegroup=<cluster_name>-spaces`), ask your
  users to stop and start their spaces, and once the old nodes hold no space pods
  set `create_default_spaces_node_group = false`. On an install that ran with the
  taint off, spaces may also run on the control-plane node, which the cordon
  above does not cover: `kubectl get pods -n marshal-spaces -o wide` shows them,
  and they need a stop and start too. Both groups run at once, so the
  vCPU quota must cover both. For capacity planning see
  https://docs.marshal.codes/sizing. To collect logs for a support case, run
  `scripts/support-bundle.sh --since 6h --space <name>` (it asks whether to include the audit log; default no).
- **Cluster Autoscaler** (`enable_cluster_autoscaler`, default `true`) —
  Helm release in `kube-system` with its own IRSA role, so the node groups grow
  when spaces are Pending and shrink when nodes are empty (GKE node pools do this
  natively). It scales each group between its `*_min_size` and `*_max_size`; the
  vCPU quota is the real ceiling. A node holding a running space is never
  removed: spaces are bare pods with emptyDir volumes, which it will not evict.
  The autoscaler owns the node count after create, so `node_desired_size` only
  applies when a group is created (Terraform ignores later changes). Set it
  `false` if you run Karpenter or your own autoscaler, and then change a running
  group's size with `aws eks update-nodegroup-config`. **Upgrading an existing
  install:** the next apply adds the autoscaler and tags the node groups; no group
  is replaced. Node groups scale one node at a time, so the first new space can
  wait a few minutes for a node to join.
- **metrics-server** (EKS-managed addon, like EBS CSI) — no IRSA role needed,
  it only talks to the in-cluster kubelet API. Backs `kubectl top` and any
  CPU/memory-based HPA.
- **OIDC provider + IRSA** for the EBS CSI driver addon and the AWS Load
  Balancer Controller (Helm-installed from `https://aws.github.io/eks-charts`
  — it is **not** an EKS-managed addon, unlike EBS CSI). The ALB controller's
  IAM policy is a **vendored, pinned copy**
  (`policies/alb_iam_policy.json`, from `kubernetes-sigs/aws-load-balancer-controller`)
  — re-vendor it deliberately whenever the chart version is bumped; a stale
  copy can silently miss newer required actions.
- **RDS** (`create_rds = true`, opt-in) — a small, cheap `db.t4g.micro`
  instance, single-AZ (`rds_multi_az`, default false), 20GB gp3 storage, 1-day
  backup retention. Cheap on purpose: Marshal is a developer tool, so its
  database is not in the customer's own availability path, and Multi-AZ roughly
  doubles the instance bill. **Upgrading from 0.29 or older:** the first plan
  replaces the RDS security group (`<cluster_name>-rds` became a `name_prefix`
  with create-before-destroy), shown as one destroy. The new group is attached
  first; measured, the database moved in 1m23s with no errors. What is NOT cheap-by-default is losing it:
  `rds_deletion_protection` is **true** and `rds_skip_final_snapshot` is
  **false**, because this database holds the envelope-encrypted credential
  store and the audit trail, and both knobs cost nothing. The consequence is
  deliberate, and the two behave differently: `terraform destroy` **refuses**
  while `rds_deletion_protection` is true, whereas `rds_skip_final_snapshot`
  refuses nothing and simply leaves a `<cluster_name>-postgres-final` snapshot
  behind. Both must be changed **and applied** before a destroy, because the
  destroy reads them from state rather than from tfvars.
  **This is new surface area beyond `gcp-gke` parity** — `gcp-gke` has never provisioned
  Cloud SQL itself (confirmed: zero `google_sql_*` resources anywhere in that
  flavor's history); `create_rds` was added deliberately for a from-scratch
  AWS account with nothing pre-existing, not because GCP has an equivalent.

## TLS: where the certificate comes from

The ALB terminates TLS with an **ACM certificate and nothing else** (see
`alb_tls.tf`'s header for the live proof). `tls_mode="self_signed"` is NOT
HTTP-only here: this flavor imports the generated placeholder into ACM, so you
get a working HTTPS:443 listener with an untrusted certificate, confirmed on a
live install. Three real-certificate paths, mutually exclusive, both postures:

| Path | Variables | DNS work |
|---|---|---|
| A cert you already own in ACM | `acm_certificate_arn` | none |
| Request one, Route53 validates | `acm_request_certificate` + `acm_validation_route53_zone_id` | automatic |
| Request one, you validate | `acm_request_certificate` | you add one CNAME per host |

- The cert must be in the **same region** as the cluster. A foreign-region ARN
  is refused at plan by an output precondition rather than failing silently at
  the controller.
- `acm_certificate_arn` works on the **reuse** path too, unlike the `tls_mode`
  import path, which is `local.provision`-gated.
- Supplying either ACM variable **suppresses the placeholder import**, so there
  is no orphan self-signed cert sitting in ACM.
- The third path is two applies on purpose: an ALB listener rejects a cert in
  `PENDING_VALIDATION`, so the first apply comes up on HTTP:80 and prints
  `acm_validation_records`; once `acm_certificate_status_line` reads `ISSUED`,
  the next apply attaches it and adds the HTTPS listener plus the `ssl-redirect`.
  `local.alb_certificate_arn` (alb_tls.tf) is the single place that decides, and
  the `ssl-redirect` annotation is set only when it is non-empty, so no apply
  ever redirects to a listener that does not exist.
- `acm_validation_records` lists each distinct record once. A wildcard
  (`*.preview.example.com`) and its parent share one CNAME, so you add one
  record for both.
- **Cloudflare:** add the validation CNAMEs as **DNS-only** (grey cloud).
  Cloudflare does not allow proxying a CNAME that points at
  `acm-validations.aws` (API error 9003, "not allowed for a proxied record"),
  so if the dashboard will not save the record, switch the cloud to grey.
  Leave the app's own record on whatever setting you want.
- ACM stops waiting after 72 hours. If the records were not in place by then,
  the certificate goes to `VALIDATION_TIMED_OUT` (or `FAILED`, for example on a
  CAA record that does not allow Amazon) and is never retried.
  `acm_certificate_status_line` says so; request a new one with
  `terraform apply -replace='aws_acm_certificate.requested[0]'` and add the new
  records.
- A **public** ACM cert is fine on an internal ALB: DNS validation needs no
  inbound reachability. An internal-only zone needs ACM Private CA or your own
  PEM via `tls_mode="inline"`.

## Registry posture — direct pull by default; Harbor as an opt-in fallback

The cluster pulls straight from `registry.marshal.codes` using `deployment_id`
+ `registry_pull_token` (`registry_auth_mode = "secret"`). **There is no ECR
pull-through cache option, and there cannot be one**: confirmed live against
the real ECR API that `CreatePullThroughCacheRule` only accepts a hardcoded
enum of known upstreams (`ecr`, `ecr-public`, `docker-hub`,
`github-container-registry`, `gitlab-container-registry`,
`azure-container-registry`, `quay`, `k8s`, `chainguard`) — AWS validates the
upstream URL server-side against each type's real hostname, so there is no
parameter combination that lets it mirror a bespoke private registry like
`registry.marshal.codes` (`UnsupportedUpstreamRegistryException` on every
attempt). This is fundamentally different from `gcp-gke`'s
`create_registry_cache`, which uses GCP Artifact Registry's
`REMOTE_REPOSITORY` mode — that mode accepts *any* Docker v2 host, which is
exactly why the GCP flavor can mirror `registry.marshal.codes` directly and
ECR cannot.

### Harbor cache (`create_harbor_cache`, opt-in fallback)

Use this **only when direct-pull's shared rate limit becomes a real problem**
— it's not a default-on replacement, and it adds real operational surface
(an extra in-cluster workload, an S3 bucket, node-level config). When
enabled (`harbor.tf`):

- Harbor is deployed in-cluster (Helm, `https://helm.goharbor.io`), pinned to
  the **control-plane node group** (it's platform infrastructure, not a
  session workload) — lean config: no vulnerability scanner (`trivy.enabled
  = false`), Harbor's own bundled internal Postgres/Redis (not Marshal's
  RDS), blob storage on **S3** (`persistence.imageChartStorage.type = s3`,
  credential-less via IRSA — `harbor_storage_s3_regionendpoint` lets a
  future non-AWS flavor point this at any S3-compatible store instead).
- **The proxy is actually configured**, not just installed: a
  `harbor_registry` (via the `goharbor/harbor` Terraform provider) targets
  `registry.marshal.codes` using Harbor's generic `docker-registry` adapter
  type — verified against Harbor's own supported-upstream-types list that
  this works (unlike ECR, Harbor's proxy-cache isn't limited to a fixed
  vendor enum) — and a `harbor_project` turns it into a public
  (anonymous-read) proxy-cache project. Public is safe here: only reachable
  from inside the private VPC/cluster network in the first place.
- **Nodes reach it via a fixed, self-chosen ClusterIP**
  (`harbor_static_cluster_ip`), not a hostname — image pulls happen via
  containerd on the node's HOST network namespace, which can't resolve
  `*.svc.cluster.local` names (only pods' injected resolv.conf can); a
  ClusterIP sidesteps DNS entirely since kube-proxy's iptables/IPVS rules
  DNAT it regardless of source. Because a raw IP has no valid hostname for a
  certificate to match, Harbor serves plain HTTP internally
  (`expose.tls.enabled = false`), and both node groups get a small custom
  launch template (an EKS `nodeadm` `NodeConfig` snippet, merged
  automatically with the cluster-join config EKS generates) telling
  containerd to treat that one IP as HTTP instead of assuming HTTPS.
- **Configuring the proxy needs one manual step**: the `harbor` Terraform
  provider talks to Harbor's REST API over that same ClusterIP — but a
  ClusterIP is only routable from actual cluster nodes (kube-proxy's rules
  live on each node, not on arbitrary VPC hosts), so the bastion can't reach
  it directly the way node-level containerd can. Rather than stand up a
  second load balancer just for this one-time call, background a port
  forward from the bastion before `terraform apply`:
  ```bash
  kubectl port-forward -n harbor-cache svc/harbor 8080:80 &
  terraform apply
  ```
  The `harbor` provider always points at `http://localhost:8080` — inert
  (never invoked) when `create_harbor_cache = false`.

## Quickstart

**Before you start: an on-demand vCPU quota of at least 72** in the region
(EC2 quota `L-1216C47A`, "Running On-Demand Standard (A, C, D, H, I, M, R, T,
Z) instances"). A new account can start as low as 5, which cannot create the
cluster at all. Where 72 comes from, with the default node sizes and limits:

| | vCPU |
|---|---|
| At create: 1 × `m5.2xlarge` spaces node + 1 × `m5.2xlarge` control-plane node | 16 |
| Optional bastion (`t3.micro`) | +2 |
| Fully scaled: 5 spaces nodes (`node_max_size`) + 2 control-plane nodes (`control_plane_max_size`) + bastion | 58 |
| One replacement node while a node group updates | +8 |

Ask for 72. With less, the install still comes up (16 is the floor), but the
autoscaler cannot add nodes past the quota, so the limit on concurrent spaces is
the quota, not `node_max_size`. A node group update also launches replacement
nodes before it drains the old ones, which needs headroom above the steady state.
Raising the quota is a support request that can take
days; `scripts/preflight-aws.sh` prints your current value and checks it
against these numbers. Changed the instance types or the max sizes? Redo the
sum with yours.

```bash
cp ../examples/aws-eks.tfvars.example terraform.tfvars
$EDITOR terraform.tfvars

terraform init
terraform plan   # review
terraform apply
```

Decide where the state lives **before** that first `init`. The default is a local
`terraform.tfstate` file, which holds your licence token, registry pull token and
database password in cleartext and exists only on the machine you ran it from.
For anything you intend to keep, create a versioned, encrypted S3 bucket with a
public access block, point `backend_override.tf` at it, and then `init`. Doing it
afterwards means `terraform init -migrate-state` instead.

On local state, a trial included, keep the files readable by you alone. Terraform
creates `terraform.tfstate` and its `.backup` with your shell's umask, which on
many machines lets every local user read them:

```bash
umask 077                          # before init and apply: new files are 0600
chmod 600 terraform.tfvars terraform.tfstate* 2>/dev/null   # files that already exist
```

No DNS of your own for a trial? `ingress_host` only has to be a name; any
placeholder such as `marshal.trial.internal` works. Reach the app over the
port-forward in [Reaching the app](#reaching-the-app), which needs no DNS.

`terraform output next_steps` prints the verify commands and the app URL.

Turn on `create_spaces_persistence_bucket` (below) for anything beyond a smoke
test: without space storage, stopping a space on a compute size without a
persistent disk loses its workspace.

## Reaching the app

The default posture is an **internal** ALB, reachable only inside your VPC, and
`https://<ingress_host>` works only once that name resolves to it. From a machine
outside the VPC, or before DNS exists, you have two supported ways in:

1. **Port-forward the web Service** (nothing to expose):

   ```bash
   aws eks update-kubeconfig --name <cluster_name> --region <region>
   kubectl port-forward -n marshal svc/web 8080:80
   ```

   Open `http://localhost:8080` for the console, and
   `marshal login --server http://localhost:8080` for the CLI. The web Service
   serves the console, the API and the space WebSocket on one port. Connecting
   the CLI to a space through this forward needs chart 0.29 or newer; on older
   charts run the CLI from the bastion.
2. **An internet-facing ALB locked to your addresses**: set
   `internal_ingress = false` (on a network you bring, also give
   `public_subnet_ids`; the network this flavor creates already has public
   subnets), and add an `alb.ingress.kubernetes.io/inbound-cidrs` annotation
   through `ingress_annotations`. Point your `ingress_host` at the ALB.

## Datastores, and `database_mode = "bundled"` for evaluations

Postgres and Redis are set independently. The default is external Postgres
(`database_mode = "external"` with `database_url`, or `create_rds = true` on a
provisioned cluster) and in-cluster Redis (`redis_mode = "bundled"`; Redis holds
only reconstructible state). `redis_mode = "external"` + `redis_url` points at
ElastiCache instead.

For a trial or a proof of concept, Postgres can run in the cluster too:

```hcl
database_mode = "bundled"   # in-cluster Postgres (Bitnami subchart); no database_url, no create_rds
redis_mode    = "bundled"   # the default
```

Use it **only for an evaluation**: a single pod on an EBS volume (the EBS CSI
driver must be present, which the provisioning path installs), a fixed demo
password, no backups and no HA, holding everything durable (orgs, credentials,
audit). Moving off it later is a `pg_dump` / `pg_restore` onto RDS, not a
variable change.

The bundled images are Bitnami images pulled from Docker Hub
(`bitnamilegacy/*`). This flavor has no Docker Hub cache, so they pull
anonymously and share Docker Hub's per-IP rate limit with everything else
behind your NAT gateway. If that bites, mirror them (an ECR pull-through cache
rule for Docker Hub, with your Docker Hub credentials) and point the subcharts
at it with `values_overrides` (`postgresql.image.registry`,
`redis.image.registry`).

## Optional storage buckets

Two independent, off-by-default toggles (`buckets.tf`, mirroring
`gcp-gke/buckets.tf`). Turn on both unless there is a reason not to: without
the spaces bucket, spaces cannot be forked or archived and keep their files
across stop/resume only on a compute size with a persistent disk, and without
the audit bucket the audit log is never exported.

```hcl
create_audit_persistence_bucket  = true   # compliance export of the session audit trail
create_spaces_persistence_bucket = true   # session pause/resume snapshots
create_lens_bucket              = true   # finished Lens reports
```

**Identity.** Two IAM roles, assumed through IRSA, no keys:

- `<cluster_name>-storage-role`: the api's ServiceAccount (`<release>-api`),
  object-level access on each enabled bucket.
- `<cluster_name>-supervisor-storage-role`: the supervisor's
  (`<release>-supervisor` in `<release>-spaces`), object-level access on the
  **spaces bucket only**. The supervisor does the snapshot I/O inside session
  pods, next to agent code, so it must never reach the audit bucket.

**Turning the features on.** Creating a bucket doesn't do it. After install an
owner or admin of each org connects it in **Settings > Space Storage** and
**Settings > Auditing** (Storage card → **Save & enable**): provider Amazon S3,
the bucket name from `terraform output spaces_persistence_bucket` /
`audit_persistence_bucket` without `s3://`, the region, and empty credential
fields.

**Provisioned clusters only.** The buckets and role are created only with
`deploy_cluster = true`, because the trust policy needs the OIDC provider this
flavor creates. On a reused cluster leave both toggles off, create the bucket
and IRSA roles yourself, and pass the role ARNs through
`api_service_account_annotations` and `supervisor_service_account_annotations`.
Give the supervisor its own role with access to the spaces bucket only, never
the api's role.

## Tearing down

One procedure, in this order. Every setting in step 2 is read from **state**, not
from tfvars, so it only counts once it has been applied.

1. **Delete every space in Marshal.** A running space keeps saving its workspace
   to the spaces bucket in the background, so it would refill a bucket the
   destroy is emptying.
2. **Turn the guardrails off and apply:**

   ```hcl
   force_destroy_buckets    = true    # empties both buckets (every object and version)
   rds_deletion_protection  = false   # only if create_rds = true
   rds_skip_final_snapshot  = true    # only if you do not want a <cluster_name>-postgres-final snapshot
   ```

   ```bash
   terraform apply
   ```

   Without `force_destroy_buckets`, destroy stops with `BucketNotEmpty`: deleting a
   space in Marshal does not empty its snapshot prefix, and the audit bucket is
   versioned. Leave it `false` for anything you intend to keep.
3. **Delete the Marshal namespaces:**

   ```bash
   kubectl delete namespace marshal marshal-spaces   # about a minute
   ```

   This lets the load balancer controller remove the ALB and the EBS CSI driver
   delete the volumes while both still have their IAM permissions. Do it after
   the apply in step 2, never before: Terraform owns the Helm release, so an
   apply after this step installs the product again.
4. **Destroy:**

   ```bash
   terraform destroy
   ```

   Expect about **12 minutes** for a default install (measured: 12m05s, 59
   resources). Most of it is the last node group: both groups are deleted
   together, the CoreDNS pods move to whichever node is left, and their disruption
   budget holds that node's drain until EKS stops waiting (about 8 minutes). It
   finishes on its own. A node group whose nodes are already gone (the autoscaler
   removed them, or they were terminated) still takes about 8 minutes to delete
   (measured: 8m16s).

If you reach the cluster through a CIDR-locked public endpoint, check it is still
open before step 2: every step runs `terraform` or `kubectl` against the API.

Afterwards, `aws eks list-clusters`, `aws rds describe-db-instances` and
`aws s3api list-buckets` in your region should show nothing of yours. A final RDS
snapshot, if you kept one, stays until you delete it.

**Check both buckets by name, even when the destroy reported success.** If the
refresh at the start of `terraform destroy` reads a bucket as missing, Terraform
drops it from state without a message and the destroy still ends with
`Destroy complete!`. The bucket stays, with its data, and keeps billing. Seen
once on the spaces bucket after an upgrade:

```bash
for b in <cluster_name>-spaces-persistence-<account_id> <cluster_name>-audit-persistence-<account_id>; do
  aws s3api head-bucket --bucket "$b" --region <region> 2>/dev/null && echo "still there: $b"
done
```
If one is still there, empty and remove it: `aws s3 rb --force s3://<name> --region <region>`.

## After the install: owner, first space, storage

Three one-time steps, in this order, take a finished apply to a working space. They
take a few minutes.

1. **Claim the owner account.** Read the setup token (Terraform never reads it, so
   it is not in state), then open `/setup#token=<TOKEN>` on your app URL
   (`kubectl port-forward -n marshal svc/web 8080:80`, then `http://localhost:8080`):

   ```bash
   kubectl get secret marshal-app-secrets -n marshal -o jsonpath='{.data.SETUP_TOKEN}' | base64 -d
   ```

   Without a browser, make the same call the page makes. Read the password
   without echoing it (it must not contain a `"` or a `\`); add `-k` while the
   certificate is the placeholder:

   ```bash
   read -rs PW
   curl -s -X POST http://localhost:8080/api/auth/setup -H 'Content-Type: application/json' \
     -d "{\"token\":\"<TOKEN>\",\"email\":\"you@example.com\",\"password\":\"$PW\",\"org_name\":\"Your Org\"}"
   ```

   A `201` returns a session and the owner exists; the CLI then works with
   `marshal login --server <url> --password` (plain `marshal login` opens a browser, which hangs on a machine without one). A second attempt returns `409`.
2. **Connect the spaces bucket** (if you created one), before the first space.
   The bucket is the storage; Marshal only uses it once an owner or admin connects it in *Settings > Space
   Storage* and selecting *Save & enable* (provider Amazon S3, the bucket name from `terraform output spaces_persistence_bucket` without the `s3://`, **Region** set to the cluster's `region`, credential fields empty; a wrong region fails with `PermanentRedirect`). Until then, and for any space created earlier, a space that is stopped on a compute
   size without a persistent disk **loses its workspace**, and cannot be forked
   or archived. Connect the audit bucket in *Settings > Auditing* the same way.
3. **Publish a first stack.** A new install has no stacks or manifests, so *New
   space* has nothing to offer and `marshal spaces new` stops with
   `a manifest is required to create a space`. As the owner: *Marketplace* >
   *Stacks*, **Install stack** on `default-engineering` (it installs the packages
   the stack needs and creates a draft), then *Stacks* > open the draft >
   **Publish v1**. Then *New space* > *Create a manifest* from it. The same steps
   are in [Publish your first stack](https://docs.marshal.codes/getting-started/owner#publish-your-first-stack).

## If an apply is interrupted

Expired credentials, a closed laptop or a timeout can stop an apply partway. The
resources created so far are in state, so run `terraform plan` before you apply
again and read it: an EKS cluster whose create did not finish waiting is
**tainted**, and the next apply destroys and recreates it (about 8 minutes for the
cluster, plus everything on it). If the cluster shows `ACTIVE`
(`aws eks describe-cluster --name <cluster_name> --query cluster.status`), take it
out of the plan with `terraform untaint 'aws_eks_cluster.this[0]'` and apply
again. Use a self-refreshing credentials profile (above) so it does not happen
twice.

## Upgrading

Back up Postgres first: [Upgrading and going back](../UPGRADING.md) has the commands.

1. Check out the new installer tag; keep `terraform.tfvars` and the state.
2. Set `chart_version`.
3. Answer every `capabilities.yaml` entry newer than your version in
   `terraform.tfvars` (the `install-marshal` skill asks them one by one). Pin
   `node_instance_types` and `node_disk_size_gb` to what you run, or the new
   defaults replace the spaces node group and stop every space on it. Set
   `pin_bundled_datastores = false` next to `taint_control_plane_pool = true`
   only when this upgrade turns `taint_control_plane_pool` on (from 0.29 or older, or it was `false`) and the bundled Redis or Postgres runs outside the control-plane pool today; check with `kubectl get pod -n marshal marshal-redis-master-0 marshal-postgresql-0 -o wide`. An install already running the taint keeps the default.
4. `terraform init -upgrade` (the lock file is not in the repository), then
   `terraform plan`. Apply only a plan that replaces nothing you did not choose;
   from 0.29 the one expected destroy is the RDS security group (see RDS above).
   If a plan shows `registryAuth.secret.password` in clear text, that value
   comes from the release record of an apply made by an older installer. It
   shows once: after this apply, plans print `(sensitive value)`. Do not share
   plan output that shows it.
5. `terraform apply`. To return to the previous version, follow
   [Upgrading and going back](../UPGRADING.md).

## Design references

- [`../modules/marshal-install`](../modules/marshal-install) — the
  cloud-agnostic install logic this flavor wraps (unchanged for AWS — its
  `registry_auth_mode = "workloadIdentity"` and `*_service_account_annotations`
  variables were already written generically enough to cover EKS IRSA, not
  just GKE Workload Identity).
- [`../gcp-gke`](../gcp-gke) — the flavor this one mirrors as closely as EKS's
  actual API allows.
