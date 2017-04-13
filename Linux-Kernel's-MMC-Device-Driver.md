```c
mmc_queue_thread
  mmc_blk_issue_rq
  (2181) mq->flags &= ~MMC_QUEUE_NEW_REQUEST
  (2209) req is not NULL, host->areq is NULL -> skip if clause
    mmc_blk_issue_rw_rq
    (1857) set mq->mqrq_cur values at mmc_blk_rw_rq_prep
      mmc_start_req(mmc_host *host, mmc_async_req *areq, int *error)
      (839) host->areq is NULL
      (860) err is 0 and areq is not NULL
        __mmc_start_data_req(host, areq->mrq)
        (650) md->queue.mqrq_cur->mmc_active->mrq->done = mmc_wait_data_done
          mmc_start_request
          (401) md->queue.mqrq_cur->mmc_active->mrq->cmd->mrq = md->queue.mqrq_cur->mmc_active->mrq
          (434) dw_mci_request -> dw_mci_queue_request : at host level, send command or add to list
        (659) __mmc_start_data_req returns 0
      (883) host->areq = areq
      (887) error value is 0
      (888) mmc_start_req returns NULL
    (1866) areq is NULL
    (1867) value of status is 0 (MMC_BLK_SUCCESS)
    (1869) mmc_blk_issue_rw_rq returns with 0
  (2219) req is not NULL, also, mq->flags MMC_QUEUE_NEW_REQUEST bit is not set
  (2229) mmc_blk_issue_rq returns with 0
(139) mq->flags MMC_QUEUE_NEW_REQUEST bit is not set
(155) mq->mqrq_prev->brq.mrq.data = NULL
(156) mq->mqrq_prev->req = NULL
(157-159) swap mq->mqrq_cur and mq->mqrq_prev

// second request comes
mmc_queue_thread
  mmc_blk_issue_rq
  (2181) mq->flags &= ~MMC_QUEUE_NEW_REQUEST
  (2209) req is not NULL, host->areq is not NULL
  (2211) is_waiting_last_req = true
    mmc_blk_issue_rw_rq
    (1857) set mq->mqrq_cur values at mmc_blk_rw_rq_prep
      mmc_start_req(mmc_host *host, mmc_async_req *areq, int *error)
      (839) host->areq is not NULL
        mmc_wait_for_data_req_done(host, host->areq->mrq, areq) // host->areq is ongoing request, areq is new request
        (696) wait_event_interruptible // blocks until is_done_rcv or is_new_req is true
          ...
          mmc_wait_data_done
          (510) is_done_rcv = true
          (511) wake_up_interruptible
        (700) is_waiting_last_req = false;
        (702) is_done_rcv is true
        (703) is_done_rcv = false
        (704) is_new_req = false
        (708) return the value returned by mmc_blk_err_check
