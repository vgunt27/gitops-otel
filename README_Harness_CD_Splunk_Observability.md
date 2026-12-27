# Harness CD Deployment Observability with Splunk

## 1. Purpose

Monitor Native Helm install, upgrade, uninstall and rollback activity, failures and troubleshooting details using Harness Delegate logs in Splunk Enterprise. This runbook records the lab configuration and searches developed on December 27, 2026.

## 2. Architecture and configuration

Harness CD → Docker delegate on AWS EC2 → Rancher-managed Minikube → Helm releases. Delegate logs are already ingested in Splunk independently of the Kubernetes collector. Cribl routing was discussed; the precise delegate forwarding configuration was not verified.

  --------------------------------------------------------------------------------------------
  Item                                Configuration
  ----------------------------------- --------------------------------------------------------
  Splunk index                        `delegate`

  Sourcetype                          `harness:delegate`

  Delegate container                  `jolly_ritchie`

  Harness project                     `K8s-Platform`

  Environment                         `k8s-dev-01`

  Rancher connector                   Account-level `rancher-vgunti`

  Helm connectors                     Project-level `Splunk-OTel-Helm`, `OpenTelemetry-Helm`

  Splunk collector chart              `splunk-otel-collector` 0.167.0

  Demo chart                          `opentelemetry-demo` 0.43.1 (app 3.2.0)

  Demo values                         `/k8s-dev-01-demo-otel-apps/splunk-values.yaml`

  Collector values                    `/k8s-dev-01-overrides/otel/otel.yaml`
  --------------------------------------------------------------------------------------------

  --------------------------------------------------------------------------------------------------------------------------------
  Application             Namespace / release                                         Pipelines
  ----------------------- ----------------------------------------------------------- --------------------------------------------
  Splunk OTel             `splunk-otel-collector` / `splunk-otel-collector-release`   `Deploy-Splunk-OTel`, `Delete-Splunk-OTel`

  Demo                    `opentelemetry-demo` / `opentelemetry-demo-release`         `Deploy-OTel-Demo`, `Delete-OTel-Demo`
  --------------------------------------------------------------------------------------------------------------------------------

Historical collector releases: `release-0edaa7` (namespace `splunk-otel-collector`) and `release-5070fd` (namespace `observability`). Demo uses node-IP OTLP routing to the existing Splunk agent; bundled collector and local observability backends are disabled in the proposed override. Demo deployment was reported working; end-to-end telemetry delivery was not independently verified.

## 3. Delegate log inspection (optional)

On the EC2 delegate host, not Minikube:

``` bash
docker ps
docker inspect --format='{{.HostConfig.LogConfig.Type}}' jolly_ritchie
docker inspect --format='{{.LogPath}}' jolly_ritchie
docker logs --since 24h jolly_ritchie 2>&1 | grep -Ei 'helm|deploy|uninstall|rollback|delete' | tail -100
docker logs --tail 30 jolly_ritchie 2>&1
```

Redact credentials and tokens before sharing logs. No new ingestion is necessary for this lab.

## 4. SPL searches: discovery and validation

Use Search & Reporting, SPL (not SPL2), time range Today for the original lab, or an appropriate historical range. Each code block is a separate search. The initial examples originally used a proposed `harness` index; all searches below use the confirmed `delegate` index.

### 4.1 All Helm activity

``` spl
index=delegate sourcetype="harness:delegate" ("helm" OR "HelmDeploy" OR "HelmDelete")
| table _time host _raw
| sort 0 - _time
```

Initial screenshot: 644 matching events, not 644 deployments. Host was `unknown`.

### 4.2 Activity by release over time

``` spl
index=delegate sourcetype="harness:delegate"
| rex field=_raw "(?<release>splunk-otel-collector-release|opentelemetry-demo-release)"
| where isnotnull(release)
| timechart span=1h count by release
```

Counts log messages, not executions.

### 4.3 General delegate errors

``` spl
index=delegate sourcetype="harness:delegate" ("ERROR" OR "Exception" OR "failed")
| table _time host _raw
| sort 0 - _time
```

Not all matches are deployment failures; INFO-level controller discovery errors occurred during a successful deployment.

### 4.4 Successful Helm completion messages

