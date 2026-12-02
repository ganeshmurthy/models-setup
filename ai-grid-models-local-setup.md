# Local OSAC setup for AI Grid model management

This guide builds a local OSAC instance with the PostgreSQL-backed AI Grid
Models and Subscriptions changes, registers an ACM hub and its workload
clusters, and exercises create, list, get, and delete through the `osac` CLI.

The commands use a local Kind `dev-full` cluster. Replace the example names,
repository URL, branch, and Quay namespace with values for your environment.
The Git repository configured for OSAC writes must be the same repository and
branch watched by Argo CD. OSAC needs read and write access to that branch.

PostgreSQL is the source of truth for Models and Subscriptions. Fulfillment
reconcilers project their desired state to Git and save observed status back to
PostgreSQL. Git-only additions are not imported into the API database; existing
catalog entries need a one-time import before OSAC can manage them through the
API. No automatic Git-to-PostgreSQL import is included in this workflow.

## Prerequisites

- Git, Go, Kind, Helm, `kubectl`, `oc`, and the OSAC CLI build dependencies.
  The commands below use Podman; set `CONTAINER_TOOL` and
  `KIND_EXPERIMENTAL_PROVIDER` for your installed container runtime.
- A Git catalog repository and a token with read and write access if it is
  private.
- A Quay namespace where you can push the Fulfillment image. The container
  tool must already have registry push credentials configured.
- Access to an ACM hub kubeconfig and permission to register the hub and
  workload clusters in OSAC. The OSAC Fulfillment pod must be able to reach the
  hub API.
- The hub must already manage the workload clusters. Choose an existing
  namespace on the hub for OSAC cluster orders.

Do not put kubeconfig contents or Git tokens in this guide or in shell
commands. Keep kubeconfigs and token files outside the repository.

## 1. Clone OSAC and apply the implementation PRs

Clone the upstream repository, update `main`, and create a temporary local
integration branch:

```bash
git clone https://github.com/osac-project/osac.git
cd osac
git switch main
git pull --ff-only origin main
git switch -c local-ai-grid-models
```

Apply Yuval's implementation PR first:

```bash
git fetch origin pull/2274/head
git merge --no-edit FETCH_HEAD
```

PR #2274 adds hub and workload-cluster registration. If it has already been
merged into `main`, skip this merge and the conflict-resolution section below.
These commands only change the local integration branch.

### Resolve migration-number conflicts

When merging PR #2274, its migration 152 collides with migrations already on
`main`. In this integration branch, `main` uses migrations through 164, so
renumber the WorkloadCluster migration and its test to 165:

```bash
git mv fulfillment-service/internal/database/migrations/152_create_workload_clusters_tables.up.sql \
  fulfillment-service/internal/database/migrations/165_create_workload_clusters_tables.up.sql
git mv fulfillment-service/internal/database/migrations/152_create_workload_clusters_tables_test.go \
  fulfillment-service/internal/database/migrations/165_create_workload_clusters_tables_test.go
(cd fulfillment-service && uv run dev.py update hashes)

git add -A -- \
  fulfillment-service/internal/database/migrations/152_create_workload_clusters_tables.up.sql \
  fulfillment-service/internal/database/migrations/152_create_workload_clusters_tables_test.go \
  fulfillment-service/internal/database/migrations/165_create_workload_clusters_tables.up.sql \
  fulfillment-service/internal/database/migrations/165_create_workload_clusters_tables_test.go
git add fulfillment-service/internal/database/migrations.sha256
git status --short
```

The WorkloadCluster migration test must be named with migration 165 and apply
version 165 (`tool.Migrate(ctx, 165)`). If `main` has advanced beyond migration
164, check the migration list and use the next unused number, updating the test
filename and target version to match. The checksum is generated from the
complete migration filename list; do not choose either side of its conflict.
After resolving the migration conflict, finish the merge:

```bash
git commit --no-edit
```

After Yuval's PR is merged and any migration conflict is resolved, apply the
Models API PR:

```bash
git fetch origin pull/2543/head
git merge --no-edit FETCH_HEAD
```

PR #2543 adds model management. If it has already been merged into `main`, skip
this merge. The workflow below also requires the follow-up PostgreSQL-backed
Models and Subscriptions implementation. If that implementation is in a
separate PR, merge it into this local integration branch before building.

