# PD2417 Kernel Port — iQOO Z9 Turbo+

从 OriginOS 6 / Android 16 官方 OTA `payload.bin` 提取的**内核移植核心产物**：板级设备树、vivo/MTK 驱动模块、GKI 内核 Image、原始 dtb。

## 设备信息

| 项 | 值 |
|---|---|
| 型号 | PD2417 / V2417A (iQOO Z9 Turbo+) |
| SoC | MediaTek Dimensity 9300+ (MT6989 / MT6989T) |
| 内核 | 6.1.145-android14-11 (GKI android14-6.1) |
| 系统 | OriginOS 6 / Android 16 |

## 仓库内容

```
dts/      板级设备树（dtc 反编译）
dtb/      原始设备树 blob
kernel/   解压后的 arm64 GKI 内核
modules/  305 个 vivo/MTK vendor DLKM 驱动模块 + 加载清单
```

### dts/
- `PD2417_vendor_boot.dts` — 主设备树，`model = "MT6989"`，`compatible = "mediatek,MT6989"`，16503 行
- `PD2417_dtbo.dts` — 板级 overlay，12992 行，含 314 处 vivo/iqoo 定制

### dtb/
- `dtbo_0.dtb` — 从 `dtbo.img` 提取
- `vendor_boot.dtb` — vendor_boot 中的 dtb 段（实为 dtbo 容器，magic `0xd7b7ab1e`）
- `vendor_boot_0.dtb` — 从上述容器解出的真实 FDT（magic `0xd00dfeed`）

### kernel/
- `boot_kernel.Image` — 解压后的 arm64 GKI 内核，36.9 MB，magic `ARMd`（偏移 56）

### modules/
- 305 个 `.ko`：涵盖 `clk-mt6989*`、`cmdq-platform-mt6989`、`ccci_*`、`mtk-dvfsrc*`、`mtk-mmdvfs*`、`mtk-scpsys*`、`panel-*`、`vfcs-*`（充电）、`vivo_*`、`wlan_drv_gen4m_6989_6639`、`ise-trusty*`（TEE）等
- 加载清单：`modules.load`、`modules.dep`、`modules.alias`、`modules.softdep`、`modules.load.recovery`
- 原始路径：vendor_boot ramdisk 的 `/lib/modules/6.1-gki/`
- 注：ramdisk 另含一套近似的 `/lib/modules/` 根级副本（同名、加载顺序一致，仅构建签名/填充相差数十字节），已省略，保留规范的 `6.1-gki` 完整集。

## 提取方法

1. `payload-dumper-go` 解 OTA `payload.bin` → 各分区 `.img`
2. Python 解析 boot / vendor_boot（header v4）与 dtbo 容器
3. LZ4 legacy 解压内核 → `boot_kernel.Image`
4. cpio newc 解包 vendor ramdisk → `.ko` 模块
5. `dtc` 反编译 dtb → dts

## 移植说明

- 本仓库只含**设备树 / 驱动模块 / GKI 内核 / dtb**，不含完整可编译内核源码树。
- GKI 基源码：AOSP common `android14-6.1`（6.1.145）；MTK 平台模块源码可参考 `OnePlusOSS/android_kernel_modules_and_devicetree_oneplus_mt6989`。
- 模块 vermagic 需与目标内核 KMI 匹配（`6.1.145-android14-11`）。

## 许可 / 注意

- dts、`.ko`、内核 Image 为 GPL-2.0 衍生作品。
- 含 vivo / MediaTek 专有固件成分，**仅供个人研究备份，请勿公开再分发**。