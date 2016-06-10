The package task is the most extensive one from this extension package. It can be used to package an extension (calls `tfx extension create` under the hood) and optionally publish (and share) it (calls `tfx extension publish` under the hood).

When you only package the extension it isn't required to setup a Visual Studio Marketplace service endpoint, but to publish the extension you must.

### Configuration
* **Extension ID** - Use this as the Extension ID. This overrides the value specified in the extension manifest.
* **Publisher ID** - Use this as the Publisher. This overrides the value specified in the extension manifest.
* **Extension Tag** - This value is appended to the Extension ID. It can be useful to create multiple versions of your extension, for example `DEV` (for your own internal development builds), `TEST` (for any private shared version of your extension) and then leave the value empty for the public marketplace version.<br/><br/>Some people use `$(Build.SourceBranchName)` to automatically inject the branch name. This can work really well when you use a GitFlow like naming pattern.
* **Extension Root** - The root folder of your extension. Generally the folder that contains the extension manifest file.
* **Manifest Globs** - Allows you to use a different filename for the extension manifest than the default `vss-extension.json`.
* **Output Path** - The path to save the generated VSIX file to. You will need to specify the folder name, since the filename for the vsix is automatically generated based on the other configuration values.
* **Enable Publishing** - Will publish the extension to the marketplace after a successful build. Requires that you set the **Global\Service Endpoint**.
* **Enable Sharing** - Will share the extension with the list of accounts specified in **Share With**. Requires **Advanced\Preview** to be turned off.
* **Share With** - The list of Visual Studio Team Services accounts to share the extension with. Only specify the account name and leave off the `http://` and `.visualstudio.com` bits. Requires **Advanced\Preview** to be turned off.

### Override - Version

* **Override Extension Version** - Will use the extension version specified in the task configuration and will override any value specified in the extension manifest.
* **Override Build Task Versions** - Will search recursively under your extension root for any file named `task.json` and  will attempt to override the version number specified in there.
* **Version** - Use this as the Extension Version (and build task version). This overrides the value specified in the extension manifest.
* **Override Visibility** - Will override the value of the `public` and `galleryFlags` properties of your extension manifest.
 * *Use Manifest* - Won't override the visibility and will use the visibility specified in the extension manifest.
 * *Private* - Will set the extension visibility to "Private". And will clear the "Preview" flag for the extension.
 * *Private Preview* - Will set the extension visibility to "Private". And will set the "Preview" flag for the extension.
 * *Public Preview* -  Will set the extension visibility to "Public". And will set the "Preview" flag for the extension.
 * *Public* -  Will set the extension visibility to "Public". And will clear the "Preview" flag for the extension.

### Override - Advanced
* **Override Type** - Specifies the type of override you want to use to override the values in the extension manifest.
 * *None* - Will not use additional overrides.
 * *Json* - Allows you to paste a snippet of JSON directly into the task configuration.
 * *File* - Will load the overrides from the specified file.

### Advanced
* **Bypass local validation** - Will by-pass local validation while generating the VSIX package
* **Localization root** - Will use this as root folder for localization files.
* **Additional arguments** - Allows you to pass any additional command line arguments to the call(s) to TFX.
* **Preview** - Will not make any calls to the marketplace, instead it just logs the command it would issue to the console. While this extension is in preview, the default value will remain `true`.
* **Output variable** - Will store the name and location of the generated VSIX file when the task is able to successfully package or publish the extension. Use this variable to publish the vsix as a Build Artefact using the Publish Build artifact task.

### Global
* **Service Endpoint** - Specifies the Visual Studio Marketplace service endpoint to use. See also: [How to: setup Marketplace Endpoint](https://github.com/jessehouwing/vsts-extension-tasks/wiki/How-to-Setup-Marketplace-Endpoint).
* **Install tfx** - Will install tfx using `npm install tfx-cli` when the build task is unable to locate `tfx.cmd` on your build agent.
* **Update tfx** - Will update tfx using `npm update tfx-cli`.
* **Tfx location** - Will be used to locate `tfx.cmd`. If `tfx.cmd` cannot be located and **Install tfx** is turned on, tfx will be installed to this folder. If no folder is specified tfx will be installed under the task folder of the Agent.