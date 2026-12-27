# Kubernetes observability & Helm lifecycle runbook

**Environment:** DEV / Minikube · **Date:** 27 December 2026\
**Scope:** Harness CD, Rancher, public Helm charts, Splunk OpenTelemetry Collector and logging.

## 1. Architecture

``` text
Harness CD (K8s-Platform)
  |-- Public Helm repository
  |-- Project File Store (values overrides)
  |-- Account-level secrets
  |
  v
Harness Delegate (Docker on AWS EC2)
  |
  v
Rancher connector -> Minikube cluster
  |
  +-- OTel agent (DaemonSet)
  +-- OTel cluster receiver (Deployment)
       |-- Metrics / traces -> Splunk Observability Cloud (us1)
       +-- Logs -> Cribl HEC -> downstream destination (unverified)
```

The objective is to install, upgrade and remove applications using Harness Native Helm without maintaining a private Git or Helm repository. The telemetry destinations are configured; successful ingestion has not yet been demonstrated in the available records.

## 2. Configuration inventory

  ------------------------------------------------------------------------------------------------
  Component                           Value
  ----------------------------------- ------------------------------------------------------------
  Harness organization                default

  Project / identifier                K8s-Platform / K8sPlatform

  Module                              Continuous Delivery

  Delegate container                  jolly_ritchie

  Delegate host                       AWS EC2

  Rancher connector                   rancher-vgunti (account scope)

  Rancher cluster                     minikube-vm (c-82pkm)

  Minikube VM address                 192.168.1.50

  Observed Kubernetes node address    192.168.50.4

  Environment / identifier            k8s-dev-01 / k8sdev01

  Environment type                    PreProduction

  Infrastructure / identifier         k8s-dev-01-infra / k8sdev01infra

  Deployment type                     Native Helm

  Namespace                           splunk-otel-collector

  Fixed release name                  splunk-otel-collector-release

  Service / identifier                splunk-otel-collector-service / splunkotelcollectorservice

  Helm connector identifier           SplunkOTelHelm

  Chart / version                     splunk-otel-collector / 0.167.0

  Helm version                        V3

  Public repository                   https://signalfx.github.io/splunk-otel-collector-chart

  Values file                         /k8s-dev-01-overrides/otel/otel.yaml
  ------------------------------------------------------------------------------------------------

## 3. Harness setup

### 3.1 Delegate and Rancher

1.  Run the Harness Docker delegate on AWS EC2 and confirm it is healthy in Harness. The existing container is `jolly_ritchie`.
2.  Confirm Rancher has imported the local Minikube cluster `minikube-vm`.
3.  Configure the account-level Rancher connector `rancher-vgunti` and select cluster `c-82pkm` in the infrastructure.
4.  Validate connector connectivity before running pipelines. Original delegate installation commands and Rancher credentials are not available in this record.

``` bash
docker ps --filter name=jolly_ritchie
kubectl get nodes -o wide
kubectl get pods -A
```

### 3.2 Environment and infrastructure

In Continuous Delivery, create or select `k8s-dev-01` (PreProduction, inline infrastructure). Add `k8s-dev-01-infra` using Native Helm, the Rancher connector and the namespace `splunk-otel-collector`. Simultaneous deployments were left unchecked.

Set the Helm release name to `splunk-otel-collector-release`. The original expression `release-<+INFRA_KEY_SHORT_ID>` produced `release-0edaa7`. Changing the release name creates a separate release; it does not rename the old release.

Create the namespace before the first deployment if it does not exist:

``` bash
kubectl get namespace splunk-otel-collector
kubectl create namespace splunk-otel-collector
```

The second command is only needed when the namespace is absent. Automatic namespace creation remains pending.

### 3.3 Service and chart

Create a Native Helm service named `splunk-otel-collector-service`. Configure the public HTTP Helm repository above, chart `splunk-otel-collector`, Helm V3 and version `0.167.0`. The chart manifest identifier was `splunk_otel_chart`.

Use a separate values override manifest `myoteloverride`. Select **Harness File Store** as its store, at project scope, and select `/k8s-dev-01-overrides/otel/otel.yaml`. Do not select InheritFromManifest for this external values file: that previously caused a NoSuchFileException because Harness searched inside the chart.

### 3.4 Secrets

Create these account-level text secrets using the appropriate token values. Never paste actual tokens into this runbook or pipeline logs.

  Secret identifier       Purpose
  ----------------------- -----------------------------------
  splunk-obs-k8s-dev-01   Splunk Observability access token
  splunk-hec-k8s-dev-01   HEC token for Cribl input

Secret creation was confirmed; runtime resolution and destination authentication remain to be verified.

## 4. Helm values override

The following is the latest proposed corrected DEV configuration. The `agent` block must be at the root, not under `splunkObservability`. The control-plane keys were confirmed in the supplied chart defaults; the kubelet override still needs runtime validation.

