---
name: zephyr-skill
description: >-
  Develop, configure, build, flash, and debug Zephyr RTOS applications on the local WSL2 Linux
  workspace across NXP (FRDM-MCXN947), Espressif (ESP32-S3 DevKitC-1 N32R16V), and ST (STM32
  Nucleo/WeAct/Blackpill) boards. Use this skill whenever the user mentions Zephyr, west,
  prj.conf, Kconfig, devicetree, overlay, dts, MCUboot, sysbuild, mcumgr, LVGL, k_msgq,
  frdm_mcxn947, esp32s3_devkitc, nucleo_*, blackpill, or Zephyr peripheral drivers
  (GPIO/UART/I2C/SPI/PWM/ADC/WiFi/BLE) and serial monitoring.
---

# Zephyr RTOS 开发技能（NXP / ESP32 / STM32）

面向本机 WSL2 Linux 工作区 `/home/hero/zephyrproject`（Zephyr 4.4.2），支持 **NXP（FRDM-MCXN947）、Espressif（ESP32-S3 DevKitC-1 N32R16V）、ST（STM32 全系）** 三大厂商。

## 1. 本机环境速查

| 参数 | 值 |
|------|-----|
| 操作系统 | WSL2 Ubuntu Linux（所有命令一律用 **bash**，不用 PowerShell） |
| West 工作区 | `/home/hero/zephyrproject`（Zephyr 4.4.2） |
| Python 虚拟环境 | `/home/hero/zephyrproject/.venv`（含 `west` / `esptool` / `pyocd` / `linkserver` / `pyserial`） |
| Zephyr SDK | `/home/hero/zephyr-sdk-1.0.1`（`ZEPHYR_TOOLCHAIN_VARIANT=zephyr`，含 ARM + Xtensa ESP32-S3） |
| STM32 烧录提示 | 本机**未安装** `STM32CubeProgrammer`，STM32 一律使用 `west flash --runner pyocd` |

---

## 2. 开工第一步：确定目标板卡与厂商

目标板卡决定 `-b` 参数、`boards/<板名>.overlay` 文件名、烧录 runner 与设备树来源。按优先级判断，**无法确定时直接询问用户，不要猜测**：

1. 用户显式提到的厂商 / 板型（如 `mcxn947`、`esp32s3`、`nucleo_f103rb`）
2. 项目 `boards/*.overlay` 文件名（规则：目标板名中的 `/` 替换为 `_`）
3. 项目 `README.md` 记载的板型号
4. 已有 `build/zephyr/.config` 中的 `CONFIG_BOARD`

### 三厂商核心差异速查

| 厂商 | 代表构建目标（`-b`） | 默认 / 本机烧录命令 | 串口监视 | 板卡参考 |
|------|----------------------|---------------------|----------|----------|
| **NXP** | `frdm_mcxn947/mcxn947/cpu0` | `west flash`（Linkserver） | 见下方串口 SOP（Flexcomm4） | [board-frdm-mcxn947.md](./references/board-frdm-mcxn947.md) |
| **Espressif** | `esp32s3_devkitc/esp32s3/procpu` | `west flash --esp-device /dev/ttyUSB0` | `west espressif monitor -p /dev/ttyUSB0` | [board-esp32s3-devkitc.md](./references/board-esp32s3-devkitc.md) |
| **ST** | `nucleo_f103rb` / `blackpill_f401cc` 等 | `west flash --runner pyocd` | `python -m serial.tools.miniterm /dev/ttyACM0 115200` | [board-stm32.md](./references/board-stm32.md) |

