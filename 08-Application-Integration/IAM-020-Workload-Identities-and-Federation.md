# IAM-020 — Workload Identities and Workload Identity Federation

**BarryTech Enterprise IAM Lab**  
**Date:** December 29–30, 2026  
**Outcome:** Validated secretless Microsoft Graph access using an Azure Automation managed identity. Configured GitHub Actions federation with Entra ID; the workflow was submitted but remained queued awaiting a runner.

## 1. Objective

Secure non-human identities by eliminating manually managed application credentials where possible. Implement two authentication patterns:

- Azure-hosted workload: Azure Automation with a system-assigned managed identity.
- External workload: GitHub Actions with an Entra federated identity credential.

Both patterns separate authentication from authorization and support least-privilege access.

## 2. Core IAM concepts

A **workload identity** represents an application, service, script or other software workload. In Entra ID, workload identities include applications, service principals and managed identities.

| Object | Purpose |
|---|---|
| Application object | Application definition, visible under App registrations |
| Service principal | Application or workload identity in a specific tenant, visible under Enterprise applications |
| Managed identity | Azure-managed service principal with automatically managed credentials |
| Federated identity credential | Trust configuration that allows an external workload token to authenticate as an Entra identity |

A managed identity has a service principal but does not have a separate application object. It still has a client ID and a service principal object ID.

Creating an Azure resource does not automatically create an App Registration. For our Automation Account, enabling the system-assigned identity creates a service principal. Without enabling or assigning an identity, the workload must use another configured authentication method.

### 2.1 Authentication methods

| Method | Credential management | Typical use |
|---|---|---|
| Client secret | Customer stores and rotates shared secret | Traditional confidential client |
| Certificate | Customer protects private key and renews certificate | Certificate-based application authentication |
| Managed identity | Azure manages credentials | Supported Azure resources |
| Workload identity federation | Trusts a short-lived external token | GitHub Actions, external Kubernetes and other supported workloads |

A certificate proves possession of a private key by signing a client assertion. Federation avoids a long-lived client secret by using an eligible external identity token as the client credential.

### 2.2 System-assigned vs. user-assigned managed identities

| Property | System-assigned | User-assigned |
|---|---|---|
| Lifecycle | Tied to one Azure resource | Independent Azure resource |
| Reusability | One resource | Multiple supported resources |
| Credential management | Azure | Azure |

Every Azure managed identity is represented by a service principal, but not every service principal is a managed identity.

### 2.3 Delegated vs. application permissions

Delegated access operates on behalf of a signed-in user, subject to both the user's and application's authorization. Application permissions allow a workload to operate as itself without a signed-in user. The latter is used in both labs.

Microsoft Graph application permissions are represented by app-role assignments, commonly reflected in the access token's `roles` claim. Delegated scopes are commonly represented by `scp`.

## 3. Lab A — Azure Automation managed identity

```mermaid
flowchart LR
    R[PowerShell runbook] --> M[System-assigned managed identity]
    M -->|Request access token| E[Microsoft Entra ID]
    E -->|Access token| R
    R -->|User.Read.All| G[Microsoft Graph API]
```

### 3.1 Enable the identity

Create or use an Azure Automation Account and enable its identity.

**Azure Portal > Automation Accounts > aa-barrytech-iam > Account Settings > Identity > System assigned**

| Setting | Configuration |
|---|---|
| Automation Account | aa-barrytech-iam |
| System-assigned identity | On |
| Principal ID | Automatically created by Azure |
| User-assigned identity | Not required for this lab |

In **Entra ID > Enterprise applications > All applications**, change the application type filter to **Managed Identities** and find `aa-barrytech-iam`.

The default Enterprise Applications filter did not display the managed identity. Changing the filter resolved this. Verify that the service principal object ID matches the principal ID in Azure.

### 3.2 Grant Microsoft Graph application permissions

Unlike traditional App Registrations, managed identities do not have an API permissions configuration page under App registrations. Graph permissions must be assigned directly to the service principal through Microsoft Graph, PowerShell or another supported API client.

The Azure RBAC portal can grant Azure resource access, but Azure RBAC is not the authorization mechanism for Microsoft Graph user operations.

Run the following from an administrative PowerShell session in the lab tenant. Use an active Privileged Role Administrator or Global Administrator and verify the tenant context before granting permissions.

```powershell
Connect-MgGraph -Scopes "Application.Read.All","AppRoleAssignment.ReadWrite.All"

# Use the principal ID shown in the Automation Account's Identity page.
$mi = Get-MgServicePrincipal -ServicePrincipalId "<managed-identity-principal-id>"

# Microsoft Graph's well-known application ID.
$graph = Get-MgServicePrincipal -Filter "appId eq '00000003-0000-0000-c000-000000000000'"

$role = $graph.AppRoles | Where-Object {
    $_.Value -eq "User.Read.All" -and
    $_.AllowedMemberTypes -contains "Application" -and
    $_.IsEnabled
}

$params = @{
    PrincipalId = $mi.Id
    ResourceId  = $graph.Id
    AppRoleId   = $role.Id
}

New-MgServicePrincipalAppRoleAssignment -ServicePrincipalId $mi.Id -BodyParameter $params

Disconnect-MgGraph
```

