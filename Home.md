### Simulator

* `FVP_Base_RevC-2xAEMvA` based on `ARM Fast Models FVP (Fixed-Virtual-Platform)` `SystemC` simulator
  * ARM Fast Models also has `ARM Fast Models Foundation` models but in contrast to FVP these are simplified versions and may not contain the latest Arm architecture features. _What they are for?... Do not know.. are free... so maybe it is it..._
* We are lucky as the model is free. `FVPs` are typically not free. We paid for a license of 100+ `FVPs` along with DStream about 10K PLN for 2 or 3x years
* It can be downloaded from [ARM Fast Models FVPs](https://developer.arm.com/Tools%20and%20Software/Fixed%20Virtual%20Platforms)
* Details of the Model:
  * **Supports CPU from ARMv8.A through ARMv9.5-A**
  * The ARM IPs the Model has is here https://developer.arm.com/documentation/100966/1126/Base-Platform-FVPs/FVP-Base-RevC-2xAEMvA
  * The CPU component of the Model is described here https://developer.arm.com/documentation/100964/1126/Fast-Models-components/Core-components/AEMvACT
  * Has annotation **Full Support**

![image](https://github.com/user-attachments/assets/e0228bac-bc17-442e-8ce9-235503ae8c98)

* `SVE`/`SVE2`/`SME`/`SME2` and deriviaties support:

|No|IP|Arch|Model param|
|---|---|---|---|
|1|`SVE`|`ARMv8.2-A`|`has_sve`|
|2|`SVE2`|`ARMv9-A`|`sve.has_sve2`|
|3|`SME`|to check|`sve.has_sme`|
|4|`SME2`|to check|`sve.has_sme2`|
|5|`SVE2_AES`|to check|`sve.has_sve2_aes`|
|6|`SVE_B16B16`|to check|`sve.has_b16b16`|
|7|`SVE BFloat16`|to check|`sve.has_sve_bf16`|
|and|loads|of|more|

### BSP

* BSP/SW components are `bl1 (ROM bootloader)`, `bl2 (SPL U-Boot)`, `bl3-1 (Secure Monitor)`, `bl3-3 (U-Boot)`, `Linux Kernel`, `device-tree`, and `rootfs`.
* They are built through `Yocto`, `Poky` distro

![image](https://github.com/user-attachments/assets/4166d75a-02e1-4e59-b672-290171e5688d)

### Cloning and building

```
git clone -b scarthgap-armv9 git@github.com:MarekBykowski/meta-arm.git
git clone -b scarthgap git://git.yoctoproject.org/poky
```

Works for any ARMv8-{0 through 9} but firmware fails booting ARMv9.

```
NOTICE:  Booting Trusted Firmware
NOTICE:  BL1: v2.10.4(release):lts-v2.10.4-dirty
NOTICE:  BL1: Built : 16:23:33, Apr 26 2024
NOTICE:  BL1: Booting BL2
ERROR:   EL1 supports AArch64-only. Please set build flag CTX_INCLUDE_AARCH32_REGS = 0
```

In more technical words the `meta-arm-bsp` layer from the `meta-arm` repo by default supports the `fvp-base` of `ARMv8.5-A` and doesn't `ARMv9`. Therefore I created a branch `scarthgap-armv9` in here to add that support in.


Go to `poky` and run
```
source oe-init-build-env
```
After sourcing you need to add `meta-arm-bsp` layer to the `poky` now

![image](https://github.com/user-attachments/assets/e5ddf747-4ffa-4603-8816-7e3c3cfe2dd2)


Then build for fvp platform
```
export MACHINE="fvp-base"
export INHERIT += "fvpboot"
bitbake core-image-base
```

### Running it all

I put a script that runs it all together. Make sure you haven't chnaged the dir. You should be in the `build` dir.
Also note where the FVP model binary is `/home/xxbykowm/Downloads/Base_RevC_AEM/Base_RevC_AEMvA_pkg/models/Linux64_GCC-9.3`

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
chmod +x ./run.sh 
./run.sh
```

To re-run it just
```
./run.sh
```

This is how the script `run.sh` runs the model
```
FVP_Base_RevC-2xAEMvA
--parameter bp.ve_sysregs.exit_on_shutdown=1
--parameter bp.virtio_net.enabled=1
--parameter bp.virtio_net.hostbridge.userNetworking=1
--parameter bp.virtio_net.hostbridge.userNetPorts=2222=22
--parameter bp.virtio_rng.enabled=1
--parameter cache_state_modelled=0
--parameter cluster0.check_memory_attributes=0
--parameter cluste r1.check_memory_attributes=0
--parameter cluster0.stage12_tlb_size=1024
--parameter cluster1.stage12_tlb_size=1024
--parameter bp.secureflashloader.fname=bl1-fvp.bin
--parameter bp.flashload er0.fname=fip-fvp.bin
--parameter bp.virtioblockdevice.image_path=core-image-base-fvp-base-20240817021501.wic
--parameter cluster0.has_arm_v8-9=1
--parameter cluster1.has_arm_v8-9=1
--parameter cluster0.has_sve=1
--parameter cluster1.has_sve=1
--parameter cluster0.sve.has_sve2=1
--parameter cluster1.sve.has_sve2=1
--parameter bp.secure_memory=1
--parameter 'bp.terminal_0.termin al_command=tmux new-window -n "%title" "telnet localhost %port"'
--parameter bp.terminal_1.start_telnet=0
--parameter bp.terminal_2.start_telnet=0
--parameter bp.terminal_3.start_telnet=0
```

### References

mailing list: https://git.yoctoproject.org/meta-arm/