```
```c
md [mmc_blk_data *] //kzalloc at mmc_blk_alloc_req
  - lock [spinlock_t] //spin_lock_init at mmc_blk_alloc_req
  - disk [gendisk *] //kmalloc at alloc_disk_node
  |   - queue [request_queue *] = "md->queue.queue"
  - queue [mmc_queue]
      - card [mmc_card *] //given as an argument to mmc_blk_probe
      |   - dev [device *]
      |   - host [mmc_host *]
      |       - ops [mmc_host_ops *] = "dw_mci_ops"
      |       |   - request [void (*)(mmc_host *, mmc_request *)] = "dw_mci_request"
      |       - card [mmc_card *] //device attached to this host
      |       - areq [mmc_async_req *] //active async req
      |       - context_info [mmc_context_info] //async synchronization info
      |           - is_done_rcv [bool] //wake up reason was done request
      |           - is_new_req [bool] //wake up reason was new request
      |           - is_waiting_last_req [bool] //mmc context waiting for single running request
      |           - wait [wait_queue_head_t]
      |           - lock [spinlock_t]
      - thread [task_struct *] = task_struct of "mmc_queue_thread" //md->queue is passed as argument
      - thread_sem [semaphore]
      - flags [unsigned int] //MMC_QUEUE_NEW_REQUEST, MMC_QUEUE_SUSPENDED
      - issue_fn [int (*)(mmc_queue *, request *)] = "mmc_blk_issue_rq" //(called at mmc_queue_thread)
      - data [void *] = "md"
      - queue [request_queue *]
      |   - queue_head [list_head] // list of "struct reqeust"
      |   - request_fn [void (*)(request_queue *)] = "mmc_request_fn"
      |   - queuedata [void *] = "md->queue"
      |   - queue_lock [spinlock_t *] = "md->lock"
      - mqrq [mmc_queue_req[16]]
      |   - req [request *] // at "mmc_request_fn", one "request" is fetched from the "reqeust_queue" and stored at "mqrq_cur->req", and "mmc_blk_issue_rq" is called
      |   - brq [mmc_blk_request]                         // memset to 0 at mmc_blk_rw_rq_prep
      |   |   - mrq [mmc_request]
      |   |   |   - sbc [mmc_command *]                   // = &brq->sbc if needed at mmc_blk_rw_rq_prep
      |   |   |   - cmd [mmc_command *]                   // = &brq->cmd at mmc_blk_rw_rq_prep
      |   |   |   - data [mmc_data *]                     // = &brq->data at mmc_blk_rw_rq_prep
      |   |   |   - stop [mmc_command *]                  // = &brq->stop if needed at mmc_blk_rw_rq_prep
      |   |   |   - completion [completion]
      |   |   |   - done [void (*)(mmc_request *)]
      |   |   |   - host [mmc_host *]
      |   |   |   - areq [mmc_async_req *]
      |   |   - sbc [mmc_command]
      |   |   |   - opcode [u32]                          // = MMC_SET_BLOCK_COUNT if needed at mmc_blk_rw_rq_prep
      |   |   |   - arg [u32]                             // = brq->data.blocks if needed at mmc_blk_rw_rq_prep
      |   |   |   - flags [unsigned int]                  // = MMC_RSP_R1 | MMC_CMD_AC if needed at mmc_blk_rw_rq_prep
      |   |   - que [mmc_command]
      |   |   - stop [mmc_command]
      |   |   |   - opcode [u32]                          // = MMC_STOP_TRANSMISSION at mmc_blk_rw_rq_prep
      |   |   |   - arg [u32]                             // = 0 at mmc_blk_rw_rq_prep
      |   |   |   - flags [unsigned int]                  // = MMC_RSP_SPI_R1B | MMC_RSP_R1B | MMC_CMD_AC at mmc_blk_rw_rq_prep
      |   |   - cmd [mmc_command]
      |   |   |   - opcode [u32]                          // = MMC_READ_SINGLE_BLOCK or MMC_READ_MULTIPLE_BLOCK or MMC_WRITE_BLOCK or MMC_WRITE_MULTIPLE_BLOCK at mmc_blk_rw_rq_prep
      |   |   |   - arg [u32]                             // = mqrq_cur->req->__sector at mmc_blk_rw_rq_prep
      |   |   |   - resp [u32[4]]
      |   |   |   - flags [unsigned int]                  // = MMC_RSP_SPI_R1 | MMC_RSP_R1 | MMC_CMD_ADTC at mmc_blk_rw_rq_prep
      |   |   |   - retries [unsigned int]
      |   |   |   - error [unsigned int]
      |   |   |   - cmd_timeout_ms [unsigned int]
      |   |   |   - data [mmc_data *]
      |   |   |   - mrq [mmc_request *]
      |   |   - data [mmc_data]
      |   |       - blksz [unsigned int]                  // = 512 at mmc_blk_rw_rq_prep
      |   |       - blocks [unsigned int]                 // = mqrq_cur->req->__data_len >> 9 at mmc_blk_rw_rq_prep
      |   |       - flags [unsigned int]                  // |= MMC_DATA_READ or MMD_DATA_WRITE at mmc_blk_rw_rq_prep
      |   |       - stop [mmc_command *]
      |   |       - mrq [mmc_request *]
      |   - mmc_active [mmc_async_req]
      |       - mrq [mmc_request *]                       // = &brq->mrq at mmc_blk_rw_rq_prep
      |       |   - done [void (*)(mmc_request *)] = "mmc_wait_data_done" // at __mmc_start_data_req
      |       |   - host [mmc_host *]                                     // = md->queue.card->host at __mmc_start_data_req
      |       - err_check [int (*)(mmc_card *, mmc_async_req *)] = "mmc_blk_err_check" // at mmc_blk_rw_rq_prep
      - mqrq_cur [mmc_queue_req *] = initialized to "&md->mqrq[0]"
      - mqrq_prev [mmc_queue_req *] = initialized to "&md->mqrq[1]"
