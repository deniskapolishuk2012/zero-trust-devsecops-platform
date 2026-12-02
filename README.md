# Zero Trust DevSecOps Platform

An end-to-end Zero Trust platform on Azure Kubernetes Service, built with Terraform:
secure infrastructure → keyless CI/CD → supply-chain verification → in-cluster
admission control → detection & response → continuous compliance. Designed as a
reference architecture and incident-response demo.

> Live deployment validated end-to-end on Azure (June 2026): Terraform-provisioned infrastructure,
> full CI/CD supply-chain pipeline (scan → sign → deploy), and workload identity reading a Key Vault
> secret — all verified with screenshots below.

## Architecture

```mermaid
graph TB
    subgraph sub["☁️ Azure Subscription"]

        subgraph rg_plat["📦 rg-platform-ztp"]
            VNET["🌐 Hub VNet 10.10.0.0/16\nsubnet-aks · subnet-endpoints · subnet-mgmt\nNSGs on AKS and endpoint subnets"]
            ACR["📦 ACR Premium\nContent Trust · retention\nAdmin user disabled"]
            AKS["☸️ AKS\nAzure AD RBAC only · OIDC issuer\nWorkload Identity · Azure CNI + NetworkPolicy"]
        end

        subgraph rg_sec["📦 rg-security-ztp"]
            KV["🔑 Key Vault\nRBAC auth · purge protection"]
            LAW["📋 Log Analytics\nlaw-ztp · 90d retention"]
            DFC["🔍 Defender for Containers"]
            SEN["🛰️ Sentinel\n4 analytics rules (deployed disabled)\nMITRE ATT&CK mapped"]
        end

        subgraph identity["🔐 Entra ID Federation — no stored secrets"]
            GHOIDC["🤖 GitHub Actions OIDC\nfederated credential per branch/PR\nAcrPush + AKS RBAC Cluster Admin"]
            WI["🪪 Workload Identity\npod ServiceAccount ⇄ Entra token exchange\nKey Vault Secrets User"]
        end

        subgraph incluster["☸️ In-cluster admission control"]
            KYV["🛡️ Kyverno\nPod Security 'restricted' · no :latest tags\nCosign signature verification · default-deny NetworkPolicy generation"]
            KB["✅ kube-bench CronJob\nCIS aks-1.0 benchmark, scheduled"]
        end

    end

    GH["🐙 GitHub Actions"] -- "OIDC token exchange\n(no client secret)" --> GHOIDC
    GHOIDC -- "push images" --> ACR
    GHOIDC -- "deploy" --> AKS
    AKS -- "OIDC issuer" --> WI
    WI -- "reads secrets" --> KV
    AKS -- "admission requests" --> KYV
    KYV -- "blocked attempt" --> LAW
    ACR -- "AcrPull (kubelet identity)" --> AKS
    AKS -- "kube-audit-admin · guard" --> LAW
    ACR -- "audit logs" --> LAW
    KV -- "audit logs" --> LAW
    LAW -- "feeds" --> SEN

    style rg_plat fill:#1a4a2a,color:#fff
    style rg_sec fill:#4a2a1a,color:#fff
    style identity fill:#1a3a5c,color:#fff
    style incluster fill:#5c1a3a,color:#fff
```

## Live Deployment Evidence

The architecture above was deployed end-to-end on Azure (47 resources via
`terraform apply`), exercised through both demo scenarios, and torn down to
stay inside the trial budget. Screenshots below are from that live run.

### Deployed resources

| | |
|---|---|
| ![Platform resource group](docs/screenshots/Screenshot%202026-06-15%20202746.png) | `rg-platform-ztp`: registry, AKS cluster, workload identity, NSGs and hub VNet, tagged `managed_by: terraform`. |
| ![AKS overview](docs/screenshots/Screenshot%202026-06-15%20202845.png) | `aks-ztp` running on the Standard tier with Azure CNI and 2 node pools. |

### Supply-chain CI/CD pipeline

| | |
|---|---|
| ![build-scan-sign all green](docs/screenshots/cicd-build-scan-sign.png) | `build-scan-sign` workflow: **all steps green** — OIDC login → build → Trivy scan → SARIF upload → push to ACR → SBOM (Syft/SPDX) → Cosign sign + attest SBOM. No client secret used anywhere. |
| ![deploy all green](docs/screenshots/cicd-deploy.png) | `deploy` workflow (triggered automatically on build success): kubelogin with Azure RBAC (no local accounts) → `kubectl apply` → rollout confirmed. |

