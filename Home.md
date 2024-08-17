### Simulator

* The simulator is `ARM Fast Models FVP (Fixed-Virtual-Platform)` SystemC simulator `FVP_Base_RevC-2xAEMvA`
* ARM Fast Models also has `ARM Fast Model Foundation` simulators which are a simplified version of the FVPs and may not contain the latest Arm architecture features
* It can be downloaded from [`ARM Fast Models FVP` (Fixed-Virtual-Platform) SystemC simulator](https://developer.arm.com/Tools%20and%20Software/Fixed%20Virtual%20Platforms)
* Details of this Model is here https://developer.arm.com/documentation/100966/1126/Base-Platform-FVPs/FVP-Base-RevC-2xAEMvA
  * The model supports CPUs from ARMv8.A through ARMv9-5-A
  * SVE/SVE2/SME are part of the CPU architecture, and not for example of other IPs of ARM the model supports
  * `SVE` is added to `ARMv8.2-A`
  * `SVE2` `ARMv9-A`
  * `SME` to check
  * 

|Number|Item|Description|Status|
|---|---|---|---|
|1|copying verdi3 and vcsmx|required SV|done 👍 |
|2|vcs/simv doesn't work on GNR|vcs/simv requires linking against older version of glibc than present on GNR. See comments below 👇 |todo ⚠️ |
|3|disk partitioning|see comments below 👇|todo ⚠️ |

### BSP

* BSP/SW components are `bl1 (ROM bootloader)`, `bl2 (SPL U-Boot)`, `bl3-1 (Secure Monitor)`, `bl3-3 (U-Boot)`, `Linux Kernel`, `device-tree`, and `rootfs`.
* They are built through `Yocto`, `Poky` distro

### Cloning and building

```
git clone -b scarthgap-armv9 git@github.com:MarekBykowski/meta-arm.git
git clone -b scarthgap git://git.yoctoproject.org/poky
```

`meta-arm=bsp` layer from `meta-arm` repo doesn't seem supporting yet `fvp-base` Armv9 hence I created `scarthgap-armv9` where I'm planning on adding that support in.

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
