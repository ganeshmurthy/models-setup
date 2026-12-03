# Local OSAC setup for AI Grid model management

This guide builds a local OSAC instance with the WorkloadCluster API from PR
#2839 and the PostgreSQL-backed Models and Subscriptions changes from PR
#2543. It registers an existing MaaS ACM hub and its spokes as WorkloadClusters,
then exercises Models and Subscriptions through the `osac` CLI.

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
- A Quay namespace where you can push the Fulfillment and operator images.
  The container tool must already have registry push credentials configured.
- Access to an existing OSAC Hub and an ACM hub kubeconfig. The OSAC Hub
  operator must be able to reach the ACM hub API, and the OSAC login must be
  authorized to create kubeconfig Secrets and WorkloadCluster registrations.
- The MaaS hub must already manage the workload clusters, and the MaaS
  namespace supplied to the WorkloadCluster registration must exist.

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
if git show-ref --quiet --verify refs/heads/local-ai-grid-models; then
  git branch -D local-ai-grid-models
fi
git switch -c local-ai-grid-models
```

Apply the WorkloadCluster API PR first, followed by the Models and Subscriptions
PR on the same branch:

```bash
git fetch origin pull/2839/head
git merge --no-edit FETCH_HEAD

git fetch origin pull/2543/head
git merge --no-edit FETCH_HEAD
```

If either PR receives new commits before setup is complete, rerun that PR's
fetch-and-merge pair from `local-ai-grid-models`. `git fetch` refreshes
`FETCH_HEAD`; the merge applies the fetched commits to the integration branch.
Fetching alone does not update the checked-out files.

PR #2839 replaces the earlier PR #2274; do not merge #2274. PR #2839 adds the
WorkloadCluster API used to register MaaS hubs and spokes. PR #2543 adds Models
and Subscriptions. Both PRs must be present on this integration branch before
continuing.

After both PRs are present, update the Models and Subscriptions code as needed
to consume the WorkloadClusters API instead of making direct ACM calls. Keep
that follow-up on this same integration branch and complete it before building
the Fulfillment image. Merging the PRs does not wire the APIs together by itself.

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

The images built below are `quay.io/ganeshmurthy/fulfillment-service:${IMAGE_TAG}` and
`quay.io/ganeshmurthy/osac-operator:${IMAGE_TAG}`.
If the catalog repository is public, the token Secret steps below can be
skipped.

## 3. Build and push the Fulfillment and operator images

The Models API and CLI commands are in Fulfillment. The WorkloadCluster
observer is in `osac-operator`. Build and push both images from this checkout
so the cluster runs the branch versions of both components:

```bash
IMAGE_REPOSITORY="${QUAY_NAMESPACE}/fulfillment-service"
IMAGE="${IMAGE_REPOSITORY}:${IMAGE_TAG}"
OPERATOR_IMAGE_REPOSITORY="${QUAY_NAMESPACE}/osac-operator"
OPERATOR_IMAGE="${OPERATOR_IMAGE_REPOSITORY}:${IMAGE_TAG}"

"$CONTAINER_TOOL" build -t "$IMAGE" -f fulfillment-service/Containerfile .
"$CONTAINER_TOOL" push "$IMAGE"
"$CONTAINER_TOOL" build -t "$OPERATOR_IMAGE" -f osac-operator/Containerfile .
"$CONTAINER_TOOL" push "$OPERATOR_IMAGE"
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

On Linux, the `dev-full` Kind setup requires at least 256 inotify instances.
Check the current value before installing infrastructure:

```bash
sysctl fs.inotify.max_user_instances
```

If it is below 256, set it to 512 for the current session:

```bash
sudo sysctl fs.inotify.max_user_instances=512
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

Install OSAC with MaaS enabled, the catalog configured, and both images set
to your Quay repository. The operator overrides ensure the branch-built
operator is deployed instead of the default `ghcr.io/osac-project` image:

```bash
EXTRA_HELM_ARGS="--set global.services.maas.enabled=true \
--set-string service.images.service.repository=${IMAGE_REPOSITORY} \
--set-string service.images.service.tag=${IMAGE_TAG} \
--set-string service.images.service.pullPolicy=Always \
--set-string operator.image.repository=${OPERATOR_IMAGE_REPOSITORY} \
--set-string operator.image.tag=${IMAGE_TAG} \
--set-string operator.image.pullPolicy=Always \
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

When you push rebuilt images to the same tag, such as `latest`, the rendered
Deployment image strings do not change, so Helm may leave existing pods
running the old images. After pushing and running `install-osac`, restart the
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

After the Fulfillment gRPC server is ready, restart `osac-operator` too so it
pulls the rebuilt image, then wait for its rollout:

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

## 8. Register the MaaS hub and workload clusters

