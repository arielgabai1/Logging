# DemoCRM v4 - Production Ready Helm Chart

A robust, high-availability Helm chart for deploying the DemoCRM application with MongoDB, NGINX Ingress, and automatic TLS management.

**Designed and Optimized for:** 2-Node Kubernetes Clusters.

## Chart Components

This chart orchestrates the following components to provide a full-stack solution:

| Component | Role |
| :--- | :--- |
| **DemoCRM Application** | The core Node.js/Next.js web application. |
| **MongoDB ReplicaSet** | High-availability database cluster (Primary-Secondary-Arbiter). |
| **NGINX Ingress** | Handles external traffic, load balancing, and SSL termination. |
| **Cert-Manager** | Automates the issuance and renewal of Let's Encrypt TLS certificates. |
| **Sealed Secrets** | Decrypts secure credentials stored in Git, converting them to standard Kubernetes Secrets. |
| **ClusterIssuer Hook** | A post-install hook that automatically configures the Let's Encrypt issuer. |
| **CRD Installer Hook** | A pre-install hook that ensures required CRDs (Cert-Manager, SealedSecrets) are present. |

## 2-Node Cluster Design

This chart is specifically tuned for environments with limited resources (e.g., 2 worker nodes).

- **Application High Availability**: 
  - `replicaCount: 2`
  - Uses `podAntiAffinity` (Soft) to attempt scheduling one pod per node.
- **Database High Availability**:
  - `replicaCount: 3` (1 Primary, 1 Secondary, 1 Arbiter).
  - The **Arbiter** (voting-only node) allows a quorum of 3 votes to exist across only 2 physical nodes.
  - If one node fails, the remaining node (holding 2 voting members) maintains the quorum, keeping the database writable.

## Scaling Guide (>2 Nodes)

For production clusters with 3 or more nodes, we recommend the following adjustments in `values.yaml` to maximize resilience:

1.  **Strengthen Anti-Affinity:**
    Change `podAntiAffinityPreset` from `"soft"` to `"hard"` for both the application and MongoDB. This forces Kubernetes to strictly never schedule replicas on the same node.
    ```yaml
    # values.yaml
    resources:
      podAntiAffinityPreset: "hard"
    
    mongodb:
      podAntiAffinityPreset: "hard"
    ```

2.  **Increase Replicas:**
    - Increase Application replicas to match your node count (e.g., 3+).
    - Disable the MongoDB Arbiter and use a full 3-data-node setup.
    ```yaml
    # values.yaml
    replicaCount: 3
    mongodb:
      arbiter:
        enabled: false
    ```

## Prerequisites

- Kubernetes Cluster (v1.25+)
- Helm (v3.10+)
- `kubeseal` (Optional, if managing new secrets)
- A domain name pointing to your cluster's LoadBalancer IP.

## Quick Start

The included startup script handles dependency updates, secret generation, and installation.

1.  **Run the automated installer:**
    ```bash
    ./startup.sh
    ```
2.  **Follow the prompts** to set your MongoDB password and Replica Key.

## Configuration

Customize the deployment in `values.yaml`.

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `replicaCount` | `2` | Number of application pods. |
| `ingress.host` | `ariel-cowsay.ddns.net` | Domain for external access. |
| `mongodb.replicaCount` | `3` | Total MongoDB pods (includes arbiter). |
| `mongodb.persistence.size` | `5Gi` | Storage size for data nodes. |
| `mongodb.arbiter.enabled` | `true` | Enables the lightweight voting node. |
| `sealedSecrets.enabled` | `true` | Set to `false` to use standard Kubernetes Secrets. |

## Sealed Secrets Workflow (Recommended) 

To encrypt your secrets safely for Git storage (GitOps):

1.  **Generate a raw secret** (dry-run):
    ```bash
    kubectl create secret generic demo-v4-connection \
      --from-literal=mongodb-replica-set-key="YOUR_SECRET_KEY" \
      --dry-run=client -o yaml > my-secret.yaml
    ```
2.  **Seal it** using your cluster's public key:
    ```bash
    kubeseal < my-secret.yaml > templates/sealed-secret.yaml
    ```
3.  **Deploy:** The encrypted file is safe to commit. The controller will decrypt it inside the cluster.

## Manual Secret Management

If you prefer standard Kubernetes Secrets over Sealed Secrets:

1.  Create your secret manually:
    ```bash
    kubectl create secret generic my-secret \
      --from-literal=connection-string="mongodb://..." \
      --from-literal=mongodb-replica-set-key="YOUR_KEY"
    ```
2.  Update `values.yaml`:
    ```yaml
    sealedSecrets:
      enabled: false
    mongodb:
      auth:
        existingSecret: "my-secret"
    ```

## Operations

**View Application Status:**
```bash
kubectl get pods -o wide
```

**Uninstall and Cleanup:**
```bash
./cleanup.sh
```
