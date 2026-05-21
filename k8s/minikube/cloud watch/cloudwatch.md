monitoring of resorces in eks cluster
1. CloudWatch Container Insights
CloudWatch Container Insights provides a comprehensive view of your containerized applications and microservices running on Amazon EKS. It collects, aggregates, and summarizes metrics and logs from your containers, allowing you to monitor the performance and health of your applications.
To enable CloudWatch Container Insights for your EKS cluster, you can use the following command:

```bash
eksctl utils associate-iam-oidc-provider --cluster <cluster-name> --approve
```
Replace `<cluster-name>` with the name of your EKS cluster. This command associates an IAM OIDC provider with your cluster, which is necessary for granting permissions to the CloudWatch agent to collect metrics and logs from your containers.
After associating the IAM OIDC provider, you can deploy the CloudWatch agent to your EKS cluster using Helm or kubectl. This will allow you to start collecting metrics and logs from your containers and view them in the CloudWatch console.

2. CloudWatch Logs
CloudWatch Logs allows you to collect and monitor log data from your EKS cluster. You can configure your applications to send logs to CloudWatch Logs, where you can search, filter, and analyze them.
To send logs from your EKS cluster to CloudWatch Logs, you can use the Fluent Bit log forwarder. Fluent Bit is a lightweight and efficient log processor that can be deployed as a DaemonSet in your EKS cluster.
You can deploy Fluent Bit using the following command:

```bash
kubectl apply -f https://raw.githubusercontent.com/fluent/fluent-bit-kubernetes-logging/master/fluent-bit-service-account.yaml
kubectl apply -f https://raw.githubusercontent.com/fluent/fluent-bit-kubernetes-logging/master/fluent-bit-role.yaml
kubectl apply -f https://raw.githubusercontent.com/fluent/fluent-bit-kubernetes-logging/master/fluent-bit-role-binding.yaml
kubectl apply -f https://raw.githubusercontent.com/fluent/fluent-bit-kubernetes-logging/master/fluent-bit-daemon-set.yaml
```
This will create the necessary service account, role, and role binding for Fluent Bit, and deploy it as a DaemonSet in your EKS cluster. Fluent Bit will then start forwarding logs from your containers to CloudWatch Logs, where you can view and analyze them.

3. CloudWatch Alarms
CloudWatch Alarms allow you to set thresholds on your metrics and receive notifications when those thresholds are breached. You can create alarms based on the metrics collected by CloudWatch Container Insights or CloudWatch Logs.
To create a CloudWatch Alarm, you can use the following command:

```bash
aws cloudwatch put-metric-alarm --alarm-name <alarm-name> --metric-name <metric-name> --namespace <namespace> --statistic <statistic> --period <period> --threshold <threshold> --comparison-operator <comparison-operator> --evaluation-periods <evaluation-periods> --alarm-actions <alarm-actions>
```
Replace the placeholders with the appropriate values for your alarm. For example, you can create an alarm that triggers when the CPU utilization of your containers exceeds a certain threshold.
By setting up CloudWatch Container Insights, CloudWatch Logs, and CloudWatch Alarms, you can effectively monitor the performance and health of your applications running on Amazon EKS.



eksctl utils associate-iam-oidc-provider --cluster ekswithsai --approve


ec2 -> iam role -> permissions
CloudWatchAgentServerPolicy

aws eks create-addon\
    --cluster-name ekswithsai \
    --addon-name amazon-cloudwatch-observability \
    --region ap-south-1

kubectl get all -n amazon-cloudwatch
kubectl get ns

kubectl get pods -n amazon-cloudwatch

node{cloudwatch-agent,fluent-bit}

cloud watch-
agent- - collect metrics
fluent-bit- - collect logs filter add metadata -runs on every node

open cloudwatch
container in


.