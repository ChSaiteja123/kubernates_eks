curl -L https://istio.io/downloadIstio | sh -

cd istio-1.29.2

export PATH=$PWD/bin:$PATH

istioctl version

istioctl install -f samples/bookinfo/demo-profile-no-gateways.yaml -y

create pod
apply
get pods


kubectl label namespace default istio-injection=enabled # sidecar pod

kubectl get pods

kubectl edit pods nginx

cd  


kubectl get crd gateways.gateway.networking.k8s.io &> /dev/null || \
{ kubectl kustomize "github.com/kubernetes-sigs/gateway-api/config/crd?ref=v1.4.0" | kubectl apply -f -; }

kubectl apply -f samples/bookinfo/platform/kube/bookinfo.yaml


kubectl get services


kubectl get pods
kubectl exec "$(kubectl get pod -l app=ratings -o jsonpath='{.items[0].metadata.name}')" -c ratings -- curl -sS productpage:9080/productpage | grep -o "<title>.*</title>"



kubectl apply -f samples/bookinfo/gateway-api/bookinfo-gateway.yaml
gateway.gateway.networking.k8s.io/bookinfo-gateway created
httproute.gateway.networking.k8s.io/bookinfo created


kubectl annotate gateway bookinfo-gateway networking.istio.io/service-type=ClusterIP --namespace=default

kubectl get gateway

kubectl port-forward svc/bookinfo-gateway-istio 8080:80

curl -sS http://localhost:8080/productpage | grep -o "<title>.*</title>"