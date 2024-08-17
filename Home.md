### Simulator

* The simulator is `ARM Fast Models FVP (Fixed-Virtual-Platform)` SystemC simulator `FVP_Base_RevC-2xAEMvA`
* ARM Fast Models also has `ARM Fast Model Foundation` simulators which are a simplified version of the FVPs and may not contain the latest Arm architecture features
* It can be downloaded from [`ARM Fast Models FVP` (Fixed-Virtual-Platform) SystemC simulator](https://developer.arm.com/Tools%20and%20Software/Fixed%20Virtual%20Platforms)

### BSP

* BSP/SW components are `bl1 (ROM bootloader)`, `bl2 (SPL U-Boot)`, `bl3-1 (Secure Monitor)`, `bl3-3 (U-Boot)`, `Linux Kernel`, `device-tree`, and `rootfs`.
* They are built through `Yocto`, `Poky` distro

### Running it all

I put a script running it all together.

```
cat << 'EOF' >> run.sh
#!/bin/bash                                                                     
                                                                                
pathadd() {                                                                     
    if [ -d "$1" ] && [[ ":$PATH:" != *":$1:"* ]]; then                         
        PATH="${PATH:+"$PATH:"}$1"                                              
    fi                                                                          
}                                                                               
pathadd /home/xxbykowm/Downloads/Base_RevC_AEM/Base_RevC_AEMvA_pkg/models/Linux64_GCC-9.3
echo $PATH                                                                      
../../meta-arm/scripts/runfvp --verbose ./tmp/deploy/images/fvp-base/core-image-base-fvp-base.fvpconf

EOF
```



### References

mailing list: https://git.yoctoproject.org/meta-arm/
