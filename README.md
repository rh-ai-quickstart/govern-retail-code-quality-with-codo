# Qodo - The AI Code Review and Governance Layer.

See how Qodo on OpenShift catches critical bugs and enforces enterprise dependency policies in a single pull request, before code reaches production.

## Table of Contents

- [Quick Start](#quick-start)
- [Overview](#overview)
- [Detailed description](#detailed-description)
  - [See it in action](#see-it-in-action)
  - [Architecture diagrams](#architecture-diagrams)
- [Requirements](#requirements)
  - [Minimum hardware requirements](#minimum-hardware-requirements)
  - [Minimum software requirements](#minimum-software-requirements)
  - [Required user permissions](#required-user-permissions)
- [Deploy](#deploy)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
    - [Sign in](#sign-in)
    - [Connect your Git provider](#connect-your-git-provider)
    - [Test model access](#test-model-access)
    - [Connect a model](#connect-a-model)
    - [Option: private access](#option-private-access)
  - [Validating the deployment](#validating-the-deployment)
  - [Delete](#delete)
- [Repository structure](#repository-structure)
- [References](#references)
- [Tags](#tags)

## Quick Start

Install Qodo 7.32.8 in an OpenShift project with one `values.yaml`, sign in and connect your Git provider from the portal. OpenShift Routes are the default; a private option keeps everything inside the cluster. Every step is in [Deploy](#deploy).

## Overview

This quickstart demonstrates how Qodo on Red Hat OpenShift brings AI-powered code review and governance into enterprise development workflows. It helps engineering teams improve code quality, enforce organizational standards, and maintain consistency across human-written and AI-generated code. Using a real-world retail scenario, you'll learn how to detect critical defects and prevent policy violations before code reaches production. [Explore Qodo’s code review and governance platform](https://www.qodo.ai/)

## Detailed description

A developer adds stock reservations and a new dependency to the same pull request. The subtraction looks reasonable when stock is plentiful. When demand exceeds supply, it leaves inventory negative. The dependency creates a second review question. Its tarball comes directly from public npm, while this retailer requires its internal registry.

Give Qodo the registry policy once. On the pull request, the checkout developer can inspect the stock calculation alongside the policy finding, reproduce the oversell locally, and push one fix. The reviewer can then trace what changed between commits in the Qodo portal. For a retailer with several teams, that shared rule carries an engineering decision into each team’s review. [How a Fortune 100 retailer uses Qodo](https://www.qodo.ai/blog/case-study-fortune-100-company-improves-code-quality-with-qodo/)

### See it in action

[Watch Qodo’s 3.0 product overview on YouTube](https://www.youtube.com/watch?v=ulEZK4SIDRs) for a look at how teams apply their engineering standards to AI-generated code.

### Architecture diagrams

![The Git provider sends a review webhook to Qodo on OpenShift. Qodo calls the OpenShift AI model endpoint and publishes findings to the pull request and its portal.](docs/images/qodo-openshift-architecture.svg)

The Git provider delivers the review event to the webhook Route. Qodo loads the diff and the team’s active rule, sends the review request through its AI gateway, and records the findings. The developer sees them on the PR and in the portal.

## Requirements

The base installation runs Qodo in one OpenShift project with bundled PostgreSQL with pgvector, Redis, RabbitMQ and local Zitadel sign-in. Reviewing pull requests also needs an AI model endpoint and a Git provider, which you connect after the install.

### Minimum hardware requirements

- Linux AMD64 workers with about 6 vCPU and 20 GiB of memory free for the installation's requests.
- A default StorageClass with ReadWriteOnce provisioning and room for five claims, 141 GiB in total: two 50 GiB Git caches, 20 GiB for PostgreSQL, 16 GiB for RabbitMQ and 5 GiB for Redis.
- Qodo itself needs no GPU. A model served on OpenShift AI uses its own compute.

For larger teams, size workers and storage from the [Qodo capacity planning](https://docs.qodo.ai/on-prem/qodo-on-premise/infrastructure-requirements#cluster-access-and-capacity) guidance.

### Minimum software requirements

| Component | Version or capability |
| --- | --- |
| Cluster | OpenShift 4.17 or later (Kubernetes 1.30 or later). [OpenShift support statement](https://docs.qodo.ai/on-prem/qodo-on-premise/infrastructure-requirements#red-hat-openshift-support) |
| Security | The default `restricted-v2` SCC. Do not grant `anyuid` or set fixed user and group IDs; OpenShift assigns them. |
| Routes | The router's default `*.apps` certificate is issued by a public CA, such as Let's Encrypt. Qodo's pods call its own hostnames through the router, and Git providers deliver webhooks to them. A self-signed router certificate needs one extra step in [Prerequisites](#prerequisites). |
| Network | Workers can pull images from `artif-reg-self-hosted.codium.ai`. Your workstation can reach `artifacts-self-hosted.qodo.ai`. If the project has a default-deny NetworkPolicy, allow traffic between its pods, DNS, the Kubernetes API and the router. |
| Workstation | Helm 3.8 or later, kubectl 1.25 or later and a browser. OpenSSL and Google Chrome or Chromium for the private access option. |
| Qodo license | A Qodo evaluation license: your registry username (Trial email) and license ID. |

The bundled PostgreSQL and Redis are fine for a proof of concept. For full production, we recommend external PostgreSQL and Redis.

Production deployments usually add external PostgreSQL, corporate SSO, monitoring and autoscaling. See [database setup](https://docs.qodo.ai/on-prem/qodo-on-prem-helm-chart-overview#5-database), [SSO configuration](https://docs.qodo.ai/on-prem/qodo-on-prem-helm-chart-overview), [network requirements](https://docs.qodo.ai/on-prem/qodo-on-premise/network-and-security-considerations) and [optional infrastructure dependencies](https://docs.qodo.ai/on-prem/qodo-on-premise/infrastructure-requirements).

### Required user permissions

- **Cluster administrator, once.** Creates the project, grants the evaluator the `admin` role in it and, if the router certificate is self-signed, adds its CA to the project.
- **Evaluator.** The `admin` role in the prepared project. Installs Qodo with Helm, signs in and promotes the first administrator.
- **Git provider administrator.** Approves the Qodo integration for the demo repositories. The developer needs permission to push a branch and open a pull request.
- **Model consumer.** Permission to call the selected chat and embedding models from the Qodo project.

## Deploy

Install Qodo 7.32.8 with standard images in an OpenShift project, publish it through OpenShift Routes and sign in from your browser. You can add AI models, Git, webhooks and corporate SSO later. If nothing may be exposed outside the cluster, use [private access](#option-private-access) instead.

> **Tested with:** Qodo 7.32.8 on Red Hat OpenShift 4.22 (Kubernetes 1.35) and Helm 4.2, installed by a user with only the `admin` role in the project. Both the Routes default and the private access option were installed, signed in to and upgraded in place.

### Prerequisites

Before you start, you need:

- your Qodo Trial email and license ID
- the `values.yaml` for your project. [`quickstart/openshift/values.yaml`](quickstart/openshift/values.yaml) is ready for a project named `qodo-eval`. It contains no credentials.
- Helm 3.8 or later, kubectl 1.25 or later and a browser
- the `admin` role in a prepared project

A prepared project is an empty, dedicated OpenShift project that meets the [requirements](#requirements). The cluster administrator creates it once:

```bash
NS=qodo-eval
EVALUATOR='evaluator-openshift-user'
kubectl create namespace "$NS"
kubectl create rolebinding qodo-evaluator --clusterrole=admin --user="$EVALUATOR" -n "$NS"
kubectl get storageclass   # one class must show (default)
```

For the Routes default only: if the router uses OpenShift's self-signed default certificate, the cluster administrator also gives Qodo's pods its CA. Skip this step for [private access](#option-private-access), which creates its own `custom-ca-cert` Secret:

```bash
kubectl get configmap default-ingress-cert -n openshift-config-managed \
  -o jsonpath='{.data.ca-bundle\.crt}' > router-ca.pem
kubectl create secret generic custom-ca-cert -n "$NS" --from-file=router-ca.pem
```

### Installation

1. **Get the values files.** Clone the quickstart and copy the install and model values into a new directory, for example `~/qodo-eval`. Run every later command from that directory.

```bash
git clone https://github.com/rh-ai-quickstart/qodo-code-review-and-governance.git
mkdir -p ~/qodo-eval
cp qodo-code-review-and-governance/quickstart/openshift/values.yaml ~/qodo-eval/values.yaml
cp qodo-code-review-and-governance/quickstart/model/values.yaml ~/qodo-eval/model-values.yaml
cd ~/qodo-eval
```

2. **Set your context, project and Trial email.**

```bash
CTX="$(kubectl config current-context)"
NS=qodo-eval
TRIAL_EMAIL='your-trial-email'
```

3. **Write your cluster's apps domain into `values.yaml`.** It is the part of the console address after `console-openshift-console.`:

```bash
APPS_DOMAIN="$(kubectl --context "$CTX" get configmap console-public -n openshift-config-managed \
  -o jsonpath='{.data.consoleURL}' | sed 's#^https://console-openshift-console\.##')"
echo "${APPS_DOMAIN:?could not read the apps domain}"
sed -i.orig "s/CLUSTER_APPS_DOMAIN/$APPS_DOMAIN/g" values.yaml
```

4. **Install Qodo using Helm.**

```bash
helm registry login artifacts-self-hosted.qodo.ai --username "$TRIAL_EMAIL"

helm upgrade --install qodo \
  oci://artifacts-self-hosted.qodo.ai/codium-stack/qodo-onprem/qodo-onprem \
  --version 7.32.8 --kube-context "$CTX" --namespace "$NS" \
  -f ./values.yaml --timeout 15m
```

At the `Password:` prompt, enter your Trial license ID.

5. **Pause the repository sync job.** The hourly sync job always calls the AI gateway, which stays off in this installation. Pause the job until you connect AI:

```bash
kubectl --context "$CTX" -n "$NS" patch cronjob qodo-sync-installations -p '{"spec":{"suspend":true}}'
```

6. **Wait for the installation.** Wait until all pods are Ready, all jobs are Complete and all claims are Bound. The first installation takes several minutes.

```bash
kubectl --context "$CTX" -n "$NS" get pods,jobs,pvc,routes
```

#### Sign in

Display the first administrator password, then open the portal at `https://qodo-app-qodo-eval.<apps domain>`:

```bash
kubectl --context "$CTX" -n "$NS" get secret qodo-zitadel-secrets \
  -o jsonpath='{.data.ZITADEL_INITIAL_ADMIN_PASSWORD}' | base64 -d; echo
echo "https://qodo-app-qodo-eval.$APPS_DOMAIN"
```

Sign in as `zitadel-admin@zitadel.qodo-auth-qodo-eval.<apps domain>` with the password. Complete any enrollment prompts, then set a new password when Zitadel asks.

Qodo makes no one an administrator automatically. After this first sign-in, promote the account:

```bash
kubectl --context "$CTX" -n "$NS" exec deploy/qodo-platform -- \
  python -m modules.auth.scripts.promote_admin_cli \
  --email admin@qodo-eval.internal --workspace-id onprem-workspace --yes
```

Reload the portal. If **Account management** does not appear, sign out and sign in again.

#### Connect your Git provider

In the portal, open **Integrations**, choose your Git provider and select **Add installation**. The wizard connects Qodo to your organization. For GitHub it creates a private GitHub App and you choose the repositories it can access. The provider delivers webhooks to `https://qodo-webhooks-qodo-eval.<apps domain>`. [Git provider setup](https://docs.qodo.ai/on-prem/git-integration/setup-the-git-integration)

Qodo reviews pull requests once a model endpoint is configured.

#### Test model access

Qodo reaches your model from inside the project, through its AI gateway, with the API key in the `qodo-openai` Secret. The model endpoint must serve an OpenAI-compatible API with a chat model that supports tool calls and an embedding model at one base URL, for example a model gateway such as MaaS. You can run this check after [Installation](#installation) step 2, before you install Qodo.

1. **Set the endpoint and store its API key.** Use the HTTPS base URL including `/v1`. If the endpoint needs no key, enter any value:

```bash
MODEL_BASE_URL='https://your-model-endpoint/v1'
CHAT_MODEL='your-chat-model'
EMBEDDING_MODEL='your-embedding-model'
read -rsp 'Model API key: ' MODEL_API_KEY; echo
printf '%s' "$MODEL_API_KEY" | kubectl --context "$CTX" -n "$NS" \
  create secret generic qodo-openai --from-file=OPENAI_API_KEY=/dev/stdin
unset MODEL_API_KEY
```

2. **Run the check in the project.** A temporary pod calls the chat model with a tool and asks the embedding model for 2000 and 1024 values, the sizes Qodo stores by default:

```bash
kubectl --context "$CTX" -n "$NS" run qodo-model-check --rm -i --restart=Never \
  --image=registry.access.redhat.com/ubi9/ubi-minimal \
  --env=MODEL_BASE_URL="$MODEL_BASE_URL" --env=CHAT_MODEL="$CHAT_MODEL" \
  --env=EMBEDDING_MODEL="$EMBEDDING_MODEL" --override-type=strategic \
  --overrides='{"spec":{"containers":[{"name":"qodo-model-check",
    "env":[{"name":"MODEL_API_KEY","valueFrom":{"secretKeyRef":{"name":"qodo-openai","key":"OPENAI_API_KEY"}}}],
    "securityContext":{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},
      "runAsNonRoot":true,"seccompProfile":{"type":"RuntimeDefault"}}}]}}' \
  -- sh -c '
set -eu
url="${MODEL_BASE_URL%/}"
auth="Authorization: Bearer $MODEL_API_KEY"
chat=$(curl -fsS --max-time 60 "$url/chat/completions" -H "$auth" -H "Content-Type: application/json" -d "{\"model\":\"$CHAT_MODEL\",\"messages\":[{\"role\":\"user\",\"content\":\"Call the get_status tool.\"}],\"tools\":[{\"type\":\"function\",\"function\":{\"name\":\"get_status\",\"description\":\"Return the service status.\",\"parameters\":{\"type\":\"object\",\"properties\":{}}}}],\"max_tokens\":256}" | tr -d " \n\t")
case "$chat" in *\"tool_calls\":\[\{*) echo "Chat model: tool call OK" ;; *) echo "Chat model: no tool call in the response"; exit 1 ;; esac
for dim in 2000 1024; do
  emb=$(curl -fsS --max-time 60 "$url/embeddings" -H "$auth" -H "Content-Type: application/json" -d "{\"model\":\"$EMBEDDING_MODEL\",\"input\":\"Qodo\",\"dimensions\":$dim}" | tr -d " \n\t")
  values=${emb#*\"embedding\":\[}; values=${values%%\]*}
  n=$(( $(printf %s "$values" | tr -cd , | wc -c) + 1 ))
  [ "$n" -eq "$dim" ] || { echo "Embedding model: returned $n values, not $dim"; exit 1; }
  echo "Embedding model: $dim values OK"
done'
```

A working endpoint prints `Chat model: tool call OK` and `Embedding model: 2000 values OK` and `1024 values OK`. If the embedding model cannot return 2000 values, ask Qodo for the embedding dimension settings before you install, because Qodo sizes its database at the first install. After you connect the model, you can also run Qodo's own gateway checks. [Verify model access and application behavior](https://docs.qodo.ai/on-prem/ai-gateway#5-verify-model-access-and-application-behavior)

#### Connect a model

**Option A: Use your own model (MaaS - Model as a Service).** Use the base URL, model names and API key your provider gives you.

**Option B: Use a model served by vLLM on OpenShift AI.** Have the model-serving team deploy a chat model with tool calling enabled and an embedding model, and give you one OpenAI-compatible base URL for both.

Both options use [`quickstart/model/values.yaml`](quickstart/model/values.yaml), which you copied to `model-values.yaml` in step 1. It turns on Qodo's AI gateway, starts the review workers and sends every review role to your chat model. For models on separate endpoints, see [Qodo AI gateway configuration](https://docs.qodo.ai/on-prem/ai-gateway).

1. **Write your models into `model-values.yaml`.** Use the variables from [Test model access](#test-model-access), and set your chat model's context window in tokens:

```bash
CHAT_CONTEXT_TOKENS=32768
sed -i.orig -e "s#MODEL_BASE_URL#$MODEL_BASE_URL#g" \
  -e "s#EMBEDDING_MODEL_NAME#$EMBEDDING_MODEL#g" -e "s#CHAT_MODEL_NAME#$CHAT_MODEL#g" \
  -e "s#CHAT_CONTEXT_TOKENS#$CHAT_CONTEXT_TOKENS#g" model-values.yaml
```

2. **Upgrade Qodo with both values files.**

```bash
helm upgrade qodo \
  oci://artifacts-self-hosted.qodo.ai/codium-stack/qodo-onprem/qodo-onprem \
  --version 7.32.8 --kube-context "$CTX" --namespace "$NS" \
  -f ./values.yaml -f ./model-values.yaml --timeout 15m
```

3. **Resume the sync job** once the new pods are Ready:

```bash
kubectl --context "$CTX" -n "$NS" get pods
kubectl --context "$CTX" -n "$NS" patch cronjob qodo-sync-installations -p '{"spec":{"suspend":false}}'
```

#### Option: private access

Use [`quickstart/openshift-private/values.yaml`](quickstart/openshift-private/values.yaml) to keep everything inside the cluster. It creates no Route, needs no DNS record or certificate, and serves Qodo through an HTTPS gateway inside the project with a certificate the installation generates. You reach it through a localhost tunnel. Git providers cannot deliver webhooks to a private installation, so use Routes to review pull requests.

Follow the same installation steps with two changes: in step 1, copy `quickstart/openshift-private/values.yaml` instead, and skip step 3 (the apps domain). Start the tunnel, which listens on 127.0.0.1 only, then display the first administrator password:

```bash
kubectl --context "$CTX" -n "$NS" port-forward --address 127.0.0.1 \
  service/qodo-private-gateway 8443:443 >/dev/null &
kubectl --context "$CTX" -n "$NS" get secret qodo-zitadel-secrets \
  -o jsonpath='{.data.ZITADEL_INITIAL_ADMIN_PASSWORD}' | base64 -d; echo
```

Open Chrome with a separate profile. It sends the project hostnames to the tunnel and accepts only this installation's certificate:

```bash
kubectl --context "$CTX" -n "$NS" get secret qodo-private-tls \
  -o jsonpath='{.data.tls\.crt}' | base64 -d > qodo-private.crt
SPKI="$(openssl x509 -in qodo-private.crt -pubkey -noout |
  openssl pkey -pubin -outform der | openssl dgst -sha256 -binary | base64)"
CHROME='/Applications/Google Chrome.app/Contents/MacOS/Google Chrome'   # Linux: google-chrome
"$CHROME" --user-data-dir="$PWD/chrome-profile" \
  --host-resolver-rules="MAP *.$NS.svc.cluster.local 127.0.0.1:8443" \
  --ignore-certificate-errors-spki-list="$SPKI" \
  "https://qodo-app.$NS.svc.cluster.local"
```

Sign in as `zitadel-admin@zitadel.qodo-auth.qodo-eval.svc.cluster.local`, set a new password and promote the account as shown in [Sign in](#sign-in). When you finish, close Chrome and stop the tunnel with `kill %1`.

### Validating the deployment

1. Check that all pods are Ready, all jobs are Complete, all claims are Bound and, for the Routes default, that the Routes exist:

```bash
kubectl --context "$CTX" -n "$NS" get pods,jobs,pvc,routes
```

2. Open the portal and sign in as described in [Sign in](#sign-in). **Account management** appears after you promote the first administrator.
3. With a Git provider and a model connected, open a test pull request in a connected repository. Qodo posts its review on the pull request, and the findings also appear in the portal.

### Delete

1. Uninstall the Helm release and remove your Qodo registry login, which Helm keeps on your workstation:

```bash
helm uninstall qodo --kube-context "$CTX" --namespace "$NS"
helm registry logout artifacts-self-hosted.qodo.ai
```

2. Helm leaves the persistent volume claims and their data. To remove everything, the cluster administrator deletes the project, which also removes its claims and Secrets:

```bash
kubectl delete namespace "$NS"
kubectl get namespace "$NS"   # NotFound once deletion finishes
```

3. In the Git provider, remove the Qodo integration you added in [Connect your Git provider](#connect-your-git-provider). For the private access option, also delete `chrome-profile` and `qodo-private.crt` from your working directory.

## Repository structure

The licensed Qodo application chart comes from the OCI registry used in the install command. The repository contains the quickstart documentation, the values files and the starter chart supplied by Red Hat.

```text
.
├── chart/
│   ├── Chart.yaml                       # Red Hat quickstart starter chart
│   ├── values.yaml                      # Starter chart values
│   └── templates/test-model-access.yaml # Starter chart's Helm test
├── quickstart/
│   ├── openshift/values.yaml            # Install values, OpenShift Routes (project qodo-eval)
│   ├── openshift-private/values.yaml    # Install values, private access (project qodo-eval)
│   └── model/values.yaml                # Model values, one OpenAI-compatible endpoint
├── docs/images/
│   └── qodo-openshift-architecture.svg  # Webhook, inference, and review flow
├── LICENSE                              # Apache-2.0, covers this repository's content
└── README.md                            # Requirements, deployment steps and product video
```

This repository's documentation, values files and starter chart are licensed under the Apache License 2.0. Qodo itself is proprietary software, installed from the Qodo registry under your Qodo license terms.

## References

- [Deploy Qodo using Helm](https://docs.qodo.ai/on-prem/qodo-on-prem-helm-chart-overview)
- [Qodo infrastructure requirements](https://docs.qodo.ai/on-prem/qodo-on-premise/infrastructure-requirements)
- [Configure the Qodo AI gateway](https://docs.qodo.ai/on-prem/ai-gateway)
- [Connect your Git provider](https://docs.qodo.ai/on-prem/git-integration/setup-the-git-integration)
- [Manage review rules](https://docs.qodo.ai/governance/rule-enforcement/generate-and-manage-rules)
- [Red Hat OpenShift AI documentation](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed)

## Tags

- **Title:** Qodo - The AI Code Review and Governance Layer.
- **Description:** See how Qodo on OpenShift catches critical bugs and enforces enterprise dependency policies in a single pull request, before code reaches production.
- **Industry:** Retail
- **Product:** Red Hat OpenShift AI
- **Use case:** Code review
- **Partner:** Qodo
