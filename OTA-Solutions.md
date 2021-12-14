## mender.io

Sample integration to `meta-mender-community` has been submitted at https://github.com/mendersoftware/meta-mender-community/pull/253

### Howto

Download the source:

```
# mkdir mender-amlogic
# cd mender-amlogic
# repo init \
           -u https://github.com/superna9999/meta-mender-community/tree/meta-mender-amlogic \
           -m meta-mender-amlogic/scripts/manifest-amlogic.xml \
           -b meta-mender-amlogic
# repo sync
# cd sources/meta-mender-community
# git fetch https://github.com/superna9999/meta-mender-community/tree/meta-mender-amlogic meta-mender-amlogic
# git checkout FETCH_HEAD
# cd ../..
```

Setup environment

```
$ . setup-environment amlogic
```

Build

```
$ bitbake core-image-base
```

## Foundries Linux microPlatform (LmP)

### local.conf changes

Use the meta-meson kernel:

```
-PREFERRED_PROVIDER_virtual/kernel ?= "linux-lmp"
```

Specify wireguard is part of the kernel:

```
+KERNEL_BUILTIN_WIREGUARD = "1"
```

## rauc.io

TODO