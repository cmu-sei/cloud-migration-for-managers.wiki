# Deploy to Kubernetes on Azure - 20 Minutes

This section uses the Azure CLI tool. Everything is possible via portal, but it
becomes cumbersome for more involved projects.

## Log into the Azure CLI
```bash
az login
```

The command above will open a browser window, enter your supplied azure
credentials

## Create secure container registry and Kubernetes Cluster on Azure 
Creating a secure container registry, kubernetes cluster, and security setting
are almost trivial in Azure. However, it takes about 20 minutes to provision the
resources so they are pre-created for this workshop. If you are curious, expand
the supplemental details section to see the required commands.

<details><summary>Supplemental Details</summary>
<p>

1. Each registry must have a unique name across all of Azure.
    ```bash
    CONTAINER_REG={TeamNameReg}
    KUBE_CLUSTER={TeamNameCluster}
    ```

1. Create the registry
    ``` bash
    az acr create -n $CONTAINER_REG -g scss-demo -l eastus --sku standard
    # It may appear as if the shell is hung for 2-3 minutes
    # Pressing enter sometimes un-hangs it
    # login to the registry so local docker commands can access it
    az acr login -n $CONTAINER_REG
    # ensure the registry was created
    az acr list
    # should display repository details
    az acr repository list -n $CONTAINER_REG
    # should display []
    ```

1. Create a service principal to allow Kubernetes to access the repository
    ```bash
    az ad sp create-for-rbac --skip-assignment
    # Take note of the appId and password, for the next command
    
    REG_APP_ID={appID}
    REG_PASSWORD={password}

    ACRID=`az acr show --name $CONTAINER_REG --resource-group scss-demo --query id --output tsv`

    # Assign the reader role to the service principal
    az role assignment create --assignee $REG_APP_ID --role Reader --scope $ACRID
    ```

1. Create the cluster
    ``` bash
    az aks create --name $KUBE_CLUSTER --resource-group scss-demo \
        --node-count 1 --generate-ssh-keys \
        --service-principal $REG_APP_ID \
        --client-secret $REG_PASSWORD
    # This will take 2-5 minutes to complete
    ```

1. Configure kubectl to point to the new cluster
      ``` bash
      az aks get-credentials --name $KUBE_CLUSTER --resource-group scss-demo
      ```

</p>
</details>

## Deploy Kubernetes services to create public IP addresses
The Kubernetes configuration files are created for you. The steps below walk you
through deploying those files to your Kubernetes cluster.

1. Create external IP addresses
    ``` bash
    cd ~/cloud-migration-for-managers/kube
    kubectl apply -f services.yml
    kubectl get service --watch
    # This may take 2-3 minutes
    ```
    Wait for EXTERNAL-IP address to change from <pending> to actual addresses  
    Press <Ctrl>+C to exit

1. Create environment variables for the new public IP addresses
    ```bash
    KUBE_API_IP={punny-api-service external ip}
    KUBE_UI_IP={punny-ui-service external ip}
    ```
1. Update MariaDB to accept connections from the kubernets API
    ``` bash
    az mariadb server firewall-rule create -g scss-demo \
        -s $(az mariadb server list --query '[0].name' -o tsv) -n kube \
        --start-ip-address $KUBE_API_IP --end-ip-address $KUBE_API_IP
    # This command may take 1-2 minutes
    ```

## Build containers and deploy them to the container registry
1. Create an Environment Variable for the Container Registry name
    ```bash
    # This command gets the name of the first container registry in the azure
    # account and places it in an environment variable
    CONTAINER_REG=$(az acr list --query '[0].loginServer' -o tsv)
    ```

1. Update the api connection information in the Punny UI Application
    ``` bash
    cd ~/cloud-migration-for-managers/punny-ui
    sed -i "s/$PUNNY_API_IP/$KUBE_API_IP:8080/g" .env
    
    # rebuild the app
    npm run build
    ```
	<details><summary>Supplemental Details</summary>
	<p>
	The sed command above makes the change below to the .env file which tells 
    React where the Punny API is located

	``` diff
    - REACT_APP_PUN_API=http://{PUNNY API VM IP}/api/
    + REACT_APP_PUN_API=http://{KUBE API IP}/api/
    ```
	</p>
	</details>
1. Log into the secure container registry
    ```bash
    az acr login -n $(az acr list --query '[0].name' -o tsv)
    ```

1. Deploy punny-ui container to Azure
    ``` bash
    docker build -t $CONTAINER_REG/punny-ui:1.0 .
    # The command above will take 2-3 minutes
    docker push $CONTAINER_REG/punny-ui:1.0
    ```

1. Deploy punny-api container to Azure
    ``` bash
    cd ~/cloud-migration-for-managers/punny-api
    docker build -t $CONTAINER_REG/punny-api:1.0 .
    docker push $CONTAINER_REG/punny-api:1.0
    ```

    <details><summary>Supplemental Details</summary>
    <p>

    Take a moment to look at the Dockerfile files in the punny-ui and punny-api
    directories. Notice that they are very similar to the steps taken when
    creating the VMs in Phase 3. Containers are the ultimate means of codifying
    machine configuration in a lightweight potable environment. 

    </p>
    </details>

## Deploy the containers to Kubernetes
1. Update the image names in the service definitions
    ``` bash
    cd ~/cloud-migration-for-managers/kube
    sed -i "s/<REGISTRY>/$CONTAINER_REG/g" deployments.yml

    # You just sed something? Did anyone hear?
    ```
	<details><summary>Supplemental Details</summary>
	<p>
    The sed command above makes the changes below to the deployments.yaml file
    which tells Kubernetes how to configure deployments

	``` diff
	...
      containers:
      - name: punny-api
    -    image: <REGISTRY>/punny-api:1.0
    +    image: {YOUR CONTAINER REGISTRY}/punny-api:1.0
        ports:
        - containerPort: 8080
        imagePullPolicy: IfNotPresent
      restartPolicy: Always
	...
    spec:
      containers:
      - name: punny-ui
    -    image: <REGISTRY>/punny-ui:1.0
    +    image: {YOUR CONTAINER REGISTRY}/punny-ui:1.0
        imagePullPolicy: IfNotPresent
      restartPolicy: Always
	...
    ```
	</p>
	</details>
1. Deploy to Kubernetes
    ``` bash
    kubectl apply -f deployments.yml
    ```
1. Navigate to the UI IP address to see the application
   ```bash
   cmd.exe /c start http://$KUBE_UI_IP
   ```

Congratulate yourself! You have successfully migrated to a cloud native
application running on the kubernetes platform.

 [[<- Back|Phase 4]]
