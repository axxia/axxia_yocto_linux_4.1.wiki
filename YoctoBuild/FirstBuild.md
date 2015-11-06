If you have completed the steps in [[Environment|Environment]] then
follow these steps for your first build. Your build directory should
only contain the conf/* files.

```text
$ cd $YOCTO
$ source poky/oe-init-build-env <build-name>
$ bitbake lsi-image-large
```

After the build completes, the images will be here:
```text
    $YOCTO/axm5500sim/tmp/deploy/images/

        lsi-image-large-axm5500sim.ext2
        u-boot-axm5500sim.bin
        u-boot-spl-axm5500sim.bin
        zImage
```

***