### Resolve Models and Subscriptions migration-number conflicts

The Models and Subscriptions migrations may arrive as 165 and 166, colliding
with the WorkloadCluster migration already numbered 165. After merging the
PostgreSQL-backed implementation, use 166 for Models and 167 for Subscriptions
in this integration branch, then regenerate the checksum:

```bash
git mv fulfillment-service/internal/database/migrations/165_create_models_tables.up.sql \
  fulfillment-service/internal/database/migrations/166_create_models_tables.up.sql
git mv fulfillment-service/internal/database/migrations/166_create_subscriptions_tables.up.sql \
  fulfillment-service/internal/database/migrations/167_create_subscriptions_tables.up.sql

(cd fulfillment-service && uv run dev.py update hashes)

git add -A -- \
  fulfillment-service/internal/database/migrations/165_create_models_tables.up.sql \
  fulfillment-service/internal/database/migrations/166_create_models_tables.up.sql \
  fulfillment-service/internal/database/migrations/166_create_subscriptions_tables.up.sql \
  fulfillment-service/internal/database/migrations/167_create_subscriptions_tables.up.sql
git add fulfillment-service/internal/database/migrations.sha256
```

### Resolve overlapping MaaS registrations if they conflict

The WorkloadClusters, Models, and Subscriptions changes all add MaaS services.
If Git reports conflicts, keep all three services in the disabled-service map
and register all three in both the public and private REST gateway lists.

In `fulfillment-service/internal/cmd/service/start/grpcserver/unknown_service_handler.go`,
the `MaaS` list must contain all six prefixes:

```go
"MaaS": {
    "/osac.public.v1.WorkloadClusters/",
    "/osac.private.v1.WorkloadClusters/",
    "/osac.public.v1.Models/",
    "/osac.private.v1.Models/",
    "/osac.public.v1.Subscriptions/",
    "/osac.private.v1.Subscriptions/",
},
```

In `fulfillment-service/internal/cmd/service/start/restgateway/start_rest_gateway_cmd.go`,
keep all three handlers in the public and private API sections:

```go
publicv1.RegisterWorkloadClustersHandler,
publicv1.RegisterModelsHandler,
publicv1.RegisterSubscriptionsHandler,
```

```go
privatev1.RegisterWorkloadClustersHandler,
privatev1.RegisterModelsHandler,
privatev1.RegisterSubscriptionsHandler,
```

The controller startup code also needs both the WorkloadCluster controller
dependencies (`internal/services`) and the Models/Subscriptions dependencies
(`internal/servers`). Keep both imports and all three reconciler setups.

The `Event` payload field numbers overlap across these changes. Preserve the
current assignments: quota payloads use 41–44, WorkloadCluster uses 45, event
`reason` and `severity` use 46 and 47, and private Model and Subscription
payloads use 48 and 49. Regenerate public protos and Go bindings from
`proto/private/` by running `make generate` from `proto/`; do not edit
generated files by hand.

Keep exactly one `default is_cloud_provider_admin = false` rule in
`fulfillment-service/internal/auth/policies/authz.rego`. Both changes use this
policy helper; duplicate defaults prevent Fulfillment's gRPC server from
starting. Add `Model`, `Subscription`, and `WorkloadCluster` to
`kindsThatUseNothing` in `proto/quota/quota.go`: these resources have no quota
annotations, and the quota registry requires every resource kind to be priced
or explicitly listed as using no quota.

Stage the resolved files and finish the merge:

```bash
git add -- \
  fulfillment-service/internal/cmd/service/start/controller/start_controller_cmd.go \
  fulfillment-service/internal/cmd/service/start/grpcserver/unknown_service_handler.go \
  fulfillment-service/internal/cmd/service/start/restgateway/start_rest_gateway_cmd.go \
  fulfillment-service/internal/auth/policies/authz.rego \
  proto/quota/quota.go \
  proto/private/osac/private/v1/event_type.proto \
  proto/public/osac/public/v1/event_type.proto \
  proto/gen/osac/private/v1/event_type.pb.go \
  proto/gen/osac/private/v1/event_type_protoopaque.pb.go \
  proto/gen/osac/public/v1/event_type.pb.go \
  proto/gen/osac/public/v1/event_type_protoopaque.pb.go
git status --short
git commit --no-edit
```

Keep the changes from all three APIs; none replaces another.

