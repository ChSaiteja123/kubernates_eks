create user add permissions


kubectl get all
error

it's look for file
cd ~
ls -a

create file kubeconfig

aws eks update-kubeconfig --region ap-south-1 --name ekswithsai

aws configure 

login

aws eks update-kubeconfig --region ap-south-1 --name ekswithsai

configfile added- /root/.kube/config

create iam user
no mngmt console
policies-> eks readonlyaccess
create policy _> select eks -> list ,read permission

create accesskey


iam permission only cluster info only modifications 
can't see workload and resources


aws sts get-caller-identity

can't cconnect user with eks

goto eks -> access -> create -> eks-user

types
https://docs.aws.amazon.com/eks/latest/userguide/creating-access-entries.html





access multiple eks clusters

aws eks update-kubeconfig --region ap-south-1 --name ekswithsai --alias saieks




kubectl config get-context

kubectl config current-context
kubectl config use-context <context-name>
kubectl config get-contexts
kubectl config view

aws eks update-kubeconfig --region ap-south-1 --name ekswithsai --alias saieks

kubectl config get-contexts

aws eks update-kubeconfig --region ap-south-1 --name demo-eks --alias demoeks


kubectl config get-contexts

kubectl --contect=demo get all

kubectl config use-context demoeks
kubectl config get-contexts
kubectl get all