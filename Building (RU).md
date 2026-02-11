## Установка зависимостей

```bash
sudo apt-get update
sudo apt-get install repo libc6-dev libssl-dev gcc rsync zip
```

## Клонирование репозиториев

```bash
mkdir kernel
cd kernel
repo init -u https://github.com/NTeditor/realme_rmx3834_manifest -b ВЕТКА
repo sync -j $(nproc)
```

> [!TIP]
> Замените `ВЕТКА` на одну из доступных веток:
>
> | Ветка      | Описание                                         |
> | ---------- | ------------------------------------------------ |
> | `main`     | Чистое ядро, с фиксами сборки                    |
> | `ksu-next` | `main` ветка, но с последним тегом KernelSU-Next |

> [!IMPORTANT]
> Если у вас не установлен `make`, создайте алиас командой:
>
> ```bash
> alias make="$(pwd)/prebuilts/build-tools/linux-x86/bin/make"
> ```
>
> Это не повлияет на саму компиляцию ядра, но необходимо для cоздание архива AnyKernel и файла `boot.img`

## Сборка Image и Модулей Ядра

```bash
BUILD_CONFIG=build.config.rmx3834 build/build.sh
```

> [!NOTE]
> После сборки, Image и Модули Ядра будут находиться в `out/android12-5.4/dist/`

## Создание архива AnyKernel

```bash
cd anykernel
make
```

## Создание boot.img

```bash
cd magiskboot
make STOCK_BOOT=путь/к/stock_boot.img
```