## 2. Set local values

Use your own Kind cluster name, Quay namespace, and AI Grid catalog repository.
The following values are examples:

For a private catalog, the token must have read access to the repository and
write permission on the repository so OSAC can commit changes to the configured
branch.

```bash
export KIND_CLUSTER_NAME=osac-dev
export NS=osac
export KUBECONFIG="$HOME/.kube/${KIND_CLUSTER_NAME}-kind-root.kubeconfig"
export CONTAINER_TOOL=podman
export KIND_EXPERIMENTAL_PROVIDER=podman

export QUAY_NAMESPACE=quay.io/ganeshmurthy
export IMAGE_TAG=latest
export AI_GRID_GIT_URL=https://github.com/cfchase/ai-grid-catalog-aio-test.git
export AI_GRID_GIT_BRANCH=main
export AI_GRID_GIT_TOKEN_FILE="$HOME/.secrets/ai-grid-catalog-token"
mkdir -p "$(dirname "$AI_GRID_GIT_TOKEN_FILE")"
read -r -s -p "Git token: " AI_GRID_GIT_TOKEN
echo
printf %s "$AI_GRID_GIT_TOKEN" > "$AI_GRID_GIT_TOKEN_FILE"
chmod 600 "$AI_GRID_GIT_TOKEN_FILE"
unset AI_GRID_GIT_TOKEN
```

**Catalog repository:** This example uses Chris’s repo. You can substitute your own AI Grid catalog repo URL when using a different repository.

The image built below is `quay.io/ganeshmurthy/fulfillment-service:${IMAGE_TAG}`.
If the catalog repository is public, the token Secret steps below can be
skipped.

## 3. Build and push the Fulfillment image

The Models API and its CLI commands are in Fulfillment. Build and push
that image when you need the code from these PRs in the cluster. This builds
one image; it does not build the other OSAC images.

```bash
IMAGE_REPOSITORY="${QUAY_NAMESPACE}/fulfillment-service"
IMAGE="${IMAGE_REPOSITORY}:${IMAGE_TAG}"

"$CONTAINER_TOOL" build -t "$IMAGE" -f fulfillment-service/Containerfile .
"$CONTAINER_TOOL" push "$IMAGE"
```

Build the CLI from the same checkout and put it on your `PATH`:

```bash
rm -rf bin
mkdir -p bin
(cd fulfillment-service && go build -o ../bin/osac ./cmd/osac)
export PATH="$PWD/bin:$PATH"
```

## 4. Start with a fresh local Kind install

If a Kind cluster with this name exists and you want to erase it, uninstall
removes that cluster and all data stored in it. Skip this command for a first
install or when keeping existing local state. This does not delete resources
from the remote ACM hub or workload clusters.

```bash
make -C osac-installer uninstall \
  PLATFORM=kind PROFILE=dev-full NS="$NS" \
  KIND_CLUSTER_NAME="$KIND_CLUSTER_NAME"
```

Install the local infrastructure:

```bash
make -C osac-installer install-infra \
  PLATFORM=kind PROFILE=dev-full NS="$NS" \
  KIND_CLUSTER_NAME="$KIND_CLUSTER_NAME"
```

## 5. Configure the catalog and install OSAC

For a private catalog, first create the token Secret in the OSAC namespace.
The token file should contain only the Git token and should be readable only
by your account.

```bash
chmod 600 "$AI_GRID_GIT_TOKEN_FILE"

kubectl --kubeconfig="$KUBECONFIG" \
  create namespace "$NS" --dry-run=client -o yaml \
  | kubectl --kubeconfig="$KUBECONFIG" apply -f -

kubectl --kubeconfig="$KUBECONFIG" -n "$NS" \
  create secret generic ai-grid-git-token \
  --from-file=token="$AI_GRID_GIT_TOKEN_FILE" \
  --dry-run=client -o yaml \
  | kubectl --kubeconfig="$KUBECONFIG" apply -f -
```

Install OSAC with MaaS enabled, the catalog configured, and the Fulfillment
image set to your Quay repository:

