Welcome to the android_kernel_leeco_msm8996 wiki!

This kernel is based on CAF 3.18 kernel at tag LA.HB.1.3.2-19000-8x96.0


TI LM3697 Backlight driver from these patches (curl ${URL}.patch | git am):
* https://github.com/milokim/linux/commit/32f7163659b014f2c9fb1e6251cd6a0a7b885828
* https://github.com/milokim/linux/commit/d79f5dd91bd49376d44d84b22f3526123d9d1330
* https://github.com/milokim/linux/commit/57e3c45505ec1cd14cb73dbcfa87453b479781f4
* https://github.com/milokim/linux/commit/5a31fa3887f2454b9a6d8c812f55c68d532620ab

vl53L0
* https://android.googlesource.com/kernel/msm/+/android-7.1.0_r0.2/drivers/input/misc/vl53L0/

***
The following haven't been done yet and are mostly hints.

DRV260X haptics driver family (todo yet):
* http://www.ti.com/tool/drv260xsw-linux
* https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/tree/drivers/input/misc/drv260x.c
* https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/commit/include/dt-bindings/input/ti-drv260x.h
* https://git.kernel.org/cgit/linux/kernel/git/torvalds/linux.git/tree/include/linux/platform_data/drv260x-pdata.h
* https://github.com/torvalds/linux/blob/master/drivers/input/misc/drv260x.c

Cameras are Sony IMX298 (back) and the OV8865 (front). LeEco's frameworks are supposedly bad enough to be unusable with CM, and thus it may be necessary to create a HAL based on the open one provided by CAF. It wouldn't have much of the proprietary post-processing filters, but it'd work (in theory).

* https://source.codeaurora.org/quic/la/platform/hardware/qcom/camera/
* https://github.com/CyanogenMod/android_device_oneplus_oneplus2/tree/cm-14.1/camera