### Vulnerability scanning — results in GitHub Security

![Trivy code scanning](docs/screenshots/github-security-trivy.png)

Trivy found 5 **Medium/Low** findings in `pip` and `flask`. Results surface in the GitHub Security tab (SARIF upload). The scan is currently report-only (`exit-code: 0`): findings are visible but do not block the pipeline.

### Signed image in ACR

![ACR cosign signatures](docs/screenshots/acr-cosign-signatures.png)

ACR `platform-app` repository: commit-SHA image tags (e.g. `e4574d46...`, `f189ad17...`) each have a corresponding `sha256-<digest>` OCI artifact — the **Cosign signature** stored alongside the image. When `cosign_public_key` is set, Kyverno's `verify-image-signatures` ClusterPolicy checks the signature at admission time and rejects unsigned images.

### Zero Trust workload identity — pod reads Key Vault secret

| | |
|---|---|
| ![Pod running](docs/screenshots/pod-running-portforward.png) | `platform-app` pod: **1/1 Running**, 0 restarts. Port-forwarded to `localhost:8080`. |
| ![Key Vault secret read](docs/screenshots/kv-secret-read.png) | `GET /` → `{"retrieved":"yes","secret_name":"demo-secret","secret_version":"8399f9..."}`. The pod exchanged its projected ServiceAccount token for an Entra ID token and read the secret — **no connection string, no API key, nothing stored in the container**. |

### Identity & access — no local accounts, no standing secrets

| | |
|---|---|
| ![AKS security configuration](docs/screenshots/Screenshot%202026-06-15%20203236.png) | AKS cluster: **Microsoft Entra ID authentication with Azure RBAC**, "Kubernetes local accounts" disabled, OIDC issuer + Workload Identity enabled. |
| ![Key Vault RBAC](docs/screenshots/Screenshot%202026-06-15%20203752.png) | Key Vault IAM, filtered to this resource: the workload's managed identity holds **Key Vault Secrets User**. |
| ![GitHub federated credentials](docs/screenshots/Screenshot%202026-06-15%20203849.png) | GitHub Actions app registration: **0 client secrets**, 2 OIDC federated credentials — CI/CD authenticates without storing any password. |

### Hardened platform

| | |
|---|---|
| ![ACR overview](docs/screenshots/Screenshot%202026-06-15%20203419.png) | ACR on the Premium tier. |
| ![ACR retention](docs/screenshots/Screenshot%202026-06-15%20203520.png) | ACR retention policy **Enabled** (30 days for untagged manifests). |
| ![Defender for Containers](docs/screenshots/Screenshot%202026-06-15%20204054.png) | Microsoft Defender for Containers plan **On** (1 registry, 4 Kubernetes cores; monitoring coverage shown as Partial). |

### Detection — Kyverno denial → Sentinel incident, mapped to MITRE ATT&CK

| | |
|---|---|
| ![Sentinel analytics rules](docs/screenshots/Screenshot%202026-06-15%20204315.png) | 4 custom Sentinel analytics rules, severities High/Medium, enabled during the 15 June run. |
| ![Sentinel rule detail](docs/screenshots/Screenshot%202026-06-15%20204436.png) | `ZTP-Privileged-Container-Blocked`: MITRE ATT&CK **T1610 / T1611**, 5-minute query frequency. |
| ![Log Analytics KQL query](docs/screenshots/Screenshot%202026-06-15%20204605.png) | Raw audit trail: Kyverno denying `attacker-privileged-probe` for violating multiple Pod Security policies. |
| ![Sentinel incident](docs/screenshots/Screenshot%202026-06-15%20204717.png) | The resulting **Sentinel incident** — Severity: High, Status: Active — created automatically. |

## Terraform Modules

