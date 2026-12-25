# kmod-cciss для OpenWrt 25.12.x (ядро 6.12)

Пакет содержит порт HP Smart Array `cciss` (исходная база Linux 4.13.16,
версия драйвера 3.6.26) на современный блочный API `blk-mq`.

## Текущее состояние

- legacy `request_fn` заменён на `blk-mq` (`queue_rq`, `.init_request`,
  completion и tag set);
- адаптированы procfs и DMA API для современного ядра;
- SCSI tape и SCSI ioctl proxy отключены; для команд управления контроллером
  сохранены `CCISS_PASSTHRU` и `CCISS_BIG_PASSTHRU`;
- обработка ошибок регистрации диска учитывает владение очередью `gendisk`
  и освобождение sysfs-объекта; проверка MMIO-сигнатуры CISS выполняется
  через `readb()` без зависимости от необязательного `CONFIG_CHECK_SIGNATURE`.

Статическая компиляция не доказывает работоспособность контроллера и дисков.
Аппаратная проверка на Smart Array 6i и проверка полного цикла OpenWrt CI
должны выполняться отдельно. Не используйте этот модуль на единственной копии
ценных данных до завершения тестов.

## GitHub Actions

Workflow `.github/workflows/build.yml` собирает OpenWrt 25.12.7 для x86_64,
собирает kernel/toolchain, затем пакет `kmod-cciss`. Запуск: вкладка Actions
-> `Build kmod-cciss` -> `Run workflow`, либо push в `main`/`master`.

Успешный запуск должен завершиться публикацией артефакта `kmod-cciss-apk`.
В нём должен находиться пакет `kmod-cciss_*.apk`. При ошибке артефакт
`build-logs` содержит логи этапов сборки и конфигурацию OpenWrt.

## Локальная сборка в дереве OpenWrt

```sh
# из корня дерева OpenWrt, после копирования package/kernel/kmod-cciss
make defconfig
make -j"$(nproc)" tools/install toolchain/install
make -j"$(nproc)" target/linux/compile
make -j"$(nproc)" package/kernel/kmod-cciss/compile V=s

find bin/packages -type f -name 'kmod-cciss*.apk' -print
```

## Установка на тестовую систему OpenWrt

```sh
scp kmod-cciss_*.apk root@192.168.1.1:/tmp/
ssh root@192.168.1.1
apk add --allow-untrusted /tmp/kmod-cciss_*.apk
modprobe cciss
dmesg | grep -i cciss
ls -l /dev/cciss/
```

Перед установкой убедитесь, что пакет собран для точно той же версии ядра,
архитектуры и vermagic, что установлены на целевой системе.

## Минимальная аппаратная проверка

Проверяйте на отдельном тестовом логическом диске:

1. обнаружение PCI-контроллера и загрузку `cciss` без oops/panic;
2. обнаружение логических дисков и создание `/dev/cciss/c*d*`;
3. чтение и запись тестового файла с последующей проверкой контрольной суммы;
4. повторное сканирование LUN и корректное удаление/повторное добавление тестового диска;
5. удаление модуля/контроллера и отсутствие зависаний или ошибок use-after-free.

До успешного завершения этой проверки статус драйвера — **экспериментальный**.
