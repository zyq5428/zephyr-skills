# Zephyr 外设代码示例（通用多线程架构）

> 所有示例严格遵循本技能架构：**独立线程文件（`K_THREAD_DEFINE`）**、基于设备树、不硬编码引脚号、注释格式 `/* [类型] 说明 */`。
> `main.c` 模板见 [project-template.md](./project-template.md)；LVGL v9 与 `k_msgq` 详见 [architecture-ipc-lvgl.md](./architecture-ipc-lvgl.md)。

---

## 1. GPIO — LED 闪烁线程（`src/led_thread.c`）

```c
/*
 * [LED 线程] 控制板载 LED 周期性闪烁
 * 依赖: overlay 中 aliases 定义 led0（如 led0 = &green_led;），prj.conf 启用 CONFIG_GPIO=y
 */

#include <zephyr/kernel.h>
#include <zephyr/drivers/gpio.h>
#include <zephyr/logging/log.h>

LOG_MODULE_REGISTER(led_thread, LOG_LEVEL_INF);

/* [设备树] 通过别名 led0 获取板载 LED */
static const struct gpio_dt_spec led = GPIO_DT_SPEC_GET(DT_ALIAS(led0), gpios);

void led_thread_entry(void *p1, void *p2, void *p3)
{
	ARG_UNUSED(p1);
	ARG_UNUSED(p2);
	ARG_UNUSED(p3);

	k_msleep(500);  /* [等待] 等待系统初始化稳定 */

	if (!gpio_is_ready_dt(&led)) {
		LOG_ERR("LED GPIO 未就绪");
		return;
	}

	/* [配置] 输出模式，初始灭（极性由设备树 flags 自动处理） */
	gpio_pin_configure_dt(&led, GPIO_OUTPUT_INACTIVE);
	LOG_INF("[LED] 线程启动");

	while (1) {
		/* [操作] 翻转 LED 状态 */
		gpio_pin_toggle_dt(&led);
		k_msleep(1000);
	}
}

/* [线程配置] 栈大小与优先级紧邻 K_THREAD_DEFINE */
#define LED_STACK_SIZE 1024
#define LED_PRIORITY   14

K_THREAD_DEFINE(led_tid, LED_STACK_SIZE,
		led_thread_entry, NULL, NULL, NULL,
		LED_PRIORITY, 0, 0);
```

---

## 2. GPIO — 按键检测线程（`src/key_thread.c`）

> **极性说明**：`gpio_pin_get_dt()` 已根据设备树中的 `GPIO_ACTIVE_LOW` / `GPIO_ACTIVE_HIGH` 转换为**逻辑电平**——按下返回 `1`，松开返回 `0`。因此“按下瞬间”是逻辑上升沿（`prev == 0 && cur == 1`）。

```c
/*
 * [按键线程] 用户按键消抖轮询检测
 * 依赖: overlay 中 aliases 定义 sw0（如 sw0 = &user_button_2;），prj.conf 启用 CONFIG_GPIO=y
 */

#include <zephyr/kernel.h>
#include <zephyr/drivers/gpio.h>
#include <zephyr/logging/log.h>

LOG_MODULE_REGISTER(key_thread, LOG_LEVEL_INF);

/* [设备树] 通过别名 sw0 获取用户按键 */
static const struct gpio_dt_spec key = GPIO_DT_SPEC_GET(DT_ALIAS(sw0), gpios);

void key_thread_entry(void *p1, void *p2, void *p3)
{
	int prev;
	int cur;

	ARG_UNUSED(p1);
	ARG_UNUSED(p2);
	ARG_UNUSED(p3);

	if (!gpio_is_ready_dt(&key)) {
		LOG_ERR("按键 GPIO 未就绪");
		return;
	}

	/* [配置] 输入模式（上/下拉与有效电平沿用设备树 flags） */
	gpio_pin_configure_dt(&key, GPIO_INPUT);
	prev = gpio_pin_get_dt(&key);
	LOG_INF("[KEY] 线程启动");

	while (1) {
		cur = gpio_pin_get_dt(&key);
		/* [检查] 逻辑电平 0 → 1 表示按键按下 */
		if (prev == 0 && cur == 1) {
			LOG_INF("按键按下");
		}
		prev = cur;
		k_msleep(20);  /* [消抖] 20ms 轮询消抖 */
	}
}

#define KEY_STACK_SIZE 1024
#define KEY_PRIORITY   14

K_THREAD_DEFINE(key_tid, KEY_STACK_SIZE,
		key_thread_entry, NULL, NULL, NULL,
		KEY_PRIORITY, 0, 0);
```