``` yaml
clusterName: minikube
environment: development

splunkObservability:
  realm: "us1"
  accessToken: "<+secrets.getValue('account.splunk-obs-k8s-dev-01')>"
  metricsEnabled: true
  tracesEnabled: true

agent:
  controlPlaneMetrics:
    controllerManager:
      enabled: false
    scheduler:
      enabled: false
  config:
    receivers:
      kubelet_stats:
        insecure_skip_verify: true

splunkPlatform:
  endpoint: "https://default.main.keen-hall-3ufjhjk.cribl.cloud:8088/services/collector"
  token: "<+secrets.getValue('account.splunk-hec-k8s-dev-01')>"
  index: "k8s"
  logsEnabled: true
  metricsEnabled: false
  tracesEnabled: false
  insecureSkipVerify: true
```

**Verify endpoint spelling:** An earlier configuration used `keen-hall-3ufjhk` rather than the latest `keen-hall-3ufjhjk`. The latest value is preserved above, but confirm the correct hostname and HEC path in Cribl before deployment. The chart defaults recommend `/services/collector/event` for field extraction; confirm the path accepted by your Cribl input.

**Security:** Both TLS verification bypasses are DEV-only workarounds. Prefer trusted certificates and hostname/IP SAN validation. The HEC setting is independent of kubelet TLS. Helm release metadata and Kubernetes Secrets may contain resolved credentials; restrict access and avoid sharing raw rendered manifests or values.

## 5. Deployment pipeline

  Setting            Value
  ------------------ ----------------------
  Pipeline           Deploy-Splunk-OTel
  Identifier         DeploySplunkOTel
  Stage              Deploy-OTel-DEV
  Stage identifier   DeployOTelDEV
  Stage type         Deploy / Native Helm
  Execution          Helm Deploy
  Timeout            10m
  Skip dry run       false
  Rollback           Helm Rollback

1.  Select the service, environment and infrastructure from section 2.
2.  Configure Helm Deploy and the Helm Rollback strategy.
3.  Save and run the pipeline. Confirm successful execution and ready agent/cluster receiver pods.
4.  To change values, edit the File Store file and rerun the same pipeline. No uninstall is required for normal upgrades.

``` bash
helm list -A
helm status splunk-otel-collector-release -n splunk-otel-collector
kubectl get pods -n splunk-otel-collector
kubectl get daemonset,deployment -n splunk-otel-collector
```

Observed chart and app version: `0.167.0`. The fixed release was deployed at revision 1, and both collector pods were previously confirmed ready.

## 6. Deletion pipeline

  Setting              Value
  -------------------- -------------------------------
  Pipeline             Delete-Splunk-OTel
  Identifier           DeleteSplunkOTel
  Stage                Delete-OTel-DEV
  Stage identifier     DeleteOTelDEV
  Stage type           Deploy / Native Helm
  Execution strategy   Blank Canvas
  Step                 Helm Delete
  Target               splunk-otel-collector-release
  Namespace            splunk-otel-collector

Reuse the same service, environment and infrastructure. Choose Blank Canvas rather than Rolling so no Helm Deploy or Helm Rollback steps are inserted automatically. Add the native Helm Delete step. Confirm the resolved target before execution. A manual approval and a non-redeploying failure strategy are recommended enhancements, not confirmed existing settings.

Equivalent CLI operation (for reference, not required when using Harness):

``` bash
helm uninstall splunk-otel-collector-release -n splunk-otel-collector
```

The old generated release was manually removed during the release-name migration:

``` bash
helm uninstall release-0edaa7 -n splunk-otel-collector
```

### Validation evidence

After the deletion workflow, the final `helm list -A` showed only `fleet-agent-c-82pkm` and `rancher-webhook`. The user also supplied these results:

``` text
$ kubectl get all -n splunk-otel-collector
No resources found in splunk-otel-collector namespace.

$ helm list -n splunk-otel-collector --all
NAME  NAMESPACE  REVISION  UPDATED  STATUS  CHART  APP VERSION
```

Release removal and workload cleanup were confirmed. The namespace was retained. `kubectl get all` does not enumerate every resource type; use additional checks if auditing residual resources:

``` bash
kubectl get namespace splunk-otel-collector
kubectl get cm,secret,sa,role,rolebinding,pvc -n splunk-otel-collector
```

Later collector logs indicate the collector was running again. The deletion evidence describes that earlier execution, not the current live cluster state.

## 7. Troubleshooting

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Symptom                                 Cause / diagnosis                                        Resolution
  --------------------------------------- -------------------------------------------------------- ------------------------------------------------------------------------
  NoSuchFileException for values          InheritFromManifest selected                             Select Harness File Store

  Namespace not found                     Namespace absent                                         Create namespace before deployment

  Unexpected second release               Release name changed                                     Remove old release after confirming target

  Scheduler port 10259 refused            Endpoint inaccessible; possibly localhost-only binding   Disable scheduler scrape for DEV, or securely expose endpoint

  Controller manager port 10257 refused   Endpoint inaccessible; possibly localhost-only binding   Disable controller manager scrape for DEV, or securely expose endpoint

  Kubelet port 10250 x509 error           Certificate lacks IP SAN for 192.168.50.4                DEV receiver override; production certificate remediation

  Overrides not applied                   Incorrect YAML indentation                               Move agent block to root
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### Inspect supported chart values

