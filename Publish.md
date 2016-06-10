The publish task can be used to publish an extension (calls `tfx extension publish` under the hood).

It is required to setup a Visual Studio Marketplace service endpoint to publish an extension.

### Configuration
* **VSIX Path** - The path to the generated VSIX file. Can contain wildcards `**`, `*` and `?`.

### Advanced
* **Bypass local validation** - Will by-pass local validation while generating the VSIX package
* **Additional arguments** - Allows you to pass any additional command line arguments to the call(s) to TFX.
* **Preview** - Will not make any calls to the marketplace, instead it just logs the command it would issue to the console. While this extension is in preview, the default value will remain `true`.

### Global
* **Service Endpoint** - Specifies the Visual Studio Marketplace service endpoint to use. See also: [How to: setup Marketplace Endpoint](https://github.com/jessehouwing/vsts-extension-tasks/wiki/How-to-Setup-Marketplace-Endpoint).
* **Install tfx** - Will install tfx using `npm install tfx-cli` when the build task is unable to locate `tfx.cmd` on your build agent.
* **Update tfx** - Will update tfx using `npm update tfx-cli`.
* **Tfx location** - Will be used to locate `tfx.cmd`. If `tfx.cmd` cannot be located and **Install tfx** is turned on, tfx will be installed to this folder. If no folder is specified tfx will be installed under the task folder of the Agent.