## Title format: 
## [DATE, MM-DD-YYY] [release_type] [project_name] fails on [name_of_failing_stage] on [provider_name]
- example [09-01-2018] Stable release of ProjectX fails on app-deploy stage on ProviderY

## Problem:
- [release_type] [project_name] fails on [name_of_failing_stage] on [provider_name]
- example "Stable release of ProjectX fails on app-deploy stage on ProviderY"

## Projects affected:
- [project_name]
- example ProjectX

## Providers affected:
- [provider_name]
- example ProviderY

## Failing Stage:
- [name_of_failing_stage]
- examples:
  - provisioning
  - compile
  - app-deploy
  - e2e

## Failed job:
- URL of failed job on https://gitlab.cncf.ci/
- go to cncf.ci 
- click on FAILED badge
- in a new window, the failed job on https://gitlab.cncf.ci/ will open
- copy/paste URL into the GitHub ticket
- example: https://gitlab.cncf.ci/cncf/cross-cloud/-/jobs/89040

## Error Logs:
- copy error logs from failed job on https://gitlab.cncf.ci/
- paste into the GitHub ticket
- example: 
`Cluster validation succeeded`
`$ helm init --service-account tiller`
`Creating /root/.helm `
`Creating /root/.helm/repository `
`Creating /root/.helm/repository/cache `
`Creating /root/.helm/repository/local `
`Creating /root/.helm/plugins `
`Creating /root/.helm/starters `
`Creating /root/.helm/cache/archive `
`Creating /root/.helm/repository/repositories.yaml `
`Adding stable repo with URL: https://kubernetes-charts.storage.googleapis.com `
`Adding local repo with URL: http://127.0.0.1:8879/charts `
`$HELM_HOME has been configured at /root/.helm.`

`Tiller (the Helm server-side component) has been installed into your Kubernetes Cluster.`

`Please note: by default, Tiller is deployed with an insecure 'allow unauthenticated users' policy.`
`For more information on securing your installation see: https://docs.helm.sh/using_helm/#securing-your-helm-installation`
`Happy Helming!`
`$ sleep 10`
`$ kubectl rollout status -w deployment/tiller-deploy --namespace=kube-system`
`Waiting for rollout to finish: 0 of 1 updated replicas are available...`
`deployment "tiller-deploy" successfully rolled out`
`Uploading artifacts...`
`./data/: found 8 matching files                    `
`Uploading artifacts to coordinator... ok            id=89040 responseStatus=201 Created token=k1nPwKyx`
`Job succeeded`

## Screenshot:
- take screengrab of cncf.ci that shows the failed badges in question