| Module | Sprint | Description |
|---|---|---|
| `governance` | 1 | `rg-platform-ztp` / `rg-security-ztp` resource groups with CanNotDelete locks |
| `networking` | 1 | Hub VNet `10.10.0.0/16`, subnets for AKS / private endpoints / mgmt, deny-by-default inbound NSGs on the AKS and endpoint subnets |
| `acr` | 1 | Premium ACR: content trust, retention, admin user disabled |
| `key-vault` | 1 | RBAC-authorized Key Vault with purge protection and a seeded demo secret |
| `aks` | 1 | AKS cluster — Entra ID + Azure RBAC only (`local_account_disabled`), OIDC issuer, workload identity, Azure CNI with network policy, separate system/user node pools, kubelet AcrPull |
| `github-oidc` | 2 | `azuread_application` + federated credentials (branch + pull_request subjects) — GitHub Actions authenticates with no client secret; roles: AcrPush, AKS Cluster User, AKS RBAC Cluster Admin |
| `workload-identity` | 2 | User-assigned identity + federated credential bound to a Kubernetes ServiceAccount; Key Vault Secrets User role — pods exchange their projected token for an Entra ID token directly |
| `monitoring` | 5 | Log Analytics workspace + diagnostic settings for AKS (`kube-audit-admin`, `guard`), ACR, and Key Vault |
| `defender` | 5 | Defender for Containers plan + workspace association |
| `sentinel` | 5 | Workspace onboarding + 4 KQL analytics rules (deployed disabled) mapped to MITRE ATT&CK: privileged-container-blocked (T1610/T1611), pod-exec-attempts (T1609), ACR-auth-failures (T1110), Key Vault secret enumeration (T1552) |
| `kyverno` | 4 | Helm-installed Kyverno + baseline Pod Security "restricted" policies, plus custom ClusterPolicies: disallow `:latest` tags, Cosign signature verification, auto-generated default-deny NetworkPolicy per namespace |
| `kube-bench` | 6 | Scheduled CronJob running the CIS `aks-1.0` benchmark against every node |

## Sprint Roadmap

1. **Foundation** — VNet, NSG, AKS, ACR, Key Vault ✅ (Terraform written)
2. **Keyless CI/CD** — GitHub → Azure OIDC federation, AKS Workload Identity, Key Vault access ✅ (Terraform written)
3. **Supply chain gates** — Checkov, Trivy, SBOM, Cosign signing ✅ (CI workflows written)
4. **Admission control** — Kyverno: VerifyImages, no `:latest` tags, no privileged containers, NetworkPolicies, namespace isolation ✅ (Terraform written)
5. **Detection** — Defender for Containers, Sentinel, audit logs, analytics rules, KQL ✅ (Terraform written)
6. **Compliance as Code** — CIS Benchmark via kube-bench ✅ (Terraform written)
7. **Incident Response Demo** — simulate a privileged-container deploy attempt → Kyverno blocks it → Sentinel raises an incident → MITRE ATT&CK mapping walkthrough ✅ (demo runbook written)

## MITRE ATT&CK coverage

Every Sentinel rule (`modules/sentinel`) and admission-control denial
(`modules/kyverno`) maps to a specific technique, so detections can be
discussed in terms reviewers recognize:

| Scenario | Tactic | Technique | Caught by |
|---|---|---|---|
| Privileged / host-mounted pod deploy | Privilege Escalation | T1610 — Deploy Container | Kyverno (deny) → `ZTP-Privileged-Container-Blocked` |
| Container escape attempt (`hostPID`/`hostNetwork`/`hostPath`) | Defense Evasion | T1611 — Escape to Host | Kyverno (deny) → `ZTP-Privileged-Container-Blocked` |
| Repeated `kubectl exec` into pods | Execution, Lateral Movement | T1609 — Container Administration Command | `ZTP-Pod-Exec-Attempts` |
| Repeated failed ACR logins | Credential Access | T1110 — Brute Force | `ZTP-ACR-Auth-Failures` |
| Burst of Key Vault `SecretGet` calls | Credential Access | T1552 — Unsecured Credentials | `ZTP-KeyVault-Secret-Enumeration` |
| East-west traffic from a pod with no granted NetworkPolicy | Lateral Movement | T1210 — Exploitation of Remote Services (blocked) | Kyverno default-deny NetworkPolicy — see [docs/NETWORK_POLICY_DEMO.md](docs/NETWORK_POLICY_DEMO.md) |

## Continuous Security (Sprint 3+)

The workflows run a layered set of free, open-source tools. Gitleaks runs on
pushes and pull requests, Checkov on Terraform changes, and the image steps on
application changes:

