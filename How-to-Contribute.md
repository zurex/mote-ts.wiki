# Contributing to Mote

## Prerequisites
In order to download necessary tools, clone the repository, and install dependencies via yarn, you need network access.

You'll need the following tools:

* [Git](https://git-scm.com/)
* [Node.JS](https://nodejs.org/en/), x64, version >=16.14.x and <17
* [Yarn](https://yarnpkg.com/en/), follow the [installation guide](https://yarnpkg.com/en/docs/install)
* [Python](https://www.python.org/downloads/) (required for node-gyp; check the [node-gyp readme](https://github.com/nodejs/node-gyp#installation) for the currently supported Python versions)
    * Note: Python will be automatically installed for Windows users through installing windows-build-tools npm module (see below)
* A C/C++ compiler tool chain for your platform:
    * Windows 10/11
        * Install the Windows Build Tools:
            * if you install Node on your system using the Node installer from the [Node.JS](https://nodejs.org/en/download/) page then ensure that you have installed the 'Tools for Native Modules'. Everything should work out of the box then.
            * if you use a node version manager like [nvm](https://github.com/coreybutler/nvm-windows) or [nvs](https://github.com/jasongin/nvs) then follow these steps:
                * Install the current version of Python using the [Microsoft Store Package](https://docs.python.org/3/using/windows.html#the-microsoft-store-package).
                * Install the Visual C++ Build Environment by either installing the [Visual Studio Build Tools](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=BuildTools) or the [Visual Studio Community Edition](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community). The minimum workload to install is 'Desktop Development with C++'.
                * open a command prompt and run npm config set msvs_version {visual studio version}. (If you are using Visual Studio 2019 then you need to run npm config set msvs_version 2019)
            * Warning: Make sure your profile path only contains ASCII letters, e.g. John, otherwise, it can lead to [node-gyp usage problems (nodejs/node-gyp/issues#297)](https://github.com/nodejs/node-gyp/issues/297)
            * Note: Building and debugging via the Windows subsystem for Linux (WSL) is currently not supported.
            * Windows WSL2: https://github.com/microsoft/vscode/wiki/Selfhosting-on-Windows-WSL
            * macOS
                * [Xcode](https://developer.apple.com/xcode/downloads/) and the Command Line Tools, which will install gcc and the related toolchain containing make
                    * Run xcode-select --install to install the Command Line Tools
            * Linux
                * On Debian-based Linux: sudo apt-get install build-essential g++ libx11-dev libxkbfile-dev libsecret-1-dev python-is-python3
                * On Red Hat-based Linux: sudo yum groupinstall "Development Tools" && sudo yum install libX11-devel.x86_64 libxkbfile-devel.x86_64 libsecret-devel # or .i686.
                * Others:
                    * make
                    * [pkg-config](https://www.freedesktop.org/wiki/Software/pkg-config/)
                    * [GCC](https://gcc.gnu.org/) or another compile toolchain
                    * Dependencies:
                * Building deb and rpm packages requires fakeroot and rpm; run: sudo apt-get install fakeroot rpm
## Troubleshooting
In case of issues, try deleting the contents of ~/.node-gyp (alternatively ~/.cache/node-gyp for Linux, ~/Library/Caches/node-gyp/ for macOS, or %USERPROFILE%\AppData\Local\node-gyp for Windows) first and then run yarn cache clean and then try again.

> If you are on Windows or Linux 64 bit systems and would like to compile to 32 bit, you'll need to set the npm_config_arch environment variable to ia32 before running yarn. This will compile all native node modules for a 32 bit architecture. Similarly, when cross-compiling for ARM, set npm_config_arch to arm.

> Note: For more information on how to install NPM modules globally on UNIX systems without resorting to sudo, refer to [this guide](http://www.johnpapa.net/how-to-use-npm-global-without-sudo-on-osx/).

> If you have Visual Studio 2019 installed, you may face issues when using the default version of node-gyp. If you have Visual Studio 2019 installed, you may need to follow the solutions [here](https://github.com/nodejs/node-gyp/issues/1747).

## Build and Run
### Getting the sources
First, fork the Mote repository so that you can make a pull request. Then, clone your fork locally:

`git clone https://github.com/<your-github-account>/mote.git` 

Occasionally you will want to merge changes in the upstream repository (the official code repo) with your fork.

```
cd mote
git checkout master
git pull https://github.com/zurex/mote.git master
```
Manage any merge conflicts, commit them, and then push them to your fork.

Note: The zurex/mote repository contains a collection of GitHub Actions that help us with triaging issues. As you probably don't want these running on your fork, you can disable Actions for your fork via `https://github.com/<Your Username>/mote/settings/actions`.

### Build
Install and build all of the dependencies using Yarn:
```
cd mote
yarn
```
Then you should run `yarn watch-client`
The incremental builder will do an initial full build and will display a message that includes the phrase "Finished compilation" once the initial build is complete. The builder will watch for file changes and compile those changes incrementally, giving you a fast, iterative coding experience.
### Run
To test the changes, you launch a development version of VS Code on the workspace vscode, which you are currently editing.

#### Desktop
Running on Electron with extensions run in NodeJS:

##### macOS and Linux
```
./scripts/code.sh
./scripts/code-cli.sh # for running CLI commands (eg --version)
```
##### Windows
```
.\scripts\code.bat
.\scripts\code-cli.bat
```
👉 Tip! If you receive an error stating that the app is not a valid Electron app, it probably means you didn't run `yarn watch-client` first.
