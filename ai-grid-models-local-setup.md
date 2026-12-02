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
git fetch origin pull/2274/head:yuval-pr-2274
git merge --no-edit yuval-pr-2274
```

PR #2274 adds hub and workload-cluster registration. If it has already been
merged into `main`, skip this merge and the conflict-resolution section below.
These commands only change the local integration branch.

### Resolve the current migration-number conflict if it occurs

Current `main` has migration 152 for named-role permissions, while PR #2274
also adds a migration numbered 152 for workload-cluster tables. If Git reports
this collision while merging PR #2274, keep the `main` migration and rename
Yuval's migration and its test to 153 on the local integration branch:

```bash
git mv fulfillment-service/internal/database/migrations/152_create_workload_clusters_tables.up.sql \
  fulfillment-service/internal/database/migrations/153_create_workload_clusters_tables.up.sql
git mv fulfillment-service/internal/database/migrations/152_create_workload_clusters_tables_test.go \
  fulfillment-service/internal/database/migrations/153_create_workload_clusters_tables_test.go

(cd fulfillment-service && uv run dev.py update hashes)

git add fulfillment-service/internal/database/migrations.sha256
git status --short
```

Confirm `migrations.sha256` no longer has an unresolved conflict, then finish
the merge:

```bash
git commit --no-edit
```

The checksum is generated from the complete list of migration filenames, so do
not choose either side of its conflict. If a newer `main` already uses 153,
renumber the incoming migration to the next unused number and regenerate the
checksum the same way.

After Yuval's PR is merged and any migration conflict is resolved, apply the
Models API PR:

```bash
git fetch origin pull/2543/head:models-api-pr
git merge --no-edit models-api-pr
```

PR #2543 adds model management. If it has already been merged into `main`, skip
this merge. The workflow below also requires the follow-up PostgreSQL-backed
Models and Subscriptions implementation. If that implementation is in a
separate PR, merge it into this local integration branch before building.

### Resolve overlapping MaaS registrations if they conflict

Yuval's PR registers the WorkloadClusters API, and the Models API PR registers
Models. Both add entries to the MaaS service list and REST gateway handler
lists. If Git reports conflicts in these files, keep both sets of entries and
remove the conflict markers.

In `fulfillment-service/internal/cmd/service/start/grpcserver/unknown_service_handler.go`,
the `MaaS` list must contain all four prefixes:

```go
"MaaS": {
    "/osac.public.v1.WorkloadClusters/",
    "/osac.private.v1.WorkloadClusters/",
    "/osac.public.v1.Models/",
    "/osac.private.v1.Models/",
},
```

In `fulfillment-service/internal/cmd/service/start/restgateway/start_rest_gateway_cmd.go`,
keep both handlers in the public and private API sections:

```go
publicv1.RegisterWorkloadClustersHandler,
publicv1.RegisterModelsHandler,
```

```go
privatev1.RegisterWorkloadClustersHandler,
privatev1.RegisterModelsHandler,
```

Stage the resolved files and finish the merge:

```bash
git add fulfillment-service/internal/cmd/service/start/grpcserver/unknown_service_handler.go \
  fulfillment-service/internal/cmd/service/start/restgateway/start_rest_gateway_cmd.go
git status --short
git commit --no-edit
```

The `HEAD` conflict side contains Yuval's entries; `models-api-pr` contains the
Models entries. Neither replaces the other.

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