```
```c
static struct mmc_driver mmc_driver = {                               /* drivers/mmc/card/block.c */
    .drv			= { .name = "mmcblk", },
    .probe			= mmc_blk_probe,
};
struct mmc_blk_data      /* one mmc_blk_data per slot */              /* drivers/mmc/card/block.c */
struct mmc_queue                                                      /* drivers/mmc/card/queue.h */
struct mmc_card                                                       /* include/linux/mmc/card.h */
struct request_queue                                                  /* include/linux/blkdev.h */
static int mmc_blk_probe(struct mmc_card *card)                       /* drivers/mmc/card/block.c */
{
    ...
    struct mmc_blk_data *md = mmc_blk_alloc(card);
    ...
}
static struct mmc_blk_data *mmc_blk_alloc(struct mmc_card *card)      /* drivers/mmc/card/block.c */
{
    ...
    struct mmc_blk_data *md = mmc_blk_alloc_req(card, &card->dev, size, false, NULL, MMC_BLK_DATA_AREA_MAIN);
    return md;
}
static struct mmc_blk_data *mmc_blk_alloc_req(struct mmc_card *card,  /* drivers/mmc/card/block.c */
                                              struct device *parent,
                                              sector_t size,
                                              bool default_ro,
                                              const char *subname,
                                              int area_type)
{
    ...
    struct mmc_blk_data *md = kzalloc(sizeof(struct mmc_blk_data), GFP_KERNEL);
    ...
    md->area_type = area_type;
    ...
    spin_lock_init(&md->lock);
    ...
    ret = mmc_init_queue(&md->queue, card, &md->lock, subname);
    md->queue.issue_fn = mmc_blk_issue_rq;
    md->queue.data = md;
    ...
}
int mmc_init_queue(struct mmc_queue *mq, struct mmc_card *card,       /* drivers/mmc/card/queue.c */
                   spinlock_t *lock, const char *subname)
{
    ...
    mq->card = card;
    mq->queue = blk_init_queue(mmc_request_fn, lock);
    ...
    mq->mqrq_cur = &mq->mqrq[0];
    mq->mqrq_prev = &mq->mqrq[1];
    mq->queue->queuedata = mq;
    ...
    sema_init(&mq->thread_sem, 1);
    mq->thread = kthread_run(mmc_queue_thread, mq, "mmcqd/%d%s",
            host->index, subname ? subname : "");
    ...
}
/* block/block-core.c */
/* blk_init_queue -> blk_init_queue_node -> blk_init_allocated_queue */
{
   ...
   q->request_fn = rfn;
   ...
   q->queue_lock = lock;
}
```
```c
host [dw_mci *] //devm_kzalloc at dw_mci_pltfm_register
  - lock [spinlock_t] // spin_lock_init at dw_mci_probe
  - regs [void __iomem *]
  - dma_ops [dw_mci_dma_ops *]
  - tasklet [tasklet_struct]
  |   - next [tasklet_struct *] = "NULL" // at dw_mci_probe > tasklet_init
  |   - func [void (*)(unsigned long)] = "dw_mci_tasklet_func" // at dw_mci_probe > tasklet_init
  |   - data [unsigned long] = "(unsigned long)host"
  - state [dw_mci_state] // STATE_IDLE = 0, STATE_SENDING_CMD, STATE_SENDING_DATA, STATE_DATA_BUSY, STATE_SENDING_STOP, STATE_DATA_ERROR
  - state_cmd [dw_mci_state]
  - state_dat [dw_mci_state]
  - queue [list_head] // INIT_LIST_HEAD at dw_mci_probe
  - dev [device *]
  - drv_data [dw_mci_drv_data *]
  - slot [dw_mci_slot *[2]] // initialized at dw_mci_init_slot
  |   - mmc [mmc_host *] // initialized at dw_mci_init_slot
  |   - host [dw_mci *] = "host" // at dw_mci_init_slot
  |   - mrq [mmc_request *]
  |   - mrq_list [list_head]
  |   - queue_node [list_head]
  |   - flags [unsigned long]
  - irq_flags [unsigned long]
  - irq [int]
