The Detect VSTS Extension Version task connects to the Visual Studio Marketplace to query the most recent Extension Version used to publish under the supplied Publisher and Extension ID.

It is required to setup a Visual Studio Marketplace service endpoint to publish an extension.

### Configuration
* **Publisher ID** - Use this Publisher ID 
* **Extension ID** - Use this Extension ID 
* **Extension Tag** - This value is appended to the Extension ID. It can be useful to create multiple versions of your extension, for example `DEV` (for your own internal development builds), `TEST` (for any private shared version of your extension) and then leave the value empty for the public marketplace version.<br/><br/>Some people use `$(Build.SourceBranchName)` to automatically inject the branch name. This can work really well when you use a GitFlow like naming pattern.
* **Output Variable** - Will store the current version of the extension. Use this variable to set the version on the **Package and Publish VSTS Extension** task.
* **Auto increase** - Allows you to automatically increase the version number.
 * *None* - Returns the current version from the Marketplace
 * *Major* - Increases the Major version by 1 and resets the Minor and Patch.
 * *Minor* - Increases the Minor version by 1 and resets the Patch.
 * *Patch* - Increases the Patch version by 1.

### Advanced
* **Additional arguments** - Allows you to pass any additional command line arguments to the call(s) to TFX.
* **Preview** - Will not make any calls to the marketplace, instead it just logs the command it would issue to the console. While this extension is in preview, the default value will remain `true`.

### Global
* **Service Endpoint** - Specifies the Visual Studio Marketplace service endpoint to use. See also: [How to: setup Marketplace Endpoint](https://github.com/jessehouwing/vsts-extension-tasks/wiki/How-to-Setup-Marketplace-Endpoint).
* **Install tfx** - Will install tfx using `npm install tfx-cli` when the build task is unable to locate `tfx.cmd` on your build agent.
* **Update tfx** - Will update tfx using `npm update tfx-cli`.
* **Tfx location** - Will be used to locate `tfx.cmd`. If `tfx.cmd` cannot be located and **Install tfx** is turned on, tfx will be installed to this folder. If no folder is specified tfx will be installed under the task folder of the Agent.