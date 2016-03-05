When you want to publish your extension to the Visual Studio Markerplace, you need to setup a Service Endpoint in in your Project Collection on Visual Studio Team Services. The endpoint will store your Personal Access Token securely and will allow you to easily re-use the same access token for multiple build workflows.

> **Personal note**
> The whole business of personal access tokens and the fact that the tfx-cli regularly re-prompts you for you access token was one of the primary reasons I started building these tasks. 

# 1. Create a personal access token.

Navigate to your profile on Visual Studio Team Services (any account will do), and go to the Security tab (`https://{YourAccount}.visualstudio.com/_details/security/tokens`). You can find this page by clicking your name in the upper right corner of your screen when you're on your account page and then chose *My profile*, *Security* and finally *Personal Access Tokens*.

Click *Add* to create a new personal access token. On the screen that appears select:

 * **Accounts**: All accessible accounts
 * **Authorized Scopes**: 
  * [x] Selected Scopes
   * [x] Marketplace
   * [x] Marketplace (manage)  
   * [x] Marketplace (publish)

Click *Create Token* and copy the generated token to your clipboard. Treat this token carefully. In the wrong hands it can be used to publish anything to the marketplace under your name.

# 2. Setup your Visual Studio Marketplace endpoint

Navigate to the Services page for the VSTS project that will host your build or release definition. (You will need to create a service endpoint for each project on VSTS if you're using multiple). (`https://{YourAccount}.visualstudio.com/DefaultCollection/{YourProject}/_admin/_services`). You can find this page by navigating to your VSTS Project home page and then clicking the little cog-wheel in the upper right corner. Then navigate to the Services tab.

You can also navigate to the Services page by clicking the *manage* link next to the Service endpoint field in the Build task's configuration.

Click *+ New Service Endpoint* and select the *Visual Studio Marketplace* option. In the dialog that pops up enter a name for your endpoint (I tend to use my Publisher ID) and paste the Personal Access Token in the API Token box. 

Save your endpoint so you can use it from the Package, Publish and Share tasks.