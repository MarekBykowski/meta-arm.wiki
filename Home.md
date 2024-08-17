### Simulator

* The simulator is `ARM Fast Models FVP (Fixed-Virtual-Platform)` SystemC simulator `FVP_Base_RevC-2xAEMvA`
* ARM Fast Models also has `ARM Fast Model Foundation` simulators which are a simplified version of the FVPs and may not contain the latest Arm architecture features
* It can be downloaded from [`ARM Fast Models FVP` (Fixed-Virtual-Platform) SystemC simulator](https://developer.arm.com/Tools%20and%20Software/Fixed%20Virtual%20Platforms)

### BSP

* BSP/SW components are `bl1 (ROM bootloader)`, `bl2 (SPL U-Boot)`, `bl3-1 (Secure Monitor)`, `bl3-3 (U-Boot)`, `Linux Kernel`, `device-tree`, and `rootfs`.
* They are built through `Yocto`, `Poky` distro

### Running it all



### References

mailing list: https://git.yoctoproject.org/meta-arm/
