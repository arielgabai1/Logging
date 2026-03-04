# Bonus Features Implementation

This document details the implementation of the "Bonus" requirements for the DemoCRM v4 Helm Chart.

---

## Bonus A: Helm Hooks for CRD Management

### 1. Implementation
We replaced the standard CRD installation (which often fails in Helm due to race conditions) with a **Pre-Install Helm Hook**.
- **File:** `templates/hooks/crd-install.yaml`
- **Mechanism:** A Kubernetes `Job` that runs `kubectl apply -f ...` *before* the main installation begins.
- **Weight:** `-5` (Ensures it runs before other hooks like the Issuer).

### 2. Research: Hooks vs. Built-in (`crds/` folder)

| Method | Pros | Cons |
| :--- | :--- | :--- |
| **Built-in (`crds/`)** | Native Helm support. Simple. | **Cannot be templated.** No `if` statements. Helm often hangs if CRDs take time to register. |
| **Helm Hooks (Our Choice)** | **Full Control.** Can be conditional (`if .Values...`). Can verify readiness before proceeding. | More complex YAML (requires RBAC, ServiceAccount, and Job). |

**Conclusion:** For a robust "Production" chart that must handle dependencies like `Cert-Manager` dynamically, **Hooks are superior** because they guarantee the CRD is available *before* the `Issuer` resource tries to use it.

---

## Bonus B: Sealed Secrets Implementation

### 1. Implementation
We integrated `bitnami/sealed-secrets` to allow GitOps-friendly secret management.
- **Dependency:** Optional dependency in `Chart.yaml` (or external controller assumption).
- **Template:** `templates/sealed-secret.yaml`
- **Toggle:** Controlled via `.Values.sealedSecrets.enabled`.

### 2. Workflow
The chart supports dual-mode operation:
1.  **Standard Mode:** Uses unsafe Kubernetes Secrets (for testing).
2.  **Secure Mode:** Uses `SealedSecret` CRD (for production).

### 3. Usage (How to create a Sealed Secret)

**Step 1: Create a raw secret locally (Dry Run):**
```bash
kubectl create secret generic demo-v4-connection \
  --from-literal=mongodb-replica-set-key="MySecureKey123" \
  --dry-run=client -o yaml > my-secret.yaml
```

**Step 2: Seal it with your Cluster's Public Key:**
```bash
kubeseal < my-secret.yaml > templates/sealed-secret.yaml
```

**Step 3: Deploy:**
Helm will now deploy the *Encrypted* `SealedSecret`, which the controller attempts to decrypt inside the cluster.
