# kmod-cciss: port of HP Smart Array driver for OpenWrt 25.12 (kernel 6.12)

Base: drivers/block/cciss from Linux 4.13.16 - last in-tree version
(removed in 4.14). Same code as out-of-tree cciss-4.6.28 (sourceforge).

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

## What must be rewritten for kernel 6.12 (main items)

1. request_fn -> blk-mq (the biggest piece).
   Code: cciss.c:1966-1968 (request_fn = do_cciss_request, cmd_size,
   initialize_rq_fn), do_cciss_request,
   blk_start_queue/blk_stop_queue (1807, 3481 pre-patch numbering).
   Since kernel 5.0 legacy request_fn is forbidden: need blk_mq_ops +
   blk_mq_tag_set with cmd_size = sizeof(struct cciss_cmd_ctx),
   implement .queue_rq, completion via blk_mq_complete_request;
   replace blk_start/stop_queue with blk_mq_start_stopped_hw_queues /
   blk_mq_run_hw_queue. This rewrite also absorbs:
   - struct scsi_request as per-request storage (cmd/result/sense) is
     GONE from modern kernels (include/scsi/scsi_request.h was removed
     around 5.15): store CDB/result/sense in your own ctx struct,
     like hpsa does with its CommandList.
   - REQ_OP_SCSI_IN/OUT request opcodes disappear together with it.
   - initialize_rq_fn -> blk-mq .init_request callback.
2. put_disk() - removed in 5.11+; gendisk freeing via del_gendisk()/
   blk_mq_free_tag_set.
3. queue->queuedata - removed in 5.16; keep context in
   gendisk->private_data (cciss already uses it).
4. blk_end_request_all() - removed; use blk_mq_end_request().
5. Minor: check class_create() (no module arg since 6.4), procfs entries.

Scope estimate: ~300-500 lines of changes, 1-2 days for an experienced
kernel developer. The hard part is converting do_cciss_request to
blk-mq (command pool, chain blocks, multiple logical volumes).

## Build (Ubuntu/Debian x86_64)

    sudo apt install build-essential git rsync python3
    git clone --branch v25.12.7 https://git.openwrt.org/openwrt.git
    cd openwrt
    # copy package/kernel/kmod-cciss from this archive into the tree
    ./scripts/feeds update -a && ./scripts/feeds install -a
    make menuconfig
      # Target System: x86 -> Subtarget: x86_64
      # Kernel modules -> Block Devices -> kmod-cciss: <M>
      # also: kmod-hpsa, kmod-fs-ext4, block-mount
    make defconfig
    make -j$(nproc) tools/install toolchain/install   # 30-60 min
    make package/kernel/cciss/compile V=s             # build the module
    # package: bin/packages/x86_64/kmod-cciss_*.apk

## Install on the server (OpenWrt lives on USB)

    apk add --allow-untrusted /tmp/kmod-cciss_*.apk
    # autoload is already described by the package: /etc/modules.d/cciss
    dmesg | grep cciss        # expect: "cciss: Device 0x103c ..."
    ls /dev/cciss/            # c0d0, c0d0p1, ...
    # then block-mount + /etc/config/fstab as usual

## Fallback plan BEFORE porting cciss (try it first!)

    Install kmod-hpsa, kernel cmdline hpsa.hpsa_allow_any=1.
    Officially Smart Array 6i is on the cciss-only list, but hpsa can
    claim "unknown" Smart Arrays (untested path).
    If dmesg shows "unrecognized board id 0x3230103c, ignored"
    - hpsa refused, then cciss porting is the way.

## Портирование под blk-mq (Linux 6.12), вторая волна правок

Модуль компилируется против ванильного ядра 6.12.122 (x86_64_defconfig)
без предупреждений и ошибок: `make ARCH=x86_64 M=<dir> KBUILD_MODPOST_WARN=1`
даёт готовый cciss.ko. Ван-предупреждений не было вовсе.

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
   - GENHD_FL_UP удалён из ядра: проверка добавленности диска теперь
     disk->state & GD_ADDED (бит публичный), после del_gendisk бит
     сбрасывается руками, чтобы teardown не вызывал del_gendisk дважды.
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
- только статическая компиляция; на железе DL380 G4 ещё не запускался;
- пересобрать в OpenWrt CI (перезапуск workflow, build.yml v3 уже в репо);
- индексация тегов в прерывании (indexed tags) не менялась — стоит
  проверить поведение sendcmd-команд (неиндексированные теги) на железе.
