# Version history and changelog

### v0.5.2 - 2018-10-30 - Florian Rücker [FjR]
- AutomaticStopAction and AutomaticStartAction are not hardcoded anymore
- implemented a variable called $VMDescription to add a description (displayed in Hyper-V-Manager)
- implemented a variable called $DynamicMemory to configure whether the VM uses dynamic RAM allocation or not
- implemented a variable called $SecureBoot to configure whether the VM uses Secure Boot or not

### v0.5.1 - 2018-10-27 - Reinhard Binder [BvO]
- creating and adding a VHD-file containing the installation tools
- implementation of three VM definition blocks: uncomment the VM you want to set up

### v0.5.0 - 2018-10-27 - Reinhard Binder [BvO]
- initial release