``` spl
index=delegate sourcetype="harness:delegate" ("has been upgraded" OR "has been installed" OR "uninstalled")
| rex field=_raw "(?i)release\s+\"(?<release_name>[^\"]+)\""
| eval operation=case(match(_raw,"(?i)has been upgraded"),"Upgrade",match(_raw,"(?i)has been installed"),"Install",match(_raw,"(?i)release\s+\"[^\"]+\"\s+uninstalled"),"Delete")
| where isnotnull(release_name) AND isnotnull(operation)
| eval status="Success"
| table _time release_name operation status
| sort 0 - _time
```

Three upgrade completion messages observed. Install and uninstall completion patterns remain unverified.

### 4.5 Successful completion counts by release

``` spl
index=delegate sourcetype="harness:delegate" ("has been upgraded" OR "has been installed" OR "uninstalled")
| rex field=_raw "(?i)release\s+\"(?<release_name>[^\"]+)\""
| eval operation=case(match(_raw,"(?i)has been upgraded"),"Upgrade",match(_raw,"(?i)has been installed"),"Install",match(_raw,"(?i)release\s+\"[^\"]+\"\s+uninstalled"),"Delete")
| where isnotnull(release_name) AND isnotnull(operation)
| chart count over release_name by operation
```

Use a column chart; counts completion messages, not deduplicated executions.

### 4.6 Discover deletion logs

``` spl
index=delegate sourcetype="harness:delegate" ("uninstall" OR "uninstalled" OR "HelmDelete" OR "Helm Delete")
| table _time _raw
| sort 0 - _time
```

Two observed `Executing command - helm uninstall` messages. These establish attempts, not completion.

### 4.7 Combined deployment completion and deletion attempts

``` spl
index=delegate sourcetype="harness:delegate" ("has been upgraded" OR "has been installed" OR "helm uninstall")
| rex field=_raw "(?i)release\s+\"(?<deploy_release>[^\"]+)\""
| rex field=_raw "(?i)helm uninstall\s+(?<delete_release>\S+)"
| eval release_name=coalesce(deploy_release,delete_release)
| eval operation=case(match(_raw,"has been upgraded"),"Upgrade",match(_raw,"has been installed"),"Install",match(_raw,"Executing command.*helm uninstall"),"Delete")
| where isnotnull(release_name) AND isnotnull(operation)
| eval status=if(operation="Delete","Initiated","Success")
| table _time release_name operation status
| sort 0 - _time
```

### 4.8 Discover initial installations

``` spl
index=delegate sourcetype="harness:delegate" ("install" OR "installed" OR "does not exist" OR "Installing it now")
| table _time _raw
| sort 0 _time
```

67 matches in the screenshot; explicit `helm install` and failed install exceptions were observed.

### 4.9 All Helm command attempts

``` spl
index=delegate sourcetype="harness:delegate" "Executing command" ("helm install" OR "helm upgrade" OR "helm uninstall" OR "helm rollback")
| rex field=_raw "helm\s+(?<operation>install|upgrade|uninstall|rollback)\s+(?<release_name>\S+)"
| rex field=_raw "--namespace[=\s]+(?<namespace>\S+)"
| where isnotnull(release_name)
| eval operation=case(operation="install","Install",operation="upgrade","Upgrade",operation="uninstall","Delete",operation="rollback","Rollback")
| table _time release_name namespace operation
| sort 0 _time
```

Assumes the release follows the command verb, as in observed logs. Flags preceding the release would require a different extraction.

### 4.10 Failed Helm operations (raw)

``` spl
index=delegate sourcetype="harness:delegate" ("Failed to install helm chart" OR "Failed to upgrade helm chart" OR "Failed to uninstall" OR "Failed to delete helm" OR "Failed to rollback")
| rex field=_raw "(?i)helm\s+(?<operation>install|upgrade|uninstall|rollback)\s+(?<release_name>\S+)"
| rex field=_raw "--namespace[=\s]+(?<namespace>[^\s.]+)"
| eval status="Failed"
| eval operation=case(operation="install","Install",operation="upgrade","Upgrade",operation="uninstall","Delete",operation="rollback","Rollback",true(),"Unknown")
| table _time release_name namespace operation status _raw
| sort 0 - _time
```

Six error events observed; three per apparent failed installation. Only install failure pattern is confirmed.

### 4.11 Group duplicate failure messages

