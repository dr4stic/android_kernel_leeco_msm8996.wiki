Welcome to the android_kernel_leeco_msm8996 wiki!

This kernel is based on CAF 3.18 kernel at tag LA.HB.1.3.2-19000-8x96.0


TI 

TI LM3697 Backlight driver from these patches (curl ${URL}.patch | git am):
* https://github.com/milokim/linux/commit/d79f5dd91bd49376d44d84b22f3526123d9d1330
* https://github.com/milokim/linux/commit/57e3c45505ec1cd14cb73dbcfa87453b479781f4
* https://github.com/milokim/linux/commit/5a31fa3887f2454b9a6d8c812f55c68d532620ab

vl53L0
* https://android.googlesource.com/kernel/msm/+/android-7.1.0_r0.2/drivers/input/misc/vl53L0/