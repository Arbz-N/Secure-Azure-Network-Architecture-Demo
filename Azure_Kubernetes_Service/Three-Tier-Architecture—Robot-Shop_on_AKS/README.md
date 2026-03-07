# AKS Three-Tier Architecture — Robot Shop on Azure Kubernetes 

    Overview

    This project deploys the Robot Shop three-tier microservices application on Azure Kubernetes Service (AKS) using Helm. 
    It demonstrates a complete production-style deployment including cluster autoscaling, namespace isolation, Helm-based release management,
    and traffic routing via the Azure Application Gateway Ingress Controller (AGIC).

    Original Project: This demo is based on the open-source three-tier architecture demo by Abhishek Veeramalla
    Repository: iam-veeramalla/three-tier-architecture-demo
    
    Robot Shop is a sample microservices e-commerce application built by Instana.
    It consists of multiple services including a web frontend, catalogue, cart, user, payment, shipping, ratings, and several databases — all deployed as individual Kubernetes workloads.
    Key highlights:
    
    AKS cluster with autoscaler (min 2, max 5 nodes)
    All microservices deployed via a single helm install command
    Dedicated robot-shop namespace for isolation
    Azure Application Gateway Ingress Controller for external traffic routing
    Ingress routes all traffic to the frontend web service on port 8080

Project Structure

    three-tier-architecture-demo/
            │
            └── AKS/
                └── helm/
                    ├── Chart.yaml              # Helm chart metadata
                    ├── values.yaml             # Default configuration values
                    ├── ingress.yaml            # Azure Application Gateway Ingress
                    └── templates/             # Kubernetes manifests for all services
                        ├── web-deployment.yaml
                        ├── catalogue-deployment.yaml
                        ├── cart-deployment.yaml
                        ├── user-deployment.yaml
                        ├── payment-deployment.yaml
                        ├── shipping-deployment.yaml
                        ├── ratings-deployment.yaml
                        ├── mysql-deployment.yaml
                        ├── mongodb-deployment.yaml
                        ├── redis-deployment.yaml
                        ├── rabbitmq-deployment.yaml
                        └── ...
    

Prerequisites

    Requirement                 Detail
    Azure Account               AKS, Application Gateway, Resource Group permissions
    Azure CLI                   Installed and logged in (az login)
    kubectl                     Installed
    Helm 3.x                    Installed
    Git                         For cloning the repository


Architecture

            Internet
                  │
                  ▼
              Azure Application Gateway
              (Ingress Controller)
                  │
                  │  path: /  → web:8080
                  ▼
              ┌──────────────────────────────────────────────────────┐
              │              Namespace: robot-shop                   │
              │                                                      │
              │  ┌──────────┐    ┌───────────┐    ┌──────────────┐   │
              │  │   web    │───►│ catalogue │    │     cart     │   │
              │  │ :8080    │    │           │    │              │   │
              │  └──────────┘    └─────┬─────┘    └──────┬───────┘   │
              │                        │                 │           │
              │            ┌───────────┴─────────────────┘           │
              │            │                                         │
              │  ┌─────────▼──┐  ┌──────────┐  ┌──────────────────┐  │
              │  │  mongodb   │  │  mysql   │  │      redis       │  │
              │  └────────────┘  └──────────┘  └──────────────────┘  │
              │                                                      │
              │  ┌────────────┐  ┌──────────┐  ┌──────────────────┐  │
              │  │  payment   │  │shipping  │  │    rabbitmq      │  │
              │  └────────────┘  └──────────┘  └──────────────────┘  │
              └──────────────────────────────────────────────────────┘
            
              AKS Cluster
              ├── Node 1 (Standard_DS2_v2)
              ├── Node 2 (Standard_DS2_v2)
              └── Autoscaler: min=2, max=5


Step 1 — Create AKS Cluster
        
            # Create Resource Group
        az group create \
          --name my-aks-rg \
          --location eastus
        
        # Create AKS Cluster with autoscaler
        az aks create \
          --resource-group my-aks-rg \
          --name my-aks-cluster \
          --node-count 2 \
          --node-vm-size Standard_DS2_v2 \
          --enable-cluster-autoscaler \
          --min-count 2 \
          --max-count 5 \
          --generate-ssh-keys
        
        # Connect kubectl to cluster
        az aks get-credentials \
          --resource-group my-aks-rg \
          --name my-aks-cluster
        
        # Verify nodes
        kubectl get nodes
        # aks-nodepool1-xxx   Ready 
        # aks-nodepool1-xxx   Ready 


Step 2 — Clone the Repository
    
    git clone https://github.com/iam-veeramalla/three-tier-architecture-demo.git
    cd three-tier-architecture-demo/AKS/helm

    Take time to read through the manifests in templates/ to understand how each microservice is configured before deploying.

Step 3 — Deploy with Helm

    # Create dedicated namespace
    kubectl create namespace robot-shop
    kubectl get ns
    # robot-shop   Active 
    
    # Deploy all microservices with a single Helm command
    helm install robot-shop --namespace robot-shop .
    
    # Watch all resources come up
    kubectl get all -n robot-shop -w

    Verify Deployment

    # All pods running?
    kubectl get pods -n robot-shop
    # catalogue-xxx   1/1   Running 
    # cart-xxx        1/1   Running 
    # web-xxx         1/1   Running 
    # payment-xxx     1/1   Running 
    # shipping-xxx    1/1   Running 
    # ...
    
    # All services exist?
    kubectl get svc -n robot-shop
    
    # Helm release status
    helm status robot-shop -n robot-shop
    # STATUS: deployed 


Step 4 — Configure Ingress (Azure Application Gateway)

    kubectl apply -f ingress.yaml -n robot-shop
    
    # Verify ingress was created
    kubectl get ingress -n robot-shop
    # robot-shop   azure-application-gateway   <pending>   


    Step 4.2 — Enable Application Gateway Ingress Controller on AKS

    Go to Azure Portal → Kubernetes Services → my-aks-cluster
    Navigate to Settings → Networking
    Under Application Gateway Ingress Controller → Click Enable
    Select or create an Application Gateway
    Click Save and wait for provisioning to complete


    Step 4.3 — Get Ingress IP and Test

    # Wait for IP to be assigned (2-5 minutes)
    kubectl get ingress -n robot-shop -w
    # robot-shop   azure-application-gateway   <IP_ADDRESS>   
    
    # Save IP
    INGRESS_IP=$(kubectl get ingress robot-shop \
      -n robot-shop \
      -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
    
    echo "App URL: http://$INGRESS_IP"
    
    # Test
    curl http://$INGRESS_IP
    # Robot Shop homepage 


Final Verification

    # Cluster nodes healthy?
    kubectl get nodes
    # aks-nodepool1-xxx   Ready 
    
    # All pods running?
    kubectl get pods -n robot-shop
    # All pods 1/1 Running 
    
    # Ingress has external IP?
    kubectl get ingress -n robot-shop
    # robot-shop   azure-application-gateway   <IP>   
    
    # App accessible?
    curl http://$INGRESS_IP
    # Robot Shop UI 

Cleanup

    # Uninstall Helm release
    helm uninstall robot-shop -n robot-shop
    
    # Delete namespace
    kubectl delete namespace robot-shop
    
    # Delete AKS cluster
    az aks delete \
      --name my-aks-cluster \
      --resource-group my-aks-rg \
      --yes --no-wait
    
    # Delete Resource Group (deletes everything)
    az group delete \
      --name my-aks-rg \
      --yes --no-wait


License

    This project is based on iam-veeramalla/three-tier-architecture-demo 
    and is licensed under the MIT License.

