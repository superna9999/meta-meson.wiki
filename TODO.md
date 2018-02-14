Welcome to the meta-meson todo list!

# TODO (ordered by personnal preference)

* Add support for mainline U-boot for P212, Odroid-C2, Khadas VIM and LibreTech-CC
  * will be fun to handle the fip files !!
* Add GPU libraries for FBdev/X/Wayland for S905 and S905X from Amlogic Buildroot release
  * https://github.com/rockchip-linux/meta-rockchip/tree/master/recipes-graphics
* keep with latest stable yocto version
* Add new class to generate clean sdcard image with u-boot fused for boards with available u-boot source
  * https://github.com/rockchip-linux/meta-rockchip/blob/master/classes/rockchip-gpt-img.bbclass
  * https://github.com/linux-meson/meta-amlogic/blob/master/classes/sdcard_image-wetek.bbclass
* Use a public u-boot source for Amlogic ref boards
  * https://github.com/khadas/u-boot/commits/Nougat
* restrict sdcard images to board with available u-boot
* install boot.ini file for odroidc2 and kvim u-boot
* only provide tar.gz/ext4 image for boards without u-boot and multi-SoC boards
* add vendor wifi modules
* test
* test
* test

Note: this is open to external pull-requests !