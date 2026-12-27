# chirunoneko_gki_android13-5.15_fix_patches_public

适用于 android13-5.15 GKI 内核（高通 SM8550 / 小米机型）的修复补丁，共 4 个。来自 [ChirunoNeko](https://github.com/NikoRurQwQRuaaMeow) 内核，在原生 AOSP 分支上也能直接使用。

| # | 标题 | 解决的问题 |
|---|---|---|
| 0001 | drm: Remove drm_atomic_check | 部分设备开机显示异常 / 无法正常亮屏 |
| 0002 | ANDROID: Remove the kmi check to bypss build error | 不用谷歌官方编译工具和对应 clang 版本时编译报错 |
| 0003 | Revert "UPSTREAM: usb: dwc3: Issue core soft reset before enabling run/stop" | 开 USB 网络共享（RNDIS）时内核崩溃重启 |
| 0004 | usb: dwc3: gadget: Keep vendor kretprobe targets out of line | 同上，让高通 dwc3 驱动的钩子能正常挂上 |

## 适用基线

- AOSP `android13-5.15-lts`（`5.15.227`，`cb2c70971551`）
- 4 个补丁在这个基线上可以直接 `git am`，改动的文件都编译通过（clang r596125）。
- 更早的 android13-5.15 版本通常也能用：只要内核里有 `dwc3_gadget_soft_connect()` 做软复位（2022 年起就有），USB 共享网络崩溃的问题就同样存在。

## 使用

```bash
cd /path/to/kernel/common
git am /path/to/chirunoneko_gki_android13-5.15_fix_patches_public/patches/*.patch
```

4 个补丁互不依赖，可以只挑需要的打。0003 和 0004 建议一起用。

---

## 0001：开机显示异常（drm）

LTS 合进来的 `drm_atomic_check_valid_clones()` 会检查同一个 CRTC 上的 encoder 组合是否在 `possible_clones` 允许的范围内，不在就返回 `-EINVAL`。部分设备上，厂商显示驱动（如高通 msm_drm）的 encoder 组合过不了这项检查，modeset 被拒绝，开机后显示异常。

补丁去掉了这项检查，`drm_atomic_helper_check_modeset()` 恢复成合入前的行为。

## 0002：非官方工具链编译报错（check_defconfig）

`build.config.gki` 里的 `POST_DEFCONFIG_CMDS="check_defconfig"` 会在生成 `.config` 之后，逐项核对它和 `gki_defconfig` 是否一致。不用谷歌官方的编译工具和配套 clang 版本时，部分选项取决于编译器支持哪些功能，生成的 `.config` 会和 defconfig 对不上，于是直接报错退出。

补丁把 `POST_DEFCONFIG_CMDS` 清空，跳过这一步核对。它不影响 KMI，也不影响生成的内核本身。

## 0003 + 0004：USB 网络共享（RNDIS）死机重启

### 现象

开 USB 网络共享时手机直接重启。只有 **RNDIS** 协议会出事，**NCM** 不受影响。重启前最后的内核日志：

```
dwc3 a600000.dwc3: request 0000000000000000 was not queued to ep0out
RNDIS_IPA NetDev pipes were connected
ipa_usb_notify_cb: Set net_ready_trigger
arm-smmu 15000000.apps-smmu: Unhandled arm-smmu context fault from a600000.dwc3!
arm-smmu 15000000.apps-smmu: FAR    = 0x0000000000000000
arm-smmu 15000000.apps-smmu: FSR    = 0x40000402 [TF W SS ]
kernel BUG at drivers/iommu/arm/arm-smmu/arm-smmu.c:968!
Kernel panic - not syncing: Oops - BUG: Fatal exception
```

USB 控制器往 **IOVA 0** 写数据，SMMU 报翻译错误，高通的 arm_smmu 驱动遇到这种错误直接 `BUG()`。

### 原因

高通平台的 RNDIS 共享走的是 GSI 硬件加速通道（`usb_f_gsi` + IPA）。这条通道用 dwc3 的额外事件缓冲区 `GEVNTADR(1..n)`，这些缓冲区的地址由厂商预编译模块 `dwc3-msm.ko` 写入。NCM 走普通的软件路径，不用 GSI，所以没事。

1. AOSP 带有 `a0b5d22b0448`（"usb: dwc3: Issue core soft reset before enabling run/stop"）。它让 `dwc3_gadget_soft_connect()` 每次 pullup 都先做一次控制器软复位（`DCTL.CSftRst`），然后只重新写入 0 号事件缓冲区。
2. 软复位会把 GSI 用的事件缓冲区地址寄存器一起清成 0。
3. 原厂内核上，`dwc3-msm.ko` 在 `__dwc3_gadget_start` 上挂了 kretprobe，会在这里把 GSI 事件缓冲区地址重新写回去（反汇编 5.15 版 `dwc3-msm.ko` 可以看到，`entry___dwc3_gadget_start` 会发出 `DWC3_GSI_EVT_BUF_SETUP`）。
4. 开了 LTO 的内核会把 `__dwc3_gadget_start` 内联掉，符号消失，开机日志里会看到：
   ```
   register_kretprobe failed for __dwc3_gadget_start, returned -2
   register_kretprobe failed for dwc3_gadget_conndone_interrupt, returned -2
   register_kretprobe failed for dwc3_gadget_init_in_endpoint, returned -2
   register_kretprobe failed for dwc3_gadget_init_out_endpoint, returned -2
   ```
5. 结果是切到 RNDIS 时软复位清掉了地址，没有人写回去，IPA 一启动通道，控制器就往地址 0 写。

### 修复

- **0003**（Juhyung Park）：回退软复位。`dwc3_gadget_soft_connect()` 不再做 `CSftRst`，GSI 事件缓冲区地址不会被清掉。单独这一个就能修好这个崩溃。
- **0004**：给 `__dwc3_gadget_start`、`dwc3_gadget_run_stop`、`dwc3_gadget_conndone_interrupt`、`dwc3_gadget_init_in_endpoint`、`dwc3_gadget_init_out_endpoint` 加 `noinline`，让高通的钩子能挂上（`run_stop` 钩子在断开时停止传输、清理 GSI 事件缓冲区；conndone 钩子负责按连接速率配置 DBM/GSI）。
  - ThinLTO 会把跨模块引用的 static 函数改名成 `xxx.llvm.<hash>`，而 kallsyms 只去掉 CFI 的 `$` 后缀，不去掉 `.llvm.`，所以只加 `noinline` 还不够。补丁同时把 `__dwc3_gadget_start` 和 `dwc3_gadget_run_stop` 改成非 static，保证它们在 kallsyms 里是原名。
  - 验证方法：`System.map` 里应该能看到 `T __dwc3_gadget_start` 和 `T dwc3_gadget_run_stop`，并且开机日志里不再有这 5 个函数的 `register_kretprobe failed`。`trace_dwc3_*` 和 `ffs_*` 的失败可以忽略。

dwc3 核心是内置在内核里的，不导出符号，所以这两个补丁都不影响 KMI，`Module.symvers` 不变。

### 实测

2026-12-27 在 ishtar（小米 13 Ultra）上临时引导测试，内核是带 0003 和 0004 的 ChirunoNeko 5.15.227：

- RNDIS 开关 5 轮，每轮都正常连上，没有重启。
- 经 `rndis0` 双向传输约 1 GB（约 300 / 350 Mbit/s），没有 SMMU 报错。
- 还没测：手动拔插线、fuxi（小米 13）。

### 更新记录

- 2026-12-27：更新 0004。旧版会让 ThinLTO 把 `dwc3_gadget_run_stop` 改名，高通挂在它上面的钩子因此失效（开机日志里有 `register_kretprobe failed for dwc3_gadget_run_stop, returned -2`）。**已经打过旧版 0004 的请换成新版。**

## 来源与许可

- 0001、0002、0004：NikoRurQwQRuaaMeow
- 0003：Juhyung Park（`Change-Id: I217429411fb6df251882a7648a7af43f6b0f9955`）

和 Linux 内核一样，按 GPL-2.0 发布。