``` spl
index=delegate sourcetype="harness:delegate" ("Failed to install helm chart" OR "Failed to upgrade helm chart" OR "Failed to uninstall" OR "Failed to delete helm" OR "Failed to rollback")
| rex field=_raw "(?i)helm\s+(?<operation>install|upgrade|uninstall|rollback)\s+(?<release_name>\S+)"
| rex field=_raw "--namespace[=\s]+(?<namespace>[^\s.]+)"
| fillnull value="Unknown" release_name namespace operation
| bin _time span=1m
| stats count as error_events by _time release_name namespace operation
| eval status="Failed", operation=upper(operation)
| table _time release_name namespace operation status error_events
| sort 0 - _time
```

Approximate grouping only; separate attempts within a minute can merge, and one failure crossing a minute boundary can split.

### 4.12 Investigate actual failure reason

``` spl
index=delegate sourcetype="harness:delegate" earliest="12/27/2026:13:54:40" latest="12/27/2026:13:55:05"
| table _time _raw
| sort 0 _time
```

Adjust timestamps for the search user's timezone. Inspect neighboring lines for Helm stderr, missing namespaces, YAML errors, timeouts or authentication errors. These are candidate causes, not confirmed root causes for these events.

### 4.13 Discover pipeline and task metadata

``` spl
index=delegate sourcetype="harness:delegate" ("pipeline" OR "pipelineIdentifier" OR "planExecutionId" OR "pipelineExecutionId" OR "stageIdentifier" OR "serviceIdentifier" OR "environmentIdentifier" OR "taskId" OR "DeploySplunkOTel" OR "DeleteSplunkOTel" OR "DeployOTelDemo" OR "DeleteOTelDemo")
| table _time _raw
| sort 0 - _time
```

602 matches; task IDs were visible, sometimes as separate events.

### 4.14 Narrow pipeline metadata discovery

``` spl
index=delegate sourcetype="harness:delegate" ("pipelineIdentifier" OR "pipelineName" OR "planExecutionId" OR "pipelineExecutionId" OR "stageIdentifier" OR "serviceIdentifier" OR "environmentIdentifier" OR "projectIdentifier" OR "DeploySplunkOTel" OR "DeleteSplunkOTel" OR "DeployOTelDemo" OR "DeleteOTelDemo")
| table _time _raw
| sort 0 - _time
```

Zero results in today's search. Actual pipeline names are not established by these logs.

## 5. Master SPL --- consolidated activity history

This is the recommended starting search for the dashboard. It preserves the earlier master search approach, with stricter command/completion matching and explicit namespace provenance. It is an activity history, not a one-row-per-execution report.

``` spl
index=delegate sourcetype="harness:delegate"
("Executing command" OR "has been upgraded" OR "has been installed" OR "uninstalled" OR "Failed to install helm chart" OR "Failed to upgrade helm chart" OR "Failed to uninstall" OR "Failed to delete helm" OR "Failed to rollback")
| rex field=_raw "(?i)helm\s+(?<helm_action>install|upgrade|uninstall|rollback)\s+(?<command_release>\S+)"
| rex field=_raw "(?i)release\s+\"(?<result_release>[^\"]+)\""
| rex field=_raw "--namespace[=\s]+(?<namespace>[^\s.]+)"
| rex field=_raw "taskId=(?<task_id>[^,\]\s]+)"
| rex field=_raw "(?i)(?<failure_reason>Failed to (?:install|upgrade|uninstall|delete|rollback)[^.]+)"
| eval release_name=coalesce(command_release,result_release)
| eval operation=case(helm_action="install","Install",helm_action="upgrade","Upgrade",helm_action="uninstall","Delete",helm_action="rollback","Rollback",match(_raw,"has been upgraded"),"Upgrade",match(_raw,"has been installed"),"Install",match(_raw,"(?i)release\s+\"[^\"]+\"\s+uninstalled"),"Delete")
| eval status=case(isnotnull(failure_reason),"Failed",match(_raw,"has been upgraded|has been installed"),"Success",match(_raw,"(?i)release\s+\"[^\"]+\"\s+uninstalled"),"Success",match(_raw,"Executing command") AND isnotnull(helm_action),"Initiated")
| where isnotnull(release_name) AND isnotnull(operation) AND isnotnull(status)
| eval application=case(release_name="opentelemetry-demo-release","OpenTelemetry Demo",in(release_name,"splunk-otel-collector-release","release-0edaa7","release-5070fd"),"Splunk OTel Collector",true(),"Unknown")
| eval pipeline_name=case(application="OpenTelemetry Demo" AND operation="Delete","Delete-OTel-Demo",application="OpenTelemetry Demo","Deploy-OTel-Demo",application="Splunk OTel Collector" AND operation="Delete","Delete-Splunk-OTel",application="Splunk OTel Collector","Deploy-Splunk-OTel",true(),"Unknown")
| eval pipeline_source=if(pipeline_name="Unknown","Unavailable","Inferred")
| eval namespace_source=if(isnotnull(namespace),"Log","Inferred")
| eval namespace=coalesce(namespace,case(application="OpenTelemetry Demo","opentelemetry-demo",release_name="release-5070fd","observability",application="Splunk OTel Collector","splunk-otel-collector",true(),"Unknown"))
| eval namespace_source=if(namespace="Unknown","Unavailable",namespace_source)
| eval failure_reason=coalesce(failure_reason,"-"), task_id=coalesce(task_id,"Unavailable")
| bin _time span=1m
| stats count as log_events values(task_id) as task_id values(failure_reason) as failure_reason values(namespace_source) as namespace_source by _time pipeline_name pipeline_source application release_name namespace operation status
| sort 0 - _time
| table _time pipeline_name application release_name namespace operation status failure_reason task_id log_events pipeline_source namespace_source
```

