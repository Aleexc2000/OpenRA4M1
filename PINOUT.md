# Open RA4M1 Core — Pinout of the RA4M1AB3CFM (LQFP-64)

Pin map of the **R7FA4M1AB3CFM** (64-pin LQFP, package PLQP0064KB-C) as seen by the board **RA4M1AB3CFM (LQFP-64)** of the Open RA4M1 Core. It describes the chip, not a particular board; the board tables at the end show where the pins are on the UNO R4 Minima and on the WeAct RA4M1 Core V1.0.

## How to read this document

- **Index** is the number used by `pinMode()`, `digitalWrite()` and the other Arduino functions. Every pin also has the name `IO_Pxxx` (for example `IO_P411`), equal to its index. Indices 0–21 and the names D0–D13, A0–A5 are identical to the UNO R4 Minima.
- Always use the names (`A6`, `IO_P003`…), never bare numbers: `analogRead(6)` reads A13, not A6 (core behaviour).
- **Port** is the chip pin name (P000–P915); **LQFP** is the physical pin number of the package.
- **5 V** marks the 7 pins that accept up to 5.8 V **whatever the supply voltage**, for example 5 V signals on a board powered at 3.3 V. Every other pin must stay within VCC + 0.3 V (port 0 within AVCC0 + 0.3 V). On a board powered at 5 V, like the UNO R4 Minima, all pins accept 5 V signals; the mark matters when VCC is lower (Datasheet Tables 2.1 and 2.4).
- Function names are those of the Renesas manuals. A function can be used on **one pin at a time**.
- Not every function listed here is available from the Arduino API: the core drives GPIO, PWM (GPT), analog inputs, DAC, external interrupts, SCI (Serial), IIC (Wire), SPI and CAN; the RA4M1_* libraries of this core add KINT, ACMPLP, AGT1 outputs, CTSU, SLCDC, ELC and others. The other functions need direct register access.

**Sources.** RA4M1 Group User’s Manual: Hardware (TRM) R01UH0887EJ0110 Rev.1.10, Tables 19.3 and 19.5–19.17 (the column *TRM table* gives the table and the printed page of each port); RA4M1 Group Datasheet R01DS0355EJ0110 Rev.1.10, section 1.7 and Table 2.1. Every pin row was checked against the TRM; the variant files (`variant.cpp`, `pins_arduino.h`, `pinmux.inc`) were checked against these tables by the script that generated this document. Board tables come from the schematics of the two boards.

![RA4M1AB3CFM LQFP-64 top view](pinout_lqfp64.svg)

## 1. Arduino pins (by index)

