# demo-apps

`gitops/` は Argo CD Application が管理します。名前空間は Application の `destination.namespace` で決まるため、各マニフェストには書いていません。

`pipeline/pipelinerun.yaml` は GitOps の対象外です。名前空間はファイルに書かず、実行時に指定します。

## Prerequisites
### Tested Operator

| Operator | Version |
| --- | --- |
| OpenShift GitOps Operator | 1.22.5 |
| OpenShift Pipelines Operator | 1.24.4 |

## Instructions
```bash
oc new-project myproject 
oc label namespace myproject argocd.argoproj.io/managed-by=openshift-gitops
```

```bash
oc apply -f demo-apps/argocd/application.yaml
```

```bash
oc create -f demo-apps/pipeline/pipelinerun.yaml -n myproject
```

`metadata.generateName` を使っているので、同じコマンドを繰り返すたびに別の PipelineRun が作成されます。

## Reference
* https://nxmxrxhx.github.io/openshift-handson/pipeline-experience/