---

## 3. UART — 串口中断接收线程（`src/uart_thread.c`）

> **⚠️ 切勿混用 Zephyr 两套 UART API**：
> - **中断驱动 API**（`CONFIG_UART_INTERRUPT_DRIVEN=y`，兼容性最广，推荐）：`uart_irq_callback_user_data_set()` + `uart_irq_update()` + `uart_irq_rx_ready()` + `uart_fifo_read()` + `uart_irq_rx_enable()`。
> - **异步 DMA API**（`CONFIG_UART_ASYNC_API=y`，需底层驱动支持）：`uart_callback_set()`（回调参数为 `struct uart_event *evt`）+ `uart_rx_enable()`。

```c
/*
 * [UART 线程] 中断驱动模式接收字节并经 k_msgq 交给线程按行处理
 * 依赖: prj.conf 启用 CONFIG_SERIAL=y 与 CONFIG_UART_INTERRUPT_DRIVEN=y
 */

#include <zephyr/kernel.h>
#include <zephyr/device.h>
#include <zephyr/drivers/uart.h>
#include <zephyr/logging/log.h>

LOG_MODULE_REGISTER(uart_thread, LOG_LEVEL_INF);

/* [设备树] 业务串口节点（节点名以目标板实际 dtsi 为准，如 flexcomm1 / uart1 / usart1） */
static const struct device *const uart_dev =
	DEVICE_DT_GET(DT_NODELABEL(flexcomm1));

/* [消息队列] 缓冲 ISR 收到的原始字节 */
K_MSGQ_DEFINE(uart_rx_msgq, sizeof(uint8_t), 128, 1);

/* [中断回调] 中断上下文仅读 FIFO 并入队，禁止打印日志或休眠 */
static void uart_isr_cb(const struct device *dev, void *user_data)
{
	uint8_t ch;

	ARG_UNUSED(user_data);

	if (!uart_irq_update(dev)) {
		return;
	}

	while (uart_irq_rx_ready(dev)) {
		if (uart_fifo_read(dev, &ch, 1) == 1) {
			(void)k_msgq_put(&uart_rx_msgq, &ch, K_NO_WAIT);
		}
	}
}

void uart_thread_entry(void *p1, void *p2, void *p3)
{
	uint8_t ch;
	char line_buf[64];
	size_t pos = 0;

	ARG_UNUSED(p1);
	ARG_UNUSED(p2);
	ARG_UNUSED(p3);

	if (!device_is_ready(uart_dev)) {
		LOG_ERR("UART 设备未就绪");
		return;
	}

	/* [配置] 注册中断回调并使能 RX 中断 */
	uart_irq_callback_user_data_set(uart_dev, uart_isr_cb, NULL);
	uart_irq_rx_enable(uart_dev);
	LOG_INF("[UART] 线程启动");

	while (1) {
		/* [阻塞等待] 无数据时挂起线程，零 CPU 占用 */
		k_msgq_get(&uart_rx_msgq, &ch, K_FOREVER);

		if (ch == '\n' || ch == '\r') {
			if (pos > 0) {
				line_buf[pos] = '\0';
				LOG_INF("UART 收到一行: %s", line_buf);
				pos = 0;
			}
		} else if (pos < sizeof(line_buf) - 1) {
			line_buf[pos++] = (char)ch;
		}
	}
}

#define UART_STACK_SIZE 2048
#define UART_PRIORITY   14

K_THREAD_DEFINE(uart_tid, UART_STACK_SIZE,
		uart_thread_entry, NULL, NULL, NULL,
		UART_PRIORITY, 0, 0);
```

---

## 4. I2C — 总线设备扫描线程（`src/i2c_scan_thread.c`）