```bash
EXTRA_HELM_ARGS="--set global.services.maas.enabled=true \
--set-string service.images.service.repository=${IMAGE_REPOSITORY} \
--set-string service.images.service.tag=${IMAGE_TAG} \
--set-string service.images.service.pullPolicy=Always \
--set-string service.aiGrid.git.url=${AI_GRID_GIT_URL} \
--set-string service.aiGrid.git.branch=${AI_GRID_GIT_BRANCH} \
--set-string service.aiGrid.git.token.secretName=ai-grid-git-token \
--set-string service.aiGrid.git.token.secretKey=token"

make -C osac-installer install-osac \
  PLATFORM=kind PROFILE=dev-full NS="$NS" \
  KIND_CLUSTER_NAME="$KIND_CLUSTER_NAME" \
  EXTRA_HELM_ARGS="$EXTRA_HELM_ARGS"
```

For a public catalog, omit the token Secret creation and remove the two
`service.aiGrid.git.token` settings from `EXTRA_HELM_ARGS`.

### Re-pull a rebuilt mutable image tag

When you push a new image to the same tag, such as `latest`, the rendered
Deployment image string does not change, so Helm may leave existing pods
running the old image. After pushing and running `install-osac`, restart the
Fulfillment deployments to pull the updated image:

```bash
kubectl --kubeconfig="$KUBECONFIG" -n "$NS" rollout restart \
  deployment/fulfillment-console-proxy \
  deployment/fulfillment-controller \
  deployment/fulfillment-event-publisher \
  deployment/fulfillment-grpc-server \
  deployment/fulfillment-rest-gateway

kubectl --kubeconfig="$KUBECONFIG" -n "$NS" rollout status \
  deployment/fulfillment-grpc-server --timeout=180s
```

The `rollout status` command above is the readiness check. Wait for it to report
`deployment "fulfillment-grpc-server" successfully rolled out`. It exits with an
error if the Deployment does not become ready within 180 seconds; inspect its
pods and logs before continuing.

Wait for the Fulfillment gRPC server to become ready before restarting
`osac-operator`. If the operator remains unavailable after the gRPC server is
ready, restart and wait for it:

```bash
kubectl --kubeconfig="$KUBECONFIG" -n "$NS" rollout restart deployment/osac-operator
kubectl --kubeconfig="$KUBECONFIG" -n "$NS" rollout status \
  deployment/osac-operator --timeout=180s
```

### Troubleshoot an operator progress-deadline failure

If `install-osac` reports that `Deployment/osac-operator` missed its progress
deadline, inspect Fulfillment first. The operator calls the Fulfillment gRPC
API during startup:

```bash
kubectl --kubeconfig="$KUBECONFIG" -n "$NS" get deployments
kubectl --kubeconfig="$KUBECONFIG" -n "$NS" logs \
  deployment/fulfillment-grpc-server --tail=100
```

An error about multiple default rules for `is_cloud_provider_admin` means the
merged `authz.rego` contains the same default twice; keep one declaration. An
error that a Model, Subscription, or WorkloadCluster has no quota annotations
means that resource is missing from `kindsThatUseNothing` in
`proto/quota/quota.go`. Fix the source, rebuild and push the Fulfillment image,
then follow the mutable-tag rollout steps above. These are application startup
errors; they do not require deleting the Kind cluster or resetting PostgreSQL.
After rebuilding and pushing, rerun the `install-osac` command from Step 5
before restarting the workloads.

## 6. Finish the local dev-full setup

Install the dev-full bootstrap with the KubeVirt/CDI/Multus installation hook
disabled. This keeps the local identity and catalog bootstrap needed for the
CLI workflow without installing that optional stack.

```bash
make -C osac-installer install-devstack \
  PLATFORM=kind PROFILE=dev-full NS="$NS" \
  KIND_CLUSTER_NAME="$KIND_CLUSTER_NAME" \
  DEVSTACK_HELM_ARGS='--set virt.enabled=false'
```

The OSAC UI is enabled at `http://ui.osac.localhost:8080`. Log in with
username `admin` and password `foobar`.

## 7. Log in to the local OSAC API

Log in to the local private API. The first login opens the device-auth flow in
a browser:

```bash
osac login --private --insecure \
  https://fulfillment-internal-api.osac.localhost:8443
```

## 8. Register the ACM hub and workload clusters

Set these values to match the ACM hub and managed clusters available to you:

```bash
export AI_GRID_HUB_NAME=ai-grid-hub
export AI_GRID_HUB_KUBECONFIG="$HOME/.kube/aigrid/acm-hub.kubeconfig"
export AI_GRID_HUB_ORDERS_NAMESPACE=ai-grid-orders
export AI_GRID_HUB_API_SERVER=https://api.your-hub-domain.example.com:6443
```

