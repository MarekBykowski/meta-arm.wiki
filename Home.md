### Simulator

* The simulator chosen is `FVP_Base_RevC-2xAEMvA`. It is `ARM Fast Models FVP` (Fixed-Virtual-Platform) SystemC simulator
* ARM Fast Models also has `ARM Fast Model Foundation` simulators which are a simplified version of the FVPs and may not contain the latest Arm architecture features
* 
FVP https://developer.arm.com/tools-and-software/simulation-models/fixed-virtual-platforms. Note though fvp_base is license-based, foundation_armv8 is free of charge and doesn't require such
- SW components, namely bl1 (ROM bootloader), bl2 (SPL U-Boot), bl3-1 (Secure Monitor), bl3-3 (U-Boot), Linux Kernel, device-tree, and rootfs and/or along. To build the SW components for fvp_base and/or foundation_armv8 follow [README](https://github.com/MarekBykowski/landing-teams-working-arm-arm-reference-platforms-manifest/blob/master/README.md)


### References

mailing list: https://git.yoctoproject.org/meta-arm/
