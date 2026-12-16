# MCUboot + Sysbuild + mcumgr 指南

> 适用于 NXP / Espressif / STM32 三厂商。启用 MCUboot 后，**每次构建都必须加 `--sysbuild`**，否则只编应用不编 Bootloader，烧录后无引导程序。

---

## 1. 项目文件结构

```text
<项目名>/
├── sysbuild.conf               # ★ Sysbuild 入口：启用 MCUboot、模式与签名密钥路径
├── prj.conf                    # 应用配置（Shell + mcumgr 等）
├── boards/
│   └── <板名>.overlay          # 应用层分区定义 + zephyr,code-partition
├── sysbuild/
│   ├── mcuboot.conf            # MCUboot 子镜像 Kconfig（串口恢复 / 签名算法）
│   └── mcuboot.overlay         # MCUboot 子镜像设备树（升级 UART + Flash 分区）
└── root-rsa-2048.pem           # (可选) 项目专用签名密钥
```

---

## 2. Overwrite-Only 升级流程（4 步）

```text
① image upload <app>/build/<app>/zephyr/zephyr.signed.bin
   └→ 将新固件写入 slot1，不影响 slot0 正在运行的固件
② image test <hash>
   └→ 将 slot1 标记为 pending（下次启动尝试运行）
③ reset
   └→ MCUboot 检测到 slot1 为 pending → 覆盖复制到 slot0 → 启动新固件
④ image confirm
   └→ 新固件运行后确认有效（overwrite-only 下有时自动确认，显式执行更稳妥）
```

---

## 3. Flash 分区布局与配置模板

### 典型分区布局（NXP / STM32）

```text
内部 Flash:                         外部 NOR Flash（可选，如 FlexSPI）:
┌──────────────────┐ 起始地址        ┌──────────────────┐ 起始地址
│ boot_partition   │ 64KB           │ slot1_partition  │ (升级暂存 image-1)
├──────────────────┤                └──────────────────┘
│ slot0_partition  │ (运行 image-0)
└──────────────────┘
```

> **ESP32-S3 差异**：分区由 Espressif 分区文件定义（板级默认 `<espressif/partitions_0x0_amp.dtsi>`）。N32R16V 模组使用 MCUboot 时在 overlay 中改包含 `<espressif/partitions_0x0_amp_32M.dtsi>`，编译同样必须加 `--sysbuild`。

### `sysbuild.conf`

```ini
SB_CONFIG_BOOTLOADER_MCUBOOT=y
SB_CONFIG_MCUBOOT_MODE_OVERWRITE_ONLY=y

# ★ 项目专用签名密钥：必须在 sysbuild.conf 中用 SB_CONFIG_ 前缀设置
SB_CONFIG_BOOT_SIGNATURE_KEY_FILE="${APP_DIR}/root-rsa-2048.pem"
```

> **关键规则**：密钥路径必须在 `sysbuild.conf` 中通过 `SB_CONFIG_BOOT_SIGNATURE_KEY_FILE` 设置，不能只在 `sysbuild/mcuboot.conf` 中设置 `CONFIG_BOOT_SIGNATURE_KEY_FILE`（会被 `.config.sysbuild` 覆盖）。

### `sysbuild/mcuboot.conf`（串口恢复 + 无按键防砖方案）

```ini
# === 串口恢复模式（应急恢复通道） ===
CONFIG_MCUBOOT_SERIAL=y
CONFIG_BOOT_SERIAL_UART=y
CONFIG_UART_CONSOLE=n

# 无按键方案：无有效应用程序时自动进入串口恢复（防砖保护）
CONFIG_BOOT_SERIAL_ENTRANCE_GPIO=n
CONFIG_BOOT_SERIAL_NO_APPLICATION=y

# 签名算法 RSA-2048
CONFIG_BOOT_SIGNATURE_TYPE_RSA=y
CONFIG_BOOT_SIGNATURE_TYPE_RSA_LEN=2048

# 自动计算扇区数（避免手动值与 AUTO 依赖冲突）
CONFIG_BOOT_MAX_IMG_SECTORS_AUTO=y
```

### `sysbuild/mcuboot.overlay`

```dts
/ {
	chosen {
		zephyr,uart-mcumgr = &<升级UART节点>;  /* 升级/恢复通道 */
	};
};

&flash0 {
	partitions {
		compatible = "fixed-partitions";
		#address-cells = <1>;
		#size-cells = <1>;

		boot_partition: partition@0 {
			label = "mcuboot";
			reg = <0x00000000 0x10000>;
			read-only;
		};

		slot0_partition: partition@10000 {
			label = "image-0";
			reg = <0x00010000 0x...>;
		};

		/* Overwrite-Only 同样需要 slot1_partition（可放内部或外部 Flash） */
	};
};
```