| **Index** | **Names** | **Port** | **LQFP** | **5 V** | **Notes** | **Functions** |
|---|---|---|---|---|---|---|
| 0 | D0, IO_P301 | P301 | 31 |  | Serial1 RX (SCI2) | IRQ6, AGTIO0, GTOULO, GTIOC4B, RXD2/MISO2/SCL2, CTS9_RTS9/SS9, SSLB2, SEG01/COM5, TS09 |
| 1 | D1, IO_P302 | P302 | 30 |  | Serial1 TX (SCI2) | IRQ5, GTOUUP, GTIOC4A, TXD2/MOSI2/SDA2, SSLB3, SEG02/COM6, TS08 |
| 2 | D2, IO_P105 | P105 | 43 |  |  | KR05, IRQ0, GTETRGA, GTIOC1A, SSLA2, COM1, TS34 |
| 3 | D3, IO_P104 | P104 | 44 |  | PWM | KR04, IRQ1, GTETRGB, GTIOC1B, RXD0/MISO0/SCL0, SSLA1, COM0, TS13 |
| 4 | D4, IO_P103 | P103 | 45 |  | CAN TX (default) | KR03, AN019/CMPREF1, GTOWUP, GTIOC2A, CTS0_RTS0/SS0, SSLA0, CTX0, VL4 |
| 5 | D5, IO_P102 | P102 | 46 |  | PWM; CAN RX (default) | KR02, AN020/CMPIN1, AGTO0, GTOWLO, GTIOC2B, SCK0, TXD2/MOSI2/SDA2, RSPCKA, CRX0, ADTRG0, VL3 |
| 6 | D6, IO_P106 | P106 | 42 |  | PWM | KR06, GTIOC0B, SSLA3, COM2 |
| 7 | D7, IO_P107 | P107 | 41 |  |  | KR07, GTIOC0A, COM3 |
| 8 | D8, IO_P304 | P304 | 28 |  |  | IRQ9, GTIOC7A, SEG20, TS11 |
| 9 | D9, IO_P303 | P303 | 29 |  | PWM | GTIOC7B, SEG03/COM7, TS02 |
| 10 | D10, IO_P112 | P112 | 37 |  | PWM; SPI CS | GTIOC3B, TXD2/MOSI2/SDA2, SCK1, SSLB0, SSIBCK0, CAPL, TSCAP |
| 11 | D11, IO_P109 | P109 | 34 |  | PWM; SPI MOSI | TDO/TRACESWO, GTOVUP, GTIOC1A, SCK1, TXD9/MOSI9/SDA9, MOSIB, CTX0, CLKOUT, SEG23, TS10 |
| 12 | D12, IO_P110 | P110 | 35 |  | SPI MISO | TDI, IRQ3, GTOVLO, GTIOC1B, CTS2_RTS2/SS2, RXD9/MISO9/SCL9, MISOB, CRX0, VCOUT, SEG24 |
| 13 | D13, IO_P111 | P111 | 36 |  | SPI SCK; LED_BUILTIN | IRQ4, GTIOC3A, SCK2, SCK9, RSPCKB, CAPH, TS12 |
| 14 | D14, A0, IO_P014 | P014 | 53 |  | DAC output | AN009/DA0 |
| 15 | D15, A1, IO_P000 | P000 | 64 |  |  | IRQ6, AN000/AMP0+, TS21 |
| 16 | A2, IO_P001 | P001 | 63 |  |  | IRQ7, AN001/AMP0-, TS22 |
| 17 | A3, IO_P002 | P002 | 62 |  |  | IRQ2, AN002/AMP0O |
| 18 | A4, IO_P101 | P101 | 47 |  | Wire SDA | KR01, IRQ1, AN021/CMPREF0, AGTEE0, GTETRGB, GTIOC5A, TXD0/MOSI0/SDA0, CTS1_RTS1/SS1, SDA1, MOSIA, VL2 |
| 19 | A5, IO_P100 | P100 | 48 |  | Wire SCL | KR00, IRQ2, AN022/CMPIN0, AGTIO0, GTETRGA, GTIOC5B, RXD0/MISO0/SCL0, SCK1, SCL1, MISOA, VL1 |
| 20 | A13, IO_P500 | P500 | 49 |  | AVCC_MEASURE_PIN (Minima divider) | AN016/CMPREF1, AGTOA0, GTIU, GTIOC2A, USB_VBUSEN, SEG34 |
| 21 | A10, IO_P012 | P012 | 55 |  | TX LED on the Minima | AN007/VREFH/AMP1- |
| 22 | A11, IO_P013 | P013 | 54 |  | RX LED on the Minima | AN008/VREFL/AMP1+ |
| 23 | A14, IO_P501 | P501 | 50 |  | TX on the Minima SWD connector | IRQ11, AN017/CMPIN1, AGTOB0, GTIV, GTIOC2B, TXD1/MOSI1/SDA1, USB_OVRCURA, SEG35 |
| 24 | A15, IO_P502 | P502 | 51 |  | RX on the Minima SWD connector | IRQ12, AN018/CMPREF0, GTIW, GTIOC3B, RXD1/MISO1/SCL1, USB_OVRCURB, SEG36 |
| 25 | IO_P108 | P108 | 33 |  | SWDIO (debug) | TMS/SWDIO, GTOULO, GTIOC0B, CTS9_RTS9/SS9, SSLB0 |
| 26 | IO_P300 | P300 | 32 |  | SWCLK (debug) | TCK/SWCLK, GTOUUP, GTIOC0A, SSLB1 |
| 27 | A7, IO_P003 | P003 | 61 |  | as on the Nano R4 | AN003/AMP1O |
| 28 | A6, IO_P004 | P004 | 60 |  | as on the Nano R4 | IRQ3, AN004/AMP2O |
| 29 | A9, IO_P011 | P011 | 58 |  | VREFL0; IRQ15 not usable with attachInterrupt() | IRQ15, AN006/VREFL0/AMP2+, TS31 |
| 30 | A12, IO_P015 | P015 | 52 |  |  | IRQ7, AN010, TS28 |
| 31 | IO_P113 | P113 | 38 |  |  | GTIOC2A, SSILRCK0/SSIFS0, SEG00/COM4, TS27 |
| 32 | IO_P204 | P204 | 24 |  |  | AGTIO1, GTIW, GTIOC4B, SCK0, SCK9, SCL0, RSPCKB, USB_OVRCURB, CACREF, SEG14, TS00 |
| 33 | IO_P205 | P205 | 23 | 5 V |  | IRQ1, AGTO1, GTIV, GTIOC4A, TXD0/MOSI0/SDA0, CTS9_RTS9/SS9, SCL1, SSLB0, USB_OVRCURA, CLKOUT, SEG13, TSCAP |
| 34 | IO_P206 | P206 | 22 | 5 V |  | IRQ0, GTIU, RXD0/MISO0/SCL0, SDA1, SSLB1, USB_VBUSEN, SEG12, TS01 |
| 35 | IO_P400 | P400 | 1 | 5 V |  | IRQ0, AGTIO1, GTIOC6A, SCK0, SCK1, SCL0, CACREF, AUDIO_CLK, SEG04, TS20 |
| 36 | IO_P401 | P401 | 2 | 5 V |  | IRQ5, GTETRGA, GTIOC6B, CTS0_RTS0/SS0, TXD1/MOSI1/SDA1, SDA0, CTX0, SEG05, TS19 |
| 37 | IO_P402 | P402 | 3 | 5 V |  | VBATWIO0, IRQ4, AGTIO0/AGTIO1, RXD1/MISO1/SCL1, CRX0, RTCIC0, SEG06, TS18 |
| 38 | IO_P408 | P408 | 15 | 5 V |  | IRQ7, GTOWLO, GTIOC5B, CTS1_RTS1/SS1, RXD9/MISO9/SCL9, SCL0, USB_ID, SEG10, TS04 |
| 39 | IO_P409 | P409 | 14 |  |  | IRQ6, GTOWUP, GTIOC5A, TXD9/MOSI9/SDA9, USB_EXICEN, SEG09, TS05 |
| 40 | IO_P410 | P410 | 13 |  |  | IRQ5, AGTOB1, GTOVLO, GTIOC6B, RXD0/MISO0/SCL0, MISOA, SEG08, TS06 |
| 41 | IO_P411 | P411 | 12 |  |  | IRQ4, AGTOA1, GTOVUP, GTIOC6A, TXD0/MOSI0/SDA0, MOSIA, SEG07, TS07 |
| 42 | A8, IO_P010 | P010 | 59 |  | VREFH0 | AN005/VREFH0/AMP2-, TS30 |
| 43 | IO_P200 | P200 | 27 |  | NMI, input only, no internal pull-up | NMI, input only |
| 44 | IO_P212 | P212 | 10 |  | EXTAL (main crystal) | EXTAL, IRQ3, AGTEE1, GTETRGB, GTIOC0B, RXD1/MISO1/SCL1 |
| 45 | IO_P213 | P213 | 9 |  | XTAL (main crystal) | XTAL, IRQ2, GTETRGA, GTIOC0A, TXD1/MOSI1/SDA1 |
| 46 | IO_P214 | P214 | 7 |  | XCOUT (sub-clock), input only | XCOUT, input only |
| 47 | IO_P215 | P215 | 6 |  | XCIN (sub-clock), input only | XCIN, input only |
| 48 | IO_P407 | P407 | 16 | 5 V | USB_VBUS sense: never drive it | AGTIO0, CTS0_RTS0/SS0, SDA0, SSLB3, USB_VBUS, RTCOUT, ADTRG0, SEG11, TS03 |

