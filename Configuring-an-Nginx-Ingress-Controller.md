Installing an ingress controller must be done to allow deployed services to be reachable from outside the kubernetes cluster (see topology image above).

An additional command is also required to resolve an error relating to webhook timeouts when creating a Kubernetes Ingress (step 4) ([source](https://stackoverflow.com/questions/61616203/nginx-ingress-controller-failed-calling-webhook)). 

1. Add the nginx Helm repository.

`helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx`

2. Refresh the local Helm repositories.

`helm repo update`

3. Install the nginx ingress. ([source](https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nginx-ingress-on-digitalocean-kubernetes-using-helm))

`helm install nginx-ingress ingress-nginx/ingress-nginx --set controller.publishService.enabled=true`

4. Stop validation of webhook configurations.

`kubectl delete -A ValidatingWebhookConfiguration ingress-nginx-admission`