- 查可用板卡：`west boards | grep -iE "mcxn947|esp32s3|stm32|nucleo|weact"`
- **ESP32-S3 N32R16V 必看**：板级默认按 8MB Flash 无 PSRAM 编译；N32R16V（32MB Flash + 16MB PSRAM）**必须在 overlay 中 `#include <espressif/esp32s3/esp32s3_wroom_n32r16.dtsi>`**，且**绝对禁止使用 GPIO35/36/37**（Octal SPI 内部占用）。环境验证请用 `hello_world`，不要直接用 `blinky`（板级无 `led0` 别名）。
- **MCX-N947 必看**：CPU1 不能独立启动，必须由 CPU0 经 sysbuild 拉起。

---

## 3. 构建、烧录与串口 SOP

每次执行 `west` 前**必须先激活虚拟环境**（禁止绕过 `west` 直接调用 `gcc`/`esptool.py`/`openocd`，调试用 `west debug`）：

```bash
# 常规完整构建
cd /home/hero/zephyrproject && source .venv/bin/activate && west build -p always -b <目标板名> <应用目录>

# ★ MCUboot 多镜像构建：若 prj.conf 含 CONFIG_BOOTLOADER_MCUBOOT=y 或 sysbuild.conf 含 SB_CONFIG_BOOTLOADER_MCUBOOT=y，必须加 --sysbuild
cd /home/hero/zephyrproject && source .venv/bin/activate && west build -p always -b <目标板名> --sysbuild <应用目录>

# Kconfig 菜单配置
cd /home/hero/zephyrproject && source .venv/bin/activate && west build -b <目标板名> -t menuconfig <应用目录>
```

### 串口监视（含中文 / UTF-8 无损方案）

> ⚠️ **`grabserial` 已知缺陷**：`grabserial` 逐字节 `decode("utf8","ignore")`，会静默吞掉所有中文/非 ASCII 字节。
> **只要输出可能包含中文或二进制字节，一律使用本技能自带的字节透明工具 [tools/serial_monitor.py](./tools/serial_monitor.py)**（支持 `-d` 通配符、`-b` 波特率、`-e` 定时退出、`-o` 原始落盘、`-l` 列出串口）：

```bash
# 使用本技能目录下的 tools/serial_monitor.py（替换为实际技能路径）
/home/hero/zephyrproject/.venv/bin/python3 <skill_dir>/tools/serial_monitor.py \
    -d '/dev/serial/by-id/usb-NXP_Semiconductors_MCU-LINK_FRDM-MCXN947*' -b 115200 -e 5
```

> 注：NXP `west flash`（Linkserver, `reset=False`）后应用连续打印两次 boot banner 属正常现象；详见 [build-and-flash.md](./references/build-and-flash.md)。

---

## 4. 必须遵守的架构与代码红线

### 不可妥协的工程红线
1. **严禁修改官方源码目录**：绝对禁止改动 `zephyr/`、`modules/`、`tools/`、`bootloader/`，所有硬件适配一律放在应用目录（`boards/*.overlay`、自定义驱动、应用 Kconfig）。
2. **仅使用 Zephyr 原生驱动 API**：禁用厂商 HAL（ESP-IDF / ST HAL / MCUXpresso SDK）。
3. **设备树优先，绝不猜引脚**：外设与引脚复用必须查目标板实际 `.dtsi` / `*-pinctrl.dtsi`，通过 `.overlay` 与 `DT_*` 宏引用。
4. **输出绝对完整的代码**：严禁使用省略号；核心代码附中文注释，格式 `/* [初始化/配置/检查/操作/设备树] 说明 */`。