P201 (MD, boot mode), P914 (USB_DP) and P915 (USB_DM) have no index: they are reserved for boot and USB.

## 2. Package pins (by LQFP number)

### 2.1 System, interrupts, analog, timers

| **LQFP** | **Port** | **Index** | **System** | **IRQ / KINT** | **Analog** | **Timers** | **TRM table** | **5 V** |
|---|---|---|---|---|---|---|---|---|
| 1 | P400 | 35 | — | IRQ0 | — | AGTIO1, GTIOC6A | 19.11 p. 375 | 5 V |
| 2 | P401 | 36 | — | IRQ5 | — | GTETRGA, GTIOC6B | 19.11 p. 375 | 5 V |
| 3 | P402 | 37 | VBATWIO0 | IRQ4 | — | AGTIO0/AGTIO1 | 19.11 p. 375 | 5 V |
| 4 | VBATT | — | power / reset | — | — | — | DS 1.7 | |
| 5 | VCL | — | power / reset | — | — | — | DS 1.7 | |
| 6 | P215 | 47 | XCIN, input only | — | — | — | 19.9 p. 373 |  |
| 7 | P214 | 46 | XCOUT, input only | — | — | — | 19.9 p. 373 |  |
| 8 | VSS | — | power / reset | — | — | — | DS 1.7 | |
| 9 | P213 | 45 | XTAL | IRQ2 | — | GTETRGA, GTIOC0A | 19.9 p. 373 |  |
| 10 | P212 | 44 | EXTAL | IRQ3 | — | AGTEE1, GTETRGB, GTIOC0B | 19.9 p. 373 |  |
| 11 | VCC | — | power / reset | — | — | — | DS 1.7 | |
| 12 | P411 | 41 | — | IRQ4 | — | AGTOA1, GTOVUP, GTIOC6A | 19.12 p. 376 |  |
| 13 | P410 | 40 | — | IRQ5 | — | AGTOB1, GTOVLO, GTIOC6B | 19.12 p. 376 |  |
| 14 | P409 | 39 | — | IRQ6 | — | GTOWUP, GTIOC5A | 19.12 p. 376 |  |
| 15 | P408 | 38 | — | IRQ7 | — | GTOWLO, GTIOC5B | 19.12 p. 376 | 5 V |
| 16 | P407 | 48 | — | — | — | AGTIO0 | 19.11 p. 375 | 5 V |
| 17 | VSS_USB | — | power / reset | — | — | — | DS 1.7 | |
| 18 | P915 | — | USB_DM | — | — | — | 19.17 p. 379 |  |
| 19 | P914 | — | USB_DP | — | — | — | 19.17 p. 379 |  |
| 20 | VCC_USB | — | power / reset | — | — | — | DS 1.7 | |
| 21 | VCC_USB_LDO | — | power / reset | — | — | — | DS 1.7 | |
| 22 | P206 | 34 | — | IRQ0 | — | GTIU | 19.8 p. 372 | 5 V |
| 23 | P205 | 33 | — | IRQ1 | — | AGTO1, GTIV, GTIOC4A | 19.8 p. 372 | 5 V |
| 24 | P204 | 32 | — | — | — | AGTIO1, GTIW, GTIOC4B | 19.8 p. 372 |  |
| 25 | RES | — | power / reset | — | — | — | DS 1.7 | |
| 26 | P201 | — | MD (boot mode) | — | — | — | 19.8 p. 372 |  |
| 27 | P200 | 43 | NMI, input only | — | — | — | 19.8 p. 372 |  |
| 28 | P304 | 8 D8 | — | IRQ9 | — | GTIOC7A | 19.10 p. 374 |  |
| 29 | P303 | 9 D9 | — | — | — | GTIOC7B | 19.10 p. 374 |  |
| 30 | P302 | 1 D1 | — | IRQ5 | — | GTOUUP, GTIOC4A | 19.10 p. 374 |  |
| 31 | P301 | 0 D0 | — | IRQ6 | — | AGTIO0, GTOULO, GTIOC4B | 19.10 p. 374 |  |
| 32 | P300 | 26 | TCK/SWCLK | — | — | GTOUUP, GTIOC0A | 19.10 p. 374 |  |
| 33 | P108 | 25 | TMS/SWDIO | — | — | GTOULO, GTIOC0B | 19.7 p. 371 |  |
| 34 | P109 | 11 D11 | TDO/TRACESWO | — | — | GTOVUP, GTIOC1A | 19.7 p. 371 |  |
| 35 | P110 | 12 D12 | TDI | IRQ3 | — | GTOVLO, GTIOC1B | 19.7 p. 371 |  |
| 36 | P111 | 13 D13 | — | IRQ4 | — | GTIOC3A | 19.7 p. 371 |  |
| 37 | P112 | 10 D10 | — | — | — | GTIOC3B | 19.7 p. 371 |  |
| 38 | P113 | 31 | — | — | — | GTIOC2A | 19.7 p. 371 |  |
| 39 | VCC | — | power / reset | — | — | — | DS 1.7 | |
| 40 | VSS | — | power / reset | — | — | — | DS 1.7 | |
| 41 | P107 | 7 D7 | — | KR07 | — | GTIOC0A | 19.6 p. 370 |  |
| 42 | P106 | 6 D6 | — | KR06 | — | GTIOC0B | 19.6 p. 370 |  |
| 43 | P105 | 2 D2 | — | KR05, IRQ0 | — | GTETRGA, GTIOC1A | 19.6 p. 370 |  |
| 44 | P104 | 3 D3 | — | KR04, IRQ1 | — | GTETRGB, GTIOC1B | 19.6 p. 370 |  |
| 45 | P103 | 4 D4 | — | KR03 | AN019/CMPREF1 | GTOWUP, GTIOC2A | 19.6 p. 370 |  |
| 46 | P102 | 5 D5 | — | KR02 | AN020/CMPIN1 | AGTO0, GTOWLO, GTIOC2B | 19.6 p. 370 |  |
| 47 | P101 | 18 A4 | — | KR01, IRQ1 | AN021/CMPREF0 | AGTEE0, GTETRGB, GTIOC5A | 19.6 p. 370 |  |
| 48 | P100 | 19 A5 | — | KR00, IRQ2 | AN022/CMPIN0 | AGTIO0, GTETRGA, GTIOC5B | 19.6 p. 370 |  |
| 49 | P500 | 20 A13 | — | — | AN016/CMPREF1 | AGTOA0, GTIU, GTIOC2A | 19.13 p. 377 |  |
| 50 | P501 | 23 A14 | — | IRQ11 | AN017/CMPIN1 | AGTOB0, GTIV, GTIOC2B | 19.13 p. 377 |  |
| 51 | P502 | 24 A15 | — | IRQ12 | AN018/CMPREF0 | GTIW, GTIOC3B | 19.13 p. 377 |  |
| 52 | P015 | 30 A12 | — | IRQ7 | AN010 | — | 19.5 p. 369 |  |
| 53 | P014 | 14 A0 | — | — | AN009/DA0 | — | 19.5 p. 369 |  |
| 54 | P013 | 22 A11 | — | — | AN008/VREFL/AMP1+ | — | 19.5 p. 369 |  |
| 55 | P012 | 21 A10 | — | — | AN007/VREFH/AMP1- | — | 19.5 p. 369 |  |
| 56 | AVCC0 | — | power / reset | — | — | — | DS 1.7 | |
| 57 | AVSS0 | — | power / reset | — | — | — | DS 1.7 | |
| 58 | P011 | 29 A9 | — | IRQ15 | AN006/VREFL0/AMP2+ | — | 19.5 p. 369 |  |
| 59 | P010 | 42 A8 | — | — | AN005/VREFH0/AMP2- | — | 19.5 p. 369 |  |
| 60 | P004 | 28 A6 | — | IRQ3 | AN004/AMP2O | — | 19.5 p. 369 |  |
| 61 | P003 | 27 A7 | — | — | AN003/AMP1O | — | 19.5 p. 369 |  |
| 62 | P002 | 17 A3 | — | IRQ2 | AN002/AMP0O | — | 19.5 p. 369 |  |
| 63 | P001 | 16 A2 | — | IRQ7 | AN001/AMP0- | — | 19.5 p. 369 |  |
| 64 | P000 | 15 A1 | — | IRQ6 | AN000/AMP0+ | — | 19.5 p. 369 |  |