int dw_mci_pltfm_register(struct platform_device *pdev,                  /* drivers/mmc/host/dw_mmc-pltfm.c */
                          const struct dw_mci_drv_data *drv_data)
{
    struct dw_mci *host = devm_kzalloc(&pdev->dev, sizeof(struct dw_mci), GFP_KERNEL);
    ...
    host->irq = platform_get_irq(pdev, 0);
    ...
    return dw_mci_probe(host);
}
int dw_mci_probe(struct dw_mci *host)                                    /* drivers/mmc/host/dw_mmc.c */
{
    ...
    tasklet_init(&host->tasklet, dw_mci_tasklet_func, (unsigned long)host);
    ...
        dw_mci_init_slot(slot, i);
}
int dw_mci_init_slot(struct dw_mci *host, unsigned int id)               /* drivers/mmc/host/dw_mmc.c */
{
    ...
    struct mmc_host *mmc = mmc_alloc_host(sizeof(struct dw_mci_slot), host->dev);
    slot = mmc_priv(mmc);
    slot->mmc = mmc;
    slot->host = host;
    host->slot[id] = slot;
    ...
}
```
```
[  192.869779] [c7] BUG: scheduling while atomic: mmcqd/0/1570/0x00000002
[  192.874858] [c7] Modules linked in: cdc_ether r8152 snd_usb_audio smsc95xx ax88179_178a usbnet snd_usbmidi_lib
[  192.884805] [c7] CPU: 7 PID: 1570 Comm: mmcqd/0 Not tainted 3.10.9-g151daea-dirty #1
[  192.892547] [c7] Backtrace:
[  192.895396] [c7] [<c00123a4>] (dump_backtrace+0x0/0x114) from [<c00126e0>] (show_stack+0x20/0x24)
[  192.904259] [c7]  r6:00000007 r5:c1dc7c40 r4:00000000 r3:00000000
[  192.910320] [c7] [<c00126c0>] (show_stack+0x0/0x24) from [<c0621f20>] (dump_stack+0x20/0x28)
[  192.918762] [c7] [<c0621f00>] (dump_stack+0x0/0x28) from [<c061f918>] (__schedule_bug+0x50/0x68)
[  192.927523] [c7] [<c061f8c8>] (__schedule_bug+0x0/0x68) from [<c0625840>] (__schedule+0x6c4/0x76c)
[  192.936454] [c7]  r4:dd484380 r3:00000000
[  192.940422] [c7] [<c062517c>] (__schedule+0x0/0x76c) from [<c0625a58>] (schedule+0x40/0x80)
[  192.948787] [c7] [<c0625a18>] (schedule+0x0/0x80) from [<c043f4c0>] (mmc_start_req+0x240/0x4f8)
[  192.957461] [c7] [<c043f280>] (mmc_start_req+0x0/0x4f8) from [<c044f020>] (mmc_blk_issue_rw_rq+0x104/0xafc)
[  192.967177] [c7] [<c044ef1c>] (mmc_blk_issue_rw_rq+0x0/0xafc) from [<c044fcc8>] (mmc_blk_issue_rq+0x2b0/0x884)
[  192.977160] [c7] [<c044fa18>] (mmc_blk_issue_rq+0x0/0x884) from [<c0450f58>] (mmc_queue_thread+0x120/0x1e4)
[  192.986873] [c7] [<c0450e38>] (mmc_queue_thread+0x0/0x1e4) from [<c00476f4>] (kthread+0xb4/0xc0)
[  192.995635] [c7] [<c0047640>] (kthread+0x0/0xc0) from [<c000e7d8>] (ret_from_fork+0x14/0x20)
[  193.004044] [c7]  r7:00000000 r6:00000000 r5:c0047640 r4:de957c10
```
```
[  193.010193] [c4] BUG: scheduling while atomic: mmcqd/0/1570/0x00000002
[  193.016628] [c4] Modules linked in: cdc_ether r8152 snd_usb_audio smsc95xx ax88179_178a usbnet snd_usbmidi_lib
[  193.026581] [c4] CPU: 4 PID: 1570 Comm: mmcqd/0 Tainted: G        W    3.10.9-g151daea-dirty #1
[  193.035273] [c4] Backtrace:
[  193.038122] [c4] [<c00123a4>] (dump_backtrace+0x0/0x114) from [<c00126e0>] (show_stack+0x20/0x24)
[  193.046997] [c4]  r6:00000004 r5:c1dacc40 r4:00000000 r3:00000000
[  193.053046] [c4] [<c00126c0>] (show_stack+0x0/0x24) from [<c0621f20>] (dump_stack+0x20/0x28)
[  193.061482] [c4] [<c0621f00>] (dump_stack+0x0/0x28) from [<c061f918>] (__schedule_bug+0x50/0x68)
[  193.070256] [c4] [<c061f8c8>] (__schedule_bug+0x0/0x68) from [<c0625840>] (__schedule+0x6c4/0x76c)
[  193.079189] [c4]  r4:dd484380 r3:00000000
[  193.083153] [c4] [<c062517c>] (__schedule+0x0/0x76c) from [<c0625a58>] (schedule+0x40/0x80)
[  193.091514] [c4] [<c0625a18>] (schedule+0x0/0x80) from [<c062344c>] (schedule_timeout+0x16c/0x228)
[  193.100440] [c4] [<c06232e0>] (schedule_timeout+0x0/0x228) from [<c0624f0c>] (wait_for_common+0xd8/0x13c)
[  193.109993] [c4] [<c0624e34>] (wait_for_common+0x0/0x13c) from [<c0624f90>] (wait_for_completion+0x20/0x24)
[  193.119704] [c4] [<c0624f70>] (wait_for_completion+0x0/0x24) from [<c043e0f0>] (mmc_wait_for_req+0x70/0xec)
[  193.129430] [c4] [<c043e080>] (mmc_wait_for_req+0x0/0xec) from [<c043e1dc>] (mmc_wait_for_cmd+0x70/0x90)
[  193.138872] [c4]  r7:c08b00c0 r6:00000005 r5:ddbfc800 r4:dd223d40
[  193.144934] [c4] [<c043e16c>] (mmc_wait_for_cmd+0x0/0x90) from [<c044cff4>] (get_card_status+0x80/0x94)
[  193.154328] [c4]  r6:dd223d9c r5:dd2381b4 r4:dd223d9c
[  193.159335] [c4] [<c044cf74>] (get_card_status+0x0/0x94) from [<c044e2b4>] (mmc_blk_err_check+0x198/0x438)
[  193.168982] [c4]  r4:ddb37800
[  193.171917] [c4] [<c044e11c>] (mmc_blk_err_check+0x0/0x438) from [<c043f3a8>] (mmc_start_req+0x128/0x4f8)
[  193.181478] [c4] [<c043f280>] (mmc_start_req+0x0/0x4f8) from [<c044f020>] (mmc_blk_issue_rw_rq+0x104/0xafc)
[  193.191209] [c4] [<c044ef1c>] (mmc_blk_issue_rw_rq+0x0/0xafc) from [<c044fcc8>] (mmc_blk_issue_rq+0x2b0/0x884)
[  193.201175] [c4] [<c044fa18>] (mmc_blk_issue_rq+0x0/0x884) from [<c0450f58>] (mmc_queue_thread+0x120/0x1e4)
[  193.210913] [c4] [<c0450e38>] (mmc_queue_thread+0x0/0x1e4) from [<c00476f4>] (kthread+0xb4/0xc0)
[  193.219657] [c4] [<c0047640>] (kthread+0x0/0xc0) from [<c000e7d8>] (ret_from_fork+0x14/0x20)
[  193.228069] [c4]  r7:00000000 r6:00000000 r5:c0047640 r4:de957c10
```
```
[  193.377222] [c7] BUG: scheduling while atomic: mmcqd/0/1570/0x00000002
[  193.383398] [c7] Modules linked in: cdc_ether r8152 snd_usb_audio smsc95xx ax88179_178a usbnet snd_usbmidi_lib
[  193.393344] [c7] CPU: 7 PID: 1570 Comm: mmcqd/0 Tainted: G        W    3.10.9-g151daea-dirty #1
[  193.402048] [c7] Backtrace:
[  193.404887] [c7] [<c00123a4>] (dump_backtrace+0x0/0x114) from [<c00126e0>] (show_stack+0x20/0x24)
[  193.413750] [c7]  r6:00000007 r5:c1dc7c40 r4:00000000 r3:00000000
[  193.419810] [c7] [<c00126c0>] (show_stack+0x0/0x24) from [<c0621f20>] (dump_stack+0x20/0x28)
[  193.428243] [c7] [<c0621f00>] (dump_stack+0x0/0x28) from [<c061f918>] (__schedule_bug+0x50/0x68)
[  193.437009] [c7] [<c061f8c8>] (__schedule_bug+0x0/0x68) from [<c0625840>] (__schedule+0x6c4/0x76c)
[  193.445963] [c7]  r4:dd484380 r3:00000000
[  193.449917] [c7] [<c062517c>] (__schedule+0x0/0x76c) from [<c0625a58>] (schedule+0x40/0x80)
[  193.458264] [c7] [<c0625a18>] (schedule+0x0/0x80) from [<c062344c>] (schedule_timeout+0x16c/0x228)
[  193.467215] [c7] [<c06232e0>] (schedule_timeout+0x0/0x228) from [<c0624f0c>] (wait_for_common+0xd8/0x13c)
[  193.476749] [c7] [<c0624e34>] (wait_for_common+0x0/0x13c) from [<c0624f90>] (wait_for_completion+0x20/0x24)
[  193.486478] [c7] [<c0624f70>] (wait_for_completion+0x0/0x24) from [<c043e0f0>] (mmc_wait_for_req+0x70/0xec)
[  193.496184] [c7] [<c043e080>] (mmc_wait_for_req+0x0/0xec) from [<c043e1dc>] (mmc_wait_for_cmd+0x70/0x90)
[  193.505645] [c7]  r7:dd238000 r6:00000003 r5:ddbfc800 r4:dd223e38
[  193.511696] [c7] [<c043e16c>] (mmc_wait_for_cmd+0x0/0x90) from [<c044596c>] (__mmc_switch+0x90/0x198)
[  193.520909] [c7]  r6:dd238008 r5:00000001 r4:ddb37800
[  193.525924] [c7] [<c04458dc>] (__mmc_switch+0x0/0x198) from [<c0445aa0>] (mmc_switch+0x2c/0x34)
[  193.534617] [c7]  r6:dd238008 r5:00000001 r4:ddb37800
[  193.539635] [c7] [<c0445a74>] (mmc_switch+0x0/0x34) from [<c043ec8c>] (mmc_flush_cache+0x74/0xa0)
[  193.548515] [c7] [<c043ec18>] (mmc_flush_cache+0x0/0xa0) from [<c044fc1c>] (mmc_blk_issue_rq+0x204/0x884)
[  193.558045] [c7]  r5:dd1e8368 r4:ddb37800
[  193.562021] [c7] [<c044fa18>] (mmc_blk_issue_rq+0x0/0x884) from [<c0450f58>] (mmc_queue_thread+0x120/0x1e4)
[  193.571768] [c7] [<c0450e38>] (mmc_queue_thread+0x0/0x1e4) from [<c00476f4>] (kthread+0xb4/0xc0)
[  193.580530] [c7] [<c0047640>] (kthread+0x0/0xc0) from [<c000e7d8>] (ret_from_fork+0x14/0x20)
[  193.588932] [c7]  r7:00000000 r6:00000000 r5:c0047640 r4:de957c10
```
```
[  193.968210] [c7] BUG: scheduling while atomic: mmcqd/0/1570/0x00000002
[  193.974632] [c7] Modules linked in: cdc_ether r8152 snd_usb_audio smsc95xx ax88179_178a usbnet snd_usbmidi_lib
[  193.984574] [c7] CPU: 7 PID: 1570 Comm: mmcqd/0 Tainted: G        W    3.10.9-g151daea-dirty #1
[  193.993271] [c7] Backtrace:
[  193.996121] [c7] [<c00123a4>] (dump_backtrace+0x0/0x114) from [<c00126e0>] (show_stack+0x20/0x24)
[  194.005008] [c7]  r6:00000007 r5:c1dc7c40 r4:00000000 r3:00000000
[  194.011046] [c7] [<c00126c0>] (show_stack+0x0/0x24) from [<c0621f20>] (dump_stack+0x20/0x28)
[  194.019477] [c7] [<c0621f00>] (dump_stack+0x0/0x28) from [<c061f918>] (__schedule_bug+0x50/0x68)
[  194.028237] [c7] [<c061f8c8>] (__schedule_bug+0x0/0x68) from [<c0625840>] (__schedule+0x6c4/0x76c)
[  194.037182] [c7]  r4:dd484380 r3:00000000
[  194.041146] [c7] [<c062517c>] (__schedule+0x0/0x76c) from [<c0625a58>] (schedule+0x40/0x80)
[  194.049497] [c7] [<c0625a18>] (schedule+0x0/0x80) from [<c062344c>] (schedule_timeout+0x16c/0x228)
[  194.058434] [c7] [<c06232e0>] (schedule_timeout+0x0/0x228) from [<c0624f0c>] (wait_for_common+0xd8/0x13c)
[  194.067977] [c7] [<c0624e34>] (wait_for_common+0x0/0x13c) from [<c0624f90>] (wait_for_completion+0x20/0x24)
[  194.077697] [c7] [<c0624f70>] (wait_for_completion+0x0/0x24) from [<c043e0f0>] (mmc_wait_for_req+0x70/0xec)
[  194.087414] [c7] [<c043e080>] (mmc_wait_for_req+0x0/0xec) from [<c043e1dc>] (mmc_wait_for_cmd+0x70/0x90)
[  194.096867] [c7]  r7:c08b00c0 r6:00000005 r5:ddbfc800 r4:dd223d40
[  194.102926] [c7] [<c043e16c>] (mmc_wait_for_cmd+0x0/0x90) from [<c044cff4>] (get_card_status+0x80/0x94)
[  194.112313] [c7]  r6:dd223d9c r5:dd238350 r4:dd223d9c
[  194.117329] [c7] [<c044cf74>] (get_card_status+0x0/0x94) from [<c044e2b4>] (mmc_blk_err_check+0x198/0x438)
[  194.126975] [c7]  r4:ddb37800
[  194.129910] [c7] [<c044e11c>] (mmc_blk_err_check+0x0/0x438) from [<c043f3a8>] (mmc_start_req+0x128/0x4f8)
[  194.139473] [c7] [<c043f280>] (mmc_start_req+0x0/0x4f8) from [<c044f020>] (mmc_blk_issue_rw_rq+0x104/0xafc)
[  194.149192] [c7] [<c044ef1c>] (mmc_blk_issue_rw_rq+0x0/0xafc) from [<c044fcc8>] (mmc_blk_issue_rq+0x2b0/0x884)
[  194.159169] [c7] [<c044fa18>] (mmc_blk_issue_rq+0x0/0x884) from [<c0450f58>] (mmc_queue_thread+0x120/0x1e4)
[  194.168900] [c7] [<c0450e38>] (mmc_queue_thread+0x0/0x1e4) from [<c00476f4>] (kthread+0xb4/0xc0)
[  194.177650] [c7] [<c0047640>] (kthread+0x0/0xc0) from [<c000e7d8>] (ret_from_fork+0x14/0x20)
[  194.186064] [c7]  r7:00000000 r6:00000000 r5:c0047640 r4:de957c10
```
```
[  194.335418] [c5] BUG: scheduling while atomic: mmcqd/0/1570/0x00000002
[  194.341401] [c5] Modules linked in: cdc_ether r8152 snd_usb_audio smsc95xx ax88179_178a usbnet snd_usbmidi_lib
[  194.351338] [c5] CPU: 5 PID: 1570 Comm: mmcqd/0 Tainted: G        W    3.10.9-g151daea-dirty #1
[  194.360041] [c5] Backtrace:
[  194.362880] [c5] [<c00123a4>] (dump_backtrace+0x0/0x114) from [<c00126e0>] (show_stack+0x20/0x24)
[  194.371745] [c5]  r6:00000005 r5:c1db5c40 r4:00000000 r3:00000000
[  194.377804] [c5] [<c00126c0>] (show_stack+0x0/0x24) from [<c0621f20>] (dump_stack+0x20/0x28)
[  194.386248] [c5] [<c0621f00>] (dump_stack+0x0/0x28) from [<c061f918>] (__schedule_bug+0x50/0x68)
[  194.394999] [c5] [<c061f8c8>] (__schedule_bug+0x0/0x68) from [<c0625840>] (__schedule+0x6c4/0x76c)
[  194.403946] [c5]  r4:dd484380 r3:00000000
[  194.407910] [c5] [<c062517c>] (__schedule+0x0/0x76c) from [<c0625a58>] (schedule+0x40/0x80)
[  194.416259] [c5] [<c0625a18>] (schedule+0x0/0x80) from [<c0450fec>] (mmc_queue_thread+0x1b4/0x1e4)
[  194.425208] [c5] [<c0450e38>] (mmc_queue_thread+0x0/0x1e4) from [<c00476f4>] (kthread+0xb4/0xc0)
[  194.433960] [c5] [<c0047640>] (kthread+0x0/0xc0) from [<c000e7d8>] (ret_from_fork+0x14/0x20)
[  194.442373] [c5]  r7:00000000 r6:00000000 r5:c0047640 r4:de957c10
```
```
[  195.479547] [c4] BUG: scheduling while atomic: mmcqd/0/1570/0x00000002
[  195.486025] [c4] Modules linked in: cdc_ether r8152 snd_usb_audio smsc95xx ax88179_178a usbnet snd_usbmidi_lib
[  195.495967] [c4] CPU: 4 PID: 1570 Comm: mmcqd/0 Tainted: G        W    3.10.9-g151daea-dirty #1
[  195.504659] [c4] Backtrace:
[  195.507508] [c4] [<c00123a4>] (dump_backtrace+0x0/0x114) from [<c00126e0>] (show_stack+0x20/0x24)
[  195.516383] [c4]  r6:00000004 r5:c1dacc40 r4:00000000 r3:00000000
[  195.522432] [c4] [<c00126c0>] (show_stack+0x0/0x24) from [<c0621f20>] (dump_stack+0x20/0x28)
[  195.530868] [c4] [<c0621f00>] (dump_stack+0x0/0x28) from [<c061f918>] (__schedule_bug+0x50/0x68)
[  195.539650] [c4] [<c061f8c8>] (__schedule_bug+0x0/0x68) from [<c0625840>] (__schedule+0x6c4/0x76c)
[  195.548565] [c4]  r4:dd484380 r3:00000000
[  195.552539] [c4] [<c062517c>] (__schedule+0x0/0x76c) from [<c0625a58>] (schedule+0x40/0x80)
[  195.560898] [c4] [<c0625a18>] (schedule+0x0/0x80) from [<c062344c>] (schedule_timeout+0x16c/0x228)
[  195.569827] [c4] [<c06232e0>] (schedule_timeout+0x0/0x228) from [<c0624f0c>] (wait_for_common+0xd8/0x13c)
[  195.579382] [c4] [<c0624e34>] (wait_for_common+0x0/0x13c) from [<c0624f90>] (wait_for_completion+0x20/0x24)
[  195.589091] [c4] [<c0624f70>] (wait_for_completion+0x0/0x24) from [<c003fc54>] (flush_work+0xb4/0x140)
[  195.598372] [c4] [<c003fba0>] (flush_work+0x0/0x140) from [<c004194c>] (__cancel_work_timer+0x84/0x110)
[  195.607758] [c4]  r6:00000000 r5:000001d1 r4:ddbfc9c8
[  195.612756] [c4] [<c00418c8>] (__cancel_work_timer+0x0/0x110) from [<c00419f4>] (cancel_delayed_work_sync+0x1c/0x20)
[  195.623272] [c4]  r7:dd2381b4 r6:ddbfca04 r5:ddbfca00 r4:ddbfc800
[  195.629331] [c4] [<c00419d8>] (cancel_delayed_work_sync+0x0/0x20) from [<c04424a4>] (mmc_host_clk_hold+0x28/0x84)
[  195.639588] [c4] [<c044247c>] (mmc_host_clk_hold+0x0/0x84) from [<c043f5c0>] (mmc_start_req+0x340/0x4f8)
[  195.649051] [c4]  r6:dcddf6c8 r5:dd238074 r4:ddbfc800 r3:c045585c
[  195.655100] [c4] [<c043f280>] (mmc_start_req+0x0/0x4f8) from [<c044f020>] (mmc_blk_issue_rw_rq+0x104/0xafc)
[  195.664845] [c4] [<c044ef1c>] (mmc_blk_issue_rw_rq+0x0/0xafc) from [<c044fcc8>] (mmc_blk_issue_rq+0x2b0/0x884)
[  195.674825] [c4] [<c044fa18>] (mmc_blk_issue_rq+0x0/0x884) from [<c0450f58>] (mmc_queue_thread+0x120/0x1e4)
[  195.684542] [c4] [<c0450e38>] (mmc_queue_thread+0x0/0x1e4) from [<c00476f4>] (kthread+0xb4/0xc0)
[  195.693295] [c4] [<c0047640>] (kthread+0x0/0xc0) from [<c000e7d8>] (ret_from_fork+0x14/0x20)
[  195.701708] [c4]  r7:00000000 r6:00000000 r5:c0047640 r4:de957c10
```