``` bash
helm show values splunk-otel-collector \
  --repo https://signalfx.github.io/splunk-otel-collector-chart \
  --version 0.167.0 > /tmp/splunk-otel-default-values.yaml

grep -inE -C 6 'scheduler|controllerManager|kubelet|insecureSkipVerify' \
  /tmp/splunk-otel-default-values.yaml
```

The supplied chart values confirm `agent.controlPlaneMetrics.scheduler.enabled`, `agent.controlPlaneMetrics.controllerManager.enabled`, and merge support under `agent.config`.

### Verify after the proposed fix

``` bash
kubectl rollout status daemonset/splunk-otel-collector-release-agent \
  -n splunk-otel-collector
kubectl logs -n splunk-otel-collector \
  daemonset/splunk-otel-collector-release-agent --since=5m -f
```

Observe at least two collection intervals (default one minute). Confirm scheduler/controller warnings disappear and kubelet scraping succeeds. If not, inspect the effective receiver configuration locally without exposing tokens. Disabling the two control-plane receivers intentionally removes their metrics; it does not restore their endpoints.

## 8. Logging and dispatcher integration

### 8.1 Confirmed Kubernetes logging design

The OTel chart is configured to collect Kubernetes container logs and export them using HEC to Cribl, with index `k8s`. Metrics and traces are directed to Splunk Observability rather than HEC. The supplied chart defaults enable container log collection, exclude the agent's own logs and disable journald collection by default.

### 8.2 Dispatcher logging --- documentation pending

The dispatcher work from 26 December was requested for inclusion, but the prior conversation/configuration was not available and the file search returned only OTel chart defaults. No dispatcher product, paths, logging configuration, routing rules or successful ingestion evidence can be established from those records.

Complete this section from yesterday's chat or configuration:

  --------------------------------------------------------------------------------------------------
  Item                                To capture
  ----------------------------------- --------------------------------------------------------------
  Dispatcher application / host       Product, deployment and environment

  Log sources                         Access, error, application or other actual files

  Collection method                   Agent, file tail, syslog or other actual method

  Parsing                             Timestamp, multiline, source and sourcetype

  Routing                             Cribl source, pipeline, route and destination, if applicable

  Authentication                      Secret references only

  Validation                          Sample sanitized event and destination search
  --------------------------------------------------------------------------------------------------

Do not assume dispatcher logs use the same collector or HEC route as Kubernetes logs. If dispatcher logs are container stdout/stderr in this cluster, default container collection may capture them; host files would require an appropriate file receiver and mounts. These are possible approaches, not a record of yesterday's implementation.

### 8.3 Suggested telemetry validation

-   Check Cribl input status and live data for the Kubernetes HEC source.
-   Verify the intended downstream destination and index routing.
-   If routed to Splunk Platform, search `index=k8s` over a recent time window and inspect Kubernetes metadata.
-   In Splunk Observability, filter Kubernetes infrastructure by cluster `minikube` and environment `development`; verify recent metrics.
-   Generate instrumented application traffic and verify traces in APM. Collector installation alone does not instrument every application.

## 9. Status and next actions

  -------------------------------------------------------------------------------------------------
  Item                                            Status
  ----------------------------------------------- -------------------------------------------------
  Delegate / Rancher connectivity                 Working during deployment

  Public chart / File Store integration           Verified

  Helm install and release-name migration         Verified

  Native Helm deletion and workload cleanup       Verified in earlier execution

  Account secrets                                 Created; resolution unverified

  Latest Minikube scrape overrides                Proposed; redeployment and verification pending

  Cribl hostname and HEC ingestion                Verify

  Splunk metrics / traces ingestion               Verify

  Automatic namespace creation                    Pending

  Manual deletion approval / reusable templates   Recommended

  Dispatcher logging history                      Missing source material
  -------------------------------------------------------------------------------------------------

## 10. Reference material

-   Public chart repository: https://signalfx.github.io/splunk-otel-collector-chart
-   Chart source: https://github.com/signalfx/splunk-otel-collector-chart
-   Advanced configuration: https://github.com/signalfx/splunk-otel-collector-chart/blob/main/docs/advanced-configuration.md
-   Implementation evidence: conversation terminal output, Harness configuration discussion and user-supplied chart default values for version 0.167.0 (27 December 2026).

This runbook records the available implementation history and separates confirmed results from proposed changes. It is not a live audit of the cluster or an export of the Harness pipeline definitions.