| Parameter | Meaning |
|---|---|
| PrincipalId | Managed identity receiving access |
| ResourceId | Microsoft Graph service principal object ID in this tenant |
| AppRoleId | ID of the API application's role being assigned |

The administrative PowerShell session needs permission to create app-role assignments. Do not grant that powerful administrative permission to the managed identity itself.

Verify under **Enterprise applications > aa-barrytech-iam > Permissions**. The lab confirmed Microsoft Graph `User.Read.All`, type **Application**, granted by admin consent.

### 3.3 Configure Azure Automation

An Automation Account hosts runbooks, identities, dependencies, schedules and execution history.

| Component | Responsibility |
|---|---|
| Runbook | PowerShell automation logic |
| Runtime environment | Language version and required modules |
| Job | An individual runbook execution, including output and status |
| Managed identity | Workload authentication |
| Schedule | When the automation runs |
| Hybrid Runbook Worker | Executes scripts on a configured machine, including private-network operations |

Switch to the Runtime Environment experience from the Automation Account **Overview** page if Runtime Environments is missing in the left menu.

Go to **Process Automation > Runtime Environments > Create**. Configure PowerShell 7.4 and add matching versions of the following packages from the gallery:

- Microsoft.Graph.Authentication
- Microsoft.Graph.Users

In this lab, the final runtime environment was named `PS74-Graph`. The earlier runbook name alone did not set its PowerShell version; the runtime configuration controls it.

Create a PowerShell runbook named `Test-ManagedIdentity-Graph` and associate it with the runtime environment.

```powershell
$ErrorActionPreference = "Stop"

Connect-MgGraph -Identity -NoWelcome

Get-MgContext | Select-Object ClientId, TenantId, AuthType

Get-MgUser -Top 5 |
    Select-Object DisplayName, UserPrincipalName |
    Format-Table -AutoSize |
    Out-String

Disconnect-MgGraph | Out-Null
```

In the editor, save and select **Test pane > Run on Azure > Start**.

### 3.4 Validation

The job completed successfully. Its Graph context showed `ManagedIdentity` for AuthType and TokenCredentialType, `aa-barrytech-iam` as the app name, `User.Read.All` in the context's Scopes field, and PowerShell 7.4.22. No manually supplied client secret, certificate or human account was needed.

A second execution with simplified formatted output successfully returned users, as confirmed during the lab. The Scopes field in the SDK context does not turn an application permission into a delegated scope.

**Result:** Authentication and authorization were both verified for the managed identity.

## 4. Lab B — GitHub Actions workload identity federation

```mermaid
flowchart LR
    W[GitHub Actions workflow] --> O[GitHub OIDC provider]
    O -->|Signed short-lived JWT| W
    W -->|Client assertion| E[Microsoft Entra ID]
    E -->|Azure access token| W
    W -->|Azure RBAC Reader| A[Azure Resource Manager]
```

### 4.1 Establish federated trust

Create a single-tenant App Registration named `BarryTech-GitHub-Federation`. Leave the redirect URI blank and do not create a client secret or certificate.

Create a separate GitHub repository named `barrytech-workload-identity-lab`. Initialize the README to create the main branch. The test repository was initially private and then made public to simplify retrieval of its identifiers.

GitHub documents the endpoints used to retrieve the immutable numeric account and repository IDs:

```powershell
(Invoke-RestMethod -Uri "https://api.github.com/users/<github-owner>").id
(Invoke-RestMethod -Uri "https://api.github.com/repos/<github-owner>/barrytech-workload-identity-lab").id
```

For a private repository, an authenticated GitHub CLI session can retrieve the repository ID instead:

```powershell
gh api repos/<github-owner>/barrytech-workload-identity-lab --jq '.id'
```

In **App registrations > BarryTech-GitHub-Federation > Certificates & secrets > Federated credentials > Add credential**, configure:

| Field | Value |
|---|---|
| Scenario | GitHub Actions deploying Azure resources |
| Issuer | https://token.actions.githubusercontent.com |
| Organization | GitHub repository owner (personal username in this lab) |
| Organization ID | Immutable numeric owner ID |
| Repository | barrytech-workload-identity-lab |
| Repository ID | Immutable numeric repository ID |
| Entity type | Branch |
| Branch | main |
| Name | GitHub-Main-Branch |
| Audience | api://AzureADTokenExchange |

The new GitHub subject format for repositories created after July 15, 2026 incorporates the owner and repository IDs:

```text
repo:OWNER@OWNER-ID/REPO@REPO-ID:ref:refs/heads/main
```

