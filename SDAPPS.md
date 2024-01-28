# SDAPPS

SDAPPS is the Serverless Decentralized Application

It's mind no server needed to work this application with Web3 decentralized network

## Installing

QML application can be installed locally directly from the Git repository.

<isn>To start installation process just enter git repository url with .git extension at the end.</isn>

If no .git extension provided in git repository url you can force install SDAPPS from context menu.

![Install SDAPS screenshot](install_sdapps.png)

After the installation process will complited "Ok" button will be enabled. By pressing it you will redirected to an installed APP by the local dapp url.

The local url format is dapp://[last_path_segment].[...].[first_path_segment].[git_domain]

For example, if you install SDAPPS from URL:

https://github.com/Toorion/qml-hello-world.git

Local path of this SDAPPS will be:

dapp://qml-hello-world.toorion.github.com

And you can access this url from installed copy

## Updating

If you will run this procedure for already installed SDAPP the updating process will be started.

If installlable DAPP has no tags last commit on HEAD tree will be installed.

If installlable DAPP has version tags like "vX.Y.Z" then latest version will be installed.
