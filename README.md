# CICDPipelineSample

A simple **Local Clock** served by NGINX and deployed to Azure Container Apps
with GitHub Actions. It displays the browser's local time in 24-hour
`HH:MM:SS` format and updates every second. JavaScript is required.

The page calls `formatTime(date)` in [source/clock.js](source/clock.js) to format
the current time with zero-padded hours, minutes, and seconds.

## Run tests

With Node.js 24 installed, run `npm test` from the repository root.
No dependency installation is needed. The tests cover zero-padding, midnight,
noon, the end of the day, and midnight rollover.

To validate the staged infrastructure and deployment helper, with Azure CLI
and Bicep installed, run:

```powershell
powershell -NoProfile -File .\tests\Deploy.Tests.ps1
```

These tests compile Bicep and mock Azure operations; they do not deploy resources.

## Run locally

From the repository root, with Docker running:

```sh
docker build --tag hello-world .
docker run --rm --publish 127.0.0.1:8080:80 hello-world
```

Open [http://localhost:8080](http://localhost:8080). Stop the container with
Ctrl+C.

## Set up Azure deployment

Complete steps 1-7 in order for a **new deployment**. You will create the Azure
infrastructure, **stop to manually upload an image to ACR**, then deploy the
Container App and configure GitHub for subsequent releases. Step 3 contains
these three separate phases. These instructions target Azure Public Cloud.

### 1. Check tools and permissions

- Install the [Azure CLI for Windows](https://learn.microsoft.com/cli/azure/install-azure-cli-windows),
  then open a new PowerShell terminal in VS Code.
- Open this repository's root folder in that terminal. For this checkout:

  ```powershell
  Set-Location D:\CICDPipelineSample
  az version
  ```

  `az version` should print version information. If `az` is not recognized,
  finish the installation and reopen the terminal.
- Have an Azure subscription and permission to create a dedicated resource
  group and register resource providers. Your signed-in account also needs
  **Contributor** plus **Role Based Access Control Administrator** on the
  resource group, or **Owner**, to deploy resources and assign roles.
  In the [Azure portal](https://portal.azure.com), open **Subscriptions**,
  select your subscription, and use **Access control (IAM) → View my access**
  to check your access. For an existing group, check its IAM page too.
  If access is missing, ask a subscription administrator to create the group,
  register the providers, and grant the required roles on that group.
- You need permission to register Microsoft Entra applications. If your
  organization's policy blocks app registration, ask your Entra administrator
  to complete steps 4-5 and provide the client ID and service principal object ID.
- You need GitHub repository access that allows managing Actions secrets and variables
  and running workflows. For a fork, enable Actions on its **Actions** tab.

Install [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/)
and Node.js 24 for the manual initial image build in step 3. Start Docker
Desktop and use Linux containers. GitHub-hosted runners handle subsequent
builds and tests.

### 2. Sign in and select your subscription

Keep the **same PowerShell terminal** open for the remaining steps; later
commands reuse variables from earlier steps. Run each command separately,
check for errors, and stop if a command fails.

```powershell
az login
az account list --query "[].{Name:name,SubscriptionId:id,TenantId:tenantId}" --output table
```

Complete the browser sign-in. Copy the subscription ID from the row you want,
then replace the placeholder below. If you use a fork, change `$repository`
to its exact `OWNER/REPOSITORY` value. Choose a dedicated resource group because
cleanup deletes everything in it.

```powershell
$subscriptionId = "<subscription-id>"
$resourceGroup = "rg-hello-world"
$deploymentName = "hello-world-infra"
$location = "eastus"
$repository = "SteveCInVA/CICDPipelineSample"

az account set --subscription $subscriptionId
az account show --query "{Name:name,SubscriptionId:id,TenantId:tenantId}" --output table
```

**Check:** the final command must show the intended subscription and tenant.
All subsequent Azure CLI commands in this walkthrough use that subscription.

### 3. Provision infrastructure, upload the image, then deploy the app

#### Phase A: infrastructure only

[infra/Deploy.ps1](infra/Deploy.ps1) registers providers, creates the resource
group if needed, and deploys [infra/main.bicep](infra/main.bicep).
It requires PowerShell 5.1+ and uses
[infra/template.parameters.json](infra/template.parameters.json).
Preview and then run the infrastructure stage:

```powershell
.\infra\Deploy.ps1 -SubscriptionId $subscriptionId -ResourceGroupName $resourceGroup -DeploymentName $deploymentName -Location $location -Stage Infrastructure -WhatIf
.\infra\Deploy.ps1 -SubscriptionId $subscriptionId -ResourceGroupName $resourceGroup -DeploymentName $deploymentName -Location $location -Stage Infrastructure
```

Provider registration and deployment can take several minutes. If Azure CLI
asks to install Bicep, allow it; if it reports Bicep is missing, run
`az bicep install` and retry the deployment.

**Check:** confirm that deployment succeeded, then capture the generated names:

```powershell
az deployment group show --name $deploymentName --resource-group $resourceGroup --query properties.provisioningState --output tsv
$outputsJson = az deployment group show --name $deploymentName --resource-group $resourceGroup --query properties.outputs --output json
if ($LASTEXITCODE -ne 0) { throw "Could not read deployment outputs." }
$outputs = $outputsJson | ConvertFrom-Json
$githubVariables = $outputs.githubVariables.value
$containerApp = $githubVariables.AZURE_CONTAINER_APP
$registryName = $githubVariables.ACR_NAME
$loginServer = $githubVariables.ACR_LOGIN_SERVER
$outputs.applicationDeployed.value
$outputs.containerAppEnvironmentName.value
```

The state must be `Succeeded` and `applicationDeployed` must be `false`.
**Stop here.** There is no Container App or application URL yet on a new
deployment; `applicationUrl` is empty. `AZURE_CONTAINER_APP` is the reserved
name for the later stage, not evidence that the app exists.

This stage creates:

- A Basic Azure Container Registry (ACR) in **RBAC Registry Permissions**
  mode, with admin credentials off and ARM audience tokens enabled.
- A Consumption Container Apps environment and a Log Analytics workspace
  with 30-day retention.
- A user-assigned managed identity named `<container-app-name>-pull` with
  `AcrPull` on ACR. This identity exists **before** the app, so its private
  image can be pulled on the app's first deployment.

ACR and log ingestion incur charges even when the app scales to zero. The
registry is publicly reachable for GitHub-hosted runners but requires
authentication.

#### Phase B: manually upload the initial image

The account uploading the image needs **AcrPush** on the registry. Resource
management roles such as Contributor do not by themselves grant image push
access. For the interactive Azure account used in step 2, an account with role
assignment permissions can grant that access:

```powershell
$registryId = az acr show --name $registryName --resource-group $resourceGroup --query id --output tsv
if ($LASTEXITCODE -ne 0) { throw "Could not find the registry." }
$uploaderId = az ad signed-in-user show --query id --output tsv
if ($LASTEXITCODE -ne 0) { throw "Could not find the signed-in user. Ask an administrator to grant AcrPush to your uploading identity." }
az role assignment create --assignee-object-id $uploaderId --assignee-principal-type User --role AcrPush --scope $registryId
```

Skip the grant if the uploader already has AcrPush at this scope or an inherited
scope. Allow several minutes for both the uploader's AcrPush and the managed
identity's AcrPull to propagate. Do not enable ACR admin credentials.

From the repository root, test and build this application's Linux image, then
manually push it:

```powershell
$image = "$loginServer/hello-world:initial"
npm test
docker build --platform linux/amd64 --tag $image .
az acr login --name $registryName
docker push $image
az acr repository show --name $registryName --image "hello-world:initial" --output json
```

Run each command separately and stop on any failure. **Check:** the last
command must return the uploaded image's metadata. If you upload using a
different process, set `$image` to that exact ACR image, including its tag
or `@sha256:<digest>`. Do not continue with an image that has not been uploaded.

#### Phase C: deploy the Container App

Use the **same resource group, deployment base name, location, and parameter
file** as Phase A. The application stage requires an explicit image (via
`-ContainerImage` or the parameter file) and checks that it exists in the
provisioned registry before submitting the deployment:

```powershell
.\infra\Deploy.ps1 -SubscriptionId $subscriptionId -ResourceGroupName $resourceGroup -DeploymentName $deploymentName -Location $location -Stage Application -ContainerImage $image -WhatIf
.\infra\Deploy.ps1 -SubscriptionId $subscriptionId -ResourceGroupName $resourceGroup -DeploymentName $deploymentName -Location $location -Stage Application -ContainerImage $image
```

The helper records this deployment as `<deployment-base-name>-app`, keeping
the infrastructure deployment's outputs available even if app creation fails.
It uses incremental mode: running Infrastructure again does not delete an
existing app. **Never use complete deployment mode** with the staged template.

**Check:** retrieve the application-stage outputs and open its URL:

```powershell
$applicationDeploymentName = "$deploymentName-app"
az deployment group show --name $applicationDeploymentName --resource-group $resourceGroup --query properties.provisioningState --output tsv
az deployment group show --name $applicationDeploymentName --resource-group $resourceGroup --query properties.outputs.applicationUrl.value --output tsv
```

The state must be `Succeeded`. The HTTPS URL should serve the **Local Clock**
immediately, with no public starter image. The app uses the pre-created
user-assigned identity for registry pulls and retains a system-assigned
identity for compatibility. Public ingress uses port **80**, single revision
mode, and zero to two replicas. If image pull is denied, confirm the image
exists and allow AcrPull propagation before retrying Phase C.

### 4. Create an identity for GitHub Actions

This is separate from the Container App's managed identities.
The user-assigned identity pulls images; GitHub needs to push images and update the app.
The Bicep template does not create this Entra registration.

Run these commands **once** to create an app registration and its service
principal, without a password or client secret:

```powershell
$clientId = az ad app create --display-name "hello-world-github-actions" --query appId --output tsv
if ($LASTEXITCODE -ne 0) { throw "Could not create the app registration." }
$principalId = az ad sp create --id $clientId --query id --output tsv
if ($LASTEXITCODE -ne 0) { throw "Could not create the service principal." }

"AZURE_CLIENT_ID = $clientId"
"Service principal object ID = $principalId"
```

Save both printed IDs. They are identifiers, not secrets:

| ID | Where it is used |
| --- | --- |
| Application (client) ID (`$clientId`) | GitHub variable `AZURE_CLIENT_ID`; use this same app registration for the client secret |
| Service principal object ID (`$principalId`) | Azure role assignments; **not** the app registration's object ID |

If you already created the registration, do not create a duplicate. Find it in
**Azure portal → Microsoft Entra ID → App registrations → All applications**,
open it, and copy **Application (client) ID** from **Overview**. Recover the
variables in your terminal with:

```powershell
$clientId = "<existing-application-client-id>"
$principalId = az ad sp show --id $clientId --query id --output tsv
if ($LASTEXITCODE -ne 0) { throw "Could not find the existing service principal." }
```

If that registration has no service principal yet, create it using the
`az ad sp create` command above.

### 5. Create a client secret for the deployment identity

Use the **same app registration and service principal** from step 4. If you
previously used a federated credential, keep the existing `AZURE_CLIENT_ID`,
tenant, subscription, and role assignments; do not create another identity.

1. Open **Azure portal → Microsoft Entra ID → App registrations → All applications**.
2. Select the app whose **Application (client) ID** matches `$clientId`.
3. Open **Certificates & secrets → Client secrets → New client secret**.
4. Enter a description such as `github-actions`, choose an expiration allowed
   by your organization's policy, and click **Add**.
5. Copy the secret's **Value**, not its **Secret ID**, directly into the GitHub
   repository secret described in step 6. The value is only shown once.
   Never commit it, put it in a repository variable, or paste it into logs or chat.

The workflow uses this secret through `azure/login`'s `creds` input and does not
request an OIDC token. The deploy job still runs only on `main`, but unlike a
federated credential, the client secret itself is not restricted to that branch.
Restrict workflow changes and repository secret access accordingly. Rotate the
secret before it expires: add a new secret on the same app, update the GitHub
secret, verify a deployment, then delete the old client secret.

After a successful client-secret deployment, you may remove the old federated
credential if no other workflow uses it. It is not used by this workflow.

Next, redeploy the template with the service principal object ID. It grants
**AcrPush** and **Reader** on the registry and **Contributor** on the Container
App, using repeatable role assignment names. These scopes do not grant it
Contributor across the whole subscription or resource group. Read and pass the
current image so this command also preserves an already-deployed application.

```powershell
$currentImage = az containerapp show --name $containerApp --resource-group $resourceGroup --query "properties.template.containers[0].image" --output tsv
if ($LASTEXITCODE -ne 0 -or [string]::IsNullOrWhiteSpace($currentImage)) { throw "Could not read the current application image." }
az deployment group create --name $applicationDeploymentName --resource-group $resourceGroup --template-file .\infra\main.bicep --mode Incremental --parameters deployContainerApp=true "containerImage=$currentImage" "githubActionsPrincipalId=$principalId" "location=$location"

$registryId = az acr show --name $registryName --resource-group $resourceGroup --query id --output tsv
if ($LASTEXITCODE -ne 0) { throw "Could not find the registry." }
$containerAppId = az containerapp show --name $containerApp --resource-group $resourceGroup --query id --output tsv
if ($LASTEXITCODE -ne 0) { throw "Could not find the Container App." }

az role assignment list --scope $registryId --query "[?principalId=='$principalId'].{Role:roleDefinitionName,Scope:scope}" --output table
az role assignment list --scope $containerAppId --query "[?principalId=='$principalId'].{Role:roleDefinitionName,Scope:scope}" --output table
```

**Check:** the registry list must show `AcrPush` and `Reader`; the app list must
show `Contributor`. Allow several minutes for new assignments to propagate
before starting the workflow. If `az containerapp` is unavailable, run
`az extension add --name containerapp --upgrade`, then retry the command.

### 6. Add the GitHub repository variables and client secret

Print the values to copy:

```powershell
"AZURE_CLIENT_ID = $clientId"
$githubVariables | Format-List
```

In the **GitHub repository that will run the workflow**:

1. Open **Settings → Secrets and variables → Actions**.
2. Select the **Variables** tab, not **Secrets**.
3. Click **New repository variable**.
4. Enter a name from the table below and paste its corresponding value,
   without quotes or extra whitespace.
5. Click **Add variable** and repeat for all seven names.

| Variable | Value to copy |
| --- | --- |
| `AZURE_CLIENT_ID` | `$clientId`, the Entra application (client) ID |
| `AZURE_TENANT_ID` | `AZURE_TENANT_ID` from the printed deployment outputs |
| `AZURE_SUBSCRIPTION_ID` | `AZURE_SUBSCRIPTION_ID` from the printed deployment outputs |
| `AZURE_RESOURCE_GROUP` | `AZURE_RESOURCE_GROUP` from the printed deployment outputs |
| `AZURE_CONTAINER_APP` | `AZURE_CONTAINER_APP` from the printed deployment outputs |
| `ACR_NAME` | `ACR_NAME` from the printed deployment outputs |
| `ACR_LOGIN_SERVER` | `ACR_LOGIN_SERVER` from the printed deployment outputs, without `https://` |

**Check:** all seven names appear under **Repository variables**. The workflow
reads `vars`, so adding these only as secrets or environment variables will
not configure it.

Then select the **Secrets** tab and click **New repository secret**. Set the
name to `AZURE_CLIENT_SECRET` and paste the client secret **Value** from step 5.
Click **Add secret**. Keep the existing seven variables unchanged when migrating
from federated authentication. **Check:** `AZURE_CLIENT_SECRET` appears under
**Repository secrets**, not Variables. An empty secret fails the deploy job's
verification step; an invalid or expired secret fails Azure Login.

### 7. Run and verify the first CI/CD release

The [Production CI/CD Pipeline](.github/workflows/pipeline.yml) runs on pushes to
`main` and manual `workflow_dispatch` runs.
Once this workflow is on the default branch, GitHub shows a **Run workflow**
button. Manual runs deploy only when you select `main`.

1. Push a change to `main`, or merge an approved pull request into `main`,
   using your normal repository process. Alternatively, open **GitHub →
   Actions → Production CI/CD Pipeline → Run workflow**, select `main`, and click
   **Run workflow** to deploy the current committed code without a new change.
2. Open **GitHub → Actions → Production CI/CD Pipeline** and select the run for that
   push or manual run on `main`.
3. Wait for **build**, then **Deploy to Azure Container
   Apps**, to succeed. CI saves the smoke-tested image as an artifact; the
   deploy job loads that exact image, pushes it to ACR, and updates the app.
4. Open the HTTPS URL printed in step 3 Phase C, or find it in **Azure portal →
   Resource groups → your resource group → your Container App → Overview →
   Application URL**.
5. Confirm the page says **Local Clock**, shows your browser's local time,
   and updates every second. A first request can take longer after scaling
   to zero; refresh if needed.

If a previous push-to-`main` run failed only because setup was incomplete,
open that run and choose **Re-run failed jobs** after completing setup.
For a new deployment without an application change, use **Run workflow** with
`main` selected. This builds and tests the committed code again; it does not
reuse an earlier deployment image or include uncommitted local changes.
Re-running an older run uses its original workflow revision, so it does not
pick up workflow fixes made later. Start a new run on `main` instead. Update
older feature branches with the current workflow before manually running them;
the current workflow builds on those branches but deploys only from `main`.

### Troubleshooting setup

| Symptom | What to check or do |
| --- | --- |
| Resource deployment or role assignment reports `AuthorizationFailed` | Check the signed-in subscription in step 2 and your Azure IAM roles in step 1. Role assignment permission is separate from Contributor. |
| `az ad app create` reports insufficient privileges | Ask your Entra administrator to create the registration and service principal or grant permission to register apps. |
| Azure Login reports an invalid or expired client secret | Update repository secret `AZURE_CLIENT_SECRET` with a current secret **Value**, not Secret ID, from the app matching `AZURE_CLIENT_ID`. Keep the same identity and role assignments. |
| Verify client secret reports `AZURE_CLIENT_SECRET` is not set | Add that exact name under GitHub **Repository secrets**, not Variables. |
| Azure Login reports a missing client, tenant, or subscription ID | Confirm the exact variable names under GitHub **Repository variables**, not Secrets. |
| Azure Login reports `AADSTS700213` for a feature branch | The run used an older OIDC-based workflow without a matching federated identity. Start a new run on `main` or update the feature branch with the current workflow; re-running the old job retains the old workflow. |
| ACR push or Container App update is denied | Check the three workflow role assignments in step 5, wait for propagation, then re-run the failed jobs. Do not enable the ACR admin account as a workaround. |
| Deploy job is skipped | Use a push to `main` or a manual run with `main` selected; manual runs on other branches intentionally build/test only. |
| Application stage rejects a missing image or registry mismatch | Complete step 3 Phase B and supply the exact tagged image from the registry created in Phase A. The helper does not build or push images. |
| App deployment reports an image pull error | Confirm the image exists and the `<container-app-name>-pull` identity has AcrPull; allow role propagation and retry Phase C. |
| Infrastructure stage has no application URL | Expected on a new deployment: complete the manual upload and Application stage. Do not start CI/CD until the app exists. |

### Optional: parameter file or deployment helper

The walkthrough above uses the template's generated resource names. Parameters
are `location`, `containerAppName`, `registryName`, `deployContainerApp`,
`containerImage`, and `githubActionsPrincipalId`. Default app and registry names are generated
deterministically from the resource group ID.

The helper accepts `-TemplateFile` and `-ParametersFile`; paths default to files
beside the script. `-Stage Infrastructure` is the default and overrides any
`deployContainerApp` value in the file to `false`. `-Stage Application`
overrides it to `true`. `-ContainerImage` overrides the file's `containerImage`.
The parameter file defaults to `eastus` and infrastructure only; add
`containerImage` with the uploaded image when resuming without that CLI argument.
Its empty `githubActionsPrincipalId` skips workflow roles. Set it to the
service principal object ID from step 4 to manage those roles in Bicep.

To use Azure CLI directly instead of the helper, register all four providers
and create the group, then deploy infrastructure only:

```powershell
az provider register --namespace Microsoft.App --wait
az provider register --namespace Microsoft.ContainerRegistry --wait
az provider register --namespace Microsoft.OperationalInsights --wait
az provider register --namespace Microsoft.ManagedIdentity --wait
az group create --name $resourceGroup --location $location
az deployment group create --name $deploymentName --resource-group $resourceGroup --template-file .\infra\main.bicep --mode Incremental --parameters "@infra\template.parameters.json" deployContainerApp=false "location=$location"
```

Capture the Phase A outputs, manually upload and verify the image as in
Phase B, then deploy the app:

```powershell
az deployment group create --name "$deploymentName-app" --resource-group $resourceGroup --template-file .\infra\main.bicep --mode Incremental --parameters "@infra\template.parameters.json" deployContainerApp=true "containerImage=$image" "location=$location"
```

Direct CLI deployments do not perform the helper's image-existence preflight;
you must verify the image manually. `containerImage` defaults to the generated
registry's `hello-world:initial` tag, but Bicep does **not** create that image.
Always pass the exact uploaded image explicitly for application deployments.

`-WhatIf` makes no Azure changes: the helper previews the deployment if
prerequisites exist, or reports prerequisite operations without creating them.
Application previews also check that the image exists. Normal execution
prints deployment outputs and stops on CLI errors. The script always uses the
specified subscription without changing your Azure CLI default.

**When redeploying the app after CI/CD has published an update**, preserve the
current image instead of restoring the initial tag:

```powershell
$currentImage = az containerapp show --name $containerApp --resource-group $resourceGroup --query "properties.template.containers[0].image" --output tsv
if ($LASTEXITCODE -ne 0 -or [string]::IsNullOrWhiteSpace($currentImage)) { throw "Could not read the current application image." }
az deployment group create --name "$deploymentName-app" --resource-group $resourceGroup --template-file .\infra\main.bicep --mode Incremental --parameters deployContainerApp=true "containerImage=$currentImage" "githubActionsPrincipalId=$principalId" "location=$location"
```

For parameter-file or helper-script deployments, set that file's
`containerImage.value` to the retrieved image and
`githubActionsPrincipalId.value` to the service principal object ID before
running the Application stage. Reuse any custom app and registry names from
Phase A for every later deployment. Existing deployments using a system-assigned
pull identity can adopt the new process without deletion: run Infrastructure
to create the user-assigned identity, then Application with the current image
to switch registry authentication.

## Clean up Azure deployment

When the deployment is no longer needed, use [infra/Cleanup.ps1](infra/Cleanup.ps1).
Requires PowerShell 5.1+ and Azure CLI; run `az login` first.

```powershell
.\infra\Cleanup.ps1 -SubscriptionId "<subscription-id>" -WhatIf
.\infra\Cleanup.ps1 -SubscriptionId "<subscription-id>"
```

The script defaults to `rg-hello-world`; pass `-ResourceGroupName` to target a
different group. It prompts for confirmation before deleting the **entire
resource group and everything in it**, including any unrelated resources added
to the group, stored container images, and logs. Only use it with a dedicated
resource group. `-WhatIf` previews the deletion without making changes.

The script uses the specified subscription without changing your Azure CLI
default, waits for deletion to finish, and stops on CLI errors. An already
absent group is reported without error. It does not remove the separately
created Entra app registration, client secrets, any old federated credential,
or GitHub Actions secrets and variables. Disable deployment workflows before cleanup to avoid failed or
concurrent deployments.

## Release a change

Pull requests targeting `main` run the clock function tests, build the container,
and check that `/` returns the Local Clock heading and `/clock.js` is served.
A push to `main` or a manual **Run workflow** run on `main` runs the same checks, pushes the tested
image to ACR, and updates the Container App to a new revision. After the deploy
job succeeds, open the app's **Application URL** in the Azure portal to confirm
that it serves the updated page.
