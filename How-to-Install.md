## Table of Contents

* How to Install
    * [How to Install](#how-to-install)
        * [Install with Package Manager (Recommended Way)](#install-with-package-manager-recommended-way-to-install)
        * [Install with Manifest URL](#install-with-manifest-url-alternative-way-to-install)
        * [Install Manually](#install-manually-not-recommended)
    * [Enabling the Module](#enabling-the-module)


## How to Install

The best way to install the Module is using the [Package Manager](#install-with-package-manager-recommended-way-to-install).

### Install with Package Manager ![Recommended Way to Install](https://img.shields.io/badge/-Recommended%20Way-blue)

1. Head to your Foundry VTT Configuration and Setup Screen.
2. Click on "Add-on Modules" in the navigation.
3. Click the "Install Module" button at the bottom of the page.
4. Search for ```Momos Token Changer``` in the Package Name textbox.
5. Click "Install".

If done correctly, Momos Token Changer should appear in the Add-on Modules list. Follow the instructions in [Enabling the Module](#enabling-the-module) to enable the Module in your Game.

### Install with Manifest URL ![Alternative Way to Install](https://img.shields.io/badge/-Alternative%20Way-orange)

1. Head to your Foundry VTT Configuration and Setup Screen.
2. Click on "Add-on Modules" in the navigation.
3. Click the "Install Module" button at the bottom of the page.
4. In the textbox beside "Manifest URL:", copy and paste the following:
    ```TEXT
    https://raw.githubusercontent.com/TheNekoMomo/Momos-Token-Changer/main/module.json
    ```
5. Click the "Install" button beside the textbox.
 
If done correctly, Momos Token Changer should appear in the Add-on Modules list. Follow the instructions in [Enabling the Module](#enabling-the-module) to enable the Module in your Game.

### Install Manually ![Not Recommended](https://img.shields.io/badge/-Not%20Recommended-red)

Installing a module manually is not recommended for users as the installer or manifest methods are more reliable and are unlikely to result in modules failing to load correctly. Regardless of that, it is not especially difficult to manually install modules to Foundry, but does require manipulating files on the hosting machine. 

1. Head over to [Releases](https://github.com/TheNekoMomo/Momos-Token-Changer/releases/) and download the latest .zip release
2. Navigate to your user data folder on the hosting machine.
3. Inside the user data folder, navigate to `data/modules/`
4. Extract the zip file, ensuring that the contents of the zip are extracted to a folder named `momos-token-changer`.
5. Open `momos-token-changer` and ensure that the module.json file along with the module's scripts and folders are present.
6. You can now start Foundry and check if the module has been installed successfully. 
    - If Foundry is already running, it must be restarted for the software to recognise and load the new module.
 
If done correctly, Momos Token Changer should appear in the Add-on Modules list. Follow the instructions in [Enabling the Module](#enabling-the-module) to enable the Module in your Game.

## Enabling the Module

Modules can only be activated from within a loaded and active game world. To activate a module, load a game world and log in as a user with gamemaster level permissions. Then, from the configuration sidebar select the Manage Modules button. This will open the module management panel. From here you can see all currently available, active, and inactive modules.

To enable Momos Token Changer, tick the box next to the module name and then click Save Module Settings. This will reload the world with the selected module active in the game world.