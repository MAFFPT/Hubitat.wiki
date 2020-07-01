# Hubitat<small><sup>&copy;</sup></small> File Driver (HFD) [BETA]

## Introduction

This solution was developed to allow you to read/write/append files at the brand new (BETA) and powerfull local storage in the Hubitat<small><sup>&copy;</sup></small> Elevation hub.

This solution intended to be a "provisory" one, while Hubitat moves ahead with the BETA and awards us with a full API to access files from apps and drivers.

**NOTE:** This solution itself is a BETA version - your input is expected and very welcome!


## HFD - "The Good, the Bad and the Ugly"

### Components

This solution has two components:

- A custom driver [Hubitat File Driver (HFD)](https://github.com/MAFFPT/Hubitat/blob/master/Hubitat%20File%20Driver%20(HFD)/driver/Hubitat%20File%20Driver%20(HFD).groovy)

- A model Rule Machine rule [HFD model rule](https://github.com/MAFFPT/Hubitat/tree/master/Hubitat%20File%20Driver%20(HFD)/rule)

### Installation

- **The custom driver above must be installed in your HE hub and used to create Virtual Devices (VD), one for each particular file you want to access**

  ### What? A Virtual Device for EACH file that I want to access?

  I am afraid this is **"The Ugly"** part: this is the way it works ... at least for now.

  I am aware that creating a VD for each file may be cumbersome. However, so far, it is the only way I have found to implement this solution. The problem that caused this is the fact that I could not find a way of referencing a file name as a variable, since a file reference is implemented as variable itself. Maybe there is, but unfortunatelly I could not find it.
  
  And there is more ...
  
  And **"The Ugly"** part goes on: this device must be created as a **child device** of the your app or driver, otherwise it will not be possible to use it.

- **A Rule Machine rule**

  This is, for sure, **"The Bad"** part: also specific for each file!
  
  And, please, do not shoot me! I have tried my best !!!
  
  So, you will need to create a rule for each file you want to access, using the model Rule Machine provided. I know ... this is really **"The Bad"**, don't you agree?
  
  When creating the rule you will need to replace the items indicated by the "clue" colored lines found all around the model rule image by the appropriate ones. The box at the upper right corner of the image tells you what you need to replace to do the necessary adjustments.
  
  **TIP**
  
  If you want to access more than one file, create the first rule, clone it and make the adjustments on the cloned rule. I am trying to help ... so, again, please do not shoot me! 
  
- **Suggested naming convention for drivers and rules**

  First of all, I must stress that this is only a suggested naming convention. You, obviously, can use the naming convention that best suits your needs or preferences.
  
  - Driver: **File Driver [** *filename* **]**
  
    Example: for the file **myLogFile**, the suggested driver name would be **File Driver [myLogFile]**
    
  - Rule: **File Driver [** *filename* **]**
  
    Example: for the same file, the suggested driver name would be **File Driver [myLogFile]**
