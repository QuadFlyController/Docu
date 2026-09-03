# ICM-42688-P Driver Library Evaluation

Spike for issue #11. The goal is to pick an existing C/C++ driver for the
**ICM-42688-P** IMU instead of writing the low-level register logic from scratch,
and to document how it fits the **STM32F411CE + FreeRTOS** target.

---

## 0. Target and constraints

| Item | Value |
|------|-------|
| MCU | STM32F411CE (Cortex-M4F @ 100 MHz, 512 KB Flash / 128 KB SRAM) |
| Sensor | ICM-42688-P (6-axis, 2 KB FIFO, ODR up to 32 kHz) |
| Bus | **SPI** (recommended) — see the microcontroller communication protocols page |
| RTOS | FreeRTOS, control loop as a periodic task |
| License constraint | Must be permissive (MIT / BSD / ISC). **GPL is not acceptable** for the firmware. |

> **Why SPI and not I2C.** The sensor supports I2C up to 1 MHz, but the STM32F411
> I2C peripheral tops out at 400 kHz (Fast mode). A 16-byte FIFO packet at 1 kHz
> already needs ~130 kbit/s of payload plus addressing overhead, and the loop
> jitter of I2C on this part is worse. SPI4 (4-wire) at 12.5 MHz leaves plenty of
> headroom and supports burst FIFO reads with DMA.

---

## 1. Candidates considered

| Library | Lang | License | Activity | Target | Verdict |
|---------|------|---------|----------|--------|---------|
| **TDK InvenSense eMD reference driver** (`inv_icm426xx`) | C | ISC-style permissive (vendor) | Maintained by TDK | MCU-agnostic (`serif` abstraction) | **Recommended** |
| **finani/ICM42688** | C++ | MIT | Last push 2024-08, 119★ | Arduino / ESP32 | Fallback / bring-up only |
| **PX4 `icm42688p`** | C++ | BSD-3-Clause | Actively maintained | PX4 + NuttX | Register/timing reference |
| AzureHalcyon/icm42688_hal | C | **GPL-3.0** | 2025-03, 49★ | STM32 HAL | Rejected (license) |
| NOKOLat/STM32_ICM42688P | C++ | **none declared** | 2026-07, 3★ | STM32 HAL | Rejected (no license, 2 files, unproven) |
| Betaflight / ArduPilot drivers | C/C++ | **GPL-3.0** | Active | Flight controllers | Rejected (license) |

Only the first three are evaluated in detail below.

---

## 2. Candidate A — TDK InvenSense eMD reference driver

