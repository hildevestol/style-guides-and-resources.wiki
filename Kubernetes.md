## Resources

- [kubectl cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

## Get info

### List

- `$ kubectl get pods`: List all pods
- `$ kubectl get pods -l role=backend-service` list pods with label `role: backend-service`
- `$ kubectl get services`: List all services
- `$ kubectl get jobs`: List all jobs
- `$ kubectl get cronjob`: List all cron jobs

### Describe

- `$ describe pod [pod name]`
- `$ describe cronjob [cronjob name]`

## Tailing logs

- `$ kubectl logs --selector role=backend-service` displays recent logg for all applications with the label `role: backend-service`
- `$ kubectl logs --selector app=app-name -f` follows log for all applications with the label `app: app-name`

## Exec into container

- `$ kubectl exec -it pod-name bash`

# Local Kubernetes

[Nice tutorial, but somewhat outdated](https://medium.com/containers-101/local-kubernetes-for-mac-minikube-vs-docker-desktop-f2789b3cad3a)

## Install locally (OS X)

NOTE: Assumes Docker is already installed. 

1. Open preferences in Docker and select Kubernetes
2. Check of "Enable Kubernetes" and "Show system containers (advances)".
3. Switch context to the local one => `kubectl config use-context docker-for-desktop`

The easiest way to start clean is to reset through Docker settings. Note: This will require adding the dashboard etc. again

### Install and config the dashboard

Install/apply the [Kubernetes dashboard](https://github.com/kubernetes/dashboard): At the moment of typing the command was: `kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.0.0-rc5/aio/deploy/recommended.yaml`

To be able to view the dashboard run: `kubectl proxy`

Now we must create a service account. Create a yml file e.g. `dashboard-adminuser.yaml` (ref: https://github.com/kubernetes/dashboard/blob/675f10619dc76c8638894f9ea1f6de3801e75eab/docs/user/access-control/creating-sample-user.md)

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: admin-user
  namespace: kubernetes-dashboard
```

And then run `kubectl apply -f dashboard-adminuser.yaml`. 

Then `kubectl -n kubernetes-dashboard describe secret $(kubectl -n kubernetes-dashboard get secret | grep admin-user | awk '{print $1}')` to get the token. Copy the token and navigate to the dashboad:  http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/

Select token and paste in the token there. And voila there is the dashboard. 

## Switch between contexts

`kubectl config get-contexts` list your contexts and `kubectl config use-context docker-for-desktop` to switch to using the local Kubernetes context.

## Install Helm

Kubernetes Package Manager. [Helm](https://github.com/helm/helm) is a tool for managing Charts. Charts are pre-configured Kubernetes resources.

- `brew install helm` (https://helm.sh/docs/intro/install/)
- `helm repo add stable https://kubernetes-charts.storage.googleapis.com/`

### Install Prometheus (monitoring)

https://www.replex.io/blog/kubernetes-in-production-the-ultimate-guide-to-monitoring-resource-metrics

- `kubectl create serviceaccount --namespace kube-system tiller`
- `kubectl create clusterrolebinding tiller-cluster-rule --clusterrole=cluster-admin --serviceaccount=kube-system:tiller`
- create namespace monitoring https://kubernetes.io/docs/tasks/administer-cluster/namespaces-walkthrough/#create-new-namespaces
- `helm install prom-operator stable/prometheus-operator --namespace monitoring`
- `kubectl port-forward -n monitoring  prometheus-prom-operator-prometheus-o-prometheus-0 9090:9090`
 