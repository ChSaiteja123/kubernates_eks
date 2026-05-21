recreate deployment

To recreate a deployment, you can follow these steps:
1. Delete the existing deployment:
   ```bash
   kubectl delete deployment <deployment-name>
   ```
2. Create a new deployment using the same configuration:
    ```bash
    kubectl apply -f <deployment-config.yaml>
    ```



rolling update deployment
To perform a rolling update on a deployment, you can use the following command:
```bash   
kubectl set image deployment/<deployment-name> <container-name>=<new-image>

```
This command will update the image of the specified container in the deployment, and Kubernetes will handle the rolling update process automatically.

blue/green deployment
To perform a blue/green deployment, you can follow these steps:
1. Create a new deployment (green) with the updated version of your application:
   ```bash
   kubectl apply -f <green-deployment-config.yaml>
   ```
2. Once the green deployment is up and running, you can switch traffic from the blue deployment to the green deployment by updating the service selector:
    ```bash
    kubectl patch service <service-name> -p '{"spec":{"selector":{"app":"green"}}}'
    ```
3. After confirming that the green deployment is working correctly, you can delete the blue deployment:
     ```bash
        kubectl delete deployment <blue-deployment-name>
        ```

canary deployment



To perform a canary deployment, you can follow these steps:
1. Create a new deployment (canary) with the updated version of your application:
   ```bash
   kubectl apply -f <canary-deployment-config.yaml>
   ```
2. Gradually shift traffic to the canary deployment by updating the service selector:
    ```bash
    kubectl patch service <service-name> -p '{"spec":{"selector":{"app":"canary"}}}'
    ```
3. Monitor the canary deployment for any issues. If everything is working fine, you can proceed to update the main deployment with the new version:
     ```bash
        kubectl set image deployment/<main-deployment-name> <container-name>=<new-image>
        ```
4. After the main deployment is updated and stable, you can delete the canary deployment:
        ```bash
            kubectl delete deployment <canary-deployment-name>
            ```

recreate



   
   

