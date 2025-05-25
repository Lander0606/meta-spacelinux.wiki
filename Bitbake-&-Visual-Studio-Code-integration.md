- First, create a directory like ```yocto-spacelinux``` on your host system and clone ```poky``` in this folder. Switch to another branch (Yocto release) if needed. Important: be sure to pick a branch that is supported by all layers used in the build.

- Then, create a folder ```layers``` and clone all other layers like the NVIDIA BSP layer ```meta-tegra``` in this folder. Switch the layers to the same branch as ```poky```.

- Open VS Code and install the **Yocto Project BitBake** extension. Once installed, add the following lines to the ```settings.json``` file under the Bitbake settings in Files -> Preferences -> Settings -> Extensions:

```json
{
    "bitbake.pathToBuildFolder": "${workspaceFolder}/build",
    "bitbake.pathToEnvScript": "${workspaceFolder}/poky/oe-init-build-env",
    "bitbake.pathToBitbakeFolder": "${workspaceFolder}/poky/bitbake",
}
```

This will enable some nice syntax highlighting, auto-completion and numerous other features in our VS Code workspace.

- Lastly, open the project folder in a trusted workspace in VS Code. From here, ```code <filename>``` can be used to open a file in VS Code from the terminal(s) below. It is advised to open multiple terminals for multiple purposes like ```build``` (a terminal in the build folder) and so on.