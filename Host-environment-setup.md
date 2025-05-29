To build an image and continue development on the `spacelinux` distro, a host (development) environment must be set up. The following host operating systems have already been tested with the `meta-spacelinux` layer:

- Fedora 40 / 41 / 42
- Ubuntu (native and WSLv2) 22.04 / 24.04

**Important**: Other operating systems may work, but have not yet been tested. However, the standard operating systems supported in the Yocto Project work, of course.

In addition, ensure that the host has sufficient computing power available to complete the build process. 16GB of RAM can work, but 32GB is recommended.

## Initialize the project directory structure

The following steps provide a handle on the folder structure in the project, which can be viewed as an industry standard.

- First, create a directory like ```yocto-spacelinux``` on your host system and clone ```poky``` in this folder. Switch to another branch (Yocto release) if needed. Important: be sure to pick a branch that is supported by all layers used in the build.

- Then, create a folder ```layers``` and clone all other layers like the NVIDIA BSP layer ```meta-tegra``` in this folder. Switch the layers to the same branch as ```poky```.

- Finally, to initialize the build environment, run ```source poky/oe-init-build-env build``` in the root project directory. This will create all build configuration files like ```bblayers.conf``` and the famous ```local.conf```.

### Optional: Set up Visual Studio Code environment

VS Code, with the help of an extension, can be a useful tool in development with the Yocto Project. Below are the steps to initialize the VS Code workspace.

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

## Creating the first `spacelinux` image

- Clone our ```meta-spacelinux``` layer from [this repo](https://github.com/Lander0606/meta-spacelinux) into the ```layers``` folder in the project directory. Source the environment with ```source poky/oe-init-build-env build``` if needed and add the layer to the ```bblayers.conf``` in ```build/conf```.

- Add the following lines to ```local.conf``` in ```build/conf```:

```bash
# Set the right target board, in our case the Jetson Orin Nano
MACHINE = "jetson-orin-nano-devkit"

# Set the right distribution to be build
DISTRO = "spacelinux"

# Change any other feature
```

- Optional: Add the following lines to ```local.conf``` in ```build/conf``` to save some disk space during the build:

```bash
# Remove the previously built image after a new one is created to save disk space.
RM_OLD_IMAGE = "1"

# Automatically remove work directories after a successful build to reduce storage usage.
# Important note: This makes debugging more difficult since intermediate files are deleted.
INHERIT += "rm_work"
```

- Lastly, and very important: build the `spacelinux-image-base` image, NOT `core-image-base`! It has no ssh server installed and `core-image-full-cmdline` misses some important kernel modules (MACHINE_EXTRA_RRECOMMENDS is not included in this build). `spacelinux-image-base` is created so that it uses the `packagroup-base` needed to implement MACHINE_EXTRA_RRECOMMENDS and has a ssh server installed for ease while developing on the board.

Please enjoy a cup of coffee during the build as this will take a few hours to complete (depending on your hardware).