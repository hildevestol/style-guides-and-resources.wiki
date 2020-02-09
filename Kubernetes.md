## Resources

- [kubectl cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

## Get info

- `$ kubectl get pods`: List all pods
- `$ kubectl get pods -l role=backend-service` list pods with label `role: backend-service`
- `$ kubectl get services`: List all services

## Tailing logs

- `$ kubectl logs --selector role=backend-service` displays recent logg for all applications with the label `role: backend-service`
- `$ kubectl logs --selector app=app-name -f` follows log for all applications with the label `app: app-name`

