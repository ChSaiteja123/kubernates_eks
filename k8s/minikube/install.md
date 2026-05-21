install docker
start and enable
install kubectl

curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64 \
  && chmod +x minikube


sudo mkdir -p /usr/local/bin/
sudo install minikube /usr/local/bin/

minikube version

usermod -aG docker ec2-user


kubectl install

kubectl cluster-info

kubectl get all

docker ps
minikube add to docker group

kubectl get all -A


minikube addons enable metrics-server

minikube start --driver=docker

kubectl cluster-info

minikube dashboard --url

open new terminal 
cd ~/Desktop

ssh -i dev.pem -L 45807:127.0.0.1:45807 ec2-user@32.196.124.90

http://127.0.0.1:45807/api/v1/namespaces/kubernetes-dashboard/services/http:kubernetes-dashboard:/proxy/


create deployment

kubectl create deployment nginx --image=nginx

minikube start --nodes=3 --driver=docker
minikube start --memory=1024 --cpus=1

minikube status
minikube dashboard
