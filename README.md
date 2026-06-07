# STM32MP157 — A7/M4 Communication Tutorial
## From Zero to Bidirectional Control over RPMsg TTY

**Author:** Benyamin Saedi
**Date:** June 2026
**Board:** STM32MP157F-DK2 (applies to any STM32MP157 board)
**Goal:** Run Linux + Qt on the Cortex-A7 and FreeRTOS on the Cortex-M4, communicate between them over OpenAMP RPMsg TTY, and control hardware from Linux userspace.

---

## Table of Contents

1. [Background & Architecture](#1-background--architecture)
2. [Hardware Setup](#2-hardware-setup)
3. [Flashing the Board](#3-flashing-the-board)
4. [Connecting to the Board](#4-connecting-to-the-board)
5. [Understanding the Software Stack](#5-understanding-the-software-stack)
6. [Setting Up the Development Environment](#6-setting-up-the-development-environment)
7. [Running the ST Echo Example](#7-running-the-st-echo-example)
8. [Writing Your First M4 Firmware](#8-writing-your-first-m4-firmware)
9. [Writing the A7 Application](#9-writing-the-a7-application)
10. [Bidirectional LED Control — Full Example](#10-bidirectional-led-control--full-example)
11. [Deploying Firmware Without the Helper Script](#11-deploying-firmware-without-the-helper-script)
12. [Common Pitfalls & Solutions](#12-common-pitfalls--solutions)
13. [Key Technical Notes](#13-key-technical-notes)
14. [Next Steps](#14-next-steps)

---

## 1. Background & Architecture

### What is the STM32MP157?

The STM32MP157 is a heterogeneous dual-core SoC from STMicroelectronics:

- **Cortex-A7** — runs Linux at up to 650 MHz. This is where your Qt application, networking, filesystem, and cloud connectivity live.
- **Cortex-M4** — runs FreeRTOS or bare metal at up to 209 MHz. This is where real-time control logic lives — GPIO, UART, relay control, sensor polling.

Both cores run simultaneously and communicate via shared SRAM using the OpenAMP framework.

### The Communication Stack

```
A7 (Linux)                          M4 (FreeRTOS)
─────────────────────────────────   ─────────────────────────────────
Your application                    Your application
  read/write /dev/ttyRPMSG0           VIRT_UART_Transmit()
        ↓                                   ↓
  rpmsg_tty kernel driver             virt_uart middleware
        ↓                                   ↓
        └──────── OpenAMP / virtio ─────────┘
                  (shared SRAM)
        ↓
  remoteproc (loads M4 firmware,
  manages lifecycle)
```

**Key terms:**
- **remoteproc** — Linux subsystem that loads the M4 ELF firmware and manages the M4 core lifecycle
- **OpenAMP** — open-source framework implementing the AMP (Asymmetric Multiprocessing) communication
- **virtio** — shared memory ring buffer mechanism used by OpenAMP
- **RPMsg** — Remote Processor Messaging — the actual message transport
- **VIRT_UART** — ST's virtual UART abstraction on top of RPMsg (M4 side)
- **rpmsg_tty** — Linux kernel driver that exposes RPMsg as `/dev/ttyRPMSG0`

### Why VIRT_UART Instead of Raw RPMsg?

There are two ways to access RPMsg from Linux:
- `/dev/ttyRPMSG0` via `rpmsg_tty` driver — byte stream, uses standard serial API
- `/dev/rpmsg0` via `rpmsg_char` driver — message boundaries preserved

The ST starter image only includes `rpmsg_tty` (`CONFIG_RPMSG_CHAR` is not compiled in). VIRT_UART on the M4 side pairs with `rpmsg_tty` on the Linux side. This is ST's documented and supported approach — it is not a limitation but a conscious choice. Both use identical OpenAMP transport underneath.

---

## 2. Hardware Setup

### What You Need

- STM32MP157F-DK2 evaluation board (or custom STM32MP157 board)
- Micro-USB cable (for debug/serial console — **CN11**)
- USB Type-C cable (for power — **PWR connector**)
- MicroSD card (8GB minimum, class 10)
- Windows or Linux PC for development
- Network cable or WiFi for SSH access

![STM32MP157F-DK2 conncted to UART](screenshots/stm32mp157f-dk2.jpg)

### Board Connectors (DK2)

```
CN11  — Micro-USB  → ST-LINK + debug UART console  ← IMPORTANT
CN7   — USB Type-C → OTG
PWR   — USB Type-C → power supply
P1    — FPC/FFC    → display connector
```

> **Critical:** CN11 is the debug UART. If you plug into any other port you will not see the serial console.

### Boot Mode Switches

The DK2 has boot switches. For SD card boot:
```
SW1: 1-0-1-0
```

For USB/DFU flashing mode (if needed):
```
SW1: 0-1-0-1
```

Check your board's reference manual for exact switch positions.

---

## 3. Flashing the Board

### Check the Included SD Card First

The DK2 often ships with a pre-flashed SD card. Before downloading anything:

1. Insert the SD card
2. Connect CN11 (Micro-USB) to your PC
3. Connect power (USB Type-C PWR)
4. Open a serial terminal at **115200 baud, 8N1, no flow control**
5. Power on — if you see Linux boot messages, skip to Section 4

### If You Need to Flash

**Download the starter image** from ST:
```
https://www.st.com/en/embedded-software/stm32mp1starter.html
→ MP1-STR-Arm → Select version → 4.0.1-openstlinux-5.15-yocto-kirkstone
```

**Install STM32CubeProgrammer:**
```
https://www.st.com/en/development-tools/stm32cubeprog.html
```

**Extract and flash:**
```bash
tar xvf en.FLASH-stm32mp1-openstlinux-*.tar.xz
cd stm32mp1-openstlinux-*/images/stm32mp1/

STM32_Programmer_CLI \
  -c port=usb1 \
  -w flashlayout_st-image-weston/trusted/FlashLayout_sdcard_stm32mp157f-dk2-trusted.tsv \
  -binPath .
```

This flashes all partitions (TF-A, FIP, rootfs, userfs) and takes about 5 minutes.

---

## 4. Connecting to the Board

### Serial Console (CN11)

Connect CN11 Micro-USB to your PC. Open a terminal:

![Windows Device Manager showing STM32 COM driver](screenshots/windows-device-manager.jpg)

**Windows (PuTTY or MobaXterm):**
- Connection type: Serial
- Serial line: `COMx` (check Device Manager → Ports)
- Speed: `115200`
- Flow control: None

**Linux:**
```bash
picocom -b 115200 /dev/ttyUSB0
# or
minicom -D /dev/ttyUSB0 -b 115200
```

Power on the board. You should see U-Boot then Linux boot messages, ending with a login prompt. Login as `root` (no password on starter image).

![MobaXterm session showing boot and ip  messages got as root user](screenshots/mobaxterm-serial-session-boot.jpg)

### SSH (Recommended for Development)

Get the board IP:
```bash
ip addr show eth0 | grep "inet "
# or for WiFi
ip addr show wlan0 | grep "inet "
```

Connect from your PC:
```bash
ssh root@<board-ip>
```

SSH is much more convenient than the serial console for development — you can open multiple sessions simultaneously.

---

## 5. Understanding the Software Stack

### Verify Your Board

Once logged in, run these checks:

```bash
# Linux version and board
cat /etc/os-release
uname -a
cat /proc/device-tree/model

# Check remoteproc is available
ls /sys/class/remoteproc/
cat /sys/class/remoteproc/remoteproc0/state   # should show "offline"
cat /sys/class/remoteproc/remoteproc0/firmware # default firmware name

# Check rpmsg_tty module
find /lib/modules/$(uname -r) -name "*rpmsg*"
# Should show: rpmsg_tty.ko

# Check kernel config
zcat /proc/config.gz | grep -i rpmsg
# Should show:
# CONFIG_RPMSG_TTY=m    ← the one we use
# CONFIG_RPMSG=y
# CONFIG_RPMSG_VIRTIO=y
# CONFIG_RPMSG_CHAR is not set  ← raw RPMsg not available

# Check pre-installed M4 examples
ls /usr/local/Cube-M4-examples/STM32MP157C-DK2/Applications/OpenAMP/
```
![Checking remoteproc if exists](screenshots/remoteproc.jpg)

### What's Pre-Installed

The DK2 starter image includes ST's M4 example firmwares:
```
/usr/local/Cube-M4-examples/STM32MP157C-DK2/
├── Applications/
│   ├── OpenAMP/
│   │   ├── OpenAMP_TTY_echo/     ← we start here
│   │   ├── OpenAMP_TTY_echo_wakeup/
│   │   └── OpenAMP_raw/
│   └── FreeRTOS/
│       └── FreeRTOS_ThreadCreation/
└── Examples/
    └── GPIO/, UART/, SPI/ ...
```

Each example folder contains:
- `fw_cortex_m4.sh` — helper script to load and start the firmware
- `lib/firmware/` — the pre-built ELF binary
- `README` — ST's documentation

---

## 6. Setting Up the Development Environment

### Install STM32CubeIDE (PC — Windows or Linux)

STM32CubeIDE is required to build M4 firmware. Download from:
```
https://www.st.com/en/development-tools/stm32cubeide.html
```

Version 2.1.1 or later recommended.

### Install STM32CubeMP1 Package

This package contains the OpenAMP middleware, FreeRTOS port, HAL drivers, and example projects for STM32MP1.

**Download directly from ST (recommended):**
```
https://www.st.com/en/embedded-software/stm32cubemp1.html
→ Get Software → download en.stm32cubemp1_v1.7.0.zip
```

Extract to:
```
C:\Users\<yourname>\STM32Cube\Repository\STM32Cube_FW_MP1_V1.7.0\
```

### Install the Cross-Compile SDK (Linux/Ubuntu PC)

The SDK provides the ARM cross-compiler and sysroot for building A7 applications.

**Download from ST:**
```
https://www.st.com/en/embedded-software/stm32mp1dev.html
→ MP1-DEV-x86 → Select version → 4.0.1-openstlinux-5.15-yocto-kirkstone
```

**Install on Ubuntu:**
```bash
# Extract
tar xvf en.SDK-x86_64-stm32mp1-openstlinux-*.tar.xz
cd stm32mp1-openstlinux-*/

# Make installer executable
chmod +x sdk/*.sh

# Install (default path: /opt/st/...)
./sdk/st-image-weston-openstlinux-weston-stm32mp1-x86_64-toolchain-*.sh

# Source the environment (do this every terminal session)
source /opt/st/stm32mp1/4.0.1-openstlinux-5.15-yocto-kirkstone-mp1-v22.06.15/\
environment-setup-cortexa7t2hf-neon-vfpv4-ostl-linux-gnueabi

# Verify
echo $CC          # → arm-ostl-linux-gnueabi-gcc ...
$CC --version     # → arm-ostl-linux-gnueabi-gcc (GCC) 11.2.0
```

> **Note:** The SDK must be sourced in every new terminal session. Add it to your `.bashrc` or create an alias.

---

## 7. Running the ST Echo Example

This is the most important validation step. Do not skip it.

### Start the Echo Firmware

On the board, navigate to the echo example:

```bash
cd /usr/local/Cube-M4-examples/STM32MP157C-DK2/Applications/OpenAMP/OpenAMP_TTY_echo
./fw_cortex_m4.sh start
```

> **Important:** Always run `fw_cortex_m4.sh` from inside its own directory. It uses relative paths to find the ELF in `lib/firmware/`. Running from another directory causes it to fail.

### Verify M4 is Running

```bash
# Check state
cat /sys/class/remoteproc/remoteproc0/state
# → running

# Check ttyRPMSG devices appeared
ls /dev/ttyRPMSG*
# → /dev/ttyRPMSG0  /dev/ttyRPMSG1

# Check kernel messages
dmesg | grep -E "remoteproc|rpmsg|virtio" | tail -15
```

Expected dmesg output:
```
remoteproc remoteproc0: powering up m4
remoteproc remoteproc0: Booting fw image OpenAMP_TTY_echo.elf, size 219192
remoteproc0#vdev0buffer: assigned reserved memory node vdev0buffer@10042000
virtio_rpmsg_bus virtio0: rpmsg host is online
virtio_rpmsg_bus virtio0: creating channel rpmsg-tty addr 0x400
remoteproc0#vdev0buffer: registered virtio0 (type 7)
remoteproc remoteproc0: remote processor m4 is now up
virtio_rpmsg_bus virtio0: creating channel rpmsg-tty addr 0x401
```
![Starting M4 core and checking dmesg output after it](screenshots/dmesg-after-m4-start.jpg)

If you see all of these — the entire stack works.

### Test Bidirectional Communication

Open two SSH sessions:

**Terminal 1 — listen:**
```bash
cat /dev/ttyRPMSG0
```

**Terminal 2 — send:**
```bash
echo "hello M4" > /dev/ttyRPMSG0
```

Terminal 1 should immediately print `hello M4`. This proves:
- remoteproc loaded and started the M4 ✅
- OpenAMP virtio rings are working ✅
- rpmsg_tty driver is active ✅
- Full A7↔M4 data path is functional ✅

![Validation of Bidirectional communication](screenshots/two-way-communication-basic.jpg)


### Why You Need to Send First

`cat /dev/ttyRPMSG0` opens the device for reading, but the RPMsg TTY channel only becomes fully active when both sides are open. Sending with `echo` opens the write side, completing the activation.

In a real application (C++ with `open(O_RDWR)` or Qt with `QSerialPort::open(ReadWrite)`) this happens automatically — you open both directions at once.

### Stop the M4 Firmware

```bash
echo stop > /sys/class/remoteproc/remoteproc0/state
```

---

## 8. Writing Your First M4 Firmware

### Import the Echo Example into CubeIDE

Do not start from a blank project. The echo example has all the OpenAMP boilerplate (resource table, virtio setup, IPCC, linker script) already configured. Starting from scratch takes days.

```
File → Import → General → Existing Projects into Workspace
→ Browse to:
C:\Users\<yourname>\STM32Cube\Repository\STM32Cube_FW_MP1_V1.7.0\
Projects\STM32MP157C-DK2\Applications\OpenAMP\OpenAMP_TTY_echo\STM32CubeIDE\CM4\
→ Select project → Finish
```
![Importing examples in CubeIDE](screenshots/cube-ide-import.jpg)


### Build the Original Example

Before modifying anything:
```
Right click project → Build Project
```

Expected output:
```
Finished building target: OpenAMP_TTY_echo_CM4.elf
17:24:41 Build Finished. 0 errors, 0 warnings. (took 2s)
```

If this fails, fix it before proceeding.

![How to build project in CubeIDE](screenshots/cube-ide-build-project.jpg)

### Understanding main.c Structure

The echo example `main.c` has this structure:

```c
// Two virtual UARTs — maps to /dev/ttyRPMSG0 and /dev/ttyRPMSG1
VIRT_UART_HandleTypeDef huart0;  // → ttyRPMSG0
VIRT_UART_HandleTypeDef huart1;  // → ttyRPMSG1

// RX complete flags (set in callback, processed in main loop)
__IO FlagStatus VirtUart0RxMsg = RESET;
uint8_t VirtUart0ChannelBuffRx[MAX_BUFFER_SIZE];
uint16_t VirtUart0ChannelRxSize = 0;

int main(void)
{
    HAL_Init();
    MX_IPCC_Init();               // IPCC hardware for inter-core interrupts
    MX_OPENAMP_Init(RPMSG_REMOTE, NULL);  // OpenAMP initialization
    VIRT_UART_Init(&huart0);      // Create virtual UART endpoint
    VIRT_UART_RegisterCallback(&huart0, VIRT_UART_RXCPLT_CB_ID, callback);

    while (1) {
        OPENAMP_check_for_message();  // Process incoming messages — MUST call this

        if (VirtUart0RxMsg) {
            VirtUart0RxMsg = RESET;
            VIRT_UART_Transmit(&huart0, buffer, size);  // Echo back
        }
    }
}

// Called from interrupt context when data arrives from A7
void VIRT_UART0_RxCpltCallback(VIRT_UART_HandleTypeDef *huart)
{
    memcpy(VirtUart0ChannelBuffRx, huart->pRxBuffPtr, huart->RxXferSize);
    VirtUart0ChannelRxSize = huart->RxXferSize;
    VirtUart0RxMsg = SET;  // Signal main loop
}
```

**Rules:**
- `OPENAMP_check_for_message()` must be called in every main loop iteration
- The RX callback runs in interrupt context — keep it minimal, just copy and set flag
- Process the data in the main loop, not the callback
- Never call `VIRT_UART_Transmit()` from the callback

### Adding a 1-Second Counter

This is the simplest useful modification — M4 sends a counter every second, proving autonomous transmission:

```c
/* Add to private variables */
static uint32_t s_counter           = 0;
static uint32_t s_last_counter_tick = 0;
static uint8_t  s_a7_connected      = 0;  // only TX when A7 is listening
static char     s_tx_buf[64];

/* In the RX callback — set connected flag */
void VIRT_UART0_RxCpltCallback(VIRT_UART_HandleTypeDef *huart)
{
    VirtUart0ChannelRxSize = huart->RxXferSize < MAX_BUFFER_SIZE ?
                             huart->RxXferSize : MAX_BUFFER_SIZE - 1;
    memcpy(VirtUart0ChannelBuffRx, huart->pRxBuffPtr, VirtUart0ChannelRxSize);
    VirtUart0RxMsg = SET;

    if (!s_a7_connected) {
        s_a7_connected      = 1;
        s_last_counter_tick = HAL_GetTick();  // seed timer from now
    }
}

/* In the main while loop */
while (1)
{
    OPENAMP_check_for_message();

    if (VirtUart0RxMsg) {
        VirtUart0RxMsg = RESET;
        /* process received data */
    }

    /* Send counter every 1 second — drift-free timing */
    if (s_a7_connected) {
        uint32_t now = HAL_GetTick();
        if ((now - s_last_counter_tick) >= 1000) {
            s_last_counter_tick += 1000;  // += not = now (prevents drift)
            s_counter++;
            int len = snprintf(s_tx_buf, sizeof(s_tx_buf),
                               "M4 counter: %lu\r\n", s_counter);
            VIRT_UART_Transmit(&huart0, (uint8_t *)s_tx_buf, len);
        }
    }
}
```

**Why `s_a7_connected`?**

The virtio ring buffer is small (~512 bytes). If the M4 transmits before A7 opens `/dev/ttyRPMSG0`, the ring fills up and `VIRT_UART_Transmit` starts failing or stalling. Always wait for the first message from A7 before transmitting.

**Why `+= 1000` not `= now`?**

Using `s_last_counter_tick = now` accumulates drift because `now` is always slightly past the threshold. Using `s_last_counter_tick += 1000` means the next trigger is always exactly 1000ms after the previous one, regardless of when the check happens.

---

## 9. Writing the A7 Application

### Option A — Python (No Compilation, Good for Testing)

Python3 is available on the board. No cross-compilation needed.

```python
#!/usr/bin/env python3
import os, sys, threading, time, fcntl

DEVICE = "/dev/ttyRPMSG0"

def reader(fd):
    buf = b""
    while True:
        try:
            chunk = os.read(fd, 256)
            if chunk:
                buf += chunk
                while b"\n" in buf:
                    line, buf = buf.split(b"\n", 1)
                    text = line.decode("utf-8", errors="replace").strip()
                    if text:
                        print(f"[{time.strftime('%H:%M:%S')}] M4: {text}")
                        print("> ", end="", flush=True)
        except BlockingIOError:
            time.sleep(0.01)

def main():
    fd = os.open(DEVICE, os.O_RDWR | os.O_NONBLOCK)
    # Switch to blocking for reads
    flags = fcntl.fcntl(fd, fcntl.F_GETFL)
    fcntl.fcntl(fd, fcntl.F_SETFL, flags & ~os.O_NONBLOCK)

    threading.Thread(target=reader, args=(fd,), daemon=True).start()

    # Activate channel — open O_RDWR is enough, but send newline to be safe
    os.write(fd, b"\n")

    while True:
        msg = input("> ")
        if msg.strip():
            os.write(fd, (msg + "\r\n").encode())

if __name__ == "__main__":
    main()
```

**Run on board:**
```bash
python3 test.py
```

### Option B — C++ (Cross-Compiled, Production-Quality)

```cpp
// test.cpp
#include <iostream>
#include <string>
#include <thread>
#include <atomic>
#include <chrono>
#include <fcntl.h>
#include <unistd.h>

static std::atomic<bool> g_running{true};
static int g_fd = -1;

void reader()
{
    char raw[256];
    std::string buf;
    while (g_running) {
        ssize_t n = read(g_fd, raw, sizeof(raw) - 1);
        if (n > 0) {
            raw[n] = '\0';
            buf += raw;
            size_t pos;
            while ((pos = buf.find('\n')) != std::string::npos) {
                std::string line = buf.substr(0, pos);
                buf = buf.substr(pos + 1);
                if (!line.empty() && line.back() == '\r') line.pop_back();
                if (!line.empty())
                    std::cout << "\rM4: " << line << "\n> " << std::flush;
            }
        } else {
            std::this_thread::sleep_for(std::chrono::milliseconds(20));
        }
    }
}

int main()
{
    g_fd = open("/dev/ttyRPMSG0", O_RDWR | O_NOCTTY | O_NONBLOCK);
    if (g_fd < 0) { perror("open"); return 1; }

    // Switch reads to blocking
    int flags = fcntl(g_fd, F_GETFL);
    fcntl(g_fd, F_SETFL, flags & ~O_NONBLOCK);

    std::thread t(reader);

    // Activate channel
    write(g_fd, "\n", 1);

    std::string input;
    while (true) {
        std::cout << "> " << std::flush;
        if (!std::getline(std::cin, input)) break;
        if (input == "quit") break;
        if (!input.empty()) {
            input += "\r\n";
            write(g_fd, input.c_str(), input.size());
        }
    }

    g_running = false;
    t.join();
    close(g_fd);
    return 0;
}
```

**Cross-compile and deploy:**
```bash
# On Ubuntu PC — source SDK first
source /opt/st/stm32mp1/.../environment-setup-*

# Compile
$CXX -o test test.cpp -pthread

# Verify it's ARM
file test   # → ELF 32-bit LSB executable, ARM

# Deploy
scp test root@<board-ip>:/home/root/

# Run on board
./test
```

---

## 10. Bidirectional LED Control — Full Example

This is the complete worked example that validates the full communication stack.

### What It Does

```
A7 sends "on\r\n"  → M4 turns LED7 on  (only if currently off)
                   → M4 replies "LED ON count=N\r\n"
A7 sends "off\r\n" → M4 turns LED7 off (only if currently on)
                   → M4 replies "LED OFF count=N\r\n"
A7 sends "on\r\n" when already on
                   → M4 replies "LED already ON count=N\r\n" (no count change)
M4 also sends      → "tick=N led=ON/OFF on_count=N\r\n" every 1 second
```

### M4 Firmware — Key Logic

```c
/* State variables */
static uint8_t  s_led_state    = 0;  // 0=off 1=on
static uint32_t s_led_on_count = 0;  // counts state transitions OFF→ON only
static uint8_t  s_a7_connected = 0;

/* Command processor */
static void process_command(const uint8_t *buf, uint16_t len)
{
    char cmd[32] = {0};
    memcpy(cmd, buf, len < 31 ? len : 31);

    // Trim whitespace
    int end = strlen(cmd) - 1;
    while (end >= 0 && (cmd[end]=='\r'||cmd[end]=='\n'||cmd[end]==' '))
        cmd[end--] = '\0';

    // Lowercase
    for (int i = 0; cmd[i]; i++)
        if (cmd[i]>='A' && cmd[i]<='Z') cmd[i] += 32;

    if (strcmp(cmd, "on") == 0) {
        if (s_led_state == 1) {
            // Already on — do not count
            snprintf(s_tx_buf, sizeof(s_tx_buf),
                     "LED already ON count=%lu\r\n", s_led_on_count);
        } else {
            // Was off → turn on, increment count
            BSP_LED_On(LED7);
            s_led_state = 1;
            s_led_on_count++;
            snprintf(s_tx_buf, sizeof(s_tx_buf),
                     "LED ON count=%lu\r\n", s_led_on_count);
        }
        VIRT_UART_Transmit(&huart0, (uint8_t*)s_tx_buf, strlen(s_tx_buf));

    } else if (strcmp(cmd, "off") == 0) {
        if (s_led_state == 0) {
            // Already off — do not count
            snprintf(s_tx_buf, sizeof(s_tx_buf),
                     "LED already OFF count=%lu\r\n", s_led_on_count);
        } else {
            // Was on → turn off (count stays the same)
            BSP_LED_Off(LED7);
            s_led_state = 0;
            snprintf(s_tx_buf, sizeof(s_tx_buf),
                     "LED OFF count=%lu\r\n", s_led_on_count);
        }
        VIRT_UART_Transmit(&huart0, (uint8_t*)s_tx_buf, strlen(s_tx_buf));
    }
}
```

### Expected Session

```
> on
[14:23:01] M4 READY. Send 'on' or 'off'
[14:23:01] LED ON count=1         ← LED7 lights up physically
> on
[14:23:03] LED already ON count=1  ← no state change, no count
> off
[14:23:06] LED OFF count=1         ← LED7 goes off
> off
[14:23:08] LED already OFF count=1 ← no state change
> on
[14:23:10] LED ON count=2          ← count increments
[14:23:11] tick=1 led=ON on_count=2
[14:23:12] tick=2 led=ON on_count=2
> quit
```

---

## 11. Deploying Firmware Without the Helper Script

### The Problem with fw_cortex_m4.sh

The ST helper script copies the ELF from its local `lib/firmware/` folder into `/lib/firmware/` every time it runs:

```bash
# Inside fw_cortex_m4.sh:
cp lib/firmware/$fmw_name $fmw_dir/   # ← overwrites your file!
```

If you copy your custom ELF to `/lib/firmware/OpenAMP_TTY_echo.elf` and then run the script, your file gets overwritten with the original ST firmware.

### The Fix — Manual Deployment

Always use a different filename for your firmware and load it manually:

```bash
# 1. Copy your ELF to the board with a different name
scp OpenAMP_TTY_echo_CM4.elf root@<board-ip>:/lib/firmware/thermo_v3.elf

# 2. Stop any running M4 firmware
echo stop > /sys/class/remoteproc/remoteproc0/state
sleep 1

# 3. Set your firmware name
echo thermo_v3.elf > /sys/class/remoteproc/remoteproc0/firmware

# 4. Start the M4
echo start > /sys/class/remoteproc/remoteproc0/state

# 5. Verify
cat /sys/class/remoteproc/remoteproc0/state   # → running
dmesg | grep "Booting fw"                      # → check size changed
ls /dev/ttyRPMSG*                              # → ttyRPMSG0 ttyRPMSG1
```

### Verify Your Firmware Loaded (Not the Old One)

```bash
dmesg | grep "Booting fw"
# → remoteproc remoteproc0: Booting fw image thermo_v3.elf, size XXXXXX
```

Check the size. If it's the same as before (219192 bytes for the original echo example) — your firmware didn't load. The size must change.

Also verify the string is in your ELF:
```bash
strings /lib/firmware/thermo_v3.elf | grep "M4 counter"
# → M4 counter: %lu    (if your counter code is compiled in)
```

### Auto-Load on Boot

Add to `/etc/rc.local` to load your firmware automatically after every power cycle:

```bash
cat > /etc/rc.local << 'EOF'
#!/bin/sh
sleep 2   # wait for system to settle
echo thermo_v3.elf > /sys/class/remoteproc/remoteproc0/firmware
echo start > /sys/class/remoteproc/remoteproc0/state
exit 0
EOF
chmod +x /etc/rc.local
```

Or use a systemd service for more control:

```bash
cat > /etc/systemd/system/m4-firmware.service << 'EOF'
[Unit]
Description=Load M4 Firmware
After=systemd-modules-load.service
DefaultDependencies=no

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/bin/sh -c '\
    echo thermo_v3.elf > /sys/class/remoteproc/remoteproc0/firmware && \
    echo start > /sys/class/remoteproc/remoteproc0/state'
ExecStop=/bin/sh -c '\
    echo stop > /sys/class/remoteproc/remoteproc0/state'

[Install]
WantedBy=multi-user.target
EOF

systemctl enable m4-firmware.service
systemctl start m4-firmware.service
```

---

## 12. Common Pitfalls & Solutions

### Problem: `fw_cortex_m4.sh: fmw_name=root.elf`

**Cause:** Running the script from the wrong directory. It determines the firmware name from the current directory name (`basename $(pwd)`).

**Fix:**
```bash
# Always cd into the example folder first
cd /usr/local/Cube-M4-examples/STM32MP157C-DK2/Applications/OpenAMP/OpenAMP_TTY_echo
./fw_cortex_m4.sh start
```

---

### Problem: `/dev/ttyRPMSG0` doesn't appear after `echo start`

**Check 1 — dmesg for errors:**
```bash
dmesg | tail -20
```

Common errors:
- `Direct firmware load for X.elf failed with error -2` → ELF not in `/lib/firmware/`
- `request_firmware failed: -2` → same as above
- `Boot failed: -2` → firmware load failed

**Check 2 — firmware is in the right place:**
```bash
ls -la /lib/firmware/
```

**Check 3 — rpmsg_tty module is loaded:**
```bash
modprobe rpmsg_tty
lsmod | grep rpmsg_tty
```

---

### Problem: `cat /dev/ttyRPMSG0` shows nothing even though M4 is running

**Cause:** The RPMsg TTY channel is not fully active until both sides are open (read AND write).

**Fix:**
```bash
# Open write side to activate channel
echo "" > /dev/ttyRPMSG0
# Now cat will receive data
cat /dev/ttyRPMSG0
```

In C++/Python — use `O_RDWR` when opening:
```c
fd = open("/dev/ttyRPMSG0", O_RDWR | O_NOCTTY | O_NONBLOCK);
```

---

### Problem: M4 counter fires 4× per second instead of 1×

**Cause:** `HAL_GetTick()` may return values in different units depending on systick configuration, OR `s_last_counter_tick = now` accumulates drift causing multiple triggers per interval.

**Fix — use `+=` not `= now`:**
```c
// WRONG — accumulates drift
if ((now - s_last_tick) >= 1000) {
    s_last_tick = now;   // ← problem

// CORRECT — drift-free
if ((now - s_last_tick) >= 1000) {
    s_last_tick += 1000;   // ← correct
```

If still firing too fast, adjust the interval:
```c
#define COUNTER_INTERVAL_MS 4000U  // try 4× if running at 4×
```

---

### Problem: virtio buffer fills up, M4 stops transmitting

**Cause:** The virtio ring is small (~512 bytes). M4 transmitting when nobody is reading on A7 fills it up.

**Fix — use `s_a7_connected` flag:**
```c
// Only transmit after A7 has opened the channel
if (s_a7_connected) {
    VIRT_UART_Transmit(&huart0, data, len);
}

// Set the flag in the RX callback
void VIRT_UART0_RxCpltCallback(VIRT_UART_HandleTypeDef *huart) {
    ...
    s_a7_connected = 1;
}
```

**Fix — safe transmit with retry:**
```c
static void tx_safe(const char *msg) {
    uint16_t len = strlen(msg);
    VIRT_UART_StatusTypeDef s =
        VIRT_UART_Transmit(&huart0, (uint8_t*)msg, len);
    if (s != VIRT_UART_OK) {
        OPENAMP_check_for_message();  // drain ring
        VIRT_UART_Transmit(&huart0, (uint8_t*)msg, len);
    }
}
```

---

### Problem: My modified firmware doesn't load — same size as original

**Cause:** The ELF on the board hasn't been updated. Either SCP didn't run, copied to wrong path, or `fw_cortex_m4.sh` overwrote it.

**Verify:**
```bash
# Check file size changed
ls -la /lib/firmware/thermo_v3.elf

# Check string is in the ELF
strings /lib/firmware/thermo_v3.elf | grep "your_unique_string"

# Check dmesg shows new size
dmesg | grep "Booting fw"
```

---

### Problem: `modprobe rpmsg_char` fails — no `/dev/rpmsg0`

**Cause:** `CONFIG_RPMSG_CHAR` is not compiled into the kernel.

```bash
zcat /proc/config.gz | grep RPMSG_CHAR
# → # CONFIG_RPMSG_CHAR is not set
```

**Solution:** Use VIRT_UART / `rpmsg_tty` instead — it uses the same OpenAMP transport, is ST's documented approach, and is already working. Raw RPMsg (`/dev/rpmsg0`) requires a kernel rebuild to enable `CONFIG_RPMSG_CHAR=m`.

---

## 13. Key Technical Notes

### VIRT_UART vs Raw RPMsg

| | VIRT_UART + rpmsg_tty | Raw RPMsg (rpmsg_char) |
|---|---|---|
| Linux device | `/dev/ttyRPMSG0` | `/dev/rpmsg0` |
| M4 API | `VIRT_UART_Transmit()` | `rpmsg_send()` |
| Data model | Byte stream | Message boundaries |
| Framing needed | Yes (add STX/ETX/CRC) | No (each write = one message) |
| Kernel config | `CONFIG_RPMSG_TTY=m` (default) | `CONFIG_RPMSG_CHAR=m` (not default) |
| ST examples | Yes, many | Limited |
| Underlying transport | Identical — OpenAMP virtio | Identical — OpenAMP virtio |

For most applications VIRT_UART is the right choice. Use raw RPMsg only if you specifically need message boundary preservation and are willing to rebuild the kernel.

### log_info() Output

`log_info()` is defined in `openamp_log.h` in the ST example. It outputs to the **ST-LINK virtual COM port** — the same physical connection as your serial console (CN11). You'll see M4 log messages mixed into your PuTTY/minicom session alongside Linux console output.

### Resource Table

Every M4 ELF must contain a `.resource_table` section describing the virtio rings and shared memory layout to remoteproc. The ST echo example generates this automatically. If you start from scratch (not recommended), you must include `rsc_table.c` from the example.

### ETZPC — Peripheral Assignment

On STM32MP157, GPIO and UART peripherals are assigned to either A7 or M4 via the ETZPC (Extended TrustZone Protection Controller). If you try to use a GPIO from M4 that's assigned to A7, it silently fails. Peripheral assignment is configured in the Linux device tree. For the DK2, ST's default assignments work for the examples. For custom hardware you may need to modify the device tree.

### HAL_GetTick() on M4

`HAL_GetTick()` returns milliseconds based on the SysTick timer. The M4 SysTick is configured by the ST BSP based on the M4 clock (typically 209 MHz on STM32MP157). The tick should be 1ms per count. If timing seems off, check `SystemCoreClock` in your startup code.

---

## 14. Next Steps

Once you have the LED control example working, the natural progression is:

### Add a Custom Protocol

Instead of plain text commands, implement a binary framed protocol for robustness:

```c
// Frame: [STX][LEN][TYPE][VERSION][SEQ][PAYLOAD...][CRC8][ETX]
#define THERMO_STX  0x02
#define THERMO_ETX  0x03
```

Benefits:
- CRC detects corrupted messages
- Type field enables multiple command types
- Sequence numbers detect lost messages
- Version field enables protocol evolution

### Implement a State Machine

Replace simple on/off with a proper FSM:

```c
typedef enum { STATE_IDLE, STATE_RUNNING, STATE_FAULT } SystemState;
```

### Add FreeRTOS Tasks

Separate concerns into tasks:

```c
xTaskCreate(rpmsg_task,  "rpmsg",  512, NULL, 3, NULL);
xTaskCreate(control_task,"ctrl",   256, NULL, 2, NULL);
xTaskCreate(sensor_task, "sensor", 256, NULL, 2, NULL);
```

### Cross-Compile a Qt Application

With the ST SDK installed:

```bash
source /opt/st/stm32mp1/.../environment-setup-*
qmake thermostat.pro
make
scp thermostat root@<board-ip>:/home/root/
```

### Get Qt on the Board

Download the X-LINUX-QT Starter Package:
```
https://www.st.com/en/embedded-software/x-linux-qt.html
```

Flash it to the SD card — gives you Qt6 runtime on the board.

### Automate the Development Loop

```bash
#!/bin/bash
# build_and_deploy.sh
set -e
# Build in CubeIDE (or via command line)
make -C path/to/project

# Deploy
echo stop > /sys/class/remoteproc/remoteproc0/state
scp OpenAMP_TTY_echo_CM4.elf root@$BOARD_IP:/lib/firmware/thermo_v3.elf
ssh root@$BOARD_IP 'echo thermo_v3.elf > /sys/class/remoteproc/remoteproc0/firmware && echo start > /sys/class/remoteproc/remoteproc0/state'
echo "Deployed. M4 state: $(ssh root@$BOARD_IP cat /sys/class/remoteproc/remoteproc0/state)"
```

---

## Summary

What you've learned and validated:

```
✅ STM32MP157 dual-core architecture (A7 Linux + M4 FreeRTOS)
✅ remoteproc — loading and managing M4 firmware from Linux
✅ OpenAMP — inter-processor communication via shared SRAM
✅ VIRT_UART on M4 / rpmsg_tty on A7 — the communication API
✅ Bidirectional data flow — A7 sends commands, M4 responds
✅ State machine logic on M4 — LED control with state tracking
✅ Drift-free 1-second timing using HAL_GetTick()
✅ Virtio buffer management — s_a7_connected pattern
✅ Firmware deployment — bypassing fw_cortex_m4.sh correctly
✅ Cross-compile toolchain — ST SDK on Ubuntu
✅ A7 application — Python and C++ test tools
```

---
The example files used above can be found in the package stm32mp1-m4-ttyrpmsg-examples.rar.
everything in one package. Here's what's inside:

```
stm32mp1-m4-ttyrpmsg-examples/
├── README.md                          ← quick start guide
├── common/
│   └── thermo_protocol.h              ← shared protocol
├── m4-firmware/
│   ├── CMakeLists.txt
│   ├── cmake/arm-none-eabi.cmake
│   └── Core/
│       ├── Inc/  main.h, rpmsg_handler.h, hvac_controller.h, sensor_uart.h
│       └── Src/  main.c, rpmsg_handler.c, hvac_controller.c, sensor_uart.c
├── a7-app/
│   ├── CMakeLists.txt
│   ├── thermostat-m4.service
│   ├── src/main.cpp
│   └── hal/stm32mp1/  RpmsgPort.h, RpmsgPort.cpp
└── tools/
    ├── led_test.cpp / led_test.py       ← LED control test (latest)
    └── thermostat_test.cpp / .py        ← general comms test
```

*Document version: 1.0 — June 2026*
*Based on: STM32MP157F-DK2, OpenSTLinux Kirkstone v22.06.15, STM32CubeMP1 v1.7.0*
