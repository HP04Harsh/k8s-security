
| Jaeger UI | Prometheus UI | Grafana UI |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/97409615-8170-403d-ba80-6370eac1f1a2" width="333" /> | <img src="https://github.com/user-attachments/assets/b3fff40e-1fe0-4a12-b7bb-c551709df3ea" width="333" /> | <img src="https://github.com/user-attachments/assets/26047765-e112-4aeb-bcec-5d8a6de974ce" width="333" /> |


# Infrastructure & Observability Documentation

**Author:** Harsh Pardhi

**Description:** Automated Azure Infrastructure deployment (Terraform) integrated with an Istio-based Observability stack (OTel, Jaeger, Grafana).

## 1\. Prerequisites

-   **Terraform:** v1.5+
-   **Azure CLI:** Logged in (az login)
-   **Kubernetes:** kubectl & helm configured to point to your AKS cluster.

## 2\. Infrastructure Deployment (Azure + Terraform)

Use these steps to provision the underlying Virtual Machines/AKS cluster.

### Initialize Terraform:

```
cd terraform/
terraform init
```

### Plan & Apply:

```
terraform plan -out=tfplan
terraform apply "tfplan"
```

### Export Kubeconfig:

Once Terraform finishes, grab your credentials:

```
az aks get-credentials --resource-group <RG_NAME> --name <CLUSTER_NAME>
```

## 3\. Observability Installation (The Stack)

After infrastructure is ready, deploy the monitoring layer as previously discussed:

### Label Namespace:

```
kubectl label namespace default istio-injection=enabled --overwrite
```

### Deploy OTel Collector:

```
kubectl apply -f k8s/otel-configmap.yaml
kubectl apply -f k8s/otel-deployment.yaml
```

### Update MeshConfig:

```
helm upgrade istiod istio/istiod -n istio-system -f istio-values.yaml
```

## 4\. Troubleshooting Guide

-   **Scenario:** TF Apply Fails
    -   **Diagnosis Command:** terraform validate
    -   **Fix:** Check Azure subscription limits & provider versions.
-   **Scenario:** OTel Collector Crash
    -   **Diagnosis Command:** kubectl logs -n istio-system -l app=otel-collector
    -   **Fix:** Check ConfigMap mountPath and subPath usage.
-   **Scenario:** Jaeger 404/Refused
    -   **Diagnosis Command:** kubectl describe svc tracing -n istio-system
    -   **Fix:** Use the correct TargetPort (16686) in port-forward.
-   **Scenario:** Port Conflicts
    -   **Diagnosis Command:** sudo lsof -i :16686
    -   **Fix:** pkill kubectl to clear all hung sessions.

## 5\. Maintenance & Best Practices

-   **State Management:** Always store your Terraform state in an Azure Storage Account (Remote Backend) to prevent data loss.
-   **Security:** Never commit .tfvars files containing secrets to Git. Use Azure Key Vault.
-   **Namespace Discipline:** Always keep telemetry components in istio-system and application workloads in specific labeled namespaces.
-   **Versioning:** Pin your Terraform provider versions in versions.tf to avoid breaking changes during terraform init.

## 6\. Access Summary

-   **Grafana:** [http://localhost:3000](http://localhost:3000) (kubectl port-forward -n istio-system svc/grafana 3000:3000)
-   **Jaeger:** [http://localhost:16686/jaeger/ui/search](http://localhost:16686/jaeger/ui/search) (kubectl port-forward -n istio-system svc/tracing 16686:80)
-   **Prometheus:** [http://localhost:9090](http://localhost:9090) (kubectl port-forward -n istio-system svc/prometheus 9090:9090)

## Professional Notes

-   **Project Context:** This stack provides an "Observability-as-Code" approach.
-   **License:** (Insert your license here, e.g., MIT).
-   **Contact:** Reach out to Harsh Pardhi for infrastructure-specific queries or architecture reviews.