```
Commit
  → Gitleaks        (secret scanning — .github/workflows/gitleaks.yml)
  → Checkov         (IaC misconfiguration — terraform-ci.yml)
  → Trivy           (image vulnerability scan, report-only — build-scan-sign.yml)
  → Syft            (SBOM generation — build-scan-sign.yml)
  → Cosign          (image signing + SBOM attestation — build-scan-sign.yml)
  → Deploy
```

## Zero Trust principles applied

- **No standing credentials**: GitHub Actions and in-cluster workloads authenticate via
  OIDC token exchange (`github-oidc`, `workload-identity`) — nothing to leak, rotate, or
  expire.
- **No local cluster accounts**: `local_account_disabled = true` on AKS — every human and
  pipeline identity goes through Entra ID + Azure RBAC, scoped per-resource.
- **Least privilege by construction**: kubelet gets `AcrPull` only, workload identities get
  `Key Vault Secrets User` (read-only) only. The CI identity is broader than it should
  be (see Known trade-offs).
- **Deny by default**: NSGs on the AKS and endpoint subnets deny inbound by default, and
  Kyverno auto-generates a default-deny `NetworkPolicy` for every new namespace.
- **Verify explicitly, continuously**: Kyverno enforces image provenance (no `:latest`,
  Cosign signatures) at admission time; kube-bench re-checks CIS compliance on a schedule;
  Sentinel rules turn audit logs into MITRE-mapped incidents once enabled.

## Repo layout

```
terraform/    root wiring — init/plan/apply lives here
modules/      one module per concern (see table above)
.github/workflows/
  terraform-ci.yml      fmt · validate · tflint · Checkov on every PR touching Terraform
  build-scan-sign.yml   build → Trivy scan → Syft SBOM → Cosign sign + attest
  deploy.yml            OIDC login → kubelogin → kubectl apply (runs after a successful build)
app/          minimal Flask demo workload — proves the workload-identity → Key Vault chain
demo/
  privileged-pod-attempt.yaml     Sprint 7 trigger: the pod Kyverno is supposed to block
  workload-identity-demo/         namespace + ServiceAccount + Deployment for the demo workload
  network-policy-demo/            namespace-a + frontend/backend/attacker-pod + NetworkPolicy
docs/
  INCIDENT_RESPONSE_DEMO.md       Sprint 7 runbook — attack → block → audit → Sentinel → MITRE
  NETWORK_POLICY_DEMO.md          east-west Zero Trust demo — frontend reaches backend, attacker doesn't
  DEFENDER_ALERT_DEMO.md          Defender for Containers alert → Sentinel incident
  DEMO_CHECKLIST.md               ordered screenshot list for a create → demo → destroy session
scripts/powershell/
  Generate-CosignKeys.ps1         one-time Cosign key pair generation
  Get-AksCredentials.ps1          az aks get-credentials + kubelogin convert, wrapped
  Start-DemoEnvironment.ps1       apply + configure kubectl + fire the Sprint 7 trigger + print the checklist
  Stop-DemoEnvironment.ps1        terraform destroy wrapper
```

## Getting started

```bash
cd terraform
cp terraform.tfvars.example terraform.tfvars   # fill in subscription_id, github_org/repo, ACR suffix, admin group IDs
terraform init
terraform plan
terraform apply
```

`kubernetes`/`helm` providers authenticate to AKS through `kubelogin` (required because
the cluster has local accounts disabled and is Azure-RBAC-only) — install it with
`az aks install-cli` before applying the `kyverno` / `kube-bench` modules. Once
applied, `scripts/powershell/Get-AksCredentials.ps1 -ResourceGroup rg-platform-ztp
-ClusterName aks-ztp` sets up `kubectl` for your own Entra ID identity.

## Wiring up CI/CD (Sprint 3)

The workflows in `.github/workflows/` need these **repo variables** (Settings →
Secrets and variables → Actions → Variables) — all of them come straight out of
`terraform output` once applied:

