Web Template Studio supports adding Azure Cosmos DB and App Service to the generated web app.

When an Azure service is added to the project, the client side will save the selection for each service in a payload. 

Here's an example of the payload from the client to extension when App Service is selected.
![](https://user-images.githubusercontent.com/20333350/63545577-9ac59500-c4dc-11e9-8f52-10c9ab81ed0b.png)

The _appService_ field is an object that contains all fields entered by the user in the App Servie form.
The _selectedAppService_ field indicates if the user added App Service to their project.

In the Azure form, we no longer provide the option to choose to deploy to an existing Azure resource group. All Azure services added in a project will be put in the same resource group. The resource group created by Web Template Studio starts with the project name (from the Home page), and is suffixed by `_<timestamp>`

Once the resource group is created, the deployment for the other Azure services will start.

**Azure App Service:**

A B1 App Service Plan will be created. For more information about App Service Plan, visit [here](https://azure.microsoft.com/en-us/pricing/details/app-service/plans/).

**Azure Cosmos DB:**

If you added Azure Cosmos DB and want to start the web app locally, make sure to click "Yes" on the prompt that shows up on the lower right corner of your screen after the database is deployed.

**Azure Cosmos DB and App Service:**

When Azure Cosmos DB and App Service are both added to a project, Web Template Studio will update the App Service application settings. Once the web app is deployed to App Service, it will be connected with Azure Cosmos DB without having to manually configure it.