### 2.2 Communication, LCD, touch

The SCI column gives the PSEL code in brackets, because it does not always follow the channel parity (exceptions on this package: P102 TXD2 00101b, P109 SCK1 00100b, P408 CTS1_RTS1 00100b; TRM Tables 19.6, 19.7, 19.12).

| **LQFP** | **Port** | **SCI [PSEL]** | **IIC** | **SPI** | **CAN, USB, other** | **SLCDC, CTSU** |
|---|---|---|---|---|---|---|
| 1 | P400 | SCK0 [00100b], SCK1 [00101b] | SCL0 | — | CACREF, AUDIO_CLK | SEG04, TS20 |
| 2 | P401 | CTS0_RTS0/SS0 [00100b], TXD1/MOSI1/SDA1 [00101b] | SDA0 | — | CTX0 | SEG05, TS19 |
| 3 | P402 | RXD1/MISO1/SCL1 [00101b] | — | — | CRX0, RTCIC0 | SEG06, TS18 |
| 6 | P215 | — | — | — | — | — |
| 7 | P214 | — | — | — | — | — |
| 9 | P213 | TXD1/MOSI1/SDA1 [00101b] | — | — | — | — |
| 10 | P212 | RXD1/MISO1/SCL1 [00101b] | — | — | — | — |
| 12 | P411 | TXD0/MOSI0/SDA0 [00100b] | — | MOSIA | — | SEG07, TS07 |
| 13 | P410 | RXD0/MISO0/SCL0 [00100b] | — | MISOA | — | SEG08, TS06 |
| 14 | P409 | TXD9/MOSI9/SDA9 [00101b] | — | — | USB_EXICEN | SEG09, TS05 |
| 15 | P408 | CTS1_RTS1/SS1 [00100b], RXD9/MISO9/SCL9 [00101b] | SCL0 | — | USB_ID | SEG10, TS04 |
| 16 | P407 | CTS0_RTS0/SS0 [00100b] | SDA0 | SSLB3 | USB_VBUS, RTCOUT, ADTRG0 | SEG11, TS03 |
| 18 | P915 | — | — | — | — | — |
| 19 | P914 | — | — | — | — | — |
| 22 | P206 | RXD0/MISO0/SCL0 [00100b] | SDA1 | SSLB1 | USB_VBUSEN | SEG12, TS01 |
| 23 | P205 | TXD0/MOSI0/SDA0 [00100b], CTS9_RTS9/SS9 [00101b] | SCL1 | SSLB0 | USB_OVRCURA, CLKOUT | SEG13, TSCAP |
| 24 | P204 | SCK0 [00100b], SCK9 [00101b] | SCL0 | RSPCKB | USB_OVRCURB, CACREF | SEG14, TS00 |
| 26 | P201 | — | — | — | — | — |
| 27 | P200 | — | — | — | — | — |
| 28 | P304 | — | — | — | — | SEG20, TS11 |
| 29 | P303 | — | — | — | — | SEG03/COM7, TS02 |
| 30 | P302 | TXD2/MOSI2/SDA2 [00100b] | — | SSLB3 | — | SEG02/COM6, TS08 |
| 31 | P301 | RXD2/MISO2/SCL2 [00100b], CTS9_RTS9/SS9 [00101b] | — | SSLB2 | — | SEG01/COM5, TS09 |
| 32 | P300 | — | — | SSLB1 | — | — |
| 33 | P108 | CTS9_RTS9/SS9 [00101b] | — | SSLB0 | — | — |
| 34 | P109 | SCK1 [00100b], TXD9/MOSI9/SDA9 [00101b] | — | MOSIB | CTX0, CLKOUT | SEG23, TS10 |
| 35 | P110 | CTS2_RTS2/SS2 [00100b], RXD9/MISO9/SCL9 [00101b] | — | MISOB | CRX0, VCOUT | SEG24 |
| 36 | P111 | SCK2 [00100b], SCK9 [00101b] | — | RSPCKB | — | CAPH, TS12 |
| 37 | P112 | TXD2/MOSI2/SDA2 [00100b], SCK1 [00101b] | — | SSLB0 | SSIBCK0 | CAPL, TSCAP |
| 38 | P113 | — | — | — | SSILRCK0/SSIFS0 | SEG00/COM4, TS27 |
| 41 | P107 | — | — | — | — | COM3 |
| 42 | P106 | — | — | SSLA3 | — | COM2 |
| 43 | P105 | — | — | SSLA2 | — | COM1, TS34 |
| 44 | P104 | RXD0/MISO0/SCL0 [00100b] | — | SSLA1 | — | COM0, TS13 |
| 45 | P103 | CTS0_RTS0/SS0 [00100b] | — | SSLA0 | CTX0 | VL4 |
| 46 | P102 | SCK0 [00100b], TXD2/MOSI2/SDA2 [00101b] | — | RSPCKA | CRX0, ADTRG0 | VL3 |
| 47 | P101 | TXD0/MOSI0/SDA0 [00100b], CTS1_RTS1/SS1 [00101b] | SDA1 | MOSIA | — | VL2 |
| 48 | P100 | RXD0/MISO0/SCL0 [00100b], SCK1 [00101b] | SCL1 | MISOA | — | VL1 |
| 49 | P500 | — | — | — | USB_VBUSEN | SEG34 |
| 50 | P501 | TXD1/MOSI1/SDA1 [00101b] | — | — | USB_OVRCURA | SEG35 |
| 51 | P502 | RXD1/MISO1/SCL1 [00101b] | — | — | USB_OVRCURB | SEG36 |
| 52 | P015 | — | — | — | — | TS28 |
| 53 | P014 | — | — | — | — | — |
| 54 | P013 | — | — | — | — | — |
| 55 | P012 | — | — | — | — | — |
| 58 | P011 | — | — | — | — | TS31 |
| 59 | P010 | — | — | — | — | TS30 |
| 60 | P004 | — | — | — | — | — |
| 61 | P003 | — | — | — | — | — |
| 62 | P002 | — | — | — | — | — |
| 63 | P001 | — | — | — | — | TS22 |
| 64 | P000 | — | — | — | — | TS21 |

PSEL codes of the other functions (same on every pin): AGT 00001b; GPT 00010b (triggers, motor outputs) and 00011b (GTIOC); SPI 00110b; IIC 00111b; KINT 01000b; CLKOUT, VCOUT, RTCOUT 01001b; CACREF, ADTRG0 01010b; CTSU 01100b; SLCDC 01101b; CAN 10000b; SSIE 10010b; USBFS 10011b (TRM section 19). SEG00–SEG03 share pins with COM4–COM7; VL1–VL4, CAPH and CAPL are the LCD supply pins; TSCAP is the CTSU filter capacitor pin. The SSIE (I²S) has no data pins on this package and cannot be used.

## 3. Peripheral routing

Each table lists the pins where a function is available (LQFP number in brackets). Source: the same TRM rows as section 2.

### 3.1 SCI (Serial, simple I²C, simple SPI)

| **Channel** | **Function** | **Pins [PSEL]** | **TRM table** |
|---|---|---|---|
| SCI0 | TXD0/MOSI0/SDA0 | P411 (12) [00100b], P205 (23) [00100b], P101 (47) [00100b] | 19.6, 19.8, 19.12 |
| SCI0 | RXD0/MISO0/SCL0 | P410 (13) [00100b], P206 (22) [00100b], P104 (44) [00100b], P100 (48) [00100b] | 19.6, 19.8, 19.12 |
| SCI0 | SCK0 | P400 (1) [00100b], P204 (24) [00100b], P102 (46) [00100b] | 19.6, 19.8, 19.11 |
| SCI0 | CTS0_RTS0/SS0 | P401 (2) [00100b], P407 (16) [00100b], P103 (45) [00100b] | 19.6, 19.11 |
| SCI1 | TXD1/MOSI1/SDA1 | P401 (2) [00101b], P213 (9) [00101b], P501 (50) [00101b] | 19.9, 19.11, 19.13 |
| SCI1 | RXD1/MISO1/SCL1 | P402 (3) [00101b], P212 (10) [00101b], P502 (51) [00101b] | 19.9, 19.11, 19.13 |
| SCI1 | SCK1 | P400 (1) [00101b], P109 (34) [00100b], P112 (37) [00101b], P100 (48) [00101b] | 19.6, 19.7, 19.11 |
| SCI1 | CTS1_RTS1/SS1 | P408 (15) [00100b], P101 (47) [00101b] | 19.6, 19.12 |
| SCI2 | TXD2/MOSI2/SDA2 | P302 (30) [00100b], P112 (37) [00100b], P102 (46) [00101b] | 19.6, 19.7, 19.10 |
| SCI2 | RXD2/MISO2/SCL2 | P301 (31) [00100b] | 19.10 |
| SCI2 | SCK2 | P111 (36) [00100b] | 19.7 |
| SCI2 | CTS2_RTS2/SS2 | P110 (35) [00100b] | 19.7 |
| SCI9 | TXD9/MOSI9/SDA9 | P409 (14) [00101b], P109 (34) [00101b] | 19.7, 19.12 |
| SCI9 | RXD9/MISO9/SCL9 | P408 (15) [00101b], P110 (35) [00101b] | 19.7, 19.12 |
| SCI9 | SCK9 | P204 (24) [00101b], P111 (36) [00101b] | 19.7, 19.8 |
| SCI9 | CTS9_RTS9/SS9 | P205 (23) [00101b], P301 (31) [00101b], P108 (33) [00101b] | 19.7, 19.8, 19.10 |

FIFO only on SCI0 and SCI1. A SCI channel works in one mode at a time: UART, simple I²C and simple SPI of the same channel exclude each other.

### 3.2 IIC (Wire)

| **Function** | **Pins** | **PSEL** | **TRM table** |
|---|---|---|---|
| SCL0 | P400 (1), P408 (15), P204 (24) | 00111b | 19.8, 19.11, 19.12 |
| SDA0 | P401 (2), P407 (16) | 00111b | 19.11 |
| SCL1 | P205 (23), P100 (48) | 00111b | 19.6, 19.8 |
| SDA1 | P206 (22), P101 (47) | 00111b | 19.6, 19.8 |

### 3.3 SPI

| **Function** | **Pins** | **PSEL** | **TRM table** |
|---|---|---|---|
| RSPCKA | P102 (46) | 00110b | 19.6 |
| MOSIA | P411 (12), P101 (47) | 00110b | 19.6, 19.12 |
| MISOA | P410 (13), P100 (48) | 00110b | 19.6, 19.12 |
| SSLA0 | P103 (45) | 00110b | 19.6 |
| SSLA1 | P104 (44) | 00110b | 19.6 |
| SSLA2 | P105 (43) | 00110b | 19.6 |
| SSLA3 | P106 (42) | 00110b | 19.6 |
| RSPCKB | P204 (24), P111 (36) | 00110b | 19.7, 19.8 |
| MOSIB | P109 (34) | 00110b | 19.7 |
| MISOB | P110 (35) | 00110b | 19.7 |
| SSLB0 | P205 (23), P108 (33), P112 (37) | 00110b | 19.7, 19.8 |
| SSLB1 | P206 (22), P300 (32) | 00110b | 19.8, 19.10 |
| SSLB2 | P301 (31) | 00110b | 19.10 |
| SSLB3 | P407 (16), P302 (30) | 00110b | 19.10, 19.11 |

On this package RSPCKA is only on P102 (D5) and MOSIB/MISOB only on P109/P110 (D11/D12).

### 3.4 CAN

| **Function** | **Pins** | **PSEL** | **TRM table** |
|---|---|---|---|
| CTX0 | P401 (2), P109 (34), P103 (45) | 10000b | 19.6, 19.7, 19.11 |
| CRX0 | P402 (3), P110 (35), P102 (46) | 10000b | 19.6, 19.7, 19.11 |

### 3.5 GPT (PWM)

| **Channel** | **GTIOCnA** | **GTIOCnB** | **TRM table** |
|---|---|---|---|
| GPT0 | P213 (9), P300 (32), P107 (41) | P212 (10), P108 (33), P106 (42) | 19.6, 19.7, 19.9, 19.10 |
| GPT1 | P109 (34), P105 (43) | P110 (35), P104 (44) | 19.6, 19.7 |
| GPT2 | P113 (38), P103 (45), P500 (49) | P102 (46), P501 (50) | 19.6, 19.7, 19.13 |
| GPT3 | P111 (36) | P112 (37), P502 (51) | 19.7, 19.13 |
| GPT4 | P205 (23), P302 (30) | P204 (24), P301 (31) | 19.8, 19.10 |
| GPT5 | P409 (14), P101 (47) | P408 (15), P100 (48) | 19.6, 19.12 |
| GPT6 | P400 (1), P411 (12) | P401 (2), P410 (13) | 19.11, 19.12 |
| GPT7 | P304 (28) | P303 (29) | 19.10 |

| **Function** | **Pins** |
|---|---|
| GTETRGA | P401 (2), P213 (9), P105 (43), P100 (48) |
| GTETRGB | P212 (10), P104 (44), P101 (47) |
| GTIU | P206 (22), P500 (49) |
| GTIV | P205 (23), P501 (50) |
| GTIW | P204 (24), P502 (51) |
| GTOULO | P301 (31), P108 (33) |
| GTOUUP | P302 (30), P300 (32) |
| GTOVLO | P410 (13), P110 (35) |
| GTOVUP | P411 (12), P109 (34) |
| GTOWLO | P408 (15), P102 (46) |
| GTOWUP | P409 (14), P103 (45) |

GPT0 and GPT1 are 32-bit, GPT2–GPT7 16-bit.

### 3.6 AGT

| **Function** | **Pins** |
|---|---|
| AGTEE0 | P101 (47) |
| AGTEE1 | P212 (10) |
| AGTIO0 | P407 (16), P301 (31), P100 (48) |
| AGTIO0/AGTIO1 | P402 (3) |
| AGTIO1 | P400 (1), P204 (24) |
| AGTO0 | P102 (46) |
| AGTO1 | P205 (23) |
| AGTOA0 | P500 (49) |
| AGTOA1 | P411 (12) |
| AGTOB0 | P501 (50) |
| AGTOB1 | P410 (13) |

### 3.7 External interrupts (IRQ)

| **Channel** | **Pins** | **TRM table** |
|---|---|---|
| IRQ0 | P400 (1), P206 (22), P105 (43) | 19.6, 19.8, 19.11 |
| IRQ1 | P205 (23), P104 (44), P101 (47) | 19.6, 19.8 |
| IRQ2 | P213 (9), P100 (48), P002 (62) | 19.5, 19.6, 19.9 |
| IRQ3 | P212 (10), P110 (35), P004 (60) | 19.5, 19.7, 19.9 |
| IRQ4 | P402 (3), P411 (12), P111 (36) | 19.7, 19.11, 19.12 |
| IRQ5 | P401 (2), P410 (13), P302 (30) | 19.10, 19.11, 19.12 |
| IRQ6 | P409 (14), P301 (31), P000 (64) | 19.5, 19.10, 19.12 |
| IRQ7 | P408 (15), P015 (52), P001 (63) | 19.5, 19.12 |
| IRQ8 | — | |
| IRQ9 | P304 (28) | 19.10 |
| IRQ10 | — | |
| IRQ11 | P501 (50) | 19.13 |
| IRQ12 | P502 (51) | 19.13 |
| IRQ13 | — | |
| IRQ14 | — | |
| IRQ15 | P011 (58) | 19.5 |

NMI is on P200. KINT inputs KR00–KR07 are on P100–P107. `attachInterrupt()` uses channels 0–14: IRQ15 (P011) is not available through it.

### 3.8 ADC, DAC, comparators, op-amps

| **Channel and analog functions** | **Pins** |
|---|---|
| AN000/AMP0+ | P000 (64) |
| AN001/AMP0- | P001 (63) |
| AN002/AMP0O | P002 (62) |
| AN003/AMP1O | P003 (61) |
| AN004/AMP2O | P004 (60) |
| AN005/VREFH0/AMP2- | P010 (59) |
| AN006/VREFL0/AMP2+ | P011 (58) |
| AN007/VREFH/AMP1- | P012 (55) |
| AN008/VREFL/AMP1+ | P013 (54) |
| AN009/DA0 | P014 (53) |
| AN010 | P015 (52) |
| AN016/CMPREF1 | P500 (49) |
| AN017/CMPIN1 | P501 (50) |
| AN018/CMPREF0 | P502 (51) |
| AN019/CMPREF1 | P103 (45) |
| AN020/CMPIN1 | P102 (46) |
| AN021/CMPREF0 | P101 (47) |
| AN022/CMPIN0 | P100 (48) |

## 4. Pins with system constraints

| **Pin** | **Constraint** |
|---|---|
| P108, P300 | SWDIO and SWCLK (debug) after reset. Using them as GPIO disables SWD debugging. |
| P109, P110 | TDO/SWO and TDI (JTAG); also D11/D12. P109 is CLKOUT with the menu *CLKOUT = 1*. |
| P200 | NMI, input only, no internal pull-up, no IRQ. If unused: external pull-up to VCC. |
| P201 | MD: low at reset release starts the ROM boot loader (SCI/USB). Not available as GPIO. |
| P212, P213 | EXTAL/XTAL. GPIO only while the main oscillator is stopped (default). Used by the *Clock* menu. |
| P214, P215 | XCOUT/XCIN, input only, no pull-up. The core starts the sub-clock: they become inputs only with the menu *Sub-clock and RTC = 2*. |
| P402 | As output or with pull-up it needs VBTCR1.BPWSWSTP = 1, set by the FSP at start-up. |
| P407 | USB_VBUS sense. On both boards it is connected to a voltage divider: never drive it. |
| P914, P915 | USB_DP/USB_DM, referred to VCC_USB. No Arduino index. |
| P010–P013 | VREFH0, VREFL0, VREFH, VREFL; also op-amp inputs (AMP2, AMP1). |
| P000–P015 | Port 0 is referred to AVCC0. While the high-precision ADC channels are used, port 0 must not be used as GPIO, IRQ2/IRQ3 input or CTSU transmit pin. |

Sources: TRM Tables 19.3, 19.5, 19.7, 19.8, 19.10, 19.11, 19.17; §3.2, §19.2.1, §19.5.5; Datasheet Tables 2.10, 2.49.

## 5. Boards

### 5.1 Arduino UNO R4 Minima

Headers identical to the official core. Extra pads are listed after the headers.

| **Header pin** | **Index** | **Port** | **Default use** |
|---|---|---|---|
| D0 | 0 | P301 | Serial1 RX (SCI2) |
| D1 | 1 | P302 | Serial1 TX (SCI2) |
| D2 | 2 | P105 |  |
| D3 | 3 | P104 | PWM |
| D4 | 4 | P103 | CAN TX (default) |
| D5 | 5 | P102 | PWM; CAN RX (default) |
| D6 | 6 | P106 | PWM |
| D7 | 7 | P107 |  |
| D8 | 8 | P304 |  |
| D9 | 9 | P303 | PWM |
| D10 | 10 | P112 | PWM; SPI CS |
| D11 | 11 | P109 | PWM; SPI MOSI |
| D12 | 12 | P110 | SPI MISO |
| D13 | 13 | P111 | SPI SCK; LED_BUILTIN |
| A0 | 14 | P014 | DAC output |
| A1 | 15 | P000 |  |
| A2 | 16 | P001 |  |
| A3 | 17 | P002 |  |
| A4 | 18 | P101 | Wire SDA |
| A5 | 19 | P100 | Wire SCL |
| SWD connector J2 pin 8 | 23 (A14) | P501 | TX on the SWD connector |
| SWD connector J2 pin 7 | 24 (A15) | P502 | RX on the SWD connector |
| «LOVE» test point | 32 | P204 | capacitive touch pad (TS00) |

Not connected on the Minima (16 ports): P003, P004, P011, P015, P113, P205, P206, P214, P215, P400, P401, P402, P408, P409, P410, P411. P212/P213 go to the empty pads of a 16 MHz crystal (not mounted). P012 and P013 drive the TX and RX LEDs, P111 the L LED; P500 measures the 5 V rail through a divider; P407 is a divider from the 5 V rail.

### 5.2 WeAct RA4M1 Core V1.0

Two 2×15 headers (P1+P3 and P2+P4) and a 2×4 SWD connector (P5); 45 of the 52 ports are on the headers. A pin is written as port and header position, for example **P411 (P2 pin 21)**.

| **Header pin** | **Signal** | **Index** | **Header pin** | **Signal** | **Index** |
|---|---|---|---|---|---|
| P2-1 | GND | — | P2-2 | GND | — |
| P2-3 | P500 | 20 (A13) | P2-4 | P501 | 23 (A14) |
| P2-5 | P502 | 24 (A15) | P2-6 | P015 | 30 (A12) |
| P2-7 | P014 | 14 (D14, A0) | P2-8 | P013 | 22 (A11) |
| P2-9 | P012 | 21 (A10) | P2-10 | P011 | 29 (A9) |
| P2-11 | P010 (VREFH0) | 42 (A8) | P2-12 | P004 | 28 (A6) |
| P2-13 | P003 | 27 (A7) | P2-14 | P002 | 17 (A3) |
| P2-15 | P001 | 16 (A2) | P2-16 | P000 | 15 (D15, A1) |
| P2-17 | P400 | 35 | P2-18 | P401 | 36 |
| P2-19 | P402 | 37 | P2-20 | VB (battery) | — |
| P2-21 | P411 | 41 | P2-22 | P410 | 40 |
| P2-23 | P409 | 39 | P2-24 | P408 | 38 |
| P1-1 | P100 | 19 (A5) | P1-2 | P101 | 18 (A4) |
| P1-3 | P102 | 5 (D5) | P1-4 | P103 | 4 (D4) |
| P1-5 | P104 | 3 (D3) | P1-6 | P105 | 2 (D2) |
| P1-7 | P106 | 6 (D6) | P1-8 | P107 | 7 (D7) |
| P1-9 | P113 | 31 | P1-10 | P112 | 10 (D10) |
| P1-11 | P111 | 13 (D13) | P1-12 | P110 | 12 (D12) |
| P1-13 | P109 | 11 (D11) | P1-14 | P301 | 0 (D0) |
| P1-15 | P302 | 1 (D1) | P1-16 | P303 | 9 (D9) |
| P1-17 | P304 | 8 (D8) | P1-18 | P200 | 43 |
| P1-19 | MD (P201) | — | P1-20 | RES | — |
| P1-21 | P204 | 32 | P1-22 | P205 | 33 |
| P1-23 | P206 | 34 | P1-24 | VDD33 | — |

| **Connector** | **Content** |
|---|---|
| P4 (2×3, under P2) | 1, 3, 5: VCC; 2, 4, 6: GND |
| P3 (2×3, under P1) | 1, 3: VCC; 5: VIN; 2, 4, 6: GND |
| P5 (SWD, 2×4) | 1, 2: GND; 3: P110; 4: SWCLK (P300); 5: P109; 6: SWDIO (P108); 7: RES; 8: VCC |

Not on the headers: P212/P213 (16 MHz crystal), P214/P215 (32.768 kHz crystal), P914/P915 (USB-C), P407 (VBUS divider). On the board: blue LED on **P012 (P2 pin 9)**, active high; key K2 on **P013 (P2 pin 8)** to GND, needs the internal pull-up; P010 (P2 pin 11) is VREFH0 with 5.1 kΩ to VCC and 1 µF to GND; P200 (P1 pin 18) has a 10 kΩ pull-up. Never fit a jumper between adjacent pins P1-19/P1-20 (MD and RES), P2-19/P2-20 (P402 and VB), P1-23/P1-24 (P206 and VDD33).

---

Generated by `M6_L4_Pinout.py` from the project reference tables and the variant files:

- `variant.cpp` SHA256 (LF) `78D163A6943246AE…`
- `pins_arduino.h` SHA256 (LF) `65896CE728F3349E…`
- `pinmux.inc` SHA256 (LF) `3DC9CED7092F9C7D…`