To obtain the API server URL and a login token, open the hub OpenShift
console, open the user menu, choose **Copy login command**, select the identity
provider, and choose **Display token**. Set
`AI_GRID_HUB_API_SERVER` to the server shown in the copied command. For
example, a login command for Chris's hub has this form; the token is only a
placeholder:

```bash
oc --kubeconfig="$AI_GRID_HUB_KUBECONFIG" login \
  --token=sha256~xxxxxxxxx \
  --server=https://api.ocp.srkr9.sandbox5383.opentlc.com:6443
```

Use your own hub URL and token. Do not paste a real token into this guide or
save it in shell history. The hidden-prompt login below avoids putting the
token in the command you type:

```bash
mkdir -p "$(dirname "$AI_GRID_HUB_KUBECONFIG")"
read -r -s -p "Hub OpenShift token: " AI_GRID_HUB_TOKEN
printf '\n'
oc --kubeconfig="$AI_GRID_HUB_KUBECONFIG" login \
  --token="$AI_GRID_HUB_TOKEN" \
  --server="$AI_GRID_HUB_API_SERVER"
unset AI_GRID_HUB_TOKEN
```

Before registering the hub, verify that the kubeconfig authenticates and can
read the ACM ManagedClusters:

```bash
oc --kubeconfig="$AI_GRID_HUB_KUBECONFIG" whoami
oc --kubeconfig="$AI_GRID_HUB_KUBECONFIG" get managedclusters
```

Both commands must succeed. `whoami --show-server` is not an authentication
check; it only prints the API server URL. If either command returns
`Unauthorized`, refresh the kubeconfig and repeat these checks before creating
the OSAC Hub. OSAC stores a copy of the kubeconfig when the Hub is created, so
refreshing the local file later does not update the credentials already stored
in OSAC.

The orders namespace must already exist on the hub. Register the hub as the
AI Grid hub. Only one registered hub should have the `ai-grid=true` label;
model management requires exactly one AI Grid hub:

```bash
osac create hub \
  --name "$AI_GRID_HUB_NAME" \
  --kubeconfig "$AI_GRID_HUB_KUBECONFIG" \
  --namespace "$AI_GRID_HUB_ORDERS_NAMESPACE" \
  --label ai-grid=true

osac hub list
```

### Refresh the Hub kubeconfig when its token expires

The Hub record stores a copy of the kubeconfig from when the Hub was created.
When its token expires, obtain a fresh login token from the Hub OpenShift
console and update the local kubeconfig:

```bash
read -r -s -p "Refreshed Hub OpenShift token: " AI_GRID_HUB_TOKEN
printf '\n'
oc --kubeconfig="$AI_GRID_HUB_KUBECONFIG" login \
  --token="$AI_GRID_HUB_TOKEN" \
  --server="$AI_GRID_HUB_API_SERVER"
unset AI_GRID_HUB_TOKEN

oc --kubeconfig="$AI_GRID_HUB_KUBECONFIG" whoami
oc --kubeconfig="$AI_GRID_HUB_KUBECONFIG" get managedclusters
```

Proceed when both checks succeed. Encode the refreshed kubeconfig as one line:

```bash
base64 < "$AI_GRID_HUB_KUBECONFIG" | tr -d '\n'
```

Copy the output, then edit the Hub record and replace `spec.kubeconfig` with
that encoded value:

```bash
EDITOR=emacs osac edit hub "$AI_GRID_HUB_NAME"
```

Save and close the editor to submit the update. Treat the encoded kubeconfig as
credential data; do not save it in shell history or commit it.

For each workload cluster, check the existing AI Grid labels on its ACM
`ManagedCluster` before changing them:

```bash
oc --kubeconfig="$AI_GRID_HUB_KUBECONFIG" get managedcluster "$MANAGED_CLUSTER_NAME" --show-labels
```

Run the labeling command below only if `ai-grid/enabled=true` or the intended
`ai-grid/role` is missing or incorrect. Preserve `combined` for a cluster that
provides both inference and ingress. Then register the cluster with OSAC. Use
the role label appropriate for the cluster; this example registers an inference
cluster:

