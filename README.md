# Production Kubernetes Deployments

> **Enterprise-grade Kubernetes manifests and Helm charts for multi-environment deployments with autoscaling, security, and observability**

[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.28+-326CE5?logo=kubernetes)](https://kubernetes.io/)
[![Helm](https://img.shields.io/badge/Helm-3.0+-0F1689?logo=helm)](https://helm.sh/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📋 Overview

This repository contains production-ready Kubernetes configurations demonstrating enterprise best practices for deploying, scaling, and managing containerized applications across multiple environments. Includes both raw manifests and Helm charts for flexibility.

**Use Case**: Deploy scalable web applications with built-in autoscaling, ingress routing, SSL/TLS termination, ConfigMaps, Secrets, RBAC policies, and monitoring integrations.

## 🏗️ Architecture

```
┌───────────────────────────────────────────────────────────────────┐
│                    KUBERNETES CLUSTER                              │
│                                                                    │
│  ┌─────────────────────────────────────────────────────────┐     │
│  │                   INGRESS LAYER                          │     │
│  │  ┌──────────────────────────────────────────────────┐   │     │
│  │  │  Ingress Controller (NGINX/Traefik)              │   │     │
│  │  │  - SSL/TLS Termination                           │   │     │
│  │  │  - Path-based Routing                            │   │     │
│  │  │  - Rate Limiting                                 │   │     │
│  │  └──────────────────────────────────────────────────┘   │     │
│  └─────────────────────────────────────────────────────────┘     │
│                             │                                     │
│  ┌──────────────────────────┼──────────────────────────────┐     │
│  │          NAMESPACE: production                          │     │
│  │                          │                              │     │
│  │  ┌───────────────────────▼────────────────────────┐    │     │
│  │  │           SERVICE (LoadBalancer/ClusterIP)     │    │     │
│  │  └───────────────────────┬────────────────────────┘    │     │
│  │                          │                              │     │
│  │  ┌───────────────────────▼────────────────────────┐    │     │
│  │  │            DEPLOYMENT (webapp)                 │    │     │
│  │  │  Replicas: 3-10 (HPA)                          │    │     │
│  │  │  ┌──────────┐  ┌──────────┐  ┌──────────┐     │    │     │
│  │  │  │  Pod 1   │  │  Pod 2   │  │  Pod 3   │     │    │     │
│  │  │  │  App     │  │  App     │  │  App     │     │    │     │
│  │  │  │Container │  │Container │  │Container │     │    │     │
│  │  │  └──────────┘  └──────────┘  └──────────┘     │    │     │
│  │  └────────────────────────────────────────────────┘    │     │
│  │                                                         │     │
│  │  ┌──────────────┐         ┌──────────────┐            │     │
│  │  │  ConfigMap   │         │   Secret     │            │     │
│  │  │  (App Config)│         │ (Credentials)│            │     │
│  │  └──────────────┘         └──────────────┘            │     │
│  │                                                         │     │
│  │  ┌──────────────────────────────────────────────┐     │     │
│  │  │  Horizontal Pod Autoscaler (HPA)             │     │     │
│  │  │  Min: 3, Max: 10                             │     │     │
│  │  │  Target CPU: 70%, Memory: 80%                │     │     │
│  │  └──────────────────────────────────────────────┘     │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐     │
│  │               RBAC & SECURITY                          │     │
│  │  - ServiceAccount                                      │     │
│  │  - Role / ClusterRole                                  │     │
│  │  - RoleBinding / ClusterRoleBinding                    │     │
│  │  - NetworkPolicy                                       │     │
│  │  - PodSecurityPolicy                                   │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐     │
│  │            MONITORING & LOGGING                        │     │
│  │  - Prometheus (Metrics)                                │     │
│  │  - Grafana (Dashboards)                                │     │
│  │  - ELK/Loki (Logs)                                     │     │
│  └────────────────────────────────────────────────────────┘     │
└───────────────────────────────────────────────────────────────────┘
```

## ✨ Features

### **Deployment Capabilities**
- **Multi-Environment Support**: Dev, Staging, Production configurations
- **Horizontal Pod Autoscaling**: CPU and memory-based autoscaling
- **Ingress Management**: NGINX Ingress with SSL/TLS
- **Configuration Management**: ConfigMaps and Secrets
- **RBAC Policies**: Role-based access control
- **Resource Management**: Requests and limits for all containers
- **Health Checks**: Liveness and readiness probes
- **Rolling Updates**: Zero-downtime deployments
- **Helm Charts**: Reusable, templated deployments

### **Security Features**
- Network policies for pod isolation
- Pod security policies
- Non-root container execution
- Secret encryption at rest
- Service account least privilege

### **Observability**
- Prometheus metrics export
- Grafana dashboards
- Centralized logging
- Distributed tracing ready

## 📁 Project Structure

```
kubernetes-deployments/
├── manifests/
│   ├── base/                      # Base Kubernetes resources
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── configmap.yaml
│   │   ├── secret.yaml
│   │   ├── hpa.yaml
│   │   ├── ingress.yaml
│   │   ├── serviceaccount.yaml
│   │   └── rbac.yaml
│   ├── dev/                       # Development environment
│   │   └── kustomization.yaml
│   ├── staging/                   # Staging environment
│   │   └── kustomization.yaml
│   └── prod/                      # Production environment
│       └── kustomization.yaml
├── helm-charts/
│   └── webapp/
│       ├── Chart.yaml
│       ├── values.yaml
│       ├── values-dev.yaml
│       ├── values-staging.yaml
│       ├── values-prod.yaml
│       └── templates/
│           ├── deployment.yaml
│           ├── service.yaml
│           ├── ingress.yaml
│           ├── hpa.yaml
│           ├── configmap.yaml
│           ├── secret.yaml
│           ├── serviceaccount.yaml
│           └── NOTES.txt
├── monitoring/
│   ├── prometheus/
│   │   └── servicemonitor.yaml
│   └── grafana/
│       └── dashboard.json
├── scripts/
│   ├── deploy.sh
│   ├── rollback.sh
│   └── health-check.sh
├── .gitignore
├── LICENSE
└── README.md
```

## 🚀 Prerequisites

### Required Tools
- **kubectl** >= 1.28 ([Installation](https://kubernetes.io/docs/tasks/tools/))
- **Helm** >= 3.0 ([Installation](https://helm.sh/docs/intro/install/))
- **Kubernetes Cluster** (EKS, GKE, AKS, or local with Minikube/kind)

### Optional Tools
- **Kustomize** (built into kubectl)
- **k9s** - Kubernetes CLI dashboard
- **kubectx/kubens** - Context and namespace switcher

### Cluster Requirements
- Kubernetes 1.24+
- NGINX Ingress Controller installed
- Metrics Server for HPA
- cert-manager for SSL certificates (optional)

## 📦 Quick Start

### 1. Using Raw Manifests with Kustomize

```bash
# Clone repository
git clone https://github.com/yourusername/kubernetes-deployments.git
cd kubernetes-deployments

# Deploy to development
kubectl apply -k manifests/dev/

# Deploy to staging
kubectl apply -k manifests/staging/

# Deploy to production
kubectl apply -k manifests/prod/

# Verify deployment
kubectl get pods -n production
kubectl get svc -n production
kubectl get ingress -n production
```

### 2. Using Helm Charts

```bash
# Add Helm repository (if published)
helm repo add myrepo https://charts.example.com
helm repo update

# Or install from local chart
cd helm-charts/webapp

# Deploy to development
helm install webapp . -f values-dev.yaml -n dev --create-namespace

# Deploy to staging
helm install webapp . -f values-staging.yaml -n staging --create-namespace

# Deploy to production
helm install webapp . -f values-prod.yaml -n production --create-namespace

# Verify deployment
helm list -n production
kubectl get all -n production
```

### 3. Using Deployment Script

```bash
# Make script executable
chmod +x scripts/deploy.sh

# Deploy to production
./scripts/deploy.sh production

# Deploy with specific version
./scripts/deploy.sh production v1.2.3
```

## 💻 Usage Examples

### Deploy Application

```bash
# Using kubectl
kubectl apply -f manifests/base/

# Using Kustomize
kubectl apply -k manifests/prod/

# Using Helm
helm upgrade --install webapp helm-charts/webapp \
  -f helm-charts/webapp/values-prod.yaml \
  -n production --create-namespace
```

### Scale Application

```bash
# Manual scaling
kubectl scale deployment webapp --replicas=5 -n production

# HPA is automatically configured
kubectl get hpa -n production
kubectl describe hpa webapp-hpa -n production
```

### Update Configuration

```bash
# Update ConfigMap
kubectl edit configmap webapp-config -n production

# Rollout restart to pick up changes
kubectl rollout restart deployment/webapp -n production

# Monitor rollout
kubectl rollout status deployment/webapp -n production
```

### Rolling Update

```bash
# Update image version
kubectl set image deployment/webapp \
  app=myorg/webapp:v2.0.0 \
  -n production

# Monitor rollout
kubectl rollout status deployment/webapp -n production

# Check rollout history
kubectl rollout history deployment/webapp -n production
```

### Rollback Deployment

```bash
# Rollback to previous version
kubectl rollout undo deployment/webapp -n production

# Rollback to specific revision
kubectl rollout undo deployment/webapp --to-revision=2 -n production

# Using script
./scripts/rollback.sh production webapp 2
```

### View Logs

```bash
# Get all pods
kubectl get pods -n production

# Tail logs from specific pod
kubectl logs -f webapp-xxxxxxxxxx-xxxxx -n production

# Logs from all pods in deployment
kubectl logs -f deployment/webapp -n production

# Previous container logs (after crash)
kubectl logs webapp-xxxxxxxxxx-xxxxx -n production --previous
```

### Port Forwarding for Testing

```bash
# Forward local port to service
kubectl port-forward svc/webapp 8080:80 -n production

# Access at http://localhost:8080

# Forward to specific pod
kubectl port-forward webapp-xxxxxxxxxx-xxxxx 8080:3000 -n production
```

## 🔧 Configuration

### Environment-Specific Values

#### Development (values-dev.yaml)
```yaml
replicaCount: 1
image:
  tag: latest
resources:
  requests:
    memory: "128Mi"
    cpu: "100m"
autoscaling:
  enabled: false
ingress:
  enabled: false
```

#### Staging (values-staging.yaml)
```yaml
replicaCount: 2
image:
  tag: staging
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 5
```

#### Production (values-prod.yaml)
```yaml
replicaCount: 3
image:
  tag: v1.0.0
resources:
  requests:
    memory: "512Mi"
    cpu: "500m"
  limits:
    memory: "1Gi"
    cpu: "1000m"
autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10
ingress:
  enabled: true
  tls: true
```

### Secrets Management

```bash
# Create secret from literal
kubectl create secret generic webapp-secret \
  --from-literal=db-password=changeme \
  -n production

# Create secret from file
kubectl create secret generic webapp-tls \
  --from-file=tls.crt=./cert.crt \
  --from-file=tls.key=./cert.key \
  -n production

# Use external secrets operator (recommended)
kubectl apply -f manifests/base/external-secret.yaml
```

### Resource Quotas

```bash
# Apply namespace resource quota
kubectl apply -f - <<EOF
apiVersion: v1
kind: ResourceQuota
metadata:
  name: production-quota
  namespace: production
spec:
  hard:
    requests.cpu: "10"
    requests.memory: "20Gi"
    limits.cpu: "20"
    limits.memory: "40Gi"
    persistentvolumeclaims: "10"
EOF
```

## 🔐 Security Best Practices

### 1. RBAC Configuration

```yaml
# ServiceAccount with minimal permissions
apiVersion: v1
kind: ServiceAccount
metadata:
  name: webapp-sa
  namespace: production
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: webapp-role
  namespace: production
rules:
- apiGroups: [""]
  resources: ["configmaps", "secrets"]
  verbs: ["get", "list"]
```

### 2. Network Policies

```yaml
# Restrict pod-to-pod communication
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: webapp-netpol
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: webapp
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          name: ingress-nginx
  egress:
  - to:
    - namespaceSelector: {}
    ports:
    - port: 5432
      protocol: TCP
```

### 3. Pod Security Standards

```yaml
# Enforce restricted pod security
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

## 📊 Monitoring Setup

### Prometheus ServiceMonitor

```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: webapp-metrics
  namespace: production
spec:
  selector:
    matchLabels:
      app: webapp
  endpoints:
  - port: metrics
    interval: 30s
```

### Key Metrics to Monitor

- **Application**: Request rate, error rate, latency
- **Kubernetes**: Pod CPU/memory, restart count, HPA events
- **Infrastructure**: Node health, resource utilization

## 🐛 Troubleshooting

### Issue: Pods Not Starting

```bash
# Check pod status
kubectl get pods -n production

# Describe pod for events
kubectl describe pod webapp-xxxxx -n production

# Check logs
kubectl logs webapp-xxxxx -n production
```

**Common Causes**:
- Image pull errors (check ImagePullPolicy)
- Resource constraints (check node resources)
- ConfigMap/Secret not found
- Liveness probe failures

### Issue: HPA Not Scaling

```bash
# Check HPA status
kubectl get hpa -n production
kubectl describe hpa webapp-hpa -n production

# Verify metrics server
kubectl get apiservice v1beta1.metrics.k8s.io
kubectl top nodes
kubectl top pods -n production
```

**Solution**: Install metrics-server if missing
```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

### Issue: Ingress Not Working

```bash
# Check ingress
kubectl get ingress -n production
kubectl describe ingress webapp-ingress -n production

# Check ingress controller pods
kubectl get pods -n ingress-nginx

# Check ingress logs
kubectl logs -f deployment/ingress-nginx-controller -n ingress-nginx
```

### Issue: Service Not Reachable

```bash
# Check service
kubectl get svc webapp -n production
kubectl describe svc webapp -n production

# Check endpoints
kubectl get endpoints webapp -n production

# Test from within cluster
kubectl run -it --rm debug --image=busybox --restart=Never -- sh
wget -O- http://webapp.production.svc.cluster.local
```

## 📈 Advanced Patterns

### Blue-Green Deployment

```bash
# Deploy green version
kubectl apply -f manifests/prod/deployment-green.yaml

# Switch traffic
kubectl patch service webapp -p '{"spec":{"selector":{"version":"green"}}}'

# Rollback if needed
kubectl patch service webapp -p '{"spec":{"selector":{"version":"blue"}}}'
```

### Canary Deployment

```bash
# Deploy canary with 10% traffic
kubectl apply -f manifests/prod/deployment-canary.yaml

# Use Flagger or Argo Rollouts for automated canary
kubectl apply -f manifests/prod/canary.yaml
```

## 📚 Additional Resources

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Helm Documentation](https://helm.sh/docs/)
- [NGINX Ingress Controller](https://kubernetes.github.io/ingress-nginx/)
- [Kubernetes Best Practices](https://kubernetes.io/docs/concepts/configuration/overview/)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**DevOps Portfolio Project**

Demonstrating enterprise-grade Kubernetes practices with 7+ years of experience in:
- Container orchestration and Kubernetes architecture
- Helm chart development and templating
- Multi-environment deployment strategies
- Production-grade security and monitoring

---

*This is a portfolio project showcasing production-ready Kubernetes deployment patterns. For professional inquiries, please connect on [LinkedIn](https://www.linkedin.com/in/yourprofile).*

**⭐ If you found this helpful, please star the repository!**
