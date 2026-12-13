# Toy launch website (Bicep)

Infrastructure as code for a product launch website: a web app on Azure App Service, plus a storage account for product manuals and specifications. Based on the Microsoft Learn module [Build your first Bicep file](https://learn.microsoft.com/en-us/training/modules/build-first-bicep-file/).

## What it deploys

| Resource | Type | Non-production | Production |
| --- | --- | --- | --- |
| Storage account | `Microsoft.Storage/storageAccounts` | Standard_LRS | Standard_GRS |
| App Service plan | `Microsoft.Web/serverfarms` | F1 (Free) | P2v3 (Premium) |
| Web app | `Microsoft.Web/sites` | HTTPS only | HTTPS only |

## File structure

```
toy-launch-bicep/
  main.bicep               Storage account, calls the App Service module, returns the app's address
  modules/
    appService.bicep       App Service plan and web app
```

## Bicep features used

- **Parameters** with defaults, so the same file deploys to any resource group without edits.
- **`resourceGroup().location`**, so resources follow the resource group's region by default.
- **`uniqueString(resourceGroup().id)`** for globally unique names that stay the same on every redeploy.
- **`@allowed` decorator** to limit `environmentType` to `nonprod` or `prod`.
- **Conditional expressions** to pick cheaper SKUs for non-production and resilient ones for production.
- **Implicit dependencies**: the web app references the plan's ID, so Bicep deploys the plan first.
- **Modules** to split the App Service resources into their own reusable file.
- **Outputs** passed from the module up to the main file, returning the web app's host name.

## Deploy it

Requires Azure PowerShell (`Az` module) and the Bicep CLI.

```powershell
Connect-AzAccount
New-AzResourceGroup -Name ToyLaunch -Location westus3
New-AzResourceGroupDeployment -ResourceGroupName ToyLaunch -Name main -TemplateFile main.bicep -environmentType nonprod
```

The web app's address is shown under **Outputs** when the deployment finishes.

Use `nonprod` for testing: the `prod` option deploys a paid Premium plan.

## Clean up

```powershell
Remove-AzResourceGroup -Name ToyLaunch
```

## What I learned

- **Regional quotas:** the first deployment failed because my subscription had a quota of 0 Free (F1) App Service plans in East US. Moving to West US 3 fixed it, and taught me to check quotas when a valid template fails.
- **Quotes change meaning:** `location: 'location'` passes the literal text "location", while `location: location` passes the parameter's value. Removing the quotes fixed a failed validation.
- **Renaming creates a new resource:** changing a resource's name in the file deployed a second copy beside the old one, because incremental deployments never delete resources. Old resources have to be removed separately.
- **Existing resources can't change region by redeploying:** moving a storage account to another region meant deleting and recreating it.
