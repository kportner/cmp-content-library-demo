# Bicep Deployment

Deploys infrastructure from an Azure Bicep template in a GitHub repository as an Azure deployment stack. CloudBolt fetches the template, compiles it with a Bicep CLI it downloads itself, shows a what-if preview, pauses for approval, then deploys. Its defaults point at the sample storage-account template.

## Contents
| Role | ID | Name |
|---|---|---|
| Build | OHK-gqvi9kv4 | Deploy Bicep Template |
| Teardown | OHK-t2gs5caq | Teardown Bicep Deployment |
| Day-2 action | RSA-fa7r7cg7 | Update Bicep Deployment |
| Day-2 action | RSA-5jeixn92 | Drift Check |
| Shared module | SHM-eybr4hgz | github |
| Shared module | SHM-bbswv27r | bicep_engine |
| Form | FRM-84n18crj | Bicep Deployment |
| Sample template | [sample-template/](sample-template/) | One storage account; the shipped order form is authored for it |

## Prerequisites
- An Azure resource handler with at least one Environment entitled to the ordering groups. The order form shows only the Environment; the handler is derived from it.
- The handler's service principal needs `Microsoft.Resources/deploymentStacks/*`, `Microsoft.Resources/deployments/*` (what-if) and rights to the resource types the template deploys. Contributor on the target resource group covers a resource-group-scoped template; a subscription-scoped template (one that creates resource groups) needs Contributor on the subscription.
- A GitHub repository holding the template.

## Setup

### 1. GitHub connection
Public repositories work without one: the engine logs a warning and fetches anonymously, under GitHub's limit of 60 requests an hour per IP. Private repositories, or a busy appliance, need a token (5,000 requests an hour).
1. In GitHub, create a fine-grained personal access token with read-only **Contents** access to the template repositories and an expiry.
2. In CloudBolt, open **Admin > Connection Info** and add a connection:

   | Field | Value |
   |---|---|
   | Name | `GitHub` (exactly; the engine finds it by name) |
   | Protocol | `https` |
   | IP/Hostname | `api.github.com` |
   | Port | `443` |
   | Password | the token |

3. Re-enter the token after every repo sync. CloudBolt redacts it on export; until you re-enter it, orders fall back to anonymous fetches.

To refuse anonymous fetches, set `ALLOW_ANONYMOUS_FALLBACK = False` in `shared_modules/SHM-eybr4hgz`.

### 2. Appliance
1. Confirm the CloudBolt service account can execute a downloaded binary from the engine's cache directory. If it cannot (a `noexec` mount or an SELinux block), every order fails at the compile step. As root on the appliance (the command runs as the owner of the proserv directory):

   ```bash
   su -s /bin/bash "$(stat -c %U /var/opt/cloudbolt/proserv)" -c '
   d=/var/opt/cloudbolt/proserv/bicep/0.44.1 && mkdir -p "$d" &&
   curl -fsSL -o "$d/bicep" https://github.com/Azure/bicep/releases/download/v0.44.1/bicep-linux-x64 &&
   chmod +x "$d/bicep" && "$d/bicep" --version'
   ```

2. Allow outbound HTTPS from the appliance to the Bicep release download (GitHub releases, or your mirror), `api.github.com`, `management.azure.com` and `login.microsoftonline.com`, plus `mcr.microsoft.com` or your private registry if templates use `br:` modules. Behind an SSL-inspecting proxy, upload the proxy's CA in **Admin > SSL Certificates**.
3. Allow disk for one extracted template per order paused at the approval gate.

### 3. Engine settings
The config block at the top of `shared_modules/SHM-bbswv27r/SHM-bbswv27r_script.py` sets:

| Setting | Default | Purpose |
|---|---|---|
| `BICEP_VERSION`, `BICEP_SHA256` | `0.44.1` and its checksum | Pinned Bicep CLI. Verify the checksum against Microsoft's release independently of any URL change. |
| `BICEP_DOWNLOAD_URL_TEMPLATE` | GitHub releases | Set an internal mirror for restricted networks. |
| `OUTPUT_ALLOWLIST` | `None` (all non-secure outputs) | Restrict which template outputs become parameters on the resource. |
| `RESOURCE_NAME_OUTPUT_CANDIDATES`, `RESOURCE_NAME_PARAM_CANDIDATES` | `resourceName`, … | The output, or failing that the parameter, that names the resource. |
| `DEFAULT_STACK_LOCATION`, `STACK_LOCATION_PARAM_CANDIDATES` | `eastus`, `rgLocation`, … | Location a subscription-scoped stack is created in. |
| `DENY_SETTINGS_MODE` | `none` | Stack deny settings (`denyDelete`, `denyWriteAndDelete`). |

Restart CloudBolt after changing a shared module; running processes keep the old one cached.

### 4. Point the blueprint at your template
The defaults are Repository `mbomb67/cloudbolt-as-code`, Ref `main`, Template Path `docs/examples/bicep/storage-account/main.bicep`, a public copy of [sample-template/](sample-template/). To use your own template:
1. Change Repository, Ref and Template Path in the build item's parameter defaults **and** in the matching hidden fields of form FRM-84n18crj. The form replaces the defaults on orders, so keep both identical.
2. Pin a tag or commit SHA. Anyone who can push to a branch ref controls the next deployment, which runs with the service principal's rights.
3. Edit the form's **Input Parameters** panel to match the template's parameters; it ships with `storageAccountName`, `sku` and `accessTier`.

## Sample template
[sample-template/main.bicep](sample-template/main.bicep) deploys one storage account into the selected resource group. Order it with an Environment, a Resource Group and a globally unique storage account name; the job pauses at the what-if preview. Update Bicep Deployment can then change `sku` or `accessTier`, and Drift Check reports no drift on an unchanged deployment.

## Operation
- **Approval.** Build and Update pause after the what-if preview. Click **Continue Job** on the job to deploy (CloudBolt admins only); cancel the job to reject. Nothing is submitted to Azure before approval. The approval window is the global `job_timeout` preference (default 8 hours); raising it affects every job. If the jobengine restarts while a job is paused, the job is canceled with nothing deployed; order or run the action again.
- **Output visibility.** The what-if summary is job output visible to the group. `@secure()` values are redacted; templates must not echo other secrets in outputs.
- **Scope.** Detected from the compiled template. A resource-group-scoped template needs the Resource Group field. A subscription-scoped template ignores it, and its stack owns the resource groups it created, so deleting the resource deletes them. Management-group and tenant scopes are rejected.
- **Teardown.** Deletes the stack and the resources it manages. A missing stack is a warning; a 409 from locked or externally managed resources fails with guidance, and CloudBolt never force-deletes.
- **Update and Drift Check.** Drift Check is read-only and never pauses. Update never edits pinned parameters; do not paste `@secure()` values into the plaintext Parameters (JSON) field.
- **Large repositories.** The engine fetches only the template's folder, plus any `bicepconfig.json` above it. Keep a template and every file it references in one folder; a `../` reference makes the engine download the whole repository.
- **Deny settings.** Before setting `DENY_SETTINGS_MODE`, note that the engine excludes its own service principal from the deny assignment. After rotating the principal to a new object ID, stacks created before the rotation still exclude the old one and can no longer be updated by the engine.
