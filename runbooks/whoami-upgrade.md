# whoami-upgrade

> [!NOTE]
> This runbook rolls out the whoami stack for install `{{ .nuon.install.id }}` and
> restarts its deployments. It is safe to re-run.

## What it does

1. **deploy-stack** — deploys the `application_load_balancer` component with
   `deploy_dependencies = true`, so its dependencies (`certificate` and `whoami`)
   are deployed first, in dependency order.
2. **restart-deployments** — runs the existing **deployments_restart** action to
   roll the `whoami` Deployment so it picks up the new release.

## Current component status

{{ if .nuon.components.populated }}

| Component | Status |
|-----------|--------|
{{- range $name, $component := .nuon.components.components }}
| `{{ $name }}` | `{{ $component.status }}` |
{{- end }}

{{ else }}

No components are active in this install yet. Run this runbook to deploy them.

{{ end }}

<nuon-component-card name="whoami"></nuon-component-card>

> [!TIP]
> After this runbook completes, run **whoami-smoke-test** to confirm the service
> is serving traffic.
