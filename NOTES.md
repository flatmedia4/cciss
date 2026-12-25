# kmod-cciss: port of HP Smart Array driver for OpenWrt 25.12 (kernel 6.12)

Base of `package/kernel/kmod-cciss/src`: `drivers/block/cciss` from Linux
4.13.16 (last in-tree version; removed in 4.14). The separately supplied
`cciss-3.6.28-25.tar.bz2` is a comparison/reference source, not the direct
base of this OpenWrt package.

## Build profile (already applied in this source)
- CONFIG_CISS_SCSI_TAPE **disabled**: no tape drive on the Smart Array bus;
  the cciss_scsi.c include is commented out.
- SCSI ioctl proxy removed: SG_IO / SCSI_IOCTL_SEND_COMMAND now return
  -ENOTTY. Diagnostic tools that talk to the controller use
  CCISS_PASSTHRU / CCISS_BIG_PASSTHRU ioctls - those still work and do
  NOT need the SCSI core (scsi_cmd_blk_ioctl call sites are gone).
- After the patches the module has NO dependency on kmod-scsi-core;
  Makefile DEPENDS is @PCI_SUPPORT only. Remaining <scsi/*.h> includes
  are compile-time only; scsi_req() / make_status_bytes are header
  inline helpers. Verify after the port build with:
  nm cciss.ko | grep -i scsi  (should show nothing from scsi core)

## Current port status (Linux 6.12)

The source in this repository already contains the blk-mq port; the legacy
`request_fn` conversion is not pending. The implementation includes:

- `cciss_queue_rq()` and `cciss_init_request()` through `blk_mq_ops`;
- per-request `cciss_cmd_ctx`, completion through `blk_mq_end_request()` and
  the controller-wide blk-mq tag set;
- explicit disk allocation with `blk_mq_alloc_disk()` and `GD_ADDED` state;
- modern procfs (`proc_ops` / `pde_data`) and DMA API calls;
- no SCSI tape registration and no SCSI ioctl proxy dependency.

The current queue ownership rule is important: `blk_mq_alloc_disk()` creates
its request queue and marks the gendisk as owning it (`GD_OWNS_QUEUE`). Do not
call `blk_mq_destroy_queue()` / `blk_put_queue()` manually from an add-disk
error path, and do not clear `disk->queue`; `put_disk()` releases the owned
queue. An add-disk error path must clear the driver's `drv->queue` back-pointer
and then let the gendisk cleanup release the queue.

`put_disk()` is still present in Linux 6.12. Do not use the obsolete claim that
it was removed in 5.11. Likewise, `queue->queuedata` is available in the 6.12
headers used for this port; it is not correct to describe it as removed in 5.16.

SCSI tape support, the SCSI ioctl proxy, 32-bit compat passthrough ioctls and
some historical diagnostic interfaces are outside the current package scope.
The passthrough interfaces retained by this port are `CCISS_PASSTHRU` and
`CCISS_BIG_PASSTHRU`.

## Build (Ubuntu/Debian x86_64)

    sudo apt install build-essential git rsync python3
    git clone --branch v25.12.7 https://github.com/openwrt/openwrt.git
    cd openwrt
    # copy package/kernel/kmod-cciss from this archive into the tree
    ./scripts/feeds update -a && ./scripts/feeds install -a
    make menuconfig
      # Target System: x86 -> Subtarget: x86_64
      # Kernel modules -> Block Devices -> kmod-cciss: <M>
      # also: kmod-hpsa, kmod-fs-ext4, block-mount
    make defconfig
    make -j$(nproc) tools/install toolchain/install   # 30-60 min
    make -j"$(nproc)" target/linux/compile V=s          # build kernel/modules
    make -j"$(nproc)" package/kernel/kmod-cciss/compile V=s
    find bin/packages -type f -name 'kmod-cciss*.apk' -print

## Install on the server (OpenWrt lives on USB)

    apk add --allow-untrusted /tmp/kmod-cciss_*.apk
    # autoload is already described by the package: /etc/modules.d/cciss
    dmesg | grep cciss        # expect: "cciss: Device 0x103c ..."
    ls /dev/cciss/            # c0d0, c0d0p1, ...
    # then block-mount + /etc/config/fstab as usual

## Alternative driver: hpsa (not yet validated for this target)

In the Linux 6.12 `hpsa.c` source inspected for this port, the parameter
`hpsa_allow_any` is absent. Do not assume the option is accepted by this
kernel or that hpsa will bind to the Smart Array 6i. Before testing, inspect
the exact target kernel's PCI ID table and `modinfo hpsa` output. Hardware
compatibility remains unverified; test either driver only with a non-production
logical volume and never with the only copy of data.

## Портирование под blk-mq (Linux 6.12), вторая волна правок

В предыдущих заметках зафиксирована успешная статическая компиляция против
vanilla Linux 6.12.122 (x86_64_defconfig). В приложенном наборе архивов нет
полного лога этой компиляции, поэтому это следует считать записью автора
проекта, а не воспроизведённым здесь результатом. Приложенные GitHub Actions
логи также не подтверждают сборку пакета: workflow вызвал неверную make-цель
`package/cciss/compile` и остановился до компиляции `cciss`. Исправленная
цель теперь находится в `.github/workflows/build.yml`.

Сделано сверх первой волны (scsi-lenta уже была вырезана ранее):

1. Блочный слой переведён на blk-mq:
   - do_cciss_request -> cciss_queue_rq (blk_mq_hw_ctx / blk_mq_queue_data),
     команда из пула берётся по rq->tag (cmd_alloc_index): tag_set общий на
     контроллер, queue_depth == nr_cmds, поэтому tag <-> слот пула 1:1.
   - cciss_initialize_rq -> .init_request (cmd_size = sizeof(cciss_cmd_ctx));
     контекст хранит CommandList_struct* и blk_status_t err.
   - cciss_softirq_done -> .complete; blk_end_request_all ->
     blk_mq_end_request(rq, ctx->err); cciss_check_queues и next_to_run
     удалены (blk-mq сам ретраит, очередь не нужна).
   - .timeout = cciss_timeout, BLK_EH_RESET_TIMER (как и раньше, запросы
     никогда не рушатся по таймеру ядра).
   - DMA-ошибки в queue_rq: размап уже замапанных сегментов
     (cciss_unmap_partial), cmd_free, blk_mq_end_request(BLK_STS_IOERR).
   - Ограничения очереди: прямая запись в q->limits
     (max_segments/max_hw_sectors/logical_block_size), blk_queue_* удалены.
   - rq->rq_disk удалён: gendisk берётся из q->disk (очередь per-disk).

2. Жизненный цикл gendisk:
   - alloc_disk -> blk_mq_alloc_disk(&h->tag_set, NULL, h); disk->minors =
     1 << NWD_SHIFT задан явно (для разделов p1-p15, first_minor = idx<<4).
   - Очередь принадлежит gendisk (`GD_OWNS_QUEUE`): при ошибке регистрации
     нельзя отдельно вызывать blk_mq_destroy_queue()/blk_put_queue() и
     обнулять disk->queue. Очередь освобождается через put_disk().
   - После успешного del_gendisk() сохраняется GD_ADDED до put_disk():
     в Linux 6.12 del_gendisk() уже вызывает blk_mq_exit_queue(), а
     disk_release() пропускает повторное завершение очереди только при
     установленном GD_ADDED.
   - GENHD_FL_UP удалён из ядра: проверка добавленности диска теперь
     disk->state & GD_ADDED. После del_gendisk этот бит нельзя сбрасывать:
     disk_release() использует его, чтобы не вызвать blk_mq_exit_queue()
     повторно. От повторного del_gendisk защищает очистка h->gendisk[] .
   - deregister_disk (кроме disk0) полностью убирает gendisk: del_gendisk +
     put_disk + слот в NULL; если диск «изменился», update_drive_info
     создаёт новый через cciss_add_gendisk. disk0 живёт всегда (узел
     контроллера), как и в legacy.
   - free_hba: полный teardown всех слотов + blk_mq_free_tag_set.
   - В kdump-пути (cciss_undo_allocations_after_kdump_soft_reset) тоже
     освобождается tag_set.
   - cciss_send_reset переведён на cmd_special_alloc (пул команд теперь
     принадлежит blk-mq тегам).

3. Прочее API:
   - fmode_t -> blk_mode_t в open/ioctl; release(void) без mode;
     getgeo по-прежнему принимает struct block_device *.
   - .revalidate_disk из fops удалён (поля больше нет): cciss_revalidate
     вызывается из cciss_unlocked_open после успешного открытия.
   - 32-битные ioctl (CCISS_PASSTHRU32/BIG_PASSTHRU32 и весь compat-код,
     включая compat_alloc_user_space) удалены: в 6.12 эти API не
     существуют. На x86_64 OpenWrt 32-битные утилиты не нужны; при желании
     compat можно вернуть через конвертацию структур вручную.
   - file_operations -> proc_ops для /proc/driver/cciss/..., PDE_DATA ->
     pde_data.
   - legacy PCI-DMA API удалён из ядра: pci_map/unmap_single/page ->
     dma_map/unmap_single/page(&pdev->dev, ...), pci_(z)alloc_consistent ->
     dma_alloc_coherent, pci_free_consistent -> dma_free_coherent,
     PCI_DMA_* -> DMA_*, pci_set_dma_mask -> dma_set_mask,
     pci_set_consistent_dma_mask -> dma_set_coherent_mask,
     pci_dma_mapping_error -> dma_mapping_error.
   - ioremap_nocache -> ioremap; MODULE_SUPPORTED_DEVICE удалён (макрос
     исчез из ядра); кейс SCSI_IOCTL_SEND_COMMAND в ioctl-таблице снят
     (SG_* кейсы остались и работают как -ENOTTY).

Что осталось проверить (не сделано):
- повторно собран исправленный исходник как внешний модуль против заголовков
  Debian Linux 6.12.107; это не заменяет сборку в OpenWrt toolchain;
- на железе DL380 G4 ещё не запускался;
- выполнить исправленный OpenWrt CI; старый запуск завершился до компиляции
  драйвера из-за неверной make-цели;
- индексация тегов в прерывании (indexed tags) не менялась — стоит
  проверить поведение sendcmd-команд (неиндексированные теги) на железе.

## OpenWrt CI: устранение undefined symbol `check_signature`

Первый фактический запуск OpenWrt 25.12.7 (x86_64, kernel 6.12.122) прошёл
подготовку toolchain/kernel и компиляцию `cciss.o`, но остановился на MODPOST:

    ERROR: modpost: "check_signature" [cciss.ko] undefined!

Это не ошибка blk-mq и не ошибка компиляции C. В Linux 6.12 функция
`check_signature()` объявлена в `include/linux/io.h`, но её реализация собирается
в ядро только при `CONFIG_CHECK_SIGNATURE=y` (`lib/Makefile` включает
`check_signature.o` через этот Kconfig-параметр). В OpenWrt-конфигурации
параметр не включён, поэтому внешний модуль не может импортировать этот символ.

Исправление: `CISS_signature_present()` сравнивает четыре байта сигнатуры
`CISS` через `readb()` непосредственно по MMIO-адресу. Это сохраняет смысл
исходной проверки и не требует включать необязательную библиотечную функцию
в конфигурацию ядра. Не следует подавлять MODPOST или разрешать неопределённые
символы: драйвер должен собираться без внешней ссылки на `check_signature`.

Предупреждения OpenWrt о несуществующих зависимостях других пакетов (`ruby/host`,
`libev`, `libpam` и т. п.) в представленном логе не остановили конфигурацию и
не являются причиной данного отказа. Следующая проверка должна повторить
`package/kernel/kmod-cciss/compile` на том же OpenWrt 25.12.7 / Linux 6.12.122.
