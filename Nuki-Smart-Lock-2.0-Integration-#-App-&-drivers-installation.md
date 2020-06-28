## App & drivers installation

### Install app & drivers code

First of all you'll need to install the app and drivers in your HE hub.

You have two options to do that: manually or using the amazing **Hubitat Package Manager (HPM)** developed by [@dman2306](https://community.hubitat.com/u/dman2306/summary).

### Automatic installation using HPM

This is the easyest way to install all components of this Integration. 

Hubitat Package Manager (HPM) made it easy to install and keep up to date apps and drivers installed using it. It is a very powerful and easy to use tool.

Before using HPM you must ollow the instructions to install HPM itself in your HE hub found [here](https://community.hubitat.com/t/beta-hubitat-package-manager/38016). Then, follow HPM instructions to install these app & drivers.

### Manual installation

If you prefer to do it by yourself, keep reading ...

**Suggestion:** Open these links in a new browser tab so it will be easier for you to follow the instructions.

* **App**

  * Nuki Smart Lock 2.0 Integration app
  
     * [see app's code raw content - DEBUG version](https://raw.githubusercontent.com/MAFFPT/Hubitat/master/Nuki%20Smart%20Lock%202.0/Apps%20%26%20drivers/debug/apps/Nuki%20Smart%20Lock%202.0%20Integration.groovy)
     * Note: PRODUCTION version not available yet
  
  Follow these Hubitat´s instructions to install the app
  
   * [Hubitat: How to install custom apps](https://docs.hubitat.com/index.php?title=How_to_Install_Custom_Apps)
  
* **Drivers**

  * Nuki Bridge driver
    * [see driver's code raw content - DEBUG version](https://raw.githubusercontent.com/MAFFPT/Hubitat/master/Nuki%20Smart%20Lock%202.0/Apps%20%26%20drivers/debug/drivers/Nuki%20Bridge.groovy)
     * Note: PRODUCTION version not available yet
  
  * Nuki Opener driver
    * [see driver's code raw content - DEBUG version](https://raw.githubusercontent.com/MAFFPT/Hubitat/master/Nuki%20Smart%20Lock%202.0/Apps%20%26%20drivers/debug/drivers/Nuki%20Opener.groovy)
     * Note: PRODUCTION version not available yet
    
  * Nuki Smart Lock driver
     * [see driver's code raw content - DEBUG version](https://raw.githubusercontent.com/MAFFPT/Hubitat/master/Nuki%20Smart%20Lock%202.0/Apps%20%26%20drivers/debug/drivers/Nuki%20Smart%20Lock%202.0.groovy)
     * Note: PRODUCTION version not available yet
    
  Follow these instructions to install the drivers
  
   * [Hubitat: How to install custom drivers](https://docs.hubitat.com/index.php?title=How_to_Install_Custom_Drivers)   

### Integration app operation

Once you have installed the app and pertinent drivers, the installation of your Nuki bridge(s) and it's paired device(s) is straightforward: just open the app and follow the steps and, very important, _read carefully_ all the information contained on each page presented to you _before_ requesting any action to the app - meaning, do not be a "fast clicker"! However, the app is - at least I hope it is ... - carefully crafted to alert you of any potential damaging operation **before** you act. So, _please read the all the information on each and every page before acting_ !!!

As much as I prioritized the "on app" documentation whenever possible, I would like to discuss about some app/drivers features an general information about them.

### Nuki bridge(s) and paired device(s) discovery and installation

The Integration app automatically detects all bridges and its paired devices automatically. Just follow the instructions presented to you in the Integration app and let it does the heavy lifting for you. However, for this to work, you must enable the "developer mode (API)" as described previously at the **"Enabling bridge control over your LAN"** section in this documentation.

After the Integration app discovers all Nuki bridges installed on your network, it provides to you the possibility to select which bridges you want to install/reinstall.

The Integration app is able to install in a single run an unlimited number of bridges installed on your LAN, and, obviously, their respectively paired device(s). It is not necessary to run it multiple times for each Nuki bridge that you eventually have.

### Installation notes
 
- The Integration app is able to discover/detect **only** the Nuki bridges that are installed on the same network as you HE hub where you run the Integration app
- It is not possible to discover bridges intalled on different networks
- If you have different networks for your household and/or home automation equipments, you will need to reconfigure your setup accordingly
- This is not an app limitation: it is Nuki´s behavior, since it is necessary contact first Nuki´s servers to discover the Nuki bridges installed on your network
- Since it is necessary to contact Nuki´s servers to do the bridges discovery, an Internet connection must be active to properly run the Integration app - no surprise here, right?
- The app automatically installs all bridge´s paired devices for a given bridge
- When requested to install an already installed bridge (reinstall), that bridge and all it's paired devices will be automatically deleted
- **IMPORTANT:** When a bridge is deleted (and by consequence it's paired devices), all Rule Machines (RM) rules that have reference for the deleted devices are affected, resting useless; this happens because HE uses an internal device id instead of their names and this is a good practice to do so
- The Integration app automatically attributes the names of all Nuki bridges and devices
- The bridges will be named like this: "Nuki bridge (bridge ID)", being 'bridge ID' the Nuki unique ID for the bridge
- The devices paired to the bridges will be named using the same name used in the Nuki smartphone app
  I recommend naming the paired devices with a name that is easely spoken, since it may be used by Alexa; I have named my lock as 7H (that's my apartment number) ang guess what? Alexa called it "Seven hours" - obviously not good ... so, choose wisely
- **VERY IMPORTANT:** All devices paired to a given bridge are installed/created as child devices of that bridge
- So, when the Integration app finishes the installation of bridges & devices, you will find the paired devices to a given bridge under it in the devices list

### Security notes

- Once the Integration app contacts Nuki´s web servers to discover wich bridge(s) is(are) installed in your LAN, there is no further contact with the web