Older repositories may use a name-only subject unless migrated to the immutable format. Always match the actual token's claims.

| Claim | Meaning |
|---|---|
| iss | Identity provider issuing the token |
| sub | Exact external workload identity trusted by Entra |
| aud | Intended audience of the external token |

Entra validates the signature, token lifetime and matching trust claims before issuing an access token for the requested resource. Immutable IDs protect against trust being inherited through reused owner or repository names.

### 4.2 Configure authorization

The intended Azure authorization for this test is the built-in Reader role on the dedicated IAM lab resource group.

**Azure Portal > Resource groups > RG-BarryTech-IAM > Access control (IAM) > Add role assignment**

Select Reader, choose **User, group, or service principal**, and select `BarryTech-GitHub-Federation`. Verify the actual assignment before running the test.

Azure RBAC limits what the federated service principal can do. It is separate from Entra's federated credential, which establishes how the workload authenticates.

### 4.3 Store repository configuration

Go to **GitHub repository > Settings > Secrets and variables > Actions > New repository secret**.

| Name | Value source |
|---|---|
| AZURE_CLIENT_ID | App Registration overview: Application (client) ID |
| AZURE_TENANT_ID | App Registration overview: Directory (tenant) ID |
| AZURE_SUBSCRIPTION_ID | Azure subscription overview: Subscription ID |

These are identifiers rather than authentication credentials. Repository secrets keep the values out of the workflow source and help mask them in logs. No AZURE_CLIENT_SECRET is required. All three entries were created.

### 4.4 Create and run the workflow

Create `.github/workflows/azure-oidc-test.yml` on the main branch:

```yaml
name: Test Azure Workload Identity Federation

on:
  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  test-federation:
    runs-on: ubuntu-latest
    steps:
      - name: Authenticate to Azure
        uses: azure/login@v2
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

      - name: Verify Azure access
        run: |
          az resource list --resource-group RG-BarryTech-IAM --query 'length(@)' --output tsv
```

Replace the resource group name if necessary. The original lab used a resource name/type listing; this documented version uses a count instead to avoid exposing detailed Azure resource inventory in public workflow logs.

- **workflow_dispatch:** Manual trigger.
- **runs-on:** Runner image that executes the workflow.
- **id-token: write:** Allows requesting the GitHub OIDC token; it does not grant Azure write permissions.
- **azure/login:** Exchanges the GitHub OIDC token for Entra-issued access tokens.
- **az resource list:** Tests the Azure RBAC authorization using Azure Resource Manager.

Navigate to **Actions > Test Azure Workload Identity Federation > Run workflow**, select main, and start the workflow.

### 4.5 Validation and troubleshooting

The workflow was accepted and manually triggered, but it remained queued for at least 38 minutes. Its job reported:

```text
Waiting for a runner to pick up this job...
```

GitHub reported Actions runner-related service degradation on December 30, 2026. This may explain the delay, but the exact cause of this individual job was not established.

The workflow had not reached the Azure login step. Do not treat a queued job as an authentication or Azure RBAC error. Retry once or wait for a runner; then verify that both Azure login and resource listing succeed.

**Result:** Federation configuration and workflow submission completed. Successful token exchange and Azure Reader authorization have not yet been validated.

## 5. Security and operational takeaways

- Use managed identities for supported Azure-hosted workloads and federation for supported external workloads.
- Grant Graph API permissions separately from Azure RBAC roles.
- Protect runbook editing and execution because runbooks sharing an Automation Account identity can exercise its permissions.
- Restrict the federated subject to the intended repository and branch; protect workflow changes and use least-privilege Azure roles.
- For production workflows, pin third-party actions to reviewed commit SHAs rather than mutable tags.
- Review Enterprise application grants, managed identity and service principal sign-in logs, and runbook or workflow job history.
- Never store real access tokens, private keys or client secrets in a public repository. Remove unused permissions and federated credentials when the lab is retired.

## References

- [Microsoft — Workload identities overview](https://learn.microsoft.com/en-us/entra/workload-id/workload-identities-overview)
- [Microsoft — Managed identities FAQ](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/managed-identities-faq)
- [Microsoft — Grant API permissions to managed identities](https://learn.microsoft.com/en-us/powershell/entra-powershell/grant-api-permissions-managed-identity)
- [Microsoft — Create and manage Automation runtime environments](https://learn.microsoft.com/en-us/azure/automation/manage-runtime-environment)
- [Microsoft — Configure a federated identity credential](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-create-trust)
- [Microsoft — Authenticate to Azure from GitHub Actions through OIDC](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect)
- [GitHub — OpenID Connect reference](https://docs.github.com/en/actions/reference/security/oidc)
- [GitHub — REST API users](https://docs.github.com/en/rest/users/users)
- [GitHub — REST API repositories](https://docs.github.com/en/rest/repos/repos)
