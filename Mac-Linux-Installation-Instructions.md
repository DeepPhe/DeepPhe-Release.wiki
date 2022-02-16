_**Optional**: The DeepPhe Visualizer requires Node.js.  If Node.js is not detected on your system, the installer will attempt to install it using the Home-brew package manager.  If you do not have Homebrew installed on your system, the installer will attempt to install that as well.  If you want to install these prerequisites yourself you can install Home-brew running the following commands:_

1. Install Homebrew: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

2. Install Node.js: `brew install node`

*Note: If, when attempting to start the Viz Tool, you see an error message in your terminal similar to <code>npm: command not found</code> You may not have Node.js installed. 


# Required: Run the DeepPhe Installer

1. Download the DeepPhe Installer from this URL: [DeepPhe.dmg](https://github.com/DeepPhe/DeepPhe-Dist/releases/download/main/DeepPhe.dmg)

2. Run the installer.

3. You may see a warning that looks as follows:
<img src="https://support.apple.com/library/content/dam/edam/applecare/images/en_US/macos/Big-Sur/macos-big-sur-alert-unverified-developer.png" height="300">

4. This warning alerts a user that the developer of the software you are installing isn't known to Apple.  This is common with open source applications such as DeepPhe.  To bypass the warning, open System Preferences -> Security & Privacy and click "Open Anyway"
<img src="https://support.apple.com/library/content/dam/edam/applecare/images/en_US/macos/Big-Sur/macos-big-sur-system-prefs-security-general-open-anyway.png" height="500">

5. Once the installer runs, follow the on screen prompts. You will be prompted to choose an installation directory for DeepPhe.

6. <code>DeepPheDocs</code> is a folder that will contain an input folder and an output folder. <code>DeepPheDocs</code> will be automatically placed on your desktop for ease of access, you can change the destination of this folder to a different location after installation if you wish.

<img src="images/Mac_installation/mac_installer_directory.png" width="500"/>

# Verify Your installation

Once the installer completes, you should see the DeepPhe folder in your Applications Directory (or wherever you chose to install it).  The contents of the installation folder should look as follows:

<img src="images/Mac_installation/mac_installer_verify_installation.png" width="500"/>

