# kmod-cciss: port of HP Smart Array driver for OpenWrt 25.12 (kernel 6.12)

Base: drivers/block/cciss from Linux 4.13.16 - last in-tree version
(removed in 4.14, commit "cciss: remove the driver"). Same code as the
out-of-tree cciss-4.6.28 tarball on sourceforge.

## Already verified
- Clean sources (v3.6.26, 5420 lines cciss.c).
- SCSI tape support (cciss_scsi.c) is fully inside
  #ifdef CONFIG_CISS_SCSI_TAPE - can build without it; currently enabled
  via KCONFIG:=CONFIG_CISS_SCSI_TAPE=y, hence DEPENDS includes kmod-scsi-core
  (also needed for scsi_cmd_blk_ioctl).
- cciss is a legacy block driver: will NOT compile on kernel 6.12 as-is.

## What must be rewritten for kernel 6.12 (main items)

1. request_fn -> blk-mq (the biggest piece).
   Code: cciss.c:1973  disk->queue->request_fn = do_cciss_request;
         cciss.c:3314  static void do_cciss_request(struct request_queue *q)
         blk_start_queue/blk_stop_queue (1814, 3488).
   Since kernel 5.0 legacy request_fn is forbidden: need blk_mq_ops +
   blk_mq_tag_set, implement .queue_rq, completion via
   blk_mq_complete_request; replace blk_start/stop_queue with
   blk_mq_start_stopped_hw_queues / blk_mq_run_hw_queue.

2. put_disk() (4 uses) - removed in 5.11+; gendisk freeing is now done
   by del_gendisk()/blk_mq_free_tag_set.

3. queue->queuedata (3 uses) - removed in 5.16; keep the context in
   gendisk->private_data (cciss already uses it) or a local struct.

4. blk_end_request_all() - removed; use blk_mq_end_request().

5. Minor: check class_create() (no module arg since 6.4),
   scsi_cmd_blk_ioctl() (scsi-core symbol), procfs entries.

Scope estimate: ~300-500 lines of changes, 1-2 days for an experienced
kernel developer. The hard part is converting do_cciss_request to
blk-mq (command pool, chain blocks, multiple logical volumes).

## Build (Ubuntu/Debian x86_64)

    sudo apt install build-essential git rsync python3
    git clone --branch v25.12.7 https://git.openwrt.org/openwrt.git
    cd openwrt
    # copy package/kernel/kmod-cciss from this archive into the source tree
    ./scripts/feeds update -a && ./scripts/feeds install -a
    make menuconfig
      # Target System: x86 -> Subtarget: x86_64
      # Kernel modules -> Block Devices -> kmod-cciss: <M>
      # also: kmod-hpsa, kmod-fs-ext4, block-mount
    make defconfig
    make -j$(nproc) tools/install toolchain/install   # 30-60 min
    make package/kernel/cciss/compile V=s             # build the module
    # package appears in bin/packages/x86_64/kmod-cciss_*.apk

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
