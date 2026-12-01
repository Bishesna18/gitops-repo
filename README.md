# gitops-repo

Everything Argo CD deploys. Argo CD's `root` Application (created by Ansible) watches `apps/`
and creates every Application in it.

```
apps/                         Argo CD Applications (one file per app/environment)
  message-app-staging.yaml    chart: infra-repo/helm/app, values: envs/staging
  message-app-prod.yaml       chart: infra-repo/helm/app, values: envs/prod
envs/
  staging/values.yaml         staging overrides (image tag updated by CI from docker-app "develop")
  prod/values.yaml            prod overrides    (image tag updated by CI from docker-app "main")
```

| Environment | Namespace | Branch in docker-app | NodePort |
|---|---|---|---|
| Staging | message-app-staging | develop | 30005 |
| Production | message-app-prod | main | 30004 |

## Rules
- Don't `kubectl apply`/`helm install` these apps by hand: Argo CD (selfHeal) reverts it.
- To change something, edit the files here, commit and push.
- No plain-text secrets in this repo.
