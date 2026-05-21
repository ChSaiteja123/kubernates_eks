Before you begin, ensure you have the following installed and configured:

eksctl
kubectl
AWS CLI tools
Also, you must have already created an EKS cluster.

Step 1: Connect kubectl to Your EKS Cluster
Create or update your kubeconfig file so that kubectl can connect to your EKS cluster.

>>aws eks update-kubeconfig --region ap-south-1 --name ekswithsai

This command fetches the cluster details and updates your local kubeconfig.

Step 2: Create an IAM OIDC Provider for Your Cluster
Set your cluster name in an environment variable:

>>cluster_name=ekswithasai

>>echo $cluster_name 

>> 

Extract the OIDC ID from your cluster:

>>oidc_id=$(aws eks describe-cluster --name $cluster_name --query "cluster.identity.oidc.issuer" --output text | cut -d '/' -f 5)

>>echo $oidc_id

Check if an IAM OIDC provider already exists for your cluster:

>>aws iam list-open-id-connect-providers | grep $oidc_id | cut -d "/" -f4


If output is returned: You already have an IAM OIDC provider and can skip the next step.
If no output is returned: Create an IAM OIDC provider for your cluster:

>>eksctl utils associate-iam-oidc-provider --cluster ekswithsai --approve
>> mkdir 2048-game

Step 3: Install AWS Load Balancer Controller with Helm
3.1 – Download and Create the IAM Policy
Download the IAM policy required for the AWS Load Balancer Controller:

>>curl -O https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/v2.11.0/docs/install/iam_policy.json

>>ls

Create the IAM policy:

>>aws iam create-policy \
    --policy-name AWSLoadBalancerControllerIAMPolicy \
    --policy-document file://iam_policy.json

>>
>>kubectl get sa
>> kubectl get sa -n kube-system



3.2 – Create the IAM Service Account
Create the IAM service account for the AWS Load Balancer Controller using eksctl. This command attaches the policy to the service account and (if it exists) overrides the existing service account:

eksctl create iamserviceaccount \
    --cluster=ekswithsai \
    --namespace=kube-system \
    --name=aws-load-balancer-controller \
    --attach-policy-arn=arn:aws:iam::<<account-id>>:policy/AWSLoadBalancerControllerIAMPolicy \
    --override-existing-serviceaccounts \
    --region ap-south-1 \
    --
>> kubectl get sa -n kube-system


3.3 – Install the AWS Load Balancer Controller
Add the Helm repository and update it:

helm repo add eks https://aws.github.io/eks-charts
helm repo update eks

AWS Load Balancer controller installed!


Install the AWS Load Balancer Controller:

helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=ekswithsai \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller


kubectl get deployment -n kube-system

kubectl get pods -n kube-system


3.4 – Verify the Controller Deployment
Confirm that the controller is installed and running:

>> kubectl get deployment -n kube-system aws-load-balancer-controller


Step 4: Deploy the 2048 Game Application
Below are the four YAML files you provided. These files create a dedicated namespace, deploy the 2048 game, create a service, and set up an ingress to expose the application via the ALB.

4.1 – Namespace (namespace.yaml)


apiVersion: v1
kind: Namespace
metadata:
  name: 2048-game


Apply the namespace:

>>kubectl apply -f namespace.yaml


4.2 – Deployment (deployment.yaml)

apiVersion: apps/v1
kind: Deployment
metadata:
  name: game-2048-deployment
  namespace: 2048-game
  labels:
    app: game-2048
spec:
  replicas: 2
  selector:
    matchLabels:
      app: game-2048
  template:
    metadata:
      labels:
        app: game-2048
    spec:
      containers:
      - name: game-2048
        image: thipparthiavinash/2048-game
        ports:
        - containerPort: 80


Deploy the application:

>>kubectl apply -f deployment.yaml


4.3 – Service (service.yaml)

apiVersion: v1
kind: Service
metadata:
  name: game-2048-service
  namespace: 2048-game
  labels:
    app: game-2048
spec:
  type: ClusterIP
  ports:
  - port: 80
    targetPort: 80
    protocol: TCP
    name: http
  selector:
    app: game-2048


Create the service:

kubectl apply -f service.yaml

If you want to deploy using "NodePort" then use below command.

apiVersion: v1
kind: Service
metadata:
  name: game-2048-service
  namespace: 2048-game
  labels:
    app: game-2048
spec:
  type: NodePort
  selector:
    app: game-2048
  ports:
    - protocol: TCP
      port: 80            # Service Port
      targetPort: 80      # Container Port
      nodePort: 30080     # NodePort (Optional: You can specify a custom port or let Kubernetes assign one)



>>kubectl get all -n 2048-game

4.4 – Ingress (ingress.yaml)

apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: game-2048-ingress
  namespace: 2048-game
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing  # ACCESS external world
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP":80}]'
spec:
  rules:
  - http:
      paths:
      - path: /*
        pathType: ImplementationSpecific
        backend:
          service:
            name: game-2048-service
            port:
              number: 80

Apply the ingress:

>>kubectl apply -f ingress.yaml


>>kubectl get ingress -n 2048-game

Step 5: Verify the Deployment
Check the status of the ingress to ensure that an ALB is provisioned:

>>kubectl describe ingress game-2048-ingress -n 2048-game

When the ALB is ready, you should see its DNS name in the Address field. You can then access the 2048 game in your browser using that DNS name.

If you have a Route53 hostedZone and an ACM Certificate to map with alb DNS name, Please deploy below ingress.yml file

>>
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: game-2048-ingress
  namespace: 2048-game
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/certificate-arn: arn:aws:acm:ap-south-1:1234567890:certificate/Your-Cert-ARN
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP":80}, {"HTTPS":443}]'
    alb.ingress.kubernetes.io/ssl-policy: ELBSecurityPolicy-TLS13-1-2-2021-06
spec:
  rules:
  - host: game.learnaws.today
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: game-2048-service
            port:
              number: 80

Then map domain name "game.learnaws.today" at route53 and test the output.



route53 
hosted zones -> create hosted zone -> create record 

https
aws certificate manager-> certificate -> request certificate