Set these values for an existing OSAC Hub and the MaaS ACM hub that it will
observe. `OSAC_SOURCE_HUB_NAME` is the OSAC Hub where the registration is
projected. `AI_GRID_HUB_NAME` is the name of the WorkloadCluster registration
for the MaaS Hub; these are distinct resources.

```bash
export OSAC_SOURCE_HUB_NAME=hub
export AI_GRID_HUB_NAME=ai-grid-hub
export AI_GRID_HUB_NAMESPACE=ai-grid
export AI_GRID_HUB_SECRET_NAME=ai-grid-hub-kubeconfig
export AI_GRID_HUB_KUBECONFIG="$HOME/.kube/aigrid/acm-hub.kubeconfig"
export AI_GRID_HUB_API_SERVER=https://api.your-hub-domain.example.com:6443
```

Confirm the source OSAC Hub exists:

```bash
osac get hubs
```

To obtain an API server URL and login token for the ACM hub, open its OpenShift
console, open the user menu, choose **Copy login command**, select the identity
provider and choose **Display token**. Set `AI_GRID_HUB_API_SERVER` to the
server shown in the copied command. The token below is only a placeholder:

```bash
oc --kubeconfig="$AI_GRID_HUB_KUBECONFIG" login \
  --token=sha256~xxxxxxxxx \
  --server="$AI_GRID_HUB_API_SERVER"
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

Verify the kubeconfig can authenticate to ACM and list ManagedClusters before
storing it in OSAC:

```bash
oc --kubeconfig="$AI_GRID_HUB_KUBECONFIG" whoami
oc --kubeconfig="$AI_GRID_HUB_KUBECONFIG" get managedclusters
```

Create an OSAC kubeconfig Secret. The WorkloadCluster registration references
this Secret by name; the operator uses it to observe the ACM hub:

```bash
osac create secret --name "$AI_GRID_HUB_SECRET_NAME" \
  --type=kubeconfig \
  --from-file="kubeconfig=$AI_GRID_HUB_KUBECONFIG"
```

Register the existing ACM hub as a MaaS Hub WorkloadCluster:

```bash
osac create workloadcluster \
  --name "$AI_GRID_HUB_NAME" \
  --source-hub "$OSAC_SOURCE_HUB_NAME" \
  --types maas-hub \
  --secret "$AI_GRID_HUB_SECRET_NAME" \
  --namespace "$AI_GRID_HUB_NAMESPACE"

osac get workloadclusters
```

For each ManagedCluster to register manually as a spoke, set its OSAC
registration name and ACM ManagedCluster name. `--maas-hub` refers to the MaaS
Hub WorkloadCluster registration created above; `--source-hub` still refers to
the OSAC Hub:

```bash
export MANAGED_CLUSTER_NAME=inference-cluster
export OSAC_WORKLOAD_CLUSTER_NAME=inference-cluster

osac create workloadcluster \
  --name "$OSAC_WORKLOAD_CLUSTER_NAME" \
  --source-hub "$OSAC_SOURCE_HUB_NAME" \
  --types maas-spoke \
  --maas-hub "$AI_GRID_HUB_NAME" \
  --role inference \
  --managed-cluster-name "$MANAGED_CLUSTER_NAME" \
  --managed-cluster-label ai-grid/enabled=true

osac get workloadclusters
```

The MaaS Hub observer can also discover ManagedClusters. WorkloadCluster
registration and observation are asynchronous. Check `osac get workloadclusters`
for the registration conditions before testing Model placement. Choose the
role value `ingress`, `inference`, or `combined` to match the spoke.

Until the follow-up integration change in Step 1 is complete, Model placement
may still use the existing direct ACM checks. After that change, Models should
use the WorkloadClusters API for registration and availability; any AI Grid
eligibility data not exposed by that API will need a separate implementation.

### Refresh the Hub kubeconfig when its token expires

The MaaS Hub WorkloadCluster references the kubeconfig Secret. When the token
expires, obtain a refreshed token from the ACM hub's OpenShift console, update
and verify the local kubeconfig, then update the Secret:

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

Proceed when both checks succeed. Edit the Secret and replace its
`data.kubeconfig` value with the base64-encoded updated kubeconfig:

```bash
base64 < "$AI_GRID_HUB_KUBECONFIG" | tr -d '\n'
EDITOR=emacs osac edit secret "$AI_GRID_HUB_SECRET_NAME"
```

Paste the encoded kubeconfig into `data.kubeconfig`, then save and close the
editor. Treat the encoded kubeconfig as credential data; base64 is encoding,
not encryption. The WorkloadCluster continues referencing the same Secret.

Run `osac get model-placement-clusters` and `osac get models` to inspect the
current Models API results:

```bash
osac get model-placement-clusters
osac get models
```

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
