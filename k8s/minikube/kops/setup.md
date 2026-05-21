curl -Lo kops https://github.com/kubernetes/kops/releases/download/$(curl -s https://api.github.com/repos/kubernetes/kops/releases/latest | grep tag_name | cut -d '"' -f 4)/kops-linux-amd64
chmod +x kops
sudo mv kops /usr/local/bin/kops

kubectl install

kops version

aws configure

create s3 bucket with name my-sai-kops-state-store

export KOPS_STATE_STORE=s3://my-sai-kops-state-store
export NAME=demo.sai.com

kops create cluster --name=$NAME --state=$KOPS_STATE_STORE --zones=ap-south-1a,ap-south-1b --node-count=2 --node-size=t3.small --control-plane-size=t3.small --dns-zone=aws


Suggestions:
 * list clusters with: kops get cluster
 * edit this cluster with: kops edit cluster demo.sai.com
 * edit your node instance group: kops edit ig --name=demo.sai.com nodes-ap-south-1a


kops get ig --name $NAME

kops edit ig --name $NAME nodes-ap-south-1a

kops update cluster --name=$NAME --state=$KOPS_STATE_STORE --yes

kops validate cluster --wait 10m
kops export kubecfg --name=$NAME #(demo.sai.com) --admin
kubectl config use-context $NAME #(demo.sai.com)
kops validate cluster --state=$KOPS_STATE_STORE --name=demo.sai.com

kubectl cluster info