| Variable | Source |
|---|---|
| `AZURE_CLIENT_ID` | `terraform output -raw github_actions_client_id` |
| `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` | `az account show` |
| `ACR_NAME`, `ACR_LOGIN_SERVER` | `terraform output -raw acr_login_server` (name = part before the first dot) |
| `AKS_RESOURCE_GROUP`, `AKS_CLUSTER_NAME` | `rg-platform-ztp`, `aks-ztp` |
| `KEY_VAULT_URI` | `terraform output -raw key_vault_uri` |
| `WORKLOAD_NAMESPACE`, `WORKLOAD_IDENTITY_CLIENT_ID` | `var.workload_namespace` (default `workload-demo`), `terraform output -raw workload_identity_client_id` |

And these **repo secrets** (generate once with `scripts/powershell/Generate-CosignKeys.ps1`):

| Secret | Source |
|---|---|
| `COSIGN_PRIVATE_KEY` | contents of the generated `cosign.key` |
| `COSIGN_PASSWORD` | the password you chose when generating the key pair |

No `AZURE_CLIENT_SECRET` anywhere — that's the entire point of `modules/github-oidc`.

## Running the incident response demo (Sprint 7)

Once the cluster is up and `kubectl` is configured:

```bash
kubectl apply -f demo/workload-identity-demo/   # gives the platform something legitimate to compare against
kubectl apply -f demo/privileged-pod-attempt.yaml
```

Then follow [docs/INCIDENT_RESPONSE_DEMO.md](docs/INCIDENT_RESPONSE_DEMO.md) to trace
the block through Kyverno → audit logs → Sentinel incident → MITRE ATT&CK mapping.

Two more demos, same pattern:

- [docs/NETWORK_POLICY_DEMO.md](docs/NETWORK_POLICY_DEMO.md) — Zero Trust
  east-west traffic: `frontend` reaches `backend`, `attacker-pod` doesn't,
  enforced by Kyverno's auto-generated default-deny NetworkPolicy.
- [docs/DEFENDER_ALERT_DEMO.md](docs/DEFENDER_ALERT_DEMO.md) — Defender for
  Containers alert flowing into the same Sentinel workspace as the Kyverno
  incidents above.

## Known trade-offs

Choices made to get a short-lived lab deploying cleanly, and what I would change for
production:

| Current code | Why | Production change |
|---|---|---|
| ACR public network access enabled | GitHub-hosted runners push images | Private endpoint + self-hosted runners |
| ACR quarantine disabled | It blocked Cosign signing | Add a release step after scanning and signing |
| Key Vault public access, network default `Allow` | Terraform runner and pods need to reach it; RBAC is the only boundary | Private endpoint, default `Deny` |
| Sentinel rules `enabled = false` | Query validation fails on a new, empty workspace | Enable once audit logs arrive |
| CI identity has AKS RBAC Cluster Admin | The deploy workflow creates a namespace | Pre-create it and scope the role to the namespace |
| Trivy `exit-code: 0` | Keeps the demo pipeline moving | Fail on fixable High/Critical findings |

The Sentinel screenshots above were taken on 15 June 2026, with the rules enabled. The
code was changed afterwards.

## Skills demonstrated

| Area | Hands-on experience in this project |
|---|---|
| Infrastructure as Code | Modular Terraform for AKS, ACR, Key Vault, networking and monitoring |
| Identity | Entra ID, Azure RBAC, GitHub OIDC federation, AKS Workload Identity |
| DevSecOps | GitHub Actions pipelines with Gitleaks, Checkov, Trivy, Syft and Cosign |
| Kubernetes security | Kyverno admission control, image signature verification, NetworkPolicies, CIS checks with kube-bench |
| Detection and response | Microsoft Sentinel, KQL analytics rules, Defender for Containers, MITRE ATT&CK mapping |

## Certification coverage

Exam topics that this project puts into practice:

| Certification | Topics covered here |
|---|---|
| **AZ-104** Azure Administrator | Virtual networks, NSGs, RBAC, monitoring |
| **AZ-500** Azure Security Engineer | Key Vault, ACR and AKS security, Defender for Containers, Sentinel |
| **AZ-400** DevOps Engineer | CI/CD with GitHub Actions, IaC, security scanning, dependency management |
| **SC-200** Security Operations Analyst | KQL, Sentinel analytics rules, incident investigation |
| **SC-300** Identity and Access Administrator | Workload identities, federated credentials, least-privilege role assignments |
| **CKS** Certified Kubernetes Security Specialist | Admission control, supply-chain security, network policies, CIS benchmarks, audit logs |
