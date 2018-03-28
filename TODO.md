Welcome to the meta-meson todo list!

# TODO (ordered by personnal preference)

* Add support for mainline U-boot for P212, Odroid-C2, Khadas VIM and LibreTech-CC
  * DONE in master, missing Odroid-C2
* Add GPU libraries for FBdev/X/Wayland/GBM for S905 and S905X from Amlogic Buildroot release
  * https://github.com/rockchip-linux/meta-rockchip/tree/master/recipes-graphics
  * Done in meta-odroid
* keep with latest stable yocto version
  * switch to 2.5 when released, will switch to 4.16 with the new yocto version
* ~~Add new class to generate clean sdcard image with u-boot fused for boards with available u-boot source~~
  * Done in master
* ~~Use a public u-boot source for Amlogic ref boards~~
  * Done in master
* ~~restrict sdcard images to board with available u-boot~~
  * Done in master
* ~~install boot.ini file for odroidc2 and kvim u-boot~~
  * => install aml_autoscript for products to boot with flashed devices
* only provide tar.gz/ext4 image for multi-SoC boards
* add vendor wifi modules
* test
* test
* test

Note: this is open to external pull-requests !