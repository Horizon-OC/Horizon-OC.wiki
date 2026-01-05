# Welcome to the Horizon OC Wiki!

This page will guide you through getting set up!

1. Install Atmosphere and Hekate on your switch. This can be done by following the guide at [Switch Hacks Guide](switch.hacks.guide). It is highly reccomended to create a emuMMC, and back up your NAND
2. Backup your PRODINFO by going into hekate->Console Info->HW & Fuses->CAL0 Info->Dump, and move the file generated to a safe place. While in this menu also note down your CPU, GPU and SOC Speedo
3. Install Homebrew App Store via instructions on Switch Guide
4. Install Ultrahand, SaltyNX and FPSLocker from HB App Store
5. Install SaltyNX and FPSLocker from the HB App Store
6. Download either the MINIMAL or FULL Horizon OC Package
 - The minimal package has all code features for overclocking and is similar to most previous overclocking tools
 - The full package has all the most advanced features and is recommended if you want to tune in your settings

7. Extract your package of choice to the root of your SD Card, replacing any files if prompted
8. Edit your hekate_ipl.ini boot entries to include these two lines. The second line is not needed if you are using the minimal version
```
kip1=atmosphere/kips/hoc.kip
secmon=exosphere.bin
```
9. Create two new boot entries which do NOT contain the additional lines. This allows you to boot your console even if your overclock is unsafe<br>

## Horizon OC is now fully set up. The next step is to follow a guide based on your console revision, which are in this wiki
