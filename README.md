# SSI: Shared System Image

### Use SSI on some product

- In your $product.mk, e.g. rk3588_u.mk

```makefile
PRODUCT_SOONG_DEFINED_SYSTEM_IMAGE := rockchip_shared_system_image
PRODUCT_USE_SOONG_NOTICE_XML := true
USE_SOONG_DEFINED_SYSTEM_IMAGE := true
```

### Use SSI product for GRF build directly

This will only build system/system_ext/product,
You can just download `A16_SSI.xml` or `A16_SSI_Express.xml` instead of `Android16.xml` or `Android16_Express.xml`

- Build
```bash
lunch ssi_16_arm64-trunk_staging-userdebug
make dist
```

### Merge with GRF vendor images

You can merge SSI with any other platform GRF based vendor image,
they can all use the same code for System(system/system_ext/product).

#### Examples:

- Merge with rk3588
```bash
./merge_unity.sh merge_from_zip out/dist/ssi_16_arm64-target_files.zip \
    ~/A14/out/dist/rk3588_u-target_files.zip ~/A14/rockdev/Image-rk3588_u/parameter.txt rk3588
```

- Merge with rk3576
```bash
./merge_unity.sh merge_from_zip out/dist/ssi_16_arm64-target_files.zip \
    ~/A14/out/dist/rk3576_u-target_files.zip ~/A14/rockdev/Image-rk3576_u/parameter.txt rk3576
```