```c
/*
 * [I2C 扫描线程] 上电扫描 I2C 总线上的 7-bit 设备地址
 * 依赖: prj.conf 启用 CONFIG_I2C=y，overlay 中目标 I2C 控制器 status = "okay"
 */

#include <zephyr/kernel.h>
#include <zephyr/device.h>
#include <zephyr/drivers/i2c.h>
#include <zephyr/logging/log.h>

LOG_MODULE_REGISTER(i2c_scan, LOG_LEVEL_INF);

/* [设备树] I2C 控制器（节点名以目标板实际 dtsi 为准，如 flexcomm0 / i2c0 / i2c1） */
static const struct device *const i2c_dev =
	DEVICE_DT_GET(DT_NODELABEL(flexcomm0));

void i2c_scan_thread_entry(void *p1, void *p2, void *p3)
{
	uint8_t addr;
	uint8_t dummy = 0;
	int found = 0;

	ARG_UNUSED(p1);
	ARG_UNUSED(p2);
	ARG_UNUSED(p3);

	k_msleep(500);  /* [等待] 等待外设上电完成 */

	if (!device_is_ready(i2c_dev)) {
		LOG_ERR("I2C 控制器未就绪");
		return;
	}

	LOG_INF("[I2C] 开始扫描总线 (0x08 ~ 0x77)...");

	for (addr = 0x08; addr <= 0x77; addr++) {
		/* [探测] 0 字节写探测 ACK（部分控制器若不支持 0 字节写，可改 len = 1, I2C_MSG_READ） */
		struct i2c_msg msg = {
			.buf = &dummy,
			.len = 0,
			.flags = I2C_MSG_WRITE | I2C_MSG_STOP,
		};

		if (i2c_transfer(i2c_dev, &msg, 1, addr) == 0) {
			LOG_INF("发现 I2C 设备: 0x%02X", addr);
			found++;
		}
	}

	LOG_INF("[I2C] 扫描结束，共发现 %d 个设备", found);
}

#define I2C_SCAN_STACK_SIZE 1024
#define I2C_SCAN_PRIORITY   14

K_THREAD_DEFINE(i2c_scan_tid, I2C_SCAN_STACK_SIZE,
		i2c_scan_thread_entry, NULL, NULL, NULL,
		I2C_SCAN_PRIORITY, 0, 0);
```

---

## 5. SPI — 全双工收发线程（`src/spi_thread.c`）

```c
/*
 * [SPI 线程] 使用 spi_dt_spec 读取 SPI 从设备寄存器（如 WHO_AM_I）
 * 依赖: prj.conf 启用 CONFIG_SPI=y，overlay 中 SPI 节点下声明从设备子节点 my_spi_dev
 */

#include <zephyr/kernel.h>
#include <zephyr/drivers/spi.h>
#include <zephyr/logging/log.h>

LOG_MODULE_REGISTER(spi_thread, LOG_LEVEL_INF);

/* [配置] SPI 模式 0（CPOL=0, CPHA=0）、8 位字长、主机模式 */
#define SPI_OP (SPI_WORD_SET(8) | SPI_TRANSFER_MSB | SPI_OP_MODE_MASTER)

/* [设备树] 直接绑定挂载在 SPI 总线上的从设备节点（自动携带片选 CS 与频率） */
static const struct spi_dt_spec spi_dev =
	SPI_DT_SPEC_GET(DT_NODELABEL(my_spi_dev), SPI_OP, 0);

void spi_thread_entry(void *p1, void *p2, void *p3)
{
	uint8_t tx_data[2] = { 0x8F, 0x00 };  /* [数据] 读寄存器示例：bit7=1 读 0x0F */
	uint8_t rx_data[2] = { 0 };
	const struct spi_buf tx_buf = { .buf = tx_data, .len = sizeof(tx_data) };
	const struct spi_buf rx_buf = { .buf = rx_data, .len = sizeof(rx_data) };
	const struct spi_buf_set tx_set = { .buffers = &tx_buf, .count = 1 };
	const struct spi_buf_set rx_set = { .buffers = &rx_buf, .count = 1 };
	int ret;

	ARG_UNUSED(p1);
	ARG_UNUSED(p2);
	ARG_UNUSED(p3);

	if (!spi_is_ready_dt(&spi_dev)) {
		LOG_ERR("SPI 总线或片选未就绪");
		return;
	}

	LOG_INF("[SPI] 线程启动");

	while (1) {
		/* [操作] 全双工收发（驱动自动拉低/释放设备树配置的 CS 引脚） */
		ret = spi_transceive_dt(&spi_dev, &tx_set, &rx_set);
		if (ret == 0) {
			LOG_INF("SPI WHO_AM_I = 0x%02X", rx_data[1]);
		} else {
			LOG_ERR("SPI 通信失败: %d", ret);
		}
		k_msleep(2000);
	}
}

#define SPI_STACK_SIZE 1024
#define SPI_PRIORITY   14

K_THREAD_DEFINE(spi_tid, SPI_STACK_SIZE,
		spi_thread_entry, NULL, NULL, NULL,
		SPI_PRIORITY, 0, 0);
```

