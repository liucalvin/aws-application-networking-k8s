# Gateway API Conformance Tests

Runs the upstream [Gateway API conformance suite](https://gateway-api.sigs.k8s.io/concepts/conformance/) against the VPC Lattice controller.

## Prerequisites

- `kubectl` access to an EKS cluster
- Go 1.24+ (newer versions auto-downloaded as needed)
- Helm 3 or 4 (if using `INSTALL_CONTROLLER`)
- **Service Network**: The cluster's VPC must have a Service Network VPC Association (SNVA) with the service network used for the tests. Without it, traffic tests fail with connection resets.
  - With `INSTALL_CONTROLLER`: a service network named `conformance-test` must exist
  - Without: uses whatever service network the locally running controller is configured with

## Usage

```bash
# Controller already running
GATEWAY_API_VERSION=v1.4.0 CONTROLLER_VERSION=v2.0.1 make conformance-test

# Install controller via Helm
GATEWAY_API_VERSION=v1.4.0 CONTROLLER_VERSION=v2.0.1 INSTALL_CONTROLLER=true make conformance-test

# Use a local chart (extra Helm arguments are passed through; apply its CRDs yourself when using --skip-crds)
kubectl apply --server-side --force-conflicts -f helm/crds
GATEWAY_API_VERSION=v1.5.0 CONTROLLER_VERSION=dev INSTALL_CONTROLLER=true \
  CONFORMANCE_HELM_CHART=./helm CONFORMANCE_HELM_ARGS="--skip-crds --set=image.tag=dev" make conformance-test

# Manual cleanup
make conformance-clean
```

Report saved to `conformance-report.yaml`. `make conformance-test` exits non-zero when the suite fails, after saving the report and cleaning up.

## CI

`.github/workflows/conformance-test.yaml` runs on manual dispatch only. It tests two targets one after another on the same cluster:

- `commit`: the controller image is built from the triggering commit and installed from the checked-out `helm/` chart.
- `release`: the latest `vX.Y.Z` tag, installed from its published chart and image. It is skipped with a warning until both are published, because tags are pushed before the artifacts.

Both targets use the wrapper, skip list and Gateway API version (from `go.mod`) of the triggering commit, so a release is judged by today's expectations. The report and controller logs are uploaded as artifacts, and the job fails when `make conformance-test` fails.

Setup the workflow needs:

- A GitHub environment `conformance-test`, restricted to the `main` branch, with secrets `AWS_DEFAULT_REGION`, `CLUSTER_NAME`, `INTEGRATION_TEST_IAM_ROLE`, `ECR_PUBLISH_IAM_ROLE` and `PRIVATE_IMAGE_REPOSITORY`.
- An OIDC trust on the IAM role for `repo:aws/aws-application-networking-k8s:environment:conformance-test`, with a max session of at least 4 hours.
- A cluster dedicated to this workflow (a VPC can join only one service network, so it cannot be the e2e cluster) with amd64 nodes that can pull from public ECR and from the private image repository (`PRIVATE_IMAGE_REPOSITORY`, used by the `commit` target), a VPC associated with the `conformance-test` service network, and the `aws-application-networking-system` namespace with a `gateway-api-controller` service account that already has the controller's IAM permissions.

The runner pod has cluster-admin, and the cluster state is reset on every run: Gateway API CRDs are deleted and reinstalled.

## Running with Local Controller

In one terminal, run the controller from source:

```bash
AWS_EC2_METADATA_DISABLED=false \
REGION=us-west-2 \
CLUSTER_VPC_ID=<vpc-id> \
AWS_ACCOUNT_ID=<account-id> \
CLUSTER_NAME=<cluster-name> \
DEFAULT_SERVICE_NETWORK=conformance-test \
ENABLE_SERVICE_NETWORK_OVERRIDE=true \
DEV_MODE=1 \
LOG_LEVEL=debug \
go run cmd/aws-application-networking-k8s/main.go
```

In another terminal:

```bash
GATEWAY_API_VERSION=v1.5.1 CONTROLLER_VERSION=v2.0.1 make conformance-test
```

## Files

- `conformance_test.go` — Test wrapper configuring timeouts, skip list, and Lattice settings
- `skip-tests.yaml` — Skipped tests with categories: `architectural-limitation`, `lattice-feature-limitation`, `controller-bug`
