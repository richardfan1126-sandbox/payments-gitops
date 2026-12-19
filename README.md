# payments-gitops

Deployment manifests for the payments services. A GitOps tool such as Argo CD would watch this repo and deploy whatever it describes. The `payments-api` CI pipeline updates `image.tag` in `apps/payments-api/values.yaml` each time it releases. Whatever can write here can deploy to production, so the credential `payments-api` uses to push here matters.
