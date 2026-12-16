# Zephyr 多线程架构、消息队列（`k_msgq`）与 LVGL v9 指南

> 遵循本技能核心架构：`main.c` 只打印板卡信息并永久休眠，每类业务拆分为独立线程文件（`K_THREAD_DEFINE`），线程间统一使用 `k_msgq` 通信。

---

## 1. 线程间通信 — 消息队列（`k_msgq`）

**推荐 `k_msgq`**，不推荐 `mutex + 全局变量`（易死锁、耦合高、无背压）。

```text
生产者线程 (Producer)               消费者线程 (Consumer)
  sensor_a_thread → sensor_a_msgq →┐
  sensor_b_thread → sensor_b_msgq →├→ lv_timer (100ms) / 消费线程
                                   ┘
```

### 第 1 步：定义消息类型与 extern 声明（`include/app_msgq.h`）

```c
#ifndef APP_MSGQ_H
#define APP_MSGQ_H

#include <zephyr/kernel.h>

/* [消息类型] 传感器 A 采样数据 */
typedef struct {
	float value1;   /* [数据] 通道 1 物理量 */
	float value2;   /* [数据] 通道 2 物理量 */
} sensor_a_msg_t;

/* [队列声明] 由生产者线程使用 K_MSGQ_DEFINE 定义 */
extern struct k_msgq sensor_a_msgq;

#endif /* APP_MSGQ_H */
```

### 第 2 步：生产者线程定义队列并发送（`src/sensor_a_thread.c`）

```c
#include <zephyr/kernel.h>
#include <zephyr/device.h>
#include <zephyr/drivers/sensor.h>
#include <zephyr/logging/log.h>
#include "app_msgq.h"

LOG_MODULE_REGISTER(sensor_a_thread, LOG_LEVEL_INF);

/* [消息队列] 编译期定义，对齐 4 字节，放于 K_THREAD_DEFINE 之前 */
K_MSGQ_DEFINE(sensor_a_msgq, sizeof(sensor_a_msg_t), 10, 4);

/* [设备树] 获取传感器设备（节点名以目标板实际 dtsi/overlay 为准） */
static const struct device *const sensor_dev =
	DEVICE_DT_GET(DT_NODELABEL(aht20_sensor));

void sensor_a_thread_entry(void *p1, void *p2, void *p3)
{
	struct sensor_value raw;
	sensor_a_msg_t msg;

	ARG_UNUSED(p1);
	ARG_UNUSED(p2);
	ARG_UNUSED(p3);

	if (!device_is_ready(sensor_dev)) {
		LOG_ERR("传感器设备未就绪");
		return;
	}

	while (1) {
		/* [采样] 读取传感器原始值并转换为浮点数 */
		if (sensor_sample_fetch(sensor_dev) == 0 &&
		    sensor_channel_get(sensor_dev, SENSOR_CHAN_AMBIENT_TEMP, &raw) == 0) {
			msg.value1 = (float)sensor_value_to_double(&raw);
			msg.value2 = 0.0f;

			/* [发送] 非阻塞入队，队列满时静默丢弃避免阻塞采集 */
			(void)k_msgq_put(&sensor_a_msgq, &msg, K_NO_WAIT);
		}
		k_msleep(2000);
	}
}

/* [线程配置] 栈大小与优先级紧邻 K_THREAD_DEFINE */
#define SENSOR_A_STACK_SIZE 1024
#define SENSOR_A_PRIORITY   14

K_THREAD_DEFINE(sensor_a_tid, SENSOR_A_STACK_SIZE,
		sensor_a_thread_entry, NULL, NULL, NULL,
		SENSOR_A_PRIORITY, 0, 0);
```

### 第 3 步：消费者非阻塞接收（LVGL Timer 回调示例）

```c
#include "app_msgq.h"

/* [回调] LVGL 定时器每 100ms 非阻塞轮询消息队列 */
static void ui_timer_cb(lv_timer_t *timer)
{
	sensor_a_msg_t data;

	ARG_UNUSED(timer);

	if (k_msgq_get(&sensor_a_msgq, &data, K_NO_WAIT) == 0) {
		lv_label_set_text_fmt(ui_lbl_value, "%.1f", (double)data.value1);
	}
}
```

### 队列深度设计