---

## 6. PWM — 呼吸灯线程（`src/pwm_thread.c`）

> ★ **PWM 纳秒陷阱**：`pwm_set()` / `pwm_set_dt()` 的 `period` 和 `pulse` 单位是**纳秒（ns）**，不是微秒！
> 错误：`pwm_set(dev, 0, 100, 50, 0)` → 100ns 周期 → `period_cycles=0` → 通道被静默禁用。
> 正确：`PWM_MSEC(1)`（1,000,000 ns = 1kHz）或 `PWM_USEC(100)`（100,000 ns = 10kHz）。
> 通道编号因厂商而异（MCX/ESP32 通常 0-based，STM32 常见 1-based），以板级 dtsi 为准。

```c
/*
 * [PWM 线程] LED 呼吸灯效果
 * 依赖: prj.conf 启用 CONFIG_PWM=y，overlay 中 pwm-leds 定义并导出别名 pwm_led0
 */

#include <zephyr/kernel.h>
#include <zephyr/drivers/pwm.h>
#include <zephyr/logging/log.h>

LOG_MODULE_REGISTER(pwm_thread, LOG_LEVEL_INF);

/* [设备树] 通过别名 pwm_led0 获取 pwm_dt_spec（含控制器、通道、默认周期与极性） */
static const struct pwm_dt_spec pwm_led =
	PWM_DT_SPEC_GET(DT_ALIAS(pwm_led0));

#define PWM_PERIOD_NS  PWM_MSEC(1)  /* [周期] 1ms = 1,000,000 ns (1 kHz) */
#define BREATH_STEPS   100          /* [步数] 渐变分辨率 */

void pwm_thread_entry(void *p1, void *p2, void *p3)
{
	uint32_t step;

	ARG_UNUSED(p1);
	ARG_UNUSED(p2);
	ARG_UNUSED(p3);

	if (!pwm_is_ready_dt(&pwm_led)) {
		LOG_ERR("PWM 设备未就绪");
		return;
	}

	LOG_INF("[PWM] 线程启动");

	while (1) {
		/* [操作] 渐亮：0% → 100% */
		for (step = 0; step <= BREATH_STEPS; step++) {
			(void)pwm_set_dt(&pwm_led, PWM_PERIOD_NS,
					 (PWM_PERIOD_NS * step) / BREATH_STEPS);
			k_msleep(10);
		}
		/* [操作] 渐灭：100% → 0% */
		for (step = BREATH_STEPS; step > 0; step--) {
			(void)pwm_set_dt(&pwm_led, PWM_PERIOD_NS,
					 (PWM_PERIOD_NS * step) / BREATH_STEPS);
			k_msleep(10);
		}
	}
}

#define PWM_STACK_SIZE 1024
#define PWM_PRIORITY   14

K_THREAD_DEFINE(pwm_tid, PWM_STACK_SIZE,
		pwm_thread_entry, NULL, NULL, NULL,
		PWM_PRIORITY, 0, 0);
```

---

## 7. ADC — 电压采样线程（`src/adc_thread.c`）

