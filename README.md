# zephyr-skills

面向 **Zephyr RTOS** 多厂商嵌入式开发（NXP / Espressif ESP32-S3 / ST STM32）的开放标准 Agent Skill（兼容 Antigravity、Claude Code、Codex、Cursor 等支持 `SKILL.md` 规范的工具）。

## 目录结构

```text
zephyr-skills/
├── SKILL.md                              # 核心入口（渐进加载、板卡选择、红线规则与索引）
├── tools/
│   └── serial_monitor.py                 # 字节透明串口抓取工具（UTF-8 中文无损，替代 grabserial）
└── references/
    ├── project-template.md               # 标准项目骨架（CMakeLists / VERSION / main.c / README）
    ├── build-and-flash.md                # 三厂商构建、烧录、SWD 调试与常见错误排查
    ├── devicetree-guide.md               # 设备树 Overlay、pinctrl 与 zephyr.dts 调试指南
    ├── peripheral-examples.md            # 多线程外设示例（GPIO/按键/UART/I2C/SPI/PWM/ADC）
    ├── architecture-ipc-lvgl.md          # 多线程 k_msgq 通信与 LVGL v9 显示指南
    ├── mcuboot-sysbuild.md               # MCUboot + Sysbuild + Shell + mcumgr SMP 完整指南
    ├── board-frdm-mcxn947.md             # NXP FRDM-MCXN947 硬件参考
    ├── board-esp32s3-devkitc.md          # Espressif ESP32-S3 DevKitC-1 (N32R16V) 硬件参考
    └── board-stm32.md                    # ST STM32 全系板卡参考与 pyocd 烧录
```

## 安装方式

### 方式一：通过 `skills` CLI 一键全局安装（推荐，支持 Antigravity / Claude Code / Codex / Cursor）

```bash
npx skills add zyq5428/zephyr-skills -g
```

### 方式二：手动复制安装

```bash
# 通用路径（Antigravity / Codex 等）
mkdir -p ~/.agents/skills/zephyr-skill
cp -r SKILL.md references tools ~/.agents/skills/zephyr-skill/

# 若仅用于 Claude Code，可复制到 ~/.claude/skills/zephyr-skill/
```

## 串口工具使用说明

`grabserial` 逐字节按 UTF-8 解码会丢弃中文字符；含中文日志时请使用内置的 `tools/serial_monitor.py`：

```bash
# 列出当前可用串口及 /dev/serial/by-id 映射
python3 tools/serial_monitor.py -l

# 按通配符抓取 5 秒（UTF-8 无损，stdout 字节透传）
python3 tools/serial_monitor.py -d '/dev/serial/by-id/usb-NXP_Semiconductors_MCU-LINK_FRDM-MCXN947*' -b 115200 -e 5
```
