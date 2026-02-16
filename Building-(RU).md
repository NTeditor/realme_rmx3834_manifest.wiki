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
> | `main`     | Чистое ядро с исправлениями для сборки           |
> | `ksu-next` | Ветка `main`, но с последним тегом KernelSU-Next |

> [!IMPORTANT]
> Если у вас не установлен `make`, создайте алиас командой:
>
> ```bash
> alias make="$(pwd)/prebuilts/build-tools/linux-x86/bin/make"
> ```
>
> Это не повлияет на компиляцию ядра, но необходимо для создания архива AnyKernel и образа `boot.img`.

## Сборка образа и модулей ядра

```bash
BUILD_CONFIG=common/build.config.rmx3834 build/build.sh
```

> [!IMPORTANT]
> При сборке ветки `ksu-next` может возникнуть ошибка определения хуков:  
> `KernelSU-Next: No hooks were defined, please integrate manual hooks in your kernel!.`  
> Для решения этой ошибки вручную удалите директорию `out/` и запустите сборку с переменной `SKIP_MRPROPER=1`:
>
> ```bash
> rm -rf out/
> SKIP_MRPROPER=1 BUILD_CONFIG=common/build.config.rmx3834 build/build.sh
> ```

> [!NOTE]
> По завершении сборки образ ядра и модули будут находиться в директории `out/android12-5.4/dist/`

### Фрагменты

Для включения дополнительных опций используйте переменную `BUILD_CONFIG_FRAGMENTS`.

- Доступные фрагменты:
  - `common/build.config.tmpfs_xattr.fragment` - Включает CONFIG_TMPFS_XATTR.
  - `common/build.config.xt_extra.fragment` - Включает сборку дополнительных модулей ядра для работы connbytes и ip_set.

#### Пример использования

```bash
BUILD_CONFIG=common/build.config.rmx3834 BUILD_CONFIG_FRAGMENTS="common/build.config.tmpfs_xattr.fragment" build/build.sh
```

## Создание архива AnyKernel

```bash
make -C anykernel
```

> [!NOTE]
> Архив по умолчанию в `anykernel/UPDATE-AnyKernel3.zip`

## Создание boot.img

```bash
make -C mkbootimg
```

> [!NOTE]
> Образ по умолчанию в `mkbootimg/new-boot.img`.