```c
/*
 * [ADC 线程] 周期采集单路 ADC 通道并换算为毫伏（mV）
 * 依赖: prj.conf 启用 CONFIG_ADC=y，overlay 中 zephyr,user 定义 io-channels = <&adc0 0>;
 */

#include <zephyr/kernel.h>
#include <zephyr/drivers/adc.h>
#include <zephyr/logging/log.h>

LOG_MODULE_REGISTER(adc_thread, LOG_LEVEL_INF);

/* [设备树] 从 zephyr,user 节点的 io-channels 属性获取第 0 个 ADC 通道配置 */
static const struct adc_dt_spec adc_chan =
	ADC_DT_SPEC_GET_BY_IDX(DT_PATH(zephyr_user), 0);

void adc_thread_entry(void *p1, void *p2, void *p3)
{
	int16_t raw_buf = 0;
	int32_t val_mv;
	struct adc_sequence sequence = {
		.buffer = &raw_buf,
		.buffer_size = sizeof(raw_buf),
	};
	int ret;

	ARG_UNUSED(p1);
	ARG_UNUSED(p2);
	ARG_UNUSED(p3);

	if (!adc_is_ready_dt(&adc_chan)) {
		LOG_ERR("ADC 设备未就绪");
		return;
	}

	/* [配置] 按设备树通道属性初始化 ADC 通道与采样序列 */
	ret = adc_channel_setup_dt(&adc_chan);
	if (ret < 0) {
		LOG_ERR("ADC 通道配置失败: %d", ret);
		return;
	}

	ret = adc_sequence_init_dt(&adc_chan, &sequence);
	if (ret < 0) {
		LOG_ERR("ADC 序列初始化失败: %d", ret);
		return;
	}

	LOG_INF("[ADC] 线程启动");

	while (1) {
		/* [采样] 读取原始码值并转换为毫伏 */
		ret = adc_read_dt(&adc_chan, &sequence);
		if (ret == 0) {
			val_mv = (int32_t)raw_buf;
			if (adc_raw_to_millivolts_dt(&adc_chan, &val_mv) == 0) {
				LOG_INF("ADC raw=%d, voltage=%d mV", raw_buf, val_mv);
			} else {
				LOG_INF("ADC raw=%d (未配置参考电压)", raw_buf);
			}
		} else {
			LOG_ERR("ADC 读取失败: %d", ret);
		}
		k_msleep(1000);
	}
}

#define ADC_STACK_SIZE 1024
#define ADC_PRIORITY   14

K_THREAD_DEFINE(adc_tid, ADC_STACK_SIZE,
		adc_thread_entry, NULL, NULL, NULL,
		ADC_PRIORITY, 0, 0);
```

---

## 8. LVGL 图形库 + LCD

完整配置与 `display_thread.c` 模板（LVGL v9 `lv_timer_handler` / `lv_screen_active` + `k_msgq` 联动）详见 [architecture-ipc-lvgl.md](./architecture-ipc-lvgl.md)。

---

## 9. 外设 `prj.conf` 依赖速查

| 外设 / 子系统 | `prj.conf` 配置 | 说明 |
|---------------|----------------|------|
| GPIO | `CONFIG_GPIO=y` | 基础 LED / 按键 |
| UART（中断） | `CONFIG_SERIAL=y` + `CONFIG_UART_INTERRUPT_DRIVEN=y` | 推荐，通用性最强 |
| UART（异步 DMA） | `CONFIG_SERIAL=y` + `CONFIG_UART_ASYNC_API=y` | 需底层驱动支持，勿与 `uart_irq_*` 混用 |
| I2C | `CONFIG_I2C=y` | 传感器总线 |
| SPI | `CONFIG_SPI=y` | LCD / NOR Flash / 传感器 |
| PWM | `CONFIG_PWM=y` | 呼吸灯 / 电机（注意 ns 单位） |
| ADC | `CONFIG_ADC=y` | 模拟量采集 |
| 传感器框架 | `CONFIG_SENSOR=y` | `sensor_sample_fetch` / `sensor_channel_get` |
| Shell | `CONFIG_SHELL=y` | 交互命令行 |
| Logging | `CONFIG_LOG=y` | 日志子系统 |
| 浮点格式化 | `CONFIG_PICOLIBC_IO_FLOAT=y` | `printf` / `LOG_INF` / LVGL `%f` 必需 |
| LVGL | `CONFIG_DISPLAY=y` + `CONFIG_LVGL=y` | 详见 [architecture-ipc-lvgl.md](./architecture-ipc-lvgl.md) |

> 厂商外设驱动在设备树 `status = "okay"` 时通常由 `DT_HAS_<厂商>_<外设>_ENABLED` 自动启用，无需手动开启底层驱动开关。