### 应用层 `boards/<板名>.overlay` 必选项

1. **必须包含 `zephyr,code-partition = &slot0_partition;`**，否则 `FLASH_LOAD_OFFSET=0x0`，应用会覆盖 MCUboot 导致 HardFault：
   ```dts
   / {
   	chosen {
   		zephyr,code-partition = &slot0_partition;
   	};
   };
   ```
2. **应用层与 MCUboot 两处 overlay 都必须包含 Flash 分区定义**（两个镜像独立编译，签名阶段需要 `slot0_partition`，Overwrite-Only 还需要 `slot1_partition`）。
3. 若启用 GPIO 按键触发串口恢复，`mcuboot_button0` 必须引用板级已有 GPIO 节点。

---

## 4. 签名密钥生成

```bash
# 生成 RSA-2048 密钥对（依赖: intelhex cbor2 pyyaml cryptography，venv 内通常已装）
python /home/hero/zephyrproject/bootloader/mcuboot/scripts/imgtool.py keygen -t rsa-2048 -k <项目>/root-rsa-2048.pem
```

> 开发阶段可临时使用 `bootloader/mcuboot/root-rsa-2048.pem`，生产环境必须使用项目专用密钥且不要提交私钥到公开仓库。

---

## 5. 应用层 Shell + mcumgr（SMP over Shell）配置

```ini
# prj.conf
CONFIG_GPIO=y
CONFIG_LOG=y
CONFIG_SHELL=y

# === mcumgr SMP 协议 — 通过 Shell 传输层共用 UART（与日志无冲突） ===
CONFIG_NET_BUF=y
CONFIG_ZCBOR=y
CONFIG_BASE64=y
CONFIG_CRC=y
CONFIG_MCUMGR=y
CONFIG_MCUMGR_TRANSPORT_SHELL=y
CONFIG_MCUMGR_GRP_IMG=y    # 镜像管理（查看/上传固件）
CONFIG_MCUMGR_GRP_OS=y     # OS 管理（复位/回显等）
CONFIG_MCUMGR_GRP_SHELL=y  # 远程执行 Shell 命令
```

> **Kconfig 命名提醒**：mcumgr 管理组前缀为 `CONFIG_MCUMGR_GRP_XXX`（不是 `MCUMGR_CMD_XXX`）。

---

## 6. 常见错误排查

| 错误 | 原因 | 解决 |
|------|------|------|
| 烧录后 HardFault / 覆盖 MCUboot | 应用 overlay 缺 `zephyr,code-partition`（`FLASH_LOAD_OFFSET=0x0`） | 应用 overlay 的 `chosen` 中添加 `zephyr,code-partition = &slot0_partition;` |
| 烧录后应用不启动 | 未加 `--sysbuild` / 未签名 / 密钥不一致 | 确认使用 `--sysbuild` 编译、上传 `.signed.bin`、密钥一致 |
| `required nodelabel not found: slot0_partition` | 缺少分区定义 | 在应用与 MCUboot 两处 overlay 添加 `fixed-partitions` |
| `required nodelabel not found: slot1_partition` | Overwrite-Only 同样需要 `slot1_partition` | 两处 overlay 均定义 `slot1_partition` |
| `BOOT_MAX_IMG_SECTORS was assigned but got ''` | 手动值与 AUTO 冲突 | 改用 `CONFIG_BOOT_MAX_IMG_SECTORS_AUTO=y` |
| `Serial recovery button must be declared as mcuboot_button0` | 启用了 GPIO 恢复入口但缺少按键别名 | 无按键方案设 `CONFIG_BOOT_SERIAL_ENTRANCE_GPIO=n`；按键方案引用板级已有按键节点 |
| `MCUMGR (=n)` 警告 | 缺少依赖项 | `prj.conf` 添加 `CONFIG_NET_BUF=y` + `CONFIG_ZCBOR=y` + `CONFIG_BASE64=y` + `CONFIG_CRC=y` |
| `MCUMGR_CMD_IMG_MGMT` undefined | 旧版/错误符号名 | 改为 `CONFIG_MCUMGR_GRP_IMG=y` |
| 自定义签名密钥不生效 | 写在 `mcuboot.conf` 中被 sysbuild 覆盖 | 在 `sysbuild.conf` 用 `SB_CONFIG_BOOT_SIGNATURE_KEY_FILE` 指定 |

## 官方参考文档（本机路径）

- MCUboot Zephyr 移植：`/home/hero/zephyrproject/bootloader/mcuboot/docs/readme-zephyr.md`
- Sysbuild 文档：`/home/hero/zephyrproject/zephyr/share/sysbuild/sysbuild.rst`
- Shell 文档：`/home/hero/zephyrproject/zephyr/docs/services/shell/index.rst`
