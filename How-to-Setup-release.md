Due to the fact that `tfx-cli` requires the manifest of an extension to match the name and the parameters on the commandline when publishing a vsix, the release options are currently limited. I'm considering creating a special task that will change the contents of the vsix before releasing it.

# 1. Generate a new VSIX using the output from a build

If you've setup a build using the steps outlined in the Build How-to, your build should be packaging the sources of your extension. You can re-package these with a different public/preview and version number in your release workflow. Simply set the extension root and output path to:

 * Extension Root: `$(System.DefaultWorkingDirectory)/name-of-your-build-definition/src`
 * Output Location: `$(System.DefaultWorkingDirectory)/name-of-your-build-definition/vsix`

You can create/publish or share directly from this task.

# 2. Publish an existing VSIX using the output from a build

If you've setup a build definition using the steps outlines in the Build Hot-to, your build should be packaging the generated VSIX of your extension. You can publish and/or share the extension in your release workflow. Simply set the VSIX path:

 * VSIX Path: `$(System.DefaultWorkingDirectory)/name-of-your-build-definition/vsix/*.vsix`

Make sure the path matches a single vsix file. This is useful when you generate a VSIX file in your build, but do not yet publish it. If you need to override the Extension ID or the Publisher, you unfortunately need to repackage the extension using the sources. This step is outlined above.