### Field interpretation

`pipeline_name` is inferred from release and operation, not authoritative. Historical releases may have been deployed by differently named pipelines. `namespace_source` distinguishes log-derived from inferred namespaces. `failure_reason` is a general Helm error, not necessarily root cause. `task_id` is extracted only when present in the same event. `log_events` counts grouped messages. `Initiated` means a command was observed; it does not mean an operation is still running. A successful Helm operation is not proof of overall pipeline success. Rollback completion patterns are not yet validated.

## 6. Observed activity (December 27, 2026)

Times are as displayed in Splunk, not raw UTC timestamps.

  Time       Release                         Action    Evidence
  ---------- ------------------------------- --------- ------------------------
  17:05:37   opentelemetry-demo-release      Upgrade   Success message
  16:45:19   opentelemetry-demo-release      Delete    Command observed
  15:56:13   splunk-otel-collector-release   Upgrade   Success message
  14:17:01   splunk-otel-collector-release   Delete    Command observed
  14:01:19   release-0edaa7                  Upgrade   Success message
  13:54:52   release-0edaa7                  Install   Three failure messages
  02:12:52   release-5070fd                  Install   Three failure messages

These are selected observed events, not a complete inventory or verified execution counts.

## 7. Dashboard Studio implementation

Save the master SPL as a report or use it as a dashboard data source. Suggested title: **Harness CD --- Deployment Observability**. Add a time range input, release/application filter, operation filter and status filter. Use a table for the master results and conditional coloring (green Success, red Failed, neutral Initiated). Add column charts for operation by release and a time series for activity. Label KPI panels as observed command attempts, completion messages or grouped failures until task-level correlation is validated. Do not calculate a pipeline success rate from these mixed event rows.

## 8. Next improvements

-   Correct multiline event breaking in the actual ingestion path so task metadata stays attached to its log message. Test with new events; historical events will not automatically be repaired.
-   Enrich `host` with a verified delegate hostname/container identity rather than `unknown`.
-   Extract task ID and correlate command, terminal status and timestamps; validate uniqueness, retries and concurrent executions before calculating duration or counts.
-   Capture Helm stderr and correlate it to the failed task to obtain the root cause.
-   Verify install, uninstall and rollback completion patterns against actual logs.
-   Supplement with Harness execution API or webhook data for authoritative pipeline name, execution ID, project, stage, service, environment, trigger/user and final status. No API integration has been implemented yet.
-   Add failure alerts only after validating terminal failure events and deduplication.

## 9. Kubernetes verification

``` bash
helm list -A
helm list -n opentelemetry-demo --all
kubectl get all -n opentelemetry-demo
kubectl get pods -n splunk-otel-collector
```

The demo deletion pipeline targets only its Helm release. Namespace, other releases and Harness configuration should remain. Helm may retain PVCs or keep-policy resources; `kubectl get all` does not list every resource type.
