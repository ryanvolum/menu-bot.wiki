# Deploy your bot to Azure from Source Control
This article will walk you through the deployment process to deploy your bot to Azure.

## 1. Create a bot
* For C#, follow [this doc](https://docs.microsoft.com/en-us/azure/bot-service/dotnet/bot-builder-dotnet-sdk-quickstart?view=azure-bot-service-4.0) to create a bot using the VSIX template.
* For JavaScript/TypeScript, follow [this doc](https://docs.microsoft.com/en-us/azure/bot-service/javascript/bot-builder-javascript-quickstart?view=azure-bot-service-4.0) to create a bot using yeoman generator.

## 2. Azure - Create a new Web App
1. Navigate to [https://portal.azure.com](https://portal.azure.com)
1. Click on the green `+ Create a resource` sign
1. Navigate to `Web` category and create a new `Web App`.
![Azure Blade Navbar](https://github.com/ryanvolum/menu-bot/blob/master/wiki_assets/one.png)

1. Fill all the fields - App name, Subscription, Resource Group, OS, Publish (Code), etc.

![Azure Blade Navbar](https://github.com/ryanvolum/menu-bot/blob/master/wiki_assets/two.png)

## 3. Azure - Create a new Bot Channels Registation Service
1. On the Azure Portal, click on the green `+ Create a resource` sign
1. In the search bar type `Bot Channels Registation` and create a new service.
![Azure Blade Navbar](https://github.com/ryanvolum/menu-bot/blob/master/wiki_assets/three.png)
1. Fill in all the details, make sure to create a new Microsoft App Id and Password. Make sure to save the App Id and Password in your `.bot` or `.env` or `appsettings.json` files.

## 4. Setup a git repository
Create a git repository using your favourite git source control provider.

## 5. Deploy using Azure Deployment Center
Now, you need to connect your git repository with Azure App Services. Follow [this doc to setup Continuous Deployment for your bot](https://docs.microsoft.com/en-us/azure/app-service/deploy-continuous-deployment). Note that it is recommended to build using `App Service Kudu build server`.

## 6. Azure App settings
1. Navigate to the new Web App from `2. Azure - Create a new Web App` that you created earlier.

1. Click on `App Settings` and update all your app settings with your credentials.
Note that if you're using `.bot` file then you will have to add/update the `botFilePath` and `botFileSecret`.

![Azure Blade Navbar](https://github.com/ryanvolum/menu-bot/blob/master/wiki_assets/four.png)

## 6. Connect to Bot Channels Registation
1. Navigate to your Bot Channels Registation service from `3. Azure - Create a new Bot Channels Registation Service` that you created earlier.

1. Click on `Settings` and update the `Messaging endpoint` with `https://<your-web-app-name>.azurewebsites.net/api/messages`.

![Azure Blade Navbar](https://github.com/ryanvolum/menu-bot/blob/master/wiki_assets/five.png)

## 7. Test your deployed bot
Wait for a few seconds after a succesful deployment and optionally restart your Web App to clear any cache. Go back to your Bot Channels Registation service blade and test using the Web Chat provided in the Azure portal or using the emulator on your machine.