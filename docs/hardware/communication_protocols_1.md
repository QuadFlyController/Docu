# Protocolos de comunicación del STM32F411

**STM32F411** — Arm Cortex-M4 @ 100 MHz, FPU, hasta 512 KB Flash / 128 KB SRAM.

---

## 0. Panorama de periféricos de comunicación

| Interfaz | Cantidad | Velocidad máx. | Bus interno | Notas |
|----------|----------|----------------|-------------|-------|
| USART/UART | 3 (USART1, USART2, USART6) | 12.5 Mbit/s (USART1/6), 6.25 Mbit/s (USART2) | APB2 / APB1 | Soporta LIN, IrDA, ISO 7816, control de módem |
| SPI / I2S | 5 (SPI1–SPI5) | hasta 50 Mbit/s | APB2 / APB1 | SPI2 y SPI3 con I2S full-duplex multiplexado |
| I2C | 3 (I2C1, I2C2, I2C3) | 400 kHz (Fast mode) | APB1 | Compatible SMBus / PMBus |
| USB OTG FS | 1 | 12 Mbit/s (Full-Speed) | AHB | PHY integrado; se usa para DFU |
| SWD (depuración) | 1 | — | Núcleo (SW-DP) | Flasheo y debug |
| SDIO | 1 | — | AHB | SD/MMC (no es tema de este doc) |

> Todas las señales lógicas del STM32F411 operan a **3.3 V**. No aplicar 5 V a los pines, especialmente a SWD/USB.

---

## 1. Flasheo: USB DFU y SWD

Son las dos vías principales para cargar el firmware al chip. No son buses de datos entre periféricos, sino mecanismos para programar la memoria Flash.

### 1.1 SWD (Serial Wire Debug)

Interfaz de 2 hilos del núcleo Arm Cortex-M para **programar y depurar** (leer/escribir memoria y registros, poner breakpoints, ejecutar paso a paso).

**Pines:**

| Señal | Función |
|-------|---------|
| SWDIO | Datos bidireccionales (PA13) |
| SWCLK | Reloj (PA14) |
| NRST | Reset (opcional pero recomendado) |
| GND / 3V3 | Referencia / alimentación |

**Características:**
- Requiere una sonda: **ST-LINK** (integrada en placas Nucleo/Discovery), J-Link, etc.
- Es el método más completo: permite depuración en vivo, no solo flasheo.
- Los pines SW-DP incorporan pull-up/pull-down internos.
- Es la vía más robusta para recuperar un chip "bloqueado" por firmware defectuoso.
- Herramientas típicas: STM32CubeProgrammer, OpenOCD, STM32CubeIDE.

### 1.2 USB DFU (Device Firmware Upgrade)

Permite flashear el chip **por USB, sin sonda externa**, usando el *bootloader de sistema* grabado de fábrica en la ROM del STM32 (no se puede borrar). En la familia STM32F4 el bootloader soporta USB DFU de forma nativa.

**Cómo se entra al modo DFU:**
1. Poner el pin **BOOT0 = 1** (a 3.3 V). Con BOOT0 = 0 el chip arranca desde la Flash de usuario.
2. Reset (o reconectar alimentación).
3. Conectar el cable USB; el equipo detecta un dispositivo DFU.

**Configuración de arranque (BOOT):**

| BOOT1 | BOOT0 | Modo de arranque |
|-------|-------|------------------|
| x | 0 | Flash principal (programa de usuario) |
| 0 | 1 | Memoria de sistema (bootloader / DFU) |
| 1 | 1 | SRAM embebida |

**Detalles importantes:**
- La Flash de usuario empieza en la dirección **0x08000000**.
- Requiere un **cristal externo** (HSE): sin él, el USB DFU del STM32F4 no funciona porque no puede generar el reloj de 48 MHz que necesita el USB.
- Tras flashear, hay que **regresar BOOT0 a 0** y resetear para que corra el programa (error común: dejarlo en 1 y quedar atrapado en el bootloader).
- Herramientas: STM32CubeProgrammer (modo USB), `dfu-util`, DfuSe.
- También existe un bootloader por **UART** como alternativa si no hay ST-LINK ni USB funcional.
- Referencia oficial: nota de aplicación **AN2606** (describe el bootloader de sistema de cada variante STM32).

**Comparación rápida:**

| | SWD | USB DFU |
|--|-----|---------|
| Hardware extra | Sí (sonda ST-LINK/J-Link) | No (solo cable USB) |
| Depuración en vivo | Sí | No (solo flasheo) |
| Recuperar chip bloqueado | Sí | Sí (bootloader en ROM) |
| Requiere cristal externo | No | Sí |

---

## 2. I2C (Inter-Integrated Circuit)

Bus **síncrono, half-duplex, de 2 hilos**, con arquitectura maestro-esclavo y direccionamiento. Ideal para conectar muchos sensores/periféricos lentos con pocos pines.

**Señales:**

| Señal | Descripción |
|-------|-------------|
| SCL | Reloj (Serial Clock), generado por el maestro |
| SDA | Datos bidireccionales (Serial Data) |

**Ejemplo de pines (I2C1):** SCL = PB6, SDA = PB7.

**Características en el STM32F411:**
- 3 interfaces: I2C1, I2C2, I2C3 (todas en el bus APB1).
- Velocidades: Standard mode 100 kHz, Fast mode 400 kHz.
- Direccionamiento de 7 y 10 bits.
- Compatible con **SMBus** y **PMBus**.
- Ambas líneas son *open-drain*: **requieren resistencias de pull-up** externas (típico 4.7 kΩ a 3.3 V).

**Ventajas / desventajas:**
- Solo 2 cables para múltiples dispositivos en el mismo bus (cada uno con su dirección única).
- Más lento que SPI; el número de dispositivos lo limita la capacitancia del bus y las direcciones disponibles.

**Usos típicos:** sensores (IMU, temperatura, presión), EEPROM, expansores de GPIO, RTC externos, pantallas OLED pequeñas.

---

## 3. SPI (Serial Peripheral Interface)

Bus **síncrono, full-duplex**, maestro-esclavo, de alta velocidad. Usa una línea de selección por cada esclavo.

**Señales:**

| Señal | Descripción |
|-------|-------------|
| SCK | Reloj, generado por el maestro |
| MOSI | Master Out / Slave In (datos del maestro al esclavo) |
| MISO | Master In / Slave Out (datos del esclavo al maestro) |
| NSS / CS | Chip Select (selecciona el esclavo, activo en bajo) |

**Ejemplo de pines (SPI1):** SCK = PA5, MISO = PA6, MOSI = PA7.

**Características en el STM32F411:**
- 5 interfaces SPI (SPI1–SPI5), hasta **50 Mbit/s**.
- SPI1, SPI4 y SPI5 en APB2 (100 MHz); SPI2 y SPI3 en APB1 (50 MHz).
- SPI2 y SPI3 comparten el bloque con **I2S** (audio) multiplexado en full-duplex.
- Modo de reloj configurable con **CPOL** (polaridad) y **CPHA** (fase) → 4 modos SPI (0–3). Ambos extremos deben usar el mismo modo.
- Soporta modo TI y transferencias por DMA.

**Ventajas / desventajas:**
- Mucho más rápido que I2C y full-duplex (transmite y recibe a la vez).
- Consume más pines: una línea CS por cada esclavo adicional.
- No hay direccionamiento ni ACK por hardware (la selección se hace por CS).

**Usos típicos:** memorias Flash externas, pantallas TFT, tarjetas SD (modo SPI), ADC/DAC de alta velocidad, módulos de radio.

---

## 4. USART / UART

**UART** = comunicación serial **asíncrona** (sin línea de reloj compartida; ambos extremos acuerdan un *baud rate*).
**USART** = el mismo periférico pero que además soporta modo **síncrono** (con línea de reloj) y protocolos extra.

**Señales:**

| Señal | Descripción |
|-------|-------------|
| TX | Transmisión |
| RX | Recepción |
| CK | Reloj (solo en modo síncrono / USART) |
| RTS / CTS | Control de flujo por hardware (opcional) |

**Conexión:** el TX de un dispositivo va al RX del otro y viceversa (cruzado). Ambos deben compartir GND y usar el mismo baud rate (p. ej. 9600, 115200 bit/s).

**Características en el STM32F411:**
- 3 interfaces: **USART1, USART2, USART6**.
- USART1 y USART6 en APB2 → hasta **12.5 Mbit/s**; USART2 en APB1 → hasta **6.25 Mbit/s**.
- Formato configurable: 8/9 bits de datos, paridad, 1/2 bits de stop.
- Modos y protocolos adicionales: **LIN**, **IrDA**, **ISO 7816** (smartcard), control de módem (RTS/CTS), modo síncrono con reloj.
- Soporta transferencias por DMA.

**Full-duplex / asíncrono:**
- Full-duplex: TX y RX independientes, pueden operar simultáneamente.
- Asíncrono: no necesita línea de reloj, solo sincronización por baud rate.

**Usos típicos:** consola de depuración (printf por serial), GPS, módulos Bluetooth/WiFi (comandos AT), comunicación PC↔MCU mediante convertidor USB-serial, bootloader UART.

---

## 5. Resumen comparativo de buses de datos

| Característica | UART/USART | I2C | SPI |
|---------------|------------|-----|-----|
| Sincronía | Asíncrono (USART también síncrono) | Síncrono | Síncrono |
| N.º de hilos | 2 (TX/RX) | 2 (SCL/SDA) | 3 + 1 CS por esclavo |
| Duplex | Full-duplex | Half-duplex | Full-duplex |
| Topología | Punto a punto | Bus multi-esclavo (por dirección) | Bus multi-esclavo (por CS) |
| Reloj compartido | No | Sí | Sí |
| Velocidad (F411) | hasta 12.5 Mbit/s | hasta 400 kHz | hasta 50 Mbit/s |
| Pull-ups externos | No | Sí | No |
| Mejor para | Enlaces punto a punto, PC/módulos | Muchos sensores lentos | Periféricos rápidos |

---

## Referencias

- Datasheet STM32F411xC/xE (STMicroelectronics).
- Reference manual RM0383 (STM32F411).
- Application note AN2606 — STM32 microcontroller system memory boot mode.