### 项目结构与编码规范（新建项目详见 [project-template.md](./references/project-template.md)）
5. **`main.c` 严禁写业务逻辑**：`int main(void)`（GCC 14+ 禁止 `void main`）只做两件事——① `LOG_INF("应用启动完成, Board: %s", CONFIG_BOARD)`；② `k_sleep(K_FOREVER)`（不要用 `k_msleep(K_FOREVER)`）。
6. **一类功能 = 一个独立线程文件 = 一个 `K_THREAD_DEFINE`**：如 `src/led_thread.c`、`src/sensor_thread.c`；线程入口签名必须为 `void xxx_thread_entry(void *p1, void *p2, void *p3)`；栈大小与优先级 `#define` 紧放在 `K_THREAD_DEFINE` 之前。
7. **线程间通信一律用 `k_msgq`**：禁止 `mutex + 全局变量`。在 `include/*_msgq.h` 定义结构体与 `extern struct k_msgq`，慢数据深度 `5~10`，快数据深度 `1`（keep-latest）；格式化 `%f` 时必须在 `prj.conf` 启用 `CONFIG_PICOLIBC_IO_FLOAT=y`。
8. **必备项目文件**：
   - `VERSION`：必须包含 `VERSION_TWEAK` 字段（GCC 14+ 强制要求）；
   - `README.md`：必须包含板型号、目标、编译/烧录/接线/运行说明；
   - `Kconfig`（如有自定义配置）：必须包含 `source "Kconfig.zephyr"`。

---

## 5. 按需加载参考文档（Progressive Disclosure）

不要凭记忆猜测细节；遇到对应主题时，**按需读取**以下参考文件：

| 任务场景 | 参考文件 |
|----------|----------|
| 新建项目完整模板（`CMakeLists.txt` / `VERSION` / `main.c` / `README.md`） | [references/project-template.md](./references/project-template.md) |
| 三厂商完整构建、烧录、SWD 调试、产物说明与报错排查表 | [references/build-and-flash.md](./references/build-and-flash.md) |
| 设备树（`.overlay`）、pinctrl 规则与 `zephyr.dts` 调试方法 | [references/devicetree-guide.md](./references/devicetree-guide.md) |
| 外设代码（GPIO / 按键 / UART / I2C / SPI / PWM 纳秒陷阱 / ADC） | [references/peripheral-examples.md](./references/peripheral-examples.md) |
| `k_msgq` 生产者/消费者架构与 LVGL v9 显示配置（`lv_timer_handler` / `lv_screen_active`） | [references/architecture-ipc-lvgl.md](./references/architecture-ipc-lvgl.md) |
| MCUboot + Sysbuild + Shell + mcumgr SMP 完整配置与报错表 | [references/mcuboot-sysbuild.md](./references/mcuboot-sysbuild.md) |
| NXP FRDM-MCXN947 硬件参数、双核与串口 | [references/board-frdm-mcxn947.md](./references/board-frdm-mcxn947.md) |
| Espressif ESP32-S3 DevKitC-1（N32R16V / WiFi / BLE / 引脚限制） | [references/board-esp32s3-devkitc.md](./references/board-esp32s3-devkitc.md) |
| ST STM32 全系板卡识别、`pyocd` 烧录与常见错误 | [references/board-stm32.md](./references/board-stm32.md) |
| 字节透明串口抓取脚本（UTF-8 无损，替代 `grabserial`） | [tools/serial_monitor.py](./tools/serial_monitor.py) |

---

## 6. 交付前验证清单

完成代码编写、构建或烧录后，务必核验以下关键点：

- [ ] 目标板名、overlay 文件名、烧录 runner 与用户板卡完全匹配
- [ ] 未改动 `zephyr/`、`modules/`、`tools/`、`bootloader/` 任何文件
- [ ] `VERSION` 含 `VERSION_TWEAK`、`main()` 返回 `int` 且无业务逻辑、存在完整 `README.md`
- [ ] 若开启 MCUboot：已用 `--sysbuild` 编译、应用 overlay 含 `zephyr,code-partition = &slot0_partition;`、密钥写在 `sysbuild.conf`
- [ ] 构建通过后，必要时检查 `build/zephyr/zephyr.dts` 与 `build/zephyr/.config` 确认外设节点 `status = "okay"` 与 Kconfig 生效
- [ ] 烧录后通过 [tools/serial_monitor.py](./tools/serial_monitor.py) 或板卡对应监视器验证串口启动日志正常
