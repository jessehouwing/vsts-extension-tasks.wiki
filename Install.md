The install task can be used to install an extension on an account  (calls `tfx extension install` under the hood).

It is required to setup a Visual Studio Marketplace service endpoint to install an extension.

### Configuration
* **Install Using**
 * *VSIX file* - use the Publisher and Extension ID as specified in the VSIX
 * *Publisher + Extension ID* - use the Publisher and Extension ID as specified in the Task Configuration.
* **VSIX Path** - The path to the generated VSIX file. Can contain wildcards `**`, `*` and `?`.
* **Publisher ID** - Use this Publisher ID 
* **Extension ID** - Use this Extension ID 
* **Extension Tag** - This value is appended to the Extension ID. It can be useful to create multiple versions of your extension, for example `DEV` (for your own internal development builds), `TEST` (for any private shared version of your extension) and then leave the value empty for the public marketplace version.<br/><br/>Some people use `$(Build.SourceBranchName)` to automatically inject the branch name. This can work really well when you use a GitFlow like naming pattern.
* **Install to** - The list of Visual Studio Team Services accounts to install the extension to. Only specify the account name and leave off the `http://` and `.visualstudio.com` bits.

### Advanced
* **Bypass local validation** - Will by-pass local validation while generating the VSIX package
* **Additional arguments** - Allows you to pass any additional command line arguments to the call(s) to TFX.
* **Preview** - Will not make any calls to the marketplace, instead it just logs the command it would issue to the console. While this extension is in preview, the default value will remain `true`.

### Global
* **Service Endpoint** - Specifies the Visual Studio Marketplace service endpoint to use. See also: [How to: setup Marketplace Endpoint](https://github.com/jessehouwing/vsts-extension-tasks/wiki/How-to-Setup-Marketplace-Endpoint).
* **Install tfx** - Will install tfx using `npm install tfx-cli` when the build task is unable to locate `tfx.cmd` on your build agent.
* **Update tfx** - Will update tfx using `npm update tfx-cli`.
* **Tfx location** - Will be used to locate `tfx.cmd`. If `tfx.cmd` cannot be located and **Install tfx** is turned on, tfx will be installed to this folder. If no folder is specified tfx will be installed under the task folder of the Agent.