# OpenRA4M1 Core

![OpenRA4M1 Core](cover.jpg)

**Arduino core for the whole Renesas RA4M1 (R7FA4M1AB3CFM, 64-pin LQFP): all 49 I/O pins, more serial ports, I²C and SPI, clock options and ten peripheral libraries.**

Version 1.0.0 · maintained by Aleexc2000 · MIT licence · based on ArduinoCore-renesas 1.6.0

> OpenRA4M1 Core is an independent project. It is not made, endorsed or supported by Arduino. "Arduino" and "UNO" are trademarks of Arduino SA and are used here only to say which boards and software this core is compatible with.

## Contents

1. [What it is](#1-what-it-is)
2. [Installation](#2-installation)
3. [First sketch](#3-first-sketch)
4. [Pins](#4-pins)
5. [The Tools menus](#5-the-tools-menus)
6. [Clock](#6-clock)
7. [The RA4M1 libraries](#7-the-ra4m1-libraries)
8. [Core behaviours to know](#8-core-behaviours-to-know)
9. [Library compatibility](#9-library-compatibility)
10. [Designing your own board](#10-designing-your-own-board)
11. [For library authors](#11-for-library-authors)
12. [Known limits and untested parts](#12-known-limits-and-untested-parts)
13. [Release notes, licence, origin](#13-release-notes-licence-origin)

Pin map with every function of every pin: **[PINOUT.md](PINOUT.md)**.

### How sure is each statement?

Each technical statement in this manual carries one of three marks:

| **Mark** | **Meaning** |
|---|---|
| **(HW)** | Verified on hardware, on an Arduino UNO R4 Minima and/or a WeAct RA4M1 Core V1.0, both powered at 5 V |
| **(SPEC)** | Taken from the Renesas manuals (hardware manual R01UH0887EJ0110 Rev.1.10, datasheet R01DS0355EJ0110 Rev.1.10), from the board schematics, from the source code or from compilation tests; not measured on a board |
| **(UNTESTED)** | Implemented or documented, but never tried on hardware |

A mark at the end of a paragraph or list item applies to the whole paragraph or item.

---

## 1. What it is

The UNO R4 Minima and the UNO R4 WiFi use the Renesas RA4M1 microcontroller in a 64-pin package, but the official core's UNO R4 Minima board gives access to only part of it: 27 pin indices (20 of them with a D/A name), one hardware serial port, one I²C, one SPI. OpenRA4M1 Core is a copy of the official core (ArduinoCore-renesas 1.6.0, architecture `renesas_uno`) with one extra board, **RA4M1AB3CFM (LQFP-64)**, that exposes the whole chip.

It describes **the chip, not a particular board**. Any board with the R7FA4M1AB3CFM and the Arduino DFU bootloader can use it: the UNO R4 Minima, the WeAct RA4M1 Core, or your own design.

**What you get on top of the UNO R4 Minima:**

- all **49 I/O pins** of the package, each with the name `IO_Pxxx` (the Minima board has 27 indices, 20 of them on its headers); analog inputs **A6–A15**; (HW)
- up to **three more serial ports** (Serial2, Serial3, Serial4), a **second I²C** (Wire1), a **second SPI** (SPI1), the CAN bus on three pin pairs, and alternative pins for Wire, SPI and CAN, all chosen from the Tools menu; (HW)
- **clock options**: 16 MHz crystal for the CAN clock, RTC on the 32.768 kHz crystal, clock output on a pin; (HW) crystal + PLL; (UNTESTED)
- **ten libraries** for peripherals the official core does not drive: CRC, temperature sensor, watchdog with window and callback, key interrupt, analog comparators, event link, PWM on the AGT1 timer, low power, capacitive touch on 24 pins, segment LCD (chapter 7).

**What stays the same:** indices 0–26 and the names D0–D13, A0–A5 are the Minima's, with the same default Serial1, Wire, SPI and CAN pins. With every menu at its default value, every macro of the Minima's `pins_arduino.h` exists with the same value, except the USB product name (`RA4M1AB3CFM` instead of `UNO R4 Minima`). (SPEC) The examples of the official core's libraries and of 70 popular third-party libraries compile with exactly the same result as with the official UNO R4 Minima board (chapter 9). (SPEC)

**Tested on:** Arduino UNO R4 Minima and WeAct RA4M1 Core V1.0, both at 5 V, with Arduino IDE 2.3.10 and 2.3.11 on Windows 11.

---

## 2. Installation

### 2.1 Arduino IDE 2

1. **File → Preferences → Additional boards manager URLs**, add:

   ```
   https://raw.githubusercontent.com/Aleexc2000/OpenRA4M1/main/package_OpenRA4M1_index.json
   ```

2. **Tools → Board → Boards Manager**, search **OpenRA4M1 Core**, click **Install**. Use the Boards Manager, not the Library Manager: their icons in the left bar look alike. The compiler and upload tools are the same as the official core's and are downloaded from Arduino's own index: GCC 7-2017q4, dfu-util 0.11.0-arduino5, OpenOCD 0.11.0-arduino2, bossac 1.9.1-arduino5. (HW)

   On Windows the installation then asks twice for permission to install the USB driver (2.3): first *"Do you want to allow this app from an unknown publisher to make changes to your device?"* for `dpinst-amd64.exe`, answer **Yes**; then *"Would you like to install this device software?"* for the Arduino USB driver by **Arduino SA**, click **Install**. (HW)
3. **Tools → Board → OpenRA4M1 Core → RA4M1AB3CFM (LQFP-64)**.

OpenRA4M1 Core can be installed next to the official "Arduino UNO R4 Boards": they use different folders. (HW) The IDE may then propose either board for the same port (2.4): always choose **RA4M1AB3CFM (LQFP-64)** yourself in **Tools → Board**.

### 2.2 arduino-cli

```
arduino-cli config add board_manager.additional_urls https://raw.githubusercontent.com/Aleexc2000/OpenRA4M1/main/package_OpenRA4M1_index.json
arduino-cli core update-index
arduino-cli core install OpenRA4M1:renesas_uno
arduino-cli compile --fqbn OpenRA4M1:renesas_uno:ra4m1ab3cfm MySketch
```

The FQBN is **case-sensitive on every operating system**: always write `OpenRA4M1:renesas_uno:ra4m1ab3cfm`. (SPEC) Menu options are added after the board, for example `OpenRA4M1:renesas_uno:ra4m1ab3cfm:serial2=1,wire1=1` (chapter 5).

### 2.3 USB driver

**Windows.** Uploading uses dfu-util, which on Windows needs the WinUSB driver of the official core. The package carries the same driver and installs it with `post_install.bat` (Windows "dpinst" installer), which the IDE runs right after installing the package (the two permission requests of 2.1). (HW) If the official UNO R4 core was ever installed on the PC, the driver is already there. If you answered No, or the upload fails with a dfu-util error and the driver is missing, run `post_install.bat` from the installed package folder:

```
%LOCALAPPDATA%\Arduino15\packages\OpenRA4M1\hardware\renesas_uno\1.0.0\post_install.bat
```

**Linux.** `post_install.sh` adds a udev rule for USB vendor 2341 and must run as root: (SPEC)

```
sudo ~/.arduino15/packages/OpenRA4M1/hardware/renesas_uno/1.0.0/post_install.sh
```

**macOS.** (UNTESTED)

### 2.4 USB identity

The board uses the **same USB identity as the UNO R4 Minima**: 2341:0069 when the sketch runs, 2341:0369 while the bootloader waits for an upload. (HW) Consequences:

- the IDE lists both "Arduino UNO R4 Minima" and "RA4M1AB3CFM (LQFP-64)" on the same port; the name in the port menu does **not** tell which core built the running sketch; (HW)
- with **two boards connected**, dfu-util picks the board by VID:PID, not by the selected port: connect one board at a time when uploading. (SPEC; seen once during the tests)

To tell the two firmwares apart, look at the USB product name: `RA4M1AB3CFM` with this core, `UNO R4 Minima` with the official one. On Windows, in PowerShell: (HW)

```powershell
Get-PnpDevice -PresentOnly | Where-Object InstanceId -like "USB\VID_2341*" | ForEach-Object {
  [pscustomobject]@{
    Bus = (Get-PnpDeviceProperty -InstanceId $_.InstanceId -KeyName 'DEVPKEY_Device_BusReportedDeviceDesc').Data
    Id  = $_.InstanceId } } | Format-List
```

The entry whose Id has no `&MI_` is the board; its "Bus" text is the product name.

---

## 3. First sketch

### 3.1 UNO R4 Minima

Select the board, open **File → Examples → 01.Basics → Blink** and upload: the yellow L LED next to D13 blinks. Upload works as with the official core: same bootloader, same tool. (HW)

### 3.2 WeAct RA4M1 Core

**The WeAct has no LED on D13** (P111): the standard Blink shows nothing. Its blue LED is on **P012 (P2 pin 9)**, which is A10 and `IO_P012`, lit with the pin HIGH. (HW)

```cpp
void setup() {
  Serial.begin(115200);
  pinMode(IO_P012, OUTPUT);          // blue LED of the WeAct
}

void loop() {
  digitalWrite(IO_P012, HIGH); Serial.println("ON");  delay(500);
  digitalWrite(IO_P012, LOW);  Serial.println("OFF"); delay(500);
}
```

**Bootloader.** If your WeAct does not have the Arduino bootloader yet, write it once, with the Renesas Flash Programmer, through the USB boot mode built into the chip: hold the **BOOT** key (it pulls the MD pin low), press and release **RESET**, then release BOOT; the board appears as "RA USB Boot(CDC)". (SPEC) The file to write is the Minima bootloader shipped with the core, `bootloaders/UNO_R4/dfu_minima.hex`; it works on the WeAct. (HW) After that, uploads from the IDE work as on the Minima.

### 3.3 If something goes wrong

| **Symptom** | **Cause and remedy** |
|---|---|
| Upload fails with a dfu-util error | Driver missing (2.3), or two boards with the same VID:PID connected (2.4) |
| Compilation stops with `#error` naming two instances | Two menu choices use the same pin or channel: change one menu (5.2) |
| A note starting with `RA4M1:` during compilation | A menu choice took the pins of a default peripheral, which is now unusable (5.2) |
| Nothing blinks on the WeAct | Use `IO_P012`, not `LED_BUILTIN` (3.2) |
| After an upload the board disappears: no port, Windows does not see it | The sketch stopped before USB started, for example SoftwareSerial on a pin above 19 (4.3). Press **RESET twice quickly**: the bootloader waits for an upload, as USB 2341:0369, listed as a DFU port (for example `2-1`); select that port and upload a corrected sketch. On the WeAct no LED shows that the bootloader is waiting: check the port list. (HW) |
| `analogRead(6)` gives strange values | It reads A13, not A6: always use the names (4.2) |

### 3.4 Chip Tour: every part of the chip in one sketch

**File → Examples → RA4M1_Common → RA4M1_ChipTour** is a programming manual written in code. It has one tab per topic (P01_Pins … P31_NotCovered): pins, digital I/O, analog inputs, DAC, PWM and tone, interrupts, serial ports, I²C, SPI, CAN, clock, RTC, time, EEPROM, op-amps, the ten libraries of chapter 7, USB keyboard and mouse, timers, FreeRTOS. For each function it shows every option and overload, the pins it can use (tables in the comments, with the header positions on the Minima and on the WeAct) and its limits.

- Each snippet says which Tools options it needs, which pins it uses, what it cannot be combined with, and how sure it is (HW, SPEC, UNTESTED).
- To try one, remove the comment lines around its code in its tab and uncomment its call in `setup()` of the main tab.
- Lines starting with `//>` are variants: other ways to call the same functions.
- Every snippet, with and without its variants, compiles with the options it lists (SPEC). The status of a snippet comes from the project test of the same function, not from running the snippet itself.

## 4. Pins

The full map, with every function of every pin, the TRM table it comes from (Tables 19.5–19.17 of the hardware manual) and the header position on the Minima and the WeAct, is in **[PINOUT.md](PINOUT.md)**. This chapter gives the rules.

### 4.1 Names

- **Indices 0–26** and **D0–D13, A0–A5** are the Minima's (indices 20–26 are P500, P012, P013, P501, P502, P108, P300). (SPEC)
- Every pin has a name **`IO_Pxxx`** equal to its index, for example `IO_P411` = 41. Indices 0–48 cover the 49 I/O pins; P201 (MD), P914 and P915 (USB) have none. (SPEC)
- The new analog inputs are **A6–A15**: A6 = P004, A7 = P003 (as on the Nano R4), A8 = P010, A9 = P011, A10 = P012, A11 = P013, A12 = P015, A13 = P500, A14 = P501, A15 = P502. (SPEC; channels of A6, A7, A9, A12 checked on hardware: HW)
- `NUM_DIGITAL_PINS` stays 20 and `NUM_ANALOG_INPUTS` 6, as on the Minima: some libraries size their tables with them. (SPEC)

### 4.2 Analog inputs

- **Always use the names.** `analogRead(n)` with n < 14 reads A0 + n, so `analogRead(6)` reads index 20 = P500 = **A13**, not A6. (SPEC)
- **AN019 (P103 = D4) and AN020 (P102 = D5)** have no A name. Read them with the port overload, which needs an extra include: (HW)

  ```cpp
  #include "analog.h"
  int v = analogRead(BSP_IO_PORT_01_PIN_03);   // AN019 on P103 (D4)
  ```

  Without the include the call compiles with a warning and reads A3 or A2; `analogRead(IO_P103)` reads A4. (HW)
- `analogReadResolution()` scales the result; it does not change the converter. (HW)
- **Port 0 (P000–P015)** is referred to AVCC0. While the high-precision channels AN000–AN010 are converting, do not use port 0 pins as GPIO, IRQ2/IRQ3 inputs or touch transmit pins. (SPEC)
- On the **Minima**, A10 (P012) and A11 (P013) drive the TX and RX LEDs: they are not clean analog inputs. (SPEC)
- **A8 (P010)** is also VREFH0, the external ADC reference. On the WeAct it is tied to VCC through 5.1 kΩ with 1 µF to GND and reads full scale (HW). On the Minima it is the AREF pin, with 1 µF to GND and the 5.1 kΩ resistor to 5 V not mounted: on our board AREF measured about 0.1 V (HW). On both boards A8 is not a free analog input; if you use AREF as a reference, feed it yourself. (SPEC, schematics)

### 4.3 Digital pins, PWM, interrupts

- **Input-only pins:** P200 (NMI, no internal pull-up), P214 and P215 (sub-clock pins, see 6.3). (SPEC)
- **P407 (index 48)** is the USB_VBUS input. Both boards connect it to a voltage divider (WeAct: from the USB VBUS; Minima: from the board's 5 V rail, so it does not tell whether USB is connected): **never drive it**. (SPEC)
- **P108 and P300** (indices 25, 26) are the SWD debug pins: using them as GPIO disables debugging. (SPEC)
- **5 V tolerant inputs:** P205, P206, P400, P401, P402, P407, P408 accept up to 5.8 V whatever the supply; every other pin must stay within VCC + 0.3 V (port 0 within AVCC0 + 0.3 V). On a 5 V board all pins accept 5 V signals. (SPEC)
- **PWM:** every pin with a GPT channel can be used with `analogWrite()`, 490 Hz by default. At most **20 different pins** can be started with `analogWrite()` in one run of the sketch. (HW; the 20-pin limit: SPEC)
- **External interrupts:** `attachInterrupt()` works on the pins with an IRQ channel 0–14. **IRQ15 (P011, A9) cannot be used** with `attachInterrupt()`. After `detachInterrupt()`, call `pinMode(pin, INPUT)` to release the pin completely. (HW; the `detachInterrupt()` note: SPEC)
- **Each IRQ channel serves one pin at a time**: for example D2 (P105), P206 and P400 are all IRQ0. Use `attachInterrupt()` on at most one pin per channel (PINOUT.md, section 3.7; TRM §19.2.5). (SPEC)
- `OUTPUT_OPENDRAIN` does **not** make the pin open-drain, and `INPUT_PULLDOWN` behaves as `INPUT` (the chip has no pull-down resistors). (HW)
- **SoftwareSerial accepts only pins 0–19** (`NUM_DIGITAL_PINS` stays 20, see 4.1): with a higher index an `assert` in the library's constructor stops the board at start-up. With a global `SoftwareSerial` object this happens **before USB starts**: no port appears, and the board must be recovered with a double press of RESET (3.3). On the extra pins use the hardware ports Serial2–Serial4 (chapter 5). (SPEC; effect of the assert and recovery: HW)
- `RA4M1_mappaPin(Serial)` prints which peripheral each pin is assigned to (output in Italian in version 1.0.0). (HW)

---

## 5. The Tools menus

### 5.1 The eleven menus

With the board selected, the **Tools** menu shows eleven extra menus. **The first option of every menu is the UNO R4 Minima behaviour**, and it is the default. Each extra serial port costs about 1.2 KB of RAM even if the sketch does not use it; Wire1 and SPI1 cost RAM only when the sketch uses the Wire or SPI library. The option label in the IDE also says which pins and functions you lose. (SPEC)

| **Menu (FQBN key)** | **Options** |
|---|---|
| **Clock** (`c1clock`) | 0: HOCO 48 MHz, P212/P213 free (default) · 1: HOCO 48 MHz + 16 MHz crystal for the CAN · 2: 12 MHz crystal + PLL 48 MHz (UNTESTED) · 3: 8 MHz crystal + PLL 48 MHz (UNTESTED) |
| **Sub-clock and RTC** (`c2rtc`) | 0: sub-clock running, RTC on LOCO (default) · 1: RTC on the 32.768 kHz crystal (crystal required) · 2: sub-clock stopped, RTC on LOCO, P214/P215 free as inputs |
| **CLKOUT** (`c3clkout`) | 0: off (default) · 1: on D11 (P109) · 2: on P205 |
| **CAN** (`can`) | 0: TX D4 / RX D5 (default) · 1: TX D11 / RX D12 · 2: TX P401 / RX P402 |
| **Serial2 (SCI1)** (`serial2`) | 0: off (default) · 1: TX P501 / RX P502 (as the UNO R4 WiFi) · 2: TX P401 / RX P402 · 3: TX P213 / RX P212 |
| **Serial3 (SCI0)** (`serial3`) | 0: off (default) · 1: TX P205 / RX P206 · 2: TX P411 / RX P410 · 3: TX A4 / RX A5 |
| **Serial4 (SCI9)** (`serial4`) | 0: off (default) · 1: TX P409 / RX P408 · 2: TX D11 / RX D12 (as the Serial of the UNO R4 WiFi) |
| **SPI (channel B)** (`spi`) | 0: MOSI D11 / MISO D12 / SCK D13 (default) · 1: MOSI D11 / MISO D12 / SCK P204, frees D13 |
| **SPI1** (`spi1`) | 0: off (default) · 1: hardware, MOSI P411 / MISO P410 / SCK D5 · 2: hardware, MOSI A4 / MISO A5 / SCK D5 · 3: on SCI0, MOSI P411 / MISO P410 / SCK P204 · 4: on SCI1, MOSI P501 / MISO P502 / SCK P400 · 5: on SCI9, MOSI P409 / MISO P408 / SCK P204 |
| **Wire (IIC1)** (`wire`) | 0: SDA A4 / SCL A5 (default) · 1: SDA P206 / SCL P205 |
| **Wire1 (IIC0)** (`wire1`) | 0: off (default) · 1: SCL P400 / SDA P401 (as the UNO R4 WiFi and Nano R4) · 2: SCL P204 / SDA P401 · 3: SCL P408 / SDA P401 |

All options were tested on hardware except the two PLL options of the Clock menu. SPI1 on a SCI channel works only in SPI mode 0, MSB first (8.1). (HW)

Each option also defines a macro `RA4M1_<MENU>` with its number (for example `RA4M1_SERIAL2 == 1`), so a sketch can check which option is selected. (SPEC)

In the Arduino IDE 2 the menus appear in alphabetical order of their key, so the clock menus (keys c1–c3) come first. (HW) They appear only after the IDE has finished indexing (HW).

### 5.2 Conflicts are checked when compiling

The menus cannot hide options, so the core checks every combination when it compiles. All 497 664 combinations were checked with the compiler's preprocessor against an independent model. (SPEC)

- **Two choices on the same pin or channel → compilation error.** The `#error` names the two instances and the menus to change. Example: Wire1 on P400/P401 together with CAN on P401/P402. (SPEC)
- **A choice takes the pins of a default peripheral → a note.** The default peripheral becomes unusable and the build prints a note. Example: Serial3 on A4/A5 makes Wire unusable. The note appears only when the core is recompiled, that is after a menu change. (SPEC)
- Conflicts can be on the **channel**, not only on the pins: Serial4 and SPI1 on SCI9 use different pins but the same SCI channel. (SPEC)
- **At run time nothing is checked:** if the sketch or a library calls `begin()` on a peripheral whose pins are taken, the last `begin()` wins. The same holds for `pinMode()`, `analogWrite()` and `attachInterrupt()` on those pins. (SPEC)

In version 1.0.0 the conflict messages and the notes are in **Italian** (the menu labels are in English).

### 5.3 Interrupt slots

The chip has 32 interrupt slots. The core takes them in order and never gives them back; 5 are already taken before `setup()` (USB and `millis()`). Costs: each UART 4, each I²C (master or slave) 4, SPI on a SCI channel 4, I²C on a SCI channel 3, hardware SPI 0, CAN 3, each `attachInterrupt()` channel 1, a timer with a callback (for example `tone()`) 1. A second `begin()` of the same UART or CAN reuses its slots. The libraries of chapter 7 take at most one slot per event. If the slots run out, `Serial.begin()` of an extra port does not stop: the code opens the port with invalid interrupt vectors (SPEC); what the port then does was never tested (UNTESTED). (HW for the rest of this paragraph)

---

## 6. Clock

### 6.1 Default: the Minima's

By default the CPU runs at 48 MHz from the internal HOCO oscillator, exactly as on the Minima; the external crystal pins P212/P213 are free I/O. (SPEC) In every Clock option the CPU stays at 48 MHz with the Minima's dividers: only the source changes, and `millis()`, Serial, I²C, SPI and CAN timing stay correct. (HW for options 0 and 1)

**How accurate is the HOCO?** With the board connected to a computer (USB host), the HOCO follows the host's USB timing: we measured −11 to +31 ppm with two PCs, and `millis()` within 4 ppm of a DS3231 reference; the mechanism is not documented by Renesas. Without a USB host (USB charger or no USB) only the datasheet tolerance applies, ±1 % between −20 and 85 °C; on our WeAct it ran 634 ppm fast. For accurate timekeeping without a computer use the crystal options or an external RTC. (HW)

### 6.2 Clock menu

- **Option 1 — 16 MHz crystal for the CAN.** The CPU stays on the HOCO; the crystal on P212/P213 clocks the CAN controller, which is then within the conditions of the hardware manual. The bit rates 125 k, 250 k, 500 k and 1 Mbit/s use 16 time quanta, sampling at 81.25 %; 300 kbit/s cannot be obtained from 16 MHz and `CAN.begin()` returns false. Tested on a real bus between a WeAct and a Minima with two TJA1050 transceivers, 1000 exchanges out of 1000 at every speed. The WeAct has this crystal (X1); the Minima has only empty pads. (HW)
- **Options 2 and 3 — 12 or 8 MHz crystal + PLL to 48 MHz.** Sequence checked against the hardware manual and compiled. (UNTESTED)
- **If the crystal does not start** (for example option 1 on a Minima), the board waits at least 100 ms, then keeps running on the HOCO with the oscillator left on; USB works and the CAN stays on its default clock. (HW)
- **Without option 1 the CAN runs outside the conditions of the hardware manual** (clock from the HOCO through the peripheral clock). On a real bus with transceivers it worked without errors from 125 kbit/s to 1 Mbit/s, but this is not guaranteed by the manufacturer. (HW)
- With the PLL, if the crystal stops while running, the chip clock stops (SPEC, hardware manual; not tested): oscillation stop detection is not enabled.

### 6.3 Sub-clock and RTC menu

- **Option 0 (default)**: as on the Minima, the core starts the 32.768 kHz sub-clock oscillator on P214/P215 and the RTC runs on the internal LOCO. The LOCO tolerance is wide: the RTC on the LOCO can be off by up to about 15 % (SPEC); on our Minima it ran 0.47 % slow (HW).
- **Option 1**: RTC on the 32.768 kHz crystal (WeAct: X2). Measured +28.9 ppm against a DS3231. Only with the crystal mounted. (HW)
- **Option 2**: sub-clock stopped; P214 and P215 become input pins. (HW: oscillator stopped; use as inputs: SPEC)
- To change the RTC source, power the board off (and remove the backup battery, if any): the hardware manual wants the source chosen once after power-up. (SPEC)

### 6.4 Clock output and clock report

With the CLKOUT menu on D11 or P205, the sketch sends a clock to the pin: (HW)

```cpp
RA4M1_clockOut(RA4M1_CLKOUT_HOCO, 32);   // 48 MHz / 32 = 1.5 MHz on the CLKOUT pin
RA4M1_clockOutStop();
```

Sources: `RA4M1_CLKOUT_HOCO`, `_MOCO`, `_LOCO`, `_MOSC` (crystal), `_SOSC` (sub-clock); dividers 1, 2, 4 … 128. `RA4M1_clockOut()` returns false with the menu off, with a stopped source, with an invalid divider, above 16 MHz, or with the MOCO not divided by 2. (HW)

`RA4M1_infoClock(Serial)` prints the menu options, whether the crystal and PLL started, the CAN clock source and the clock registers (in Italian in 1.0.0). (HW)

---

## 7. The RA4M1 libraries

Ten libraries for peripherals that the official core does not drive, plus `RA4M1_Common`, a helper used by the others, which also holds the **RA4M1_ChipTour** example (3.4). They are installed with the core and appear under **File → Examples** when the board **RA4M1AB3CFM (LQFP-64)** is selected. Each has one example, named `<peripheral>_Base`, except RA4M1_SLCDC (`LCD_SetteSegmenti`).

- They are part of this core and are tested only with its board. They declare `architectures=renesas_uno`, so they can also be copied by hand into your sketchbook `libraries` folder and used with the official UNO R4 Minima board (copy RA4M1_Common too; the `IO_Pxxx` names and some pins do not exist on the official board), but that is not tested or supported.
- **In version 1.0.0 the comments and the examples are in Italian**; the function names are in English. English comments and examples come with version 1.0.1.
- Functions passed as callbacks run inside an interrupt: keep them short, do not use `Serial` or `delay()` in them.
- Every library was tested on hardware with its own test sketch on the WeAct and the Minima, except where noted; the test reports are kept in the development repository (not public).

| **Library** | **Peripheral** | **Example** | **Tested on** |
|---|---|---|---|
| [RA4M1_CRC](#71-ra4m1_crc) | CRC calculator | CRC_Base | WeAct, Minima |
| [RA4M1_TSN](#72-ra4m1_tsn) | Temperature sensor | TSN_Base | WeAct, Minima |
| [RA4M1_WDT](#73-ra4m1_wdt) | Watchdog timer | WDT_Base | WeAct, Minima |
| [RA4M1_KINT](#74-ra4m1_kint) | Key interrupt | KINT_Base | WeAct, Minima |
| [RA4M1_ACMPLP](#75-ra4m1_acmplp) | Analog comparators and 8-bit DAC | ACMPLP_Base | WeAct, Minima |
| [RA4M1_ELC](#76-ra4m1_elc) | Event link controller | ELC_Base | WeAct, Minima |
| [RA4M1_AGT](#77-ra4m1_agt) | PWM on timer AGT1 | AGT_Base | WeAct (the Minima does not connect the AGT1 pins) |
| [RA4M1_LowPower](#78-ra4m1_lowpower) | Sleep and Software Standby | LowPower_Base | WeAct, Minima |
| [RA4M1_CapacitiveTouch](#79-ra4m1_capacitivetouch) | Capacitive touch (CTSU) | CapacitiveTouch_Base | WeAct, Minima |
| [RA4M1_SLCDC](#710-ra4m1_slcdc) | Segment LCD controller | LCD_SetteSegmenti | WeAct, Minima, without a display |

### 7.1 RA4M1_CRC

Hardware CRC calculator: CRC-32 of 1 KB in 110 µs instead of about 3.2 ms in software. (HW)

```cpp
#include <RA4M1_CRC.h>
RA4M1_CRC crc;
crc.begin(CRC_32);
uint32_t r = crc.compute(data, length);      // or add() piece by piece, then result()
```

- Presets: `CRC_8_SMBUS`, `CRC_16_MODBUS`, `CRC_16_XMODEM`, `CRC_16_CCITT_FALSE`, `CRC_32`, `CRC_32C`. Generic mode: `begin(polynomial, msbFirst, init, xorOut)` with the five polynomials of the chip (`CRC_POLY_8`, `_16`, `_CCITT`, `_32`, `_32C`). All checked against the standard check values of "123456789" and a software calculation. (HW)
- `reset()`, `add()`, `result()` (does not change the state), `compute()`, `width()`, `end()`.
- One calculation at a time: the chip has one CRC unit. (SPEC)
- Not possible in hardware: CRC-8 Dallas/Maxim (1-Wire, DS18B20) and CRC-8 Sensirion, whose polynomials the chip does not have. (SPEC)

### 7.2 RA4M1_TSN

Temperature of the chip (the silicon, usually a few degrees above ambient), from the factory calibration.

```cpp
#include <RA4M1_TSN.h>
TSN.begin();                       // AVCC0 = 5.000 V
float t = TSN.readCelsius();       // average of 8 conversions
```

- The result depends on the real **AVCC0** voltage: 1 % error on AVCC0 gives about 2.8 °C. Pass the measured value, `TSN.begin(4.853)`, or on the Minima `TSN.begin(analogReference())`, which measures it through the divider on P500. (SPEC)
- `readRaw()`, `readVoltage()`, `setOffset()`, `calibration()`, `avcc0()`, `end()`.
- Measured: chip +1.45 °C (WeAct) and +0.77 °C (Minima) above a DS3231 reading. The datasheet gives ±1.5 °C relative accuracy; with the single factory calibration point and the typical slope used here, the hardware manual expects a larger error (TRM Fig. 37.2). (HW for the measurements, SPEC for the rest)
- `analogRead()` works normally after a temperature reading. (HW)

### 7.3 RA4M1_WDT

Watchdog timer with only the settings the chip really has, a refresh window, and an optional callback instead of the reset.

```cpp
#include <RA4M1_WDT.h>
RA4M1_WDT wdt;
wdt.begin(1000);          // smallest period >= 1000 ms: 1398 ms
// in loop():
wdt.refresh();
```

- `begin(timeoutMs, windowStartPercent)`: the window (25, 50, 75, 100 %) makes a refresh valid only in the last part of the period; a refresh outside the window resets the board. Maximum period 5592 ms. (HW)
- `onTimeout(function)` before `begin()`: the function runs (in the NMI) instead of the reset. After it the counter stops; `refresh()` restarts it. (HW)
- `stopInSleep(false)` before `begin()`: keep counting in Sleep. `getTimeout()`, `getCounter()`.
- `RA4M1_WDT::causedReset()`: whether the last reset came from the watchdog. It is **also true right after an upload** (HW); the flag is probably left set by the bootloader. To recognise a reset caused by your own watchdog, write a marker in a backup register (VBTBKR, not cleared by any reset) before it can expire and check it at start-up. (SPEC)
- **One `begin()` per run, and never together with the core's `WDT` library**: the chip accepts the configuration once until the next reset. (SPEC) A software reset allows a new configuration. (HW)
- Why not the core's `WDT` library? For some timeouts (0, 3–21, 88–174 ms) it writes dividers that the hardware manual forbids (SPEC). On our two chips the /16 and /256 cases (3–10 and 88–174 ms) counted as the nominal divider and the reset came (HW); 0 ms and 11–21 ms (/1 and /32) were not tested (UNTESTED). No guarantee on other chips.
- The independent watchdog (IWDT) is not available: it can only be started from the boot area, which belongs to the bootloader. (SPEC)

### 7.4 RA4M1_KINT

One interrupt for up to 8 pins: **KR00–KR07 = P100–P107** (TRM Table 19.6), on the Minima A5, A4, D5, D4, D3, D2, D6, D7.

```cpp
#include <RA4M1_KINT.h>
RA4M1_KINT keys;
keys.attachPin(2, INPUT_PULLUP);       // before begin()
keys.attachPin(3, INPUT_PULLUP);
keys.begin(FALLING);                   // one edge for all pins; optional callback(mask)
uint8_t m = keys.read();               // bit n = KRn, cleared by the read
```

- `RA4M1_KINT::channel(pin)` gives the KR number of a pin (−1 if none); `end()`.
- Rising and falling edges, 20 µs pulses all counted, same interrupt slot after a second `begin()`; wakes the chip from Software Standby (7.8). (HW)

### 7.5 RA4M1_ACMPLP

Two low-power analog comparators. The threshold can be the internal reference (about 1.44 V), a pin, or the 8-bit DAC (from 0 to VCC − 1.4 V). Window mode, interrupts, filter, output pin.

| **Comparator** | **Input** | **Reference pin** |
|---|---|---|
| ACMPLP0 | P100 (A5) | P101 (A4) |
| ACMPLP1 | P102 (D5), or P501 | P103 (D4), or P500 with input P501 |

Output VCOUT on P110 (D12). Input P501 for ACMPLP1: `RA4M1_ACMPLP cmp(ACMPLP1, IO_P501);`. (SPEC, TRM Table 39.2 and Tables 19.6, 19.7, 19.13)

```cpp
#include <RA4M1_ACMPLP.h>
RA4M1_ACMPLP cmp(ACMPLP0);
cmp.begin(ACMPLP_REF_DAC8, 2.5);       // threshold 2.5 V from the DAC8
bool above = cmp.read();
cmp.attachInterrupt(onCross, RISING);  // RISING, FALLING, CHANGE
```

- `RA4M1_ACMPLP::setVcc(4.85)` sets the VCC used for DAC8 thresholds (default 5.0 V). `beginWindow(low, high)`, `setThreshold()`, `setWindow()`, `detachInterrupt()`, `filter(0/1/8/32)`, `output(enable, inverted)`, `speed(ACMPLP_FAST / ACMPLP_SLOW)` before the first `begin()`, `end()`.
- Measured: internal reference 1.464–1.483 V; DAC8 thresholds within 21 mV; window mode, interrupts, VCOUT, filter, slow speed. (HW) Reference from a pin and input P501: compiled only. (UNTESTED)
- `begin()`, `setThreshold()` and `end()` of one comparator stop the other for about 100 µs. (SPEC)
- Do not use `analogRead()` on the comparator pins. A5/A4 are also Wire, D12 is also SPI MISO. (SPEC)
- Calling `analogWrite()` on A0 (DAC12) with the value it already has gave one extra comparator interrupt without filter: probably a glitch of the DAC output. (HW; cause: UNTESTED)

### 7.6 RA4M1_ELC

The Event Link Controller connects an event of a peripheral to an action of another one, **without the CPU**: a timer starts the ADC, a pin starts a timer, a timer sets a pin.

```cpp
#include <RA4M1_ELC.h>
RA4M1_ELC elc;
pinMode(7, INPUT_PULLUP);
pinMode(13, OUTPUT);
elc.begin();
elc_event_t pressed = elc.pinEvent(7, FALLING);   // falling edge on D7 (P107)
elc.pinOnEvent(13, HIGH, pressed);                // sets D13 (P111) HIGH, no code involved
```

- `link(destination, event)`, `unlink()`, `trigger(0 or 1)` (software events), `pinOnEvent()`, `releasePin()`, `latchOnEvent()` and `latched()` (store input pins at the event), `pinEvent()`, `end()`. Events and destinations are the FSP names `ELC_EVENT_…` and `ELC_PERIPHERAL_…`; `RA4M1_ELC.h` lists the most useful ones. While a pin is driven by the ELC, `digitalWrite()` has no effect on it: call `releasePin()` first. All pins of one port share the same event.
- **Only ports 1–4 (P1xx–P4xx)** can be driven or used as event sources: it is a limit of the chip. The WeAct LED (P012, port 0) cannot be driven by the ELC. (SPEC)
- `begin()` keeps the links made by other code; `end()` removes only its own. (HW)
- **SoftwareSerial uses the ELC**: its `begin()` deletes all links and its `end()` switches the ELC off. With SoftwareSerial, start it first and do not use `ELC_PERIPHERAL_GPT_A`. (SPEC; together: UNTESTED)

### 7.7 RA4M1_AGT

PWM on the low-power timer AGT1 (AGT0 is the time base of `millis()` and is not touched). One frequency, two independent duty cycles, one square-wave output. From the internal LOCO or the 32.768 kHz crystal it keeps counting in Software Standby and can wake the chip (SPEC; wake-up from the LOCO: HW); whether the PWM outputs keep running in Standby is UNTESTED.

| **Pin** | **Output** |
|---|---|
| P411 (index 41) | PWM, own duty: `write(IO_P411, percent)` |
| P410 (index 40) | PWM, own duty: `write(IO_P410, percent)` |
| P205 (index 33) | Square wave at 50 %, **half** the frequency: `squareWave(true)` |

The WeAct has them on the headers; **the Minima does not connect them**. (SPEC, TRM Tables 19.8, 19.12)

```cpp
#include <RA4M1_AGT.h>
RA4M1_AGT pwm;
pwm.begin(1000.0f);               // 1 kHz from PCLKB
pwm.write(IO_P410, 75.0f);        // 75 %
```

- Sources: `AGT1_CLOCK_PCLKB` 45.8 Hz – 12 MHz; `AGT1_CLOCK_LOCO` and `AGT1_CLOCK_SUBCLOCK` 0.0039 Hz (256 s) – 16 384 Hz. `frequency()` gives the real frequency after rounding (for example 993 Hz for 1000 Hz from the LOCO). (HW)
- Duty changes take effect from the next period, without glitches; 0 % and 100 % make the pin a fixed output. `setFrequency()` restarts the timer. `onPeriod(f)`, `onCompare(pin, f)`, `end()`. (HW)
- **tone()** takes the AGT1 only when all GPT timers are busy. `begin()` returns false if the AGT1 is already used; `beginForced()` takes it anyway (then do not call `tone()` or `noTone()`). After `begin()` the AGT1 stays reserved until reset and `tone()`, if it needs it, stays silent. (HW)
- The sub-clock source needs the 32.768 kHz crystal (WeAct: yes; Minima: no). (SPEC)
- Frequency and duty were measured by the chip itself (HW); not checked with an external instrument (UNTESTED).

### 7.8 RA4M1_LowPower

Two modes: **`sleep()`** stops the CPU only (everything else runs, return is immediate); **`standby()`** (Software Standby) also stops the flash, the HOCO and most peripherals, keeping RAM, registers and pin states; wake-up takes about 50 µs. (SPEC)

```cpp
#include <RA4M1_LowPower.h>
RA4M1_LowPower lp;
lp.attachWakeup(2, onButton, FALLING);    // pin with an IRQ, wakes the chip
RA4M1_WakeSource why = lp.standby();      // or lp.standby(5000) for 5 s
```

**Rule:** each wake-up source is prepared with the library that owns it; this library only chooses which sources may wake the chip (`wakeOn()`) and puts it to sleep.

| **Source** | **Prepare with** | **Then** |
|---|---|---|
| Pin with an IRQ | `attachInterrupt(…)`, or all in one: `attachWakeup(pin, f, mode)` | `wakeOn(WAKE_PIN, pin)` |
| Key interrupt | RA4M1_KINT `attachPin()`, `begin()` | `wakeOn(WAKE_KINT)` |
| Comparator ACMPLP0 | RA4M1_ACMPLP `begin()`, `filter(0)`, `attachInterrupt()` | `wakeOn(WAKE_COMPARATOR)` |
| RTC alarm / periodic | `RTC.begin()`, `RTC.setAlarmCallback()` / `RTC.setPeriodicCallback()` | `wakeOn(WAKE_RTC_ALARM)` / `wakeOn(WAKE_RTC_PERIOD)` |
| AGT1 | RA4M1_AGT `begin(hz, AGT1_CLOCK_LOCO)`, `onPeriod()` / `onCompare()` | `wakeOn(WAKE_AGT1_PERIOD)` … |
| Time only | nothing | `standby(ms)` / `sleep(ms)` |

- Tested wake-up sources: pin, KINT, ACMPLP0, AGT1 from the LOCO, RTC periodic and alarm, from both Sleep and Software Standby. (HW) AGT1 compare and AGT1 from the sub-clock: (UNTESTED)
- **`millis()` stops in Software Standby.** `compensateMillis(true)` adds the sleep time after `standby(ms)`; `sleptMs()` tells how long it slept. (HW) `compensateMillis()` writes `agt_time_ms`, an internal variable of the official core 1.6.0: if a future core renames it, the library stops compiling. (SPEC)
- **`standby(ms)`** uses the AGT1 on the LOCO. If the AGT1 is busy it falls back on the RTC periodic interrupt (error up to 1/16 of the time, at least 4 ms) and, if the RTC is not running, starts it at 1 January 2000. After `standby(ms)` with the AGT1, the AGT1 stays reserved: `tone()` will not use it. (HW for the fallback; the rest SPEC)
- **USB:** in Software Standby the USB clock stops. `standby()` therefore disconnects the USB before sleeping and reconnects it on wake-up: the serial port disappears and comes back about 0.55 s later; the IDE 2 Serial Monitor should reopen it by itself (UNTESTED). Call `Serial.flush()` before `standby()` and wait for the port (`while (!Serial && …)`) before printing. Without this (`usbReconnect(false)`) the USB serial no longer works after a Standby until reset. `sleep()` does not touch the USB. (HW)
- **RTC after Standby:** read `RTC.getTime()` at least 8 ms (1/128 s) after waking; earlier it still gives the time before the sleep. (HW)
- If a chosen source is not ready, the call returns `WAKE_NONE` without sleeping, with the reason in `lastError()`: `LP_SOURCE_NOT_READY`, `LP_COMPARATOR_FILTER`, `LP_AGT1_CLOCK` (AGT1 on PCLKB stops in Standby), `LP_TIMER_BUSY`, `LP_DMA_ACTIVE`, `LP_NO_SOURCE`. (HW, except `LP_DMA_ACTIVE`: SPEC)
- Output pins and LEDs keep their state in Standby and keep drawing current. Current consumption has not been measured. (UNTESTED)

### 7.9 RA4M1_CapacitiveTouch

Capacitive touch on **all 24 touch channels** of the chip, with **the same API as the official `Arduino_CapacitiveTouch` library**: to switch, change the `#include` and the class name.

```cpp
#include <RA4M1_CapacitiveTouch.h>
RA4M1_CapacitiveTouch button(LOVE_BUTTON);   // P204, the "LOVE" pad of the Minima
button.begin();                              // TSCAP capacitor on D10 (P112)
if (button.isTouched()) { … }
```

- **A 10 nF capacitor (9–11 nF) between the TSCAP pin and GND is required**: on D10 (P112) with `begin()`, or on P205 with `begin(IO_P205)`. Without it, or with a bad one, the counts are meaningless or about one third of normal and touches are barely visible. (HW)
- Touch pins: P204, P206, P303, P407, P408, P409, P410, P411, P302, P301, P109, P304, P111, P104, P402, P401, P400, P000, P001, P113, P015, P010, P011, P105. On the Minima: D0, D1, D2, D3, D8, D9, D11, D13, A1, A2 and the LOVE pad. On the WeAct all are on the headers except P407; P010 has a 1 µF capacitor and cannot be used. (SPEC)
- `read()` gives the difference from the baseline (never negative), `isTouched()` compares it with the threshold (default 500), `setThreshold()`, `getThreshold()`; added: `readRaw()`, `calibrate()`, `getBaseline()`, `end()`, `channel(pin)`. (HW)
- One reading takes 0.41 ms and uses no interrupt slot and no DTC (HW), so `RA4M1_LowPower` can put the chip in Standby between readings (SPEC; not tested together).
- Keep fingers away during `begin()`: the baseline is measured then (`calibrate()` measures it again). With a finger directly on a large bare pad the count can saturate (65535); the touch is still detected. (HW)
- Do not use this library and `Arduino_CapacitiveTouch` at the same time. The official library also works with this core's board, on its 11 pins. (HW, Minima)

### 7.10 RA4M1_SLCDC

Drives a **bare segment LCD glass** (no controller on the panel): COM rows and SEG columns. The library switches pixels on and off; which pixels form a digit depends on the panel and is up to the sketch (see the example `LCD_SetteSegmenti`, a seven-segment display).

```cpp
#include <RA4M1_SLCDC.h>
RA4M1_SLCDC lcd;
lcd.begin(LCD_STATIC);         // 1 COM, external resistor divider, 64 Hz, LOCO clock
lcd.attachPin(IO_P400);        // SEG4
lcd.pixel(IO_P400, 0, true);   // SEG4 × COM0 on
```

- **Fixed pins:** VL1–VL4 = P100–P103 (A5, A4, D5, D4: the default Wire cannot be used), COM0–COM3 = P104–P107 (D3, D2, D6, D7), COM4–COM7 = P113, P301, P302, P303 with 8 COM, CAPH/CAPL = P111/P112 (D13/D10) for boost and capacitor split. SEG pins: see `RA4M1_SLCDC.h` and PINOUT.md; on the Minima only D0, D1, D8, D9, D11, D12 and the LOVE pad. (SPEC, TRM Tables 45.3–45.4)
- Modes `LCD_STATIC`, `LCD_2_HALF`, `LCD_3_HALF`, `LCD_3_THIRD`, `LCD_4_THIRD`, `LCD_8_QUARTER` and the B-waveform variants; drives `LCD_RESISTOR` (external divider), `LCD_BOOST` (internal), `LCD_CAPSPLIT`; clock LOCO or sub-clock. The panel datasheet gives the mode ("1/4 duty, 1/3 bias" = `LCD_4_THIRD`).
- `write()`, `writeB()`, `pixel()`, `clear()`, `display()`, `showB()`, `blink()` (alternates pages A and B; needs the RTC periodic interrupt at 0.5 s), `contrast()`, `frameHz()`, `end()`. With the LOCO or the sub-clock the display stays on in Software Standby. (SPEC)
- **Tested without a display**, in static mode with the resistor divider: frame rate, segment phase, page B, blinking, stop. Boost, capacitor split, contrast and the modes with more COM lines were only compiled. (HW static mode; the rest UNTESTED)
- With the sub-clock source on a board without the 32.768 kHz crystal (Minima), `begin()` succeeds but the display does not run: use `LCD_CLOCK_LOCO`. (HW)
- Never leave a panel powered with the display stopped in a fixed state: DC voltage damages it. `end()` grounds the pins before stopping. (SPEC)
- Pins in LCD mode cannot be read back with `digitalRead()`. (HW)
- Boost and capacitor split do not work without their 0.47 µF capacitors; with the resistor divider VL4 must be at least 2.0 V (static), 2.5 V (1/3 bias) or 2.7 V (1/2, 1/4 bias). (SPEC)
- The example `LCD_SetteSegmenti` was only compiled: adapt its tables `PIN_SEG[]` and `MAPPA[][]` to your panel. (UNTESTED)

---

## 8. Core behaviours to know

These behaviours belong to the official core 1.6.0 and its libraries: they are the same with the official UNO R4 Minima board and with this core's board. This core does not modify the official core files, so they are documented here with their remedy.

### 8.1 Can cause errors without a message

| **Behaviour** | **Remedy** |
|---|---|
| **Serial ports losing bytes.** With two ports with a hardware FIFO (SCI0, SCI1: Serial3, Serial2) receiving at the same time, a port without FIFO can lose bytes without any error: observed on Serial4 (SCI9) (HW). Serial1 (SCI2) has no FIFO either but never lost bytes in the tests; why is not known. | After `begin()`, lower the FIFO threshold: `R_SCI0->FCR_b.RTRG = 1;` (and/or `R_SCI1->…`). Tested: no more losses. (HW) |
| **SPI on a SCI channel** (SPI1 options 3–5) is correct only in **mode 0, MSB first**: later changes of mode or bit order are applied wrongly. Hardware SPI (SPI, SPI1 options 1–2) is not affected. (HW) | Use mode 0 MSB first on SCI, or a hardware SPI. |
| **Wire changing role.** A Wire instance that switches between master and slave in the same run stops communicating. (HW) | One role per instance until reset. |
| **`UART::end()` before the first `begin()`** hangs the board. (HW) | Call `end()` only after `begin()`. |
| **Interrupt slots run out** (5.3): an extra serial port is opened without valid interrupts (SPEC); the effect is UNTESTED. | Count the slots when combining many peripherals. |
| **Core `WDT` library** writes forbidden dividers for timeouts of 0, 3–21 and 88–174 ms. (SPEC; 3–10 and 88–174 ms worked on our chips: HW; 0 and 11–21 ms: UNTESTED) | Use RA4M1_WDT (7.3). |

### 8.2 Work, with limits

| **Behaviour** | **Remedy** |
|---|---|
| **Wire at "400 kHz" runs between about 450 and 615 kHz**, depending on the bus; measured 480 kHz with a DS3231 and with another RA4M1, without errors. `setClock()` sets the dividers only for 100000 and 400000. (HW) | With demanding devices use 100 kHz (measured 97–98 kHz). |
| **Wire turns on the internal pull-ups** (about 20 kΩ) in parallel with any external ones (HW). Neither the Minima (resistors not mounted) nor the WeAct has I²C pull-ups on the board (SPEC). | Add external pull-ups for long buses or fast speeds. |
| **I²C with 3.3 V devices on a 5 V board.** The datasheet gives no input threshold for P100, P101 (Wire on A4/A5) and P204 in standard I²C mode; for the other I²C pins it is 0.7 × VCC = 3.5 V at 5 V. A bus pulled up to 3.3 V does not reach it. (SPEC) | Use a level shifter, or pull up to 5 V if the device tolerates it. |
| **`delayMicroseconds()` is 4.2 % slow**, plus about 1 µs on short delays (10 µs → 11.5 µs) (HW): the FSP rounds the cycle time to 20 ns instead of 20.83 ns (SPEC). | For precise short delays use a timer or `micros()`. |
| **`analogWrite()` and `tone()` share timers.** `tone()` takes the first free GPT; `analogWrite()` on a pin of that GPT retunes it (1000 Hz became about 244 Hz). (HW) | Use `tone()` on a pin whose timer is not used for PWM. |
| **`analogReference()` by default measures the 5 V rail** through the divider on P500 (A13). It makes sense only on the Minima; on the WeAct the value is meaningless. (HW) | On other boards pass the real reference voltage. |
| **The HOCO is accurate only with a USB host** (6.1). (HW) | Crystal options or external RTC for timekeeping. |
| **RTC on the LOCO** can be off by up to about 15 % (SPEC); the Minima's ran 0.47 % slow. (HW) | RTC on the crystal (6.3) or an external RTC. |
| **CAN on the default clock** is outside the conditions of the hardware manual; it worked on a real bus. (HW) | Clock menu option 1 with a 16 MHz crystal (6.2). |

### 8.3 Good to know

- **After an upload the watchdog reset flag is set** (HW; probably by the bootloader): a reset-cause check sees "watchdog" after every upload. Remedy: 7.3.
- **UNO R4 Minima:** P400 (not on its headers) is an output at power-up until the first `pinMode()`; it matters only if you solder to it. (HW)
- **While the bootloader waits**, D13 (P111) carries a PWM signal: do not connect delicate loads to it. (HW) On the Minima it makes the L LED pulse; on the WeAct P111 is **P1 pin 11** and has no LED, so nothing shows that the bootloader is waiting. (HW)
- **P407 starts as USB_VBUS** on both boards (4.3). (HW)
- **RTC source:** changing it requires a power cycle (6.3). Reading the RTC control registers before `RTC.begin()` does not tell which source was used. (HW)
- **SoftwareSerial** resets all ELC links (7.6). (SPEC)
- **`tone()`** takes the AGT1 when all GPTs are busy (7.7). (HW)
- **CAN `enableInternalLoopback()`** actually enables the hardware manual's *external* loopback: the signal goes through the pins, so it needs the transceiver or a wire from CTX0 to CRX0. (SPEC)
- **Compilation:** in a `.ino` sketch, a type (struct, enum) used in a function signature must be declared before the first function, because the IDE adds function prototypes at the top. (SPEC)

---

## 9. Library compatibility

### 9.1 The core's own libraries

All libraries of the official core are included unchanged. Results of the examples of the libraries for the UNO R4 boards, compiled with the official UNO R4 Minima board and with this core's board: **identical**, example by example. (SPEC, compiled 15/12/2026)

| **Library** | **Examples compiling** | **Note** |
|---|---|---|
| AnalogWave, Arduino_FreeRTOS, EEPROM, OPAMP, SDU, SoftwareSerial, WDT | all | |
| Arduino_CAN | 3 of 5 | the two CAN1 examples are for the Portenta C33 |
| RTC | 5 of 6 | RTC_NTPSync needs WiFi |
| Arduino_LED_Matrix | 6 of 8 | two examples need the ArduinoGraphics library; the matrix exists only on the UNO R4 WiFi |
| WiFiS3, OTAUpdate, SoftwareATSE, Preferences | none | they need the WiFi module of the UNO R4 WiFi |
| I2S | none | the I2S driver is not in the core for the UNO R4 boards; the SSIE has no data pins on this package anyway |

Libraries for the Portenta C33 only (Ethernet, WiFi, Storage, SSLClient, KVStore, UsbMsd and others) are included but were not compiled.

### 9.2 Third-party libraries

70 popular libraries from the Library Manager, 189 examples, compiled with both boards on 15/12/2026: **same result, example by example, with the official UNO R4 Minima board and with this core's board**. A failing example is therefore not a problem of this core: it fails on the UNO R4 Minima too. "OK" counts the examples that compile. (SPEC)

| **Library** | **Version** | **OK** | **Note** |
|---|---|---|---|
| AccelStepper | 1.64 | 1/3 | 2 examples need the AFMotor library (not installed) |
| Adafruit ADS1X15 | 2.6.2 | 3/3 |  |
| Adafruit BME280 Library | 2.3.0 | 3/3 |  |
| Adafruit BMP3XX Library | 2.1.6 | 2/2 |  |
| Adafruit BNO055 | 1.6.4 | 3/3 |  |
| Adafruit GFX Library | 2.0.1 | 3/3 |  |
| Adafruit INA219 | 1.2.3 | 2/2 |  |
| Adafruit LSM6DS | 4.7.4 | 3/3 |  |
| Adafruit MAX31855 library | 1.4.2 | 2/2 |  |
| Adafruit MAX31865 library | 1.6.2 | 1/1 |  |
| Adafruit MCP23017 Arduino Library | 2.3.2 | 3/3 |  |
| Adafruit MLX90614 Library | 2.1.7 | 2/2 |  |
| Adafruit Motor Shield V2 Library | 1.1.4 | 3/3 |  |
| Adafruit MPRLS Library | 1.2.2 | 1/1 |  |
| Adafruit MPU6050 | 2.2.9 | 3/3 |  |
| Adafruit NeoPixel | 1.16.0 | 3/3 |  |
| Adafruit PWM Servo Driver Library | 3.0.3 | 3/3 |  |
| Adafruit SSD1306 | 2.5.18 | 3/3 |  |
| Adafruit ST7735 and ST7789 Library | 1.12.0 | 2/3 | 1 example is for an ESP32-S2 board |
| ArduinoGraphics | 1.1.5 | 1/1 |  |
| ArduinoJson | 7.4.3 | 2/3 | 1 example uses strlcpy(), not declared on the UNO R4 |
| ArduinoModbus | 1.0.9 | 0/3 | does not compile on any UNO R4 |
| ArduinoRS485 | 1.1.1 | 3/3 |  |
| Bounce2 | 2.71 | 3/3 |  |
| CAN | 0.3.1 | 3/3 |  |
| CapacitiveSensor | 0.5.1 | 0/1 | does not support the UNO R4 |
| DallasTemperature | 4.1.0 | 2/3 | 1 example is for the ESP8266 |
| DHT sensor library | 1.4.7 | 2/2 |  |
| Dynamixel2Arduino | 0.8.2 | 3/3 |  |
| Encoder | 1.4.4 | 0/3 | does not support the UNO R4 |
| Ethernet | 2.0.2 | 3/3 |  |
| FastLED | 3.10.10 | 1/3 | 2 examples fail (cause not analysed) |
| HCSR04 | 2.0.0 | 2/2 |  |
| HX711 Arduino Library | 0.7.5 | 3/3 |  |
| IRremote | 4.7.1 | 3/3 |  |
| Keypad | 3.1.1 | 3/3 |  |
| L298N | 2.0.3 | 3/3 |  |
| LiquidCrystal | 1.0.7 | 3/3 |  |
| LiquidCrystal_I2C | 2.0.0 | 3/3 | architecture warning (9.3) |
| Madgwick | 1.2.0 | 0/1 | the example needs CurieIMU (Arduino 101) |
| MAVLink | 2.0.36 | 1/2 | 1 example is for the ESP32 |
| MAX30100lib | 1.2.1 | 3/3 |  |
| MD_MAX72XX | 3.5.1 | 3/3 |  |
| MFRC522 | 1.4.12 | 3/3 | architecture warning (9.3) |
| ModbusMaster | 2.0.1 | 3/3 |  |
| Mozzi | 2.0.4 | 2/3 | 1 example uses an audio mode not available on this platform |
| MPU9250 | 0.4.8 | 3/3 |  |
| NTPClient | 3.2.1 | 0/3 | the examples are for the ESP8266 |
| OBD2 | 0.0.1 | 3/3 |  |
| OneWire | 2.3.8 | 3/3 |  |
| PID | 1.2.0 | 3/3 |  |
| ProtoCentral MAX30003 ECG AFE Sensor Library | 2.0.0 | 2/3 | 1 example has a narrowing-conversion error |
| PubSubClient | 2.8 | 2/3 | 1 example is for the ESP8266 |
| PulseSensor Playground | 2.5.0 | 3/3 |  |
| QTRSensors | 4.0.0 | 3/3 |  |
| QuickPID | 3.1.9 | 1/3 | 2 examples are for AVR timers or the ESP Ticker |
| RF24 | 1.6.2 | 3/3 |  |
| RTClib | 2.1.4 | 2/3 | 1 example is for SAMD21 boards |
| SD | 1.3.0 | 3/3 |  |
| SdFat | 2.3.0 | 2/3 | 1 example is for AVR only |
| Servo | 1.3.0 | 2/2 |  |
| SparkFun MAX3010x Pulse and Proximity Sensor Library | 1.1.2 | 3/3 |  |
| Stepper | 1.1.3 | 3/3 |  |
| TimerOne | 1.1.1 | 0/3 | AVR only |
| TinyGPSPlus | 1.0.3 | 3/3 |  |
| TM1637 | 1.2.0 | 1/1 |  |
| TMCStepper | 0.7.3 | 1/3 | 2 examples fail (cause not analysed) |
| U8g2 | 2.36.19 | 0/3 | the examples need a display constructor chosen by the user |
| VL53L0X | 1.3.1 | 2/2 |  |
| VL53L1X | 1.3.1 | 3/3 |  |

Total: 155 of 189 examples compile. Also installed as dependencies: Adafruit BusIO 1.17.4, Adafruit ILI9341 1.7.1, Adafruit seesaw Library 1.8.0, Adafruit SH110X 2.1.15, Adafruit STMPE610 1.1.6, Adafruit TouchScreen 1.1.6, Adafruit TSC2007 1.1.2, Adafruit Unified Sensor 1.2.0, FixMath 1.0.9.

Four libraries do not compile on any UNO R4: **ArduinoModbus, CapacitiveSensor, Encoder, TimerOne**. (SPEC)

### 9.3 Architecture warnings and library priority

The board is in the architecture folder `renesas_uno`, like the official R4 boards. Therefore:

- libraries that declare `renesas_uno` compile **without the "may be incompatible" warning**; (SPEC)
- if you install a library with the same name as a core library (for example another `EEPROM`), the IDE chooses between them exactly as with the official board. (SPEC)

The warning still appears, with both boards, for libraries that do not declare `renesas_uno`: among the 70 above, ArduinoModbus, LiquidCrystal_I2C, MFRC522, TimerOne; in the core, the `WDT` library (it declares only `renesas`). It is a warning: the library compiles anyway. (SPEC)

---

## 10. Designing your own board

This chapter is for designers of a board with the R7FA4M1AB3CFM that want to use this core.

### 10.1 What the core expects

- **Bootloader:** the Minima DFU bootloader (`bootloaders/UNO_R4/dfu_minima.hex`), written once through the chip's USB boot mode: **MD (P201) low at reset release**. Provide a button or a pad to pull MD low, and a reset button. (HW on the WeAct, with its BOOT button; on the Minima MD is on pin 1 of the analog header, from the schematic: SPEC)
- **USB:** as on the Minima, VCC_USB_LDO (pin 21) on the 5 V supply and VCC_USB (pin 20) as the 3.3 V output of the chip's internal USB regulator (`VUSB_LDO_ENABLE` = 1). With the regulator enabled VCC_USB_LDO must be 3.8–5.5 V: a board powered at 3.3 V needs the regulator disabled, which this version does not support. (SPEC, schematics, datasheet Table 2.2)
- **P407** is USB_VBUS: both boards connect it to a divider (VBUS or 5 V to about 3.3 V). (SPEC)
- **P200 (NMI)** has no internal pull-up: add an external one to VCC. (SPEC)
- **Board settings inherited from the Minima:** `LED_BUILTIN` on P111 (D13); `AVCC_MEASURE_PIN` on P500 with factor 8.33, which `analogReference()` uses: the Minima has 100 kΩ (to 5 V) and 13.7 kΩ (to GND), and the voltage on the pin must stay below 1.36 V (minimum of the internal reference). Without that divider, `analogReference()` returns a meaningless value. (SPEC) Making these settings changeable per board is planned for a later version.
- **5 V tolerant pins** and **port 0 referred to AVCC0**: 4.3 and PINOUT.md. (SPEC)
- **P402** as an output or with pull-up needs a bit the FSP sets at start-up (VBTCR1.BPWSWSTP), even without a backup battery. (SPEC)

### 10.2 Crystals: macros for a custom board entry

These macros are for a **custom board entry** in `boards.txt`: they go into its build flags, for example `-DRA4M1_CLOCK=1 -DRA4M1_XTAL_HZ=20000000UL`. With the RA4M1AB3CFM board use the Clock menu instead: its `build.extra_flags` already carries the menu choices and must not be overridden. (SPEC, compiled)

| **Macro** | **Meaning** |
|---|---|
| `RA4M1_CLOCK` | 0–3, as the Clock menu |
| `RA4M1_XTAL_HZ` | Main crystal, 1–20 MHz (defaults 16, 12, 8 MHz for options 1, 2, 3) |
| `RA4M1_PLL_MUL` | PLL multiplier: PLL output = crystal × multiplier / 2 = 48 MHz (×8 with 12 MHz, ×12 with 8 MHz); PLL input 4–12.5 MHz |
| `RA4M1_CAN_CANMCLK` | 1: CAN clocked by the crystal (default with `RA4M1_CLOCK=1`). **Also add** `compiler.c.elf.extra_flags=-Wl,--wrap=R_CAN_Open` to the board entry, otherwise the CAN stays on its default clock |
| `RA4M1_XTAL_ESTERNO` | 1: external clock on EXTAL instead of a crystal (UNTESTED) |

Out-of-range values stop the compilation with an `#error`. Crystal frequencies other than 16 MHz, the PLL and the external clock are not tested on hardware. (UNTESTED)

### 10.3 Things not to do

- **Do not change the Access Window, the FSPR bit or the Startup Area** of the flash: if FSPR is programmed to 0, the protection becomes permanent. (SPEC)
- Do not set an OCD/serial programmer ID without reading the hardware manual §6.2.6. (SPEC)

### 10.4 USB identity of a product

This core uses Arduino's USB VID/PID 2341:0069/0369, shared with the UNO R4 Minima, and the USB manufacturer string "Arduino" (fixed in the official core). A product sold to others should have its own VID/PID and its own bootloader; this is planned for the project's own boards. (SPEC)

---

## 11. For library authors

- Declare **`architectures=renesas_uno`** in `library.properties`: the library is then a first choice both for the official UNO R4 boards and for this core, without warnings. (SPEC)
- To recognise this core's board, test **`ARDUINO_RA4M1AB3CFM`**. The board also defines `ARDUINO_UNOR4_MINIMA`, `ARDUINO_MINIMA`, `ARDUINO_ARCH_RENESAS_UNO` and `ARDUINO_ARCH_RENESAS`, so code written for the Minima compiles unchanged. A future 100-pin board is planned with its own macro. (SPEC)
- The extra pins: use the `IO_Pxxx` names, the `A6`–`A15` names and `PINS_COUNT` (49 at run time: it is a function call, not usable in `#if` or array sizes); `NUM_DIGITAL_PINS` stays 20. (SPEC)
- The menu options are visible as `RA4M1_SERIAL2`, `RA4M1_WIRE1`, `RA4M1_SPI1`, `RA4M1_CAN`, `RA4M1_CLOCK` … (5.1). (SPEC)
- Interrupt slots are never given back (5.3): take a slot once and reuse it on a second `begin()`. (SPEC)

---

## 12. Known limits and untested parts

| **Item** | **Status** |
|---|---|
| Clock options 2 and 3 (crystal + PLL), external clock on EXTAL, crystals other than 16 MHz | Compiled, sequence checked on the hardware manual; not tested on hardware |
| SLCDC with a real LCD panel; boost, capacitor split, contrast, modes with more COM lines | Tested only in static mode without a display |
| ACMPLP reference from a pin, input P501 | Compiled only |
| ACMPLP: output VCOUT with both comparators on; current in fast mode with the DAC8 | Not tested |
| Core `WDT` library at 0 and 11–21 ms (dividers /1, /32) | Not tested |
| AGT1 on the sub-clock on a board without the crystal: whether `begin()` refuses it | Not tested |
| Serial Monitor reopening the port after `standby()` | Not tested |
| AGT1 frequency and duty with an external instrument; AGT1 wake-up on compare or from the sub-clock | Not measured / not tested |
| Current consumption in Sleep and Software Standby | Not measured |
| ELC together with SoftwareSerial | Documented, not tested |
| P214, P215, P407 as GPIO | Not testable on the two boards (crystal, USB divider); P010 only read |
| USB as host or OTG | Needs the PLL for the USB clock and a change to the official core: not available |
| Independent watchdog (IWDT) | Not available (start-up area belongs to the bootloader) |
| SSIE (I²S) | Not on this package (no data pins); planned for the 100-pin board |
| SWD debugging, USB HID | Not tested |
| Snooze mode, DTC/DMAC, LVD, DOC, CAC, POEG, SCE5 (AES, TRNG) | No library yet |
| macOS and Linux installation | Not tested (the package is tested on Windows 11) |

---

## 13. Release notes, licence, origin

### 13.1 Version 1.0.0

First public release.

- Board **RA4M1AB3CFM (LQFP-64)**: 49 I/O pins, A6–A15, eleven Tools menus (Serial2–4, Wire1, SPI1, alternative pins for Wire, SPI and CAN, clock, RTC and clock output), conflict checks at compile time.
- Ten libraries RA4M1_CRC, RA4M1_TSN, RA4M1_WDT, RA4M1_KINT, RA4M1_ACMPLP, RA4M1_ELC, RA4M1_AGT, RA4M1_LowPower, RA4M1_CapacitiveTouch, RA4M1_SLCDC (version 1.0.0), plus RA4M1_Common with the **RA4M1_ChipTour** example (3.4).
- The files of the official core 1.6.0 that are in the package are unchanged, except the platform name and the line endings of 14 files (LF instead of CRLF: the bootloader .hex files, FATFilesystem, OPAMP, `TextAnimation.h`, the .svd file); this core adds its board entry, its variant and its libraries. The official board entries and variants are not in the package: for the official UNO R4 Minima board install "Arduino UNO R4 Boards" (2.1). With all menus at their default values the pins and peripherals are those of the UNO R4 Minima.
- Untested parts and pending tests: chapter 12.
- Known: compile messages, the clock and pin reports, library comments and examples are in Italian (the menu labels are in English). **1.0.1** will translate them to English.

### 13.2 Licence

The files written for this project (variant, libraries, scripts, documentation) are released under the **MIT licence**, like the `LICENSE` file of the official core. Files of the official core keep their own licence headers: several of them are under the GNU LGPL. (SPEC)

### 13.3 Origin

Derived from **ArduinoCore-renesas 1.6.0** (github.com/arduino/ArduinoCore-renesas, tag 1.6.0), which includes the Renesas FSP 4.0.0. Hardware data from the Renesas RA4M1 Group User's Manual: Hardware R01UH0887EJ0110 Rev.1.10 and Datasheet R01DS0355EJ0110 Rev.1.10. Boards used for testing: Arduino UNO R4 Minima (ABX00080) and WeAct RA4M1 Core V1.0.

OpenRA4M1 Core is maintained by **Aleexc2000** (github.com/Aleexc2000). It is not affiliated with Arduino or Renesas.