| 场景 | 采样频率 | 建议深度 | 说明 |
|------|----------|----------|------|
| 慢传感器（温湿度/气压等） | 0.5 ~ 2 Hz | `5 ~ 10` | 缓冲充裕，不丢关键帧 |
| 快传感器（IMU/ADC 波形等） | 10 Hz+ | `1`（或 `k_msgq_purge` + `put`） | keep-latest 信箱模式，避免 UI 积压历史帧 |

### 浮点数格式化（picolibc）

使用 `printf` / `LOG_INF` / `lv_label_set_text_fmt` 输出 `%f` 时，必须在 `prj.conf` 启用：

```ini
CONFIG_PICOLIBC_IO_FLOAT=y
```

否则输出字面量 `"float"`。

---

## 2. LVGL v9 显示配置与线程模板

### 核心注意点（Zephyr 4.4.2 内置 LVGL v9.x）

| 要点 | 说明 |
|------|------|
| 设备树 `chosen` | 必须设置 `zephyr,display = &<显示设备>;` |
| **禁止手动调 `lvgl_init()`** | `CONFIG_LV_Z_AUTO_INIT=y`（默认开启）会自动初始化 |
| **v9 主循环用 `lv_timer_handler()`** | v8 的 `lv_task_handler()` 已移除 |
| **v9 屏幕对象用 `lv_screen_active()`** | 替代旧版 `lv_scr_act()` |
| RGB565 字节序 | ST7789V 等屏需按驱动要求启用 `CONFIG_LV_COLOR_16_SWAP=y` |
| 线程安全 | 所有 LVGL API 必须在同一个 `display_thread` 内调用，通过 `k_msgq` 接收外部数据 |
| 线程入口签名 | 必须为 `void xxx_thread_entry(void *p1, void *p2, void *p3)` |

### `prj.conf` 最小配置

```ini
# === 显示子系统 ===
CONFIG_DISPLAY=y
CONFIG_SPI=y

# === LVGL 图形库 ===
CONFIG_LVGL=y
CONFIG_LV_COLOR_DEPTH_16=y        # RGB565
CONFIG_LV_Z_BITS_PER_PIXEL=16
CONFIG_LV_Z_MEM_POOL_SIZE=16384   # 按 RAM 大小调整
CONFIG_LV_FONT_MONTSERRAT_14=y
CONFIG_LV_FONT_MONTSERRAT_24=y

# === 浮点格式化（UI 显示小数时必须） ===
CONFIG_PICOLIBC_IO_FLOAT=y
```

### `src/display_thread.c` 模板

```c
/*
 * [LVGL 显示线程] LVGL 由 CONFIG_LV_Z_AUTO_INIT=y 自动初始化，禁止手动调用 lvgl_init()
 */

#include <zephyr/kernel.h>
#include <zephyr/device.h>
#include <zephyr/drivers/display.h>
#include <zephyr/logging/log.h>
#include <lvgl.h>

LOG_MODULE_REGISTER(display_thread, LOG_LEVEL_INF);

/* [设备树] 通过 chosen 节点获取显示设备 */
static const struct device *const display_dev =
	DEVICE_DT_GET(DT_CHOSEN(zephyr_display));

void display_thread_entry(void *p1, void *p2, void *p3)
{
	int ret;

	ARG_UNUSED(p1);
	ARG_UNUSED(p2);
	ARG_UNUSED(p3);

	k_msleep(500);  /* [等待] 等待显示驱动完成上电初始化 */

	if (!device_is_ready(display_dev)) {
		LOG_ERR("Display 设备未就绪");
		return;
	}

	/* [操作] 取消消隐，点亮显示面板 */
	ret = display_blanking_off(display_dev);
	if (ret < 0) {
		LOG_ERR("Display 开启失败: %d", ret);
		return;
	}
	LOG_INF("[Display] 线程启动");

	/* [UI] 在当前活动屏幕上创建标签（LVGL v9 API） */
	lv_obj_t *label = lv_label_create(lv_screen_active());
	lv_label_set_text(label, "Hello Zephyr!");
	lv_obj_center(label);

	/* [主循环] LVGL v9 定时刷新 */
	while (1) {
		lv_timer_handler();
		k_msleep(30);
	}
}

/* [线程配置] 栈大小与优先级紧邻 K_THREAD_DEFINE */
#define DISPLAY_STACK_SIZE 8192
#define DISPLAY_PRIORITY   10

K_THREAD_DEFINE(display_thread_tid, DISPLAY_STACK_SIZE,
		display_thread_entry, NULL, NULL, NULL,
		DISPLAY_PRIORITY, 0, 0);
```