The vendor driver ships inside the **SmartMotion eMD** package for the
ICM-42688-P (TDK developer portal, registration required). TDK also publishes the
same driver architecture openly for sibling parts of the 426xx family, e.g.
[`motion.mcu.icm42670p.driver`](https://github.com/tdk-invn-oss/motion.mcu.icm42670p.driver)
(BSD-3-Clause) — useful to inspect the structure before downloading the 42688-P package.

### Architecture

The driver is split in two layers:

* **Transport layer** (`inv_imu_transport.h` / `.c`) — everything platform-specific is
  funnelled through one struct of function pointers:

```c
typedef struct inv_imu_serif {
    void *context;
    int (*read_reg)(struct inv_imu_serif *serif, uint8_t reg, uint8_t *buf, uint32_t len);
    int (*write_reg)(struct inv_imu_serif *serif, uint8_t reg, const uint8_t *buf, uint32_t len);
    uint32_t max_read;
    uint32_t max_write;
    uint32_t serif_type;   /* ICM426XX_UI_SPI4 or ICM426XX_UI_I2C */
} inv_imu_serif_t;
```

* **Driver layer** (`inv_imu_driver.*`, plus `inv_imu_selftest`, `inv_imu_apex`) — pure
  register logic, no HAL calls, no `delay()`, no globals tied to a bus instance.

### Why it fits

* **Porting effort is two functions.** We implement `read_reg` / `write_reg` on top of
  `HAL_SPI_TransmitReceive()` (or LL + DMA) and nothing else. No `#ifdef` surgery.
* **No hidden blocking.** Timing waits are the caller's responsibility, so a FreeRTOS
  task can yield with `vTaskDelay()` instead of busy-waiting.
* **Re-entrant by construction.** All state lives in the `inv_imu_device`/`serif`
  instance passed by the caller — no file-scope statics — so one mutex around the
  device handle is enough to make it thread-safe (see §5).
* Covers the parts we need: FIFO configuration and parsing, data-ready and FIFO
  watermark interrupts, self-test, offset/bias registers, APEX motion features.

### Costs

* Not on GitHub for the 42688-P: requires a TDK account download, so the source must be
  vendored into the repo (`lib/inv_imu/`) and pinned to a version.
* Large register map header (`inv_imu_regmap_*.h` is ~90 KB of source) — header-only
  defines, so it costs Flash only for what is used.
* API is verbose compared to the Arduino wrapper; a thin project-level wrapper is worth writing.

---

## 3. Candidate B — finani/ICM42688 (Arduino, MIT)

The most popular open-source driver (119★, MIT, C++). Clean and readable, and its
register sequences are a good cross-check.

**Blocking issues for our target:**

* **Hard Arduino dependency.** The constructors take `TwoWire&` / `SPIClass&`, and the
  I/O layer calls `_spi->beginTransaction()`, `_spi->transfer()`, `_i2c->beginTransmission()`.
  Using it on bare STM32 HAL means rewriting the transport layer anyway — the same work
  as porting the vendor driver, but on a library we do not control.
* **Blocking by design.** `writeRegister()` ends with an unconditional `delay(10)`, and
  the configuration path calls it dozens of times. In a FreeRTOS build that is either a
  busy-wait (Arduino core without RTOS shim) or several hundred ms of task sleep during init.
* **Not thread-safe.** The class caches scale factors and the last sample in member
  variables and does read-modify-write on registers with no locking.
* **No DMA path.** `readRegisters()` transfers byte by byte in a loop.

**Verdict:** acceptable to validate wiring on an Arduino/ESP32 breadboard in an afternoon.
Not acceptable as the flight firmware driver.

---

## 4. Candidate C — PX4 `icm42688p` (BSD-3-Clause)

Production driver from PX4-Autopilot
(`src/drivers/imu/invensense/icm42688p/`): `ICM42688P.cpp` (~22 KB),
`ICM42688P.hpp`, `InvenSense_ICM42688P_registers.hpp` (~12 KB).

It does exactly what we want at runtime — DRDY interrupt → burst FIFO read over SPI with
DMA → timestamped publish — but it is built on PX4's `SPI` class, `ScheduledWorkItem`,
uORB and NuttX. Extracting it means dragging the framework in.

**Use it as a reference, not as a dependency:** the register header and the FIFO
watermark / reset sequence in `ICM42688P.cpp` are the best documented real-world
example of the 42688-P startup and error-recovery order.

---

## 5. FreeRTOS integration

### Recommended runtime pattern

```
DRDY pin (INT1) ──► EXTI ISR ──► xTaskNotifyFromISR()
                                        │
                                        ▼
                            imu_task (priority high)
                                        │
                     HAL_SPI_TransmitReceive_DMA() burst read of FIFO
                                        │
                        DMA TC ISR ──► xTaskNotifyFromISR()
                                        │
                                        ▼
                            parse packets ──► xQueueSend() to control loop
```

Rules we enforce:

1. **No SPI transaction inside an ISR.** The EXTI handler only notifies; all bus traffic
   happens in task context.
2. **One owner task per sensor.** The IMU task is the only caller of the driver, which
   removes most of the thread-safety problem. If a second task ever needs the bus
   (e.g. the barometer on the same SPI), guard the *bus* with a
   `SemaphoreHandle_t` mutex taken around each transaction, not around the whole read.
3. **Priority inheritance on.** Use `xSemaphoreCreateMutex()` (not a binary semaphore)
   so a lower-priority logging task cannot invert priority against the control loop.
4. **No `HAL_Delay()` anywhere in the driver path.** Replace with `vTaskDelay()`; it is
   only needed at init (the 42688-P needs ~1 ms after soft reset and ~45 ms of
   accel/gyro startup before valid data).
5. **DMA buffers in a fixed region, `__attribute__((aligned(4)))`**, and not on the task
   stack, since the DMA controller writes to them after the call returns.

### Thread-safety summary

| Library | Global state | Blocking calls | Safe under FreeRTOS |
|---------|--------------|----------------|---------------------|
| eMD reference driver | None (state in handle) | None internal | Yes, with a bus mutex |
| finani/ICM42688 | Member state, no locks | `delay(10)` per register write | No |
| PX4 driver | PX4 work-queue owned | Non-blocking | Yes, but only inside PX4 |

---

## 6. Recommendation

**Adopt the TDK eMD reference driver for the ICM-42688-P**, vendored under
`lib/inv_imu/` with the version pinned, plus a project wrapper `imu_icm42688p.[ch]`
that exposes a small API to the control loop.

Rationale: it is the only candidate that is simultaneously permissively licensed,
MCU-agnostic, free of blocking delays, and maintained by the part vendor. The porting
surface is two functions.

### Integration constraints

* SPI1 on APB2 (100 MHz). The sensor accepts up to 24 MHz, so use **prescaler /8 →
  12.5 MHz** for data reads and **/64 → ~1.5 MHz** for the configuration phase.
* **SPI mode 0 or mode 3** (CPOL/CPHA both 0 or both 1), MSB first, 8-bit frames.
* Register read = address with **bit 7 set** (`reg | 0x80`); write = address as-is.
* CS must be a plain GPIO driven by software (hardware NSS toggles per byte and breaks
  burst reads).
* INT1 routed to an EXTI line; configure it push-pull, active low, pulsed.
* Keep `BOOT0` and SWD pins clear of the SPI/EXTI assignment.

### Memory footprint

Measure, do not guess — the numbers depend on which modules are compiled in
(`inv_imu_apex.c` and `inv_imu_selftest.c` can be excluded from the flight build).

```
arm-none-eabi-size -A build/firmware.elf
arm-none-eabi-nm --print-size --size-sort build/firmware.elf | grep inv_imu
```

Order of magnitude expected from the source: the register map is header-only
(no Flash cost for unused defines), the driver core is ~56 KB of C source, and RAM is
dominated by the FIFO staging buffer we size ourselves — 16 bytes per packet, so a
32-packet burst is 512 B. Record the measured values here once the first build exists.

### Porting effort

| Task | Estimate |
|------|----------|
| Vendor the driver, CMake/Makefile wiring | 0.5 day |
| Implement `read_reg` / `write_reg` on HAL SPI | 0.5 day |
| DRDY interrupt + DMA burst FIFO read | 1 day |
| FreeRTOS task, queue, mutex, init sequence | 1 day |
| Self-test + gyro bias calibration on boot | 0.5 day |
| **Total** | **~3.5 days** |

---

## 7. Core API

The names below follow the eMD 426xx driver. Exact signatures come with the package
version we pin; the wrapper hides them from the rest of the firmware.

| Stage | Function | Purpose |
|-------|----------|---------|
| Transport | `inv_imu_init_transport()` | Bind the `serif` callbacks to the device |
| Init | `inv_icm426xx_init()` | Soft reset, WHO_AM_I check, load defaults |
| Identity | `inv_icm426xx_get_who_am_i()` | Must return `0x47` for the 42688-P |
| Config | `inv_icm426xx_set_accel_fsr()` / `set_gyro_fsr()` | Full-scale range (±16 g / ±2000 dps) |
| Config | `inv_icm426xx_set_accel_frequency()` / `set_gyro_frequency()` | ODR (e.g. 1 kHz) |
| Power | `inv_icm426xx_enable_accel_low_noise_mode()` / `enable_gyro_low_noise_mode()` | Leave low-power/off mode |
| FIFO | `inv_icm426xx_configure_fifo()` | Streaming mode, watermark, packet format |
| FIFO | `inv_icm426xx_get_data_from_fifo()` | Drain the FIFO and invoke the sample callback |
| Registers | `inv_icm426xx_get_data_from_registers()` | Direct read path (no FIFO) |
| Interrupt | `inv_icm426xx_set_config_int1()` | Route DRDY / FIFO-watermark to INT1 |
| Calibration | `inv_icm426xx_set_accel_offset()` / `set_gyro_offset()` | Apply stored bias |
| Health | `inv_icm426xx_run_selftest()` | Factory self-test, run once at boot |

### Project wrapper (what the rest of the firmware sees)

```c
/* imu_icm42688p.h */
typedef struct {
    float accel_mps2[3];
    float gyro_rads[3];
    uint32_t timestamp_us;
} imu_sample_t;

int  imu_init(SPI_HandleTypeDef *hspi);   /* blocking, call once before the scheduler */
void imu_task(void *arg);                 /* FreeRTOS task, owns the sensor */
BaseType_t imu_get_sample(imu_sample_t *out, TickType_t timeout);
```

---

## 8. Minimal usage inside a FreeRTOS task

```c
#include "imu_icm42688p.h"
#include "inv_imu_driver.h"

static inv_imu_device_t  imu_dev;
static inv_imu_serif_t   imu_serif;
static SPI_HandleTypeDef *imu_spi;
static SemaphoreHandle_t  spi_mutex;
static TaskHandle_t       imu_task_handle;
static QueueHandle_t      imu_queue;

/* ---- transport: the only platform-specific code ---- */

static int spi_read(struct inv_imu_serif *s, uint8_t reg, uint8_t *buf, uint32_t len)
{
    uint8_t addr = reg | 0x80U;                 /* bit 7 = read */
    int rc = 0;
    (void)s;
    xSemaphoreTake(spi_mutex, portMAX_DELAY);
    HAL_GPIO_WritePin(IMU_CS_GPIO_Port, IMU_CS_Pin, GPIO_PIN_RESET);
    if (HAL_SPI_Transmit(imu_spi, &addr, 1, 10) != HAL_OK ||
        HAL_SPI_Receive(imu_spi, buf, (uint16_t)len, 50) != HAL_OK) {
        rc = -1;
    }
    HAL_GPIO_WritePin(IMU_CS_GPIO_Port, IMU_CS_Pin, GPIO_PIN_SET);
    xSemaphoreGive(spi_mutex);
    return rc;
}

static int spi_write(struct inv_imu_serif *s, uint8_t reg, const uint8_t *buf, uint32_t len)
{
    int rc = 0;
    (void)s;
    xSemaphoreTake(spi_mutex, portMAX_DELAY);
    HAL_GPIO_WritePin(IMU_CS_GPIO_Port, IMU_CS_Pin, GPIO_PIN_RESET);
    if (HAL_SPI_Transmit(imu_spi, &reg, 1, 10) != HAL_OK ||
        HAL_SPI_Transmit(imu_spi, (uint8_t *)buf, (uint16_t)len, 50) != HAL_OK) {
        rc = -1;
    }
    HAL_GPIO_WritePin(IMU_CS_GPIO_Port, IMU_CS_Pin, GPIO_PIN_SET);
    xSemaphoreGive(spi_mutex);
    return rc;
}

/* ---- init ---- */

int imu_init(SPI_HandleTypeDef *hspi)
{
    imu_spi   = hspi;
    spi_mutex = xSemaphoreCreateMutex();          /* priority inheritance */
    imu_queue = xQueueCreate(4, sizeof(imu_sample_t));

    imu_serif.context    = NULL;
    imu_serif.read_reg   = spi_read;
    imu_serif.write_reg  = spi_write;
    imu_serif.max_read   = 1024;
    imu_serif.max_write  = 1024;
    imu_serif.serif_type = ICM426XX_UI_SPI4;

    if (inv_icm426xx_init(&imu_dev, &imu_serif, imu_fifo_callback) != 0) return -1;

    uint8_t who = 0;
    inv_icm426xx_get_who_am_i(&imu_dev, &who);
    if (who != 0x47) return -2;                    /* wrong part or bad wiring */

    inv_icm426xx_set_accel_fsr(&imu_dev, ICM426XX_ACCEL_CONFIG0_FS_SEL_16g);
    inv_icm426xx_set_gyro_fsr(&imu_dev,  ICM426XX_GYRO_CONFIG0_FS_SEL_2000dps);
    inv_icm426xx_set_accel_frequency(&imu_dev, ICM426XX_ACCEL_CONFIG0_ODR_1_KHZ);
    inv_icm426xx_set_gyro_frequency(&imu_dev,  ICM426XX_GYRO_CONFIG0_ODR_1_KHZ);
    inv_icm426xx_enable_accel_low_noise_mode(&imu_dev);
    inv_icm426xx_enable_gyro_low_noise_mode(&imu_dev);

    vTaskDelay(pdMS_TO_TICKS(50));                 /* gyro startup time */
    return 0;
}

/* ---- the task ---- */

void imu_task(void *arg)
{
    (void)arg;
    imu_task_handle = xTaskGetCurrentTaskHandle();

    for (;;) {
        /* block until INT1 fires; 10 ms watchdog on a 1 kHz sensor */
        if (ulTaskNotifyTake(pdTRUE, pdMS_TO_TICKS(10)) == 0) {
            /* no data: sensor stalled, re-init instead of flying blind */
            inv_icm426xx_reset_fifo(&imu_dev);
            continue;
        }
        inv_icm426xx_get_data_from_fifo(&imu_dev);  /* calls imu_fifo_callback */
    }
}

/* ---- EXTI: notify only, never touch the bus here ---- */

void HAL_GPIO_EXTI_Callback(uint16_t pin)
{
    BaseType_t woken = pdFALSE;
    if (pin == IMU_INT1_Pin && imu_task_handle != NULL) {
        vTaskNotifyGiveFromISR(imu_task_handle, &woken);
        portYIELD_FROM_ISR(woken);
    }
}

BaseType_t imu_get_sample(imu_sample_t *out, TickType_t timeout)
{
    return xQueueReceive(imu_queue, out, timeout);
}
```

`imu_fifo_callback()` receives each parsed packet from the driver, converts the raw
counts with the configured full-scale factors, and pushes an `imu_sample_t` into
`imu_queue`. The control loop only ever calls `imu_get_sample()`.

---

## 9. Open points

* Confirm the exact eMD package version for the ICM-42688-P and vendor it into the repo.
* Measure Flash/RAM with and without `inv_imu_apex.c` / `inv_imu_selftest.c` and fill in §6.
* Decide whether the barometer (BMP390, issue #12) shares SPI1 — if so, the bus mutex
  in §5 becomes mandatory rather than optional.
* Define where the gyro bias calibration is stored between boots (Flash page vs. recomputed at startup).

---

## References

- [ICM-42688-P product page — TDK InvenSense](https://www.invensense.tdk.com/en-us/products/6-axis/icm-42688-p)
- [SmartMotion ICM-42688-P Software User Guide v2.0 (PDF)](http://invensense.tdk.com/wp-content/uploads/2020/05/SmartMotion_ICM42688P_Software_Guide.pdf)
- [tdk-invn-oss/motion.mcu.icm42670p.driver — same eMD architecture, BSD-3-Clause](https://github.com/tdk-invn-oss/motion.mcu.icm42670p.driver)
- [finani/ICM42688 — Arduino library, MIT](https://github.com/finani/ICM42688)
- [PX4-Autopilot ICM42688P driver, BSD-3-Clause](https://github.com/PX4/PX4-Autopilot/tree/main/src/drivers/imu/invensense/icm42688p)
- [ICM-426xx APEX Motion Functions — AN-000173 (PDF)](https://invensense.tdk.com/wp-content/uploads/2023/05/an-000173_icm-426xx-motion-functions-description-and-usage.pdf)
- Reference manual RM0383 (STM32F411) — SPI and EXTI chapters.