```bash
export MANAGED_CLUSTER_NAME=inference-cluster
export OSAC_WORKLOAD_CLUSTER_NAME=inference-cluster

oc --kubeconfig="$AI_GRID_HUB_KUBECONFIG" \
  label managedcluster "$MANAGED_CLUSTER_NAME" \
  ai-grid/enabled=true ai-grid/role=inference --overwrite

osac workload-cluster create \
  --name "$OSAC_WORKLOAD_CLUSTER_NAME" \
  --source-hub "$AI_GRID_HUB_NAME" \
  --managed-cluster-name "$MANAGED_CLUSTER_NAME" \
  --supported-workloads maas

osac workload-cluster list
osac get model-placement-clusters
osac get models
```

Repeat the registration commands for each workload cluster. A cluster appears
in `placement-clusters` when it is available and its ACM labels match the AI
Grid inference placement rules. On a fresh installation, `osac get models` is
empty until Models are created through the API or imported into PostgreSQL;
models already present only in Git are not listed.

## 9. Create and delete a model through the CLI

This smoke test creates an unplaced Model. The API saves it to PostgreSQL,
then the Fulfillment reconciler projects it to the configured Git branch. The
CLI create may return before that Git commit appears. This does not ask Argo CD
to deploy a model:

```bash
cat <<'JSON' | osac create model -f -
{
  "id": "local-model-smoke-test",
  "metadata": {
    "name": "local-model-smoke-test"
  },
  "spec": {
    "source_uri": "hf://HuggingFaceTB/SmolLM2-135M-Instruct",
    "serving_profile": "default",
    "replicas": 1,
    "placement": {
      "clusters": []
    }
  }
}
JSON
```

Verify the database-backed Model record:

```bash
osac get model local-model-smoke-test
osac get models
```

Wait for the Fulfillment reconciler to commit the Model projection under
`catalog/models/local-model-smoke-test/` on the configured branch. A Git-only
Model added manually will not appear in `osac get models`.

Delete the smoke-test record. Repeat `osac get models` until it no longer
appears; the controller removes its Git projection before completing deletion:

```bash
osac delete model local-model-smoke-test
osac get models
```

For deployment tests, configure Argo CD to watch the same repository and
branch. After the Git projection changes, Argo CD asynchronously reconciles the
model on the workload cluster.


## 10. Create and delete a subscription through the CLI

A Subscription must reference a Model that already exists in PostgreSQL. Create
a temporary unplaced Model for this smoke test. Its Git projection may still be
pending when the Subscription is created; the Subscription reconciler retries
until its referenced Model is present in Git:

```bash
cat <<'JSON' | osac create model -f -
{
  "id": "local-subscription-model",
  "metadata": {
    "name": "local-subscription-model"
  },
  "spec": {
    "source_uri": "hf://HuggingFaceTB/SmolLM2-135M-Instruct",
    "serving_profile": "default",
    "replicas": 1,
    "placement": {
      "clusters": []
    }
  }
}
JSON
```

Create a subscription that grants `tenant1_user` access to that model:

```bash
cat <<'JSON' | osac create subscription -f -
{
  "id": "local-subscription-smoke-test",
  "metadata": {
    "name": "local-subscription-smoke-test"
  },
  "spec": {
    "owner": {
      "users": ["tenant1_user"]
    },
    "model_refs": [
      {
        "name": "local-subscription-model",
        "unlimited": true
      }
    ],
    "priority": 1,
    "organization": {
      "id": "tenant1"
    }
  }
}
JSON
```

Verify the database-backed Subscription record:

```bash
osac get subscription local-subscription-smoke-test
osac get subscriptions
```

Wait for the reconciler to commit the Subscription projection at
`catalog/subscriptions/local-subscription-smoke-test.yaml` on the configured
branch. Delete the Subscription, then repeat `osac get subscriptions` until it
no longer appears. Its finalizer keeps the database record until the Git
manifest has been removed. Then delete the temporary Model:

```bash
osac delete subscription local-subscription-smoke-test
osac get subscriptions
```

```bash
osac delete model local-subscription-model
```

Subscription deletion removes desired access from Git asynchronously. Argo CD
and MaaS apply the removal afterward; API access revocation can take up to five
minutes.

## Extending this guide

Keep this runbook focused on the currently available CLI workflow. Add
instructions for additional AI Grid capabilities when their implementation
and validation steps are available.
