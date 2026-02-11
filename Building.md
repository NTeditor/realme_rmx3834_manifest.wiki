## Installing dependencies

```bash
sudo apt-get update
sudo apt-get install repo libc6-dev libssl-dev gcc rsync zip
```

## Cloning repositories

```bash
mkdir kernel
cd kernel
repo init -u https://github.com/NTeditor/realme_rmx3834_manifest -b BRANCH
repo sync -j $(nproc)
```

> [!TIP]
> Replace `BRANCH` with one of the available branches:
>
> | Branch     | Description                                          |
> | ---------- | ---------------------------------------------------- |
> | `main`     | Clean kernel, with build fixes                       |
> | `ksu-next` | `main` branch, but with the latest tag KernelSU-Next |

> [!IMPORTANT]
> If you don't have `make` installed, create an alias using the command:
>
> ```bash
> alias make="$(pwd)/prebuilts/build-tools/linux-x86/bin/make"
> ```
>
> This will not affect the kernel compilation itself, but is required for creating the AnyKernel archive and `boot.img`.

## Building Image and Kernel Modules

```bash
BUILD_CONFIG=common/build.config.rmx3834 build/build.sh
```

> [!IMPORTANT]
> When building the `ksu-next` branch, you may encounter a hook definition error:  
> `KernelSU-Next: No hooks were defined, please integrate manual hooks in your kernel!.`  
> To resolve this error, manually delete the `out/` directory and run the build with the `SKIP_MRPROPER=1` variable:
>
> ```bash
> rm -rf out/
> SKIP_MRPROPER=1 BUILD_CONFIG=common/build.config.rmx3834 build/build.sh
> ```

> [!NOTE]
> Once the build is complete, the kernel image and modules can be found in `out/android12-5.4/dist/`

## Creating an AnyKernel archive

```bash
cd anykernel
make
```

## Creating boot.img

```bash
cd magiskboot
make STOCK_BOOT=path/to/stock_boot.img
```
