### Enabling Linux Fault Injection Capabilities Infrastructure
```
make ARCH=arm odroidxu3_defconfig
make ARCH=arm menuconfig
```
1. Under `Kernel hacking`, enable `Fault-injection framework with built-in option`. (press 'y')
2. Enable `Debugfs entries for fault-injection capabilities` that show up when you do step 1.

The above setting defines `CONFIG_FAULT_INJECTION_DEBUG_FS`.

### Hang Experiment

http://caplab.snu.ac.kr/chjej202/Fault_Injection_kernel/commit/719de0afad049a39b0649aa0d05d93971f8b44b0
is the **first** commit that modifies existing kernel.

The modified file is `drivers/mmc/core/core.c`.

```c
#ifdef CONFIG_FAULT_INJECTION_DEBUG_FS
static DECLARE_FAULT_ATTR(hang_fault_attr);
static int __init hang_fault_init(void)
{
	fault_create_debugfs_attr("hang_fault", NULL, &hang_fault_attr);
	return 0;
}
late_initcall(hang_fault_init);
#endif
```
You'll have `hang_fault` directory created under `/sys/kernel/debug` at boot time.
```c
void mmc_request_done(struct mmc_host *host, struct mmc_request *mrq)
{
#ifdef CONFIG_FAULT_INJECTION_DEBUG_FS
	if (should_fail(&hang_fault_attr, 0))
		return;
#endif
...
}
```
Now you can inject fault by `echo 100 > /sys/kernel/debug/hang_fault/probability`.

If you perform some commands that access mmc device after injecting fault, you'll see the "D" state in `ps`.
```
# rm /data/zImage-dtb &
# cp /storage/sdcard0/zImage-dtb /data/zImage-dtb &
# ps
...
root      3947  3868  1244   436   c012da00 b6e849f0 D rm
root      3958  2     0      0     c004359c 00000000 S kworker/u16:0
root      3962  3868  1248   452   c012da00 b6efb3a8 D cp
root      3966  3868  1248   472   00000000 b6f79318 R ps
#
```
### Emulating Erroneous Response

http://caplab.snu.ac.kr/chjej202/Fault_Injection_kernel/commit/151daead57522ca5f0feba8664d025c611d5fee8
is the **second** commit that modifies the existing kernel. 
The modified file is `drivers/mmc/card/block.c`.
You'll have `artificial_fault` directory created under `/sys/kernel/debug` at boot time.

If you want to see the retrying behavior of the `mmcqd` after receiving erroneous response,
```
# echo 5 > /sys/kernel/debug/artificial_fault/times // times <= 5
# echo 100 > /sys/kernel/debug/artificial_fault/probability`
```
If you want to kill the kernel, repeat the following fault injection setting.
```
# echo 6 > /sys/kernel/debug/artificial_fault/times // times >= 6
# echo 100 > /sys/kernel/debug/artificial_fault/probability`
```