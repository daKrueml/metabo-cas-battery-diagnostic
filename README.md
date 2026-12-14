# Metabo CAS 18V Communication Protocol

## 1. System Overview & Pinout

The Metabo Cordless Alliance System (CAS) uses a 5-pin flat-blade connector interface (`6.3 × 0.8 mm` blades) between the battery pack, charger, and power tool. Digital communication between the battery pack's Battery Management System (BMS) and the host (charger or tool) operates bidirectionally in half-duplex mode over the shared data line **`D`** referenced to battery negative **`B−`**.

* **Pin 1 (`B+`):** Battery positive terminal (`18 V` nominal, 5S Li-Ion configuration, approx. `15.0 V` to `21.0 V`).
* **Pin 2 (`T+`):** Temperature sensor / analog monitoring (NTC branch positive / charge enable).
* **Pin 3 (`D`):** Bidirectional digital single-wire data line (UART framing, open-drain / diode-decoupled).
* **Pin 4 (`T−`):** Temperature sensor return line / analog reference.
* **Pin 5 (`B−`):** Battery negative terminal (common ground reference for power and the `D` signal).

---

## 2. Physical Layer & UART Framing

* **UART Configuration:** Standard asynchronous serial framing with **8 data bits, no parity, and 1 stop bit (`8N1`)**.
* **Logic Levels:** Idle state is logic `HIGH` (held via a pull-up to `3.3 V`); active nodes pull line `D` `LOW` toward `B−` via an open-drain driver or a decoupling diode (e.g., `1N4148`, cathode connected to the TX pin).
* **Standard Baud Rate:** `2400 bps` (bit period `≈ 416.7 µs`; common scan rates for diagnostic tools: `1200`, `2400`, `4800`, `9600`, `19200 bps`).
* **Single-Wire Echo Behavior:** Because transmit (`TX`) and receive (`RX`) paths share the same physical line `D`, an active transmitter immediately receives every byte it transmits as an echo on its own `RX` line.
* **Frame Synchronization:** Every valid telegram consists of **exactly 4 bytes**. Inter-byte delays within a single frame are well below `30 ms`; an inter-byte timeout of `≥ 30 ms` resets the receive buffer back to byte 0.

---

## 3. Telegram Structure & Checksum Algorithm

Every valid CAS telegram—whether sent as a request by the master (charger/tester, `>`) or as a response by the slave (battery BMS, `<`)—has a fixed length of 4 bytes:

```text
Telegram Layout: [ Byte 0: CMD ]  [ Byte 1: DATA_1 ]  [ Byte 2: DATA_2 ]  [ Byte 3: CHK ]

Checksum Calculation (8-Bit Two's Complement):
CHK = ( -(CMD + DATA_1 + DATA_2) ) mod 256  =  ( 0x100 - ((CMD + DATA_1 + DATA_2) & 0xFF) ) & 0xFF

Receiver Validation Condition:
( CMD + DATA_1 + DATA_2 + CHK ) & 0xFF == 0x00
```

Multi-byte payloads in `DATA_1` and `DATA_2` are transmitted in **little-endian format** unless noted otherwise: `Value_16Bit = DATA_1 | (DATA_2 << 8)`.

---

## 4. Complete BMS Register Map & Telemetry Encoding

When polled by a charger or diagnostic tester (`[REG] 0x00 0x00 [CHK]`), the BMS responds with the requested 2-byte register value in `DATA_1` and `DATA_2`:

| Register | Parameter Name | Byte Format / Endianness | Scaling / Formula | Description & Example Values |
| :--- | :--- | :--- | :--- | :--- |
| **`0x02`** | BMS Platform / Generation | Raw Bytes (`DATA_1`, `DATA_2`) | Lookup Table | `0x16 0x40` = **BMS-G1** (classic 18650 packs)<br>`0x0E 0x20` = **BMS-G2** (modern LiHD / 21700 packs) |
| **`0x04`** | Cell Topology (`S` / `P`) | Nibbles in `DATA_2` | High Nibble = `S`<br>Low Nibble = `P` | `DATA_2 = (S << 4) \| P`<br>`0x51` = `5S1P`, `0x52` = `5S2P`, `0x53` = `5S3P` |
| **`0x08`** | BMS Protocol / History Info | 16-bit LE (`DATA_1 \| DATA_2<<8`) | Bitfield / Word | `0x15D0` (`5584`) = Intact factory pack (`Bit 0 = 0`)<br>`0x15D1` (`5585`) = Repair/history flag (`Bit 0 = 1`) |
| **`0x0E`** | Nominal Capacity | `DATA_2` (uint8) | `DATA_2 / 10.0` Ah | `0x14` (`20`) = `2.0 Ah`, `0x28` (`40`) = `4.0 Ah`,<br>`0x37` (`55`) = `5.5 Ah`, `0x50` (`80`) = `8.0 Ah` |
| **`0x10`** | Max. Charge Current | `DATA_2` (uint8) | `DATA_2 / 10.0` A | Maximum permissible fast-charge current (e.g. `0x41` = `6.5 A`, `0x50` = `8.0 A`) |
| **`0x12`** | Standard Charge Current | `DATA_2` (uint8) | `DATA_2 / 10.0` A | Nominal / standard charge current (e.g. `0x1E` = `3.0 A`, `0x28` = `4.0 A`) |
| **`0x16`** | Protocol Version / ID | Raw Bytes (`DATA_1`, `DATA_2`) | Constant / Version | Typically `0x0D 0x03` across CAS 18V packs |
| **`0x18`** | BMS Sensor / Aux Status | Raw Bytes (`DATA_1`, `DATA_2`) | uint8 / uint8 | Internal temperature / sensor telemetry status |
| **`0x1E`** | BMS Reference / Balance Threshold | 16-bit LE (`DATA_1 \| DATA_2<<8`) | `LE16 × 5.0` mV | Cell balancing / reference voltage threshold (e.g. `840` = `4.200 V`) |
| **`0x30`** | Battery Pack Identifier | 16-bit BE (`DATA_1<<8 \| DATA_2`) | Hex ID | Unique / model-specific pack identifier |
| **`0x80`** | Operational Status & Faults | `DATA_1` = Flags<br>`DATA_2` = Error Code | Bitmask + Error ID | `0x02 0x00` = OK / Ready / Full<br>`0x06 0x01` = Fault (`Bit 2` set, error `0x01`) |
| **`0x8A`** | Cell Group 1 Voltage | 16-bit LE (`DATA_1 \| DATA_2<<8`) | G1: `LE16 × 5` mV<br>G2: `LE16 × 1` mV | Voltage of series cell group 1 (bottom cell) |
| **`0x8C`** | Cell Group 2 Voltage | 16-bit LE (`DATA_1 \| DATA_2<<8`) | G1: `LE16 × 5` mV<br>G2: `LE16 × 1` mV | Voltage of series cell group 2 |
| **`0x8E`** | Cell Group 3 Voltage | 16-bit LE (`DATA_1 \| DATA_2<<8`) | G1: `LE16 × 5` mV<br>G2: `LE16 × 1` mV | Voltage of series cell group 3 |
| **`0x90`** | Cell Group 4 Voltage | 16-bit LE (`DATA_1 \| DATA_2<<8`) | G1: `LE16 × 5` mV<br>G2: `LE16 × 1` mV | Voltage of series cell group 4 |
| **`0x92`** | Cell Group 5 Voltage | 16-bit LE (`DATA_1 \| DATA_2<<8`) | G1: `LE16 × 5` mV<br>G2: `LE16 × 1` mV | Voltage of series cell group 5 (top cell) |
| **`0x94`** | Cell Channel 6 / Reference | 16-bit LE (`DATA_1 \| DATA_2<<8`) | G1: `LE16 × 5` mV<br>G2: `LE16 × 1` mV | Auxiliary / 6th channel or reference measurement on 5S packs |
| **`0xC0`** | Cycle / Sync Counter | 16-bit LE (`DATA_1 \| DATA_2<<8`) | uint16 count | Operational / charge-sync counter (mirrors `0x3E`; e.g. `394` → `404` after topping-off) |
| **`0xC4`** | Session Termination | Echo (`0x01 0x00`) | Handshake | Master sends `C4 01 00 3B`, BMS echoes `C4 01 00 3B` before entering bus idle |

---

## 5. Battery Pack Classification, Cell Topologies & Scaling Rules

### 5.1 BMS Generation & Cell Voltage Resolution (`Reg 0x02`)

The resolution (LSB weight) of the cell voltage registers `0x8A` through `0x94` depends directly on the BMS hardware generation reported in register `0x02`:

| `Reg 0x02` (`DATA_1 DATA_2`) | BMS Platform | Cell Voltage Scaling (`0x8A`–`0x94`) | Example Raw Value (`3.700 V`) | Typical Cell Format & Pack Series |
| :--- | :--- | :--- | :--- | :--- |
| **`16 40`** (`0x1640`) | **BMS-G1** | **`5 mV / LSB`** (`raw × 0.005 V`) | `740` (`0x02E4`) | 18650 cells (e.g., `2.0 Ah`, `4.0 Ah`, `5.2 Ah` Li-Power) |
| **`0E 20`** (`0x0E20`) | **BMS-G2** | **`1 mV / LSB`** (`raw × 0.001 V`) | `3700` (`0x0E74`) | 21700 / high-drain cells (e.g., `3.1 Ah`, `4.0 Ah`, `5.5 Ah`, `8.0 Ah`, `10.0 Ah` LiHD) |
| *Other / Unknown* | Auto-Detect | `raw > 1200` → `1 mV`<br>`raw ≤ 1200` → `5 mV` | Fallback heuristic | Used if `0x02` has not yet been polled |

### 5.2 Cell Topology (`Reg 0x04`) & Pack Type (`Li-Power` vs. `LiHD`)

Register `0x04` encodes the series (`S`) and parallel (`P`) cell configuration in the upper and lower nibbles of `DATA_2`. Combined with nominal capacity (`Reg 0x0E`) and BMS generation (`Reg 0x02`), the exact battery pack architecture can be determined:

| `Reg 0x04` (`DATA_2`) | Topology | `Reg 0x0E` (`DATA_2`) | Nominal Capacity | `Reg 0x02` | Pack Series | Cell Configuration Details |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`0x51`** | `5S1P` | `0x14` (`20`) | `2.0 Ah` | `16 40` (G1) | **Li-Power** | 5× 18650 cells (`2000 mAh` each), single row |
| **`0x51`** | `5S1P` | `0x1F` (`31`) | `3.1 Ah` | `0E 20` (G2) | **LiHD** | 5× 21700 high-drain cells (`3100 mAh`), single row |
| **`0x51`** | `5S1P` | `0x28` (`40`) | `4.0 Ah` | `0E 20` (G2) | **LiHD** | 5× 21700 high-drain cells (`4000 mAh`), single row (compact) |
| **`0x52`** | `5S2P` | `0x28` (`40`) | `4.0 Ah` | `16 40` (G1) | **Li-Power** | 10× 18650 cells (`2000 mAh` each), two rows |
| **`0x52`** | `5S2P` | `0x34` (`52`) | `5.2 Ah` | `16 40` (G1) | **Li-Power** | 10× 18650 cells (`2600 mAh` each), two rows |
| **`0x52`** | `5S2P` | `0x37` (`55`) | `5.5 Ah` | `0E 20` (G2) | **LiHD** | 10× 18650/20700 high-drain cells (`2750 mAh`), two rows |
| **`0x52`** | `5S2P` | `0x50` (`80`) | `8.0 Ah` | `0E 20` (G2) | **LiHD** | 10× 21700 high-drain cells (`4000 mAh`), two rows |
| **`0x53`** | `5S3P` | `0x46` (`70`) | `7.0 Ah` | `0E 20` (G2) | **LiHD** | 15× high-drain cells, three rows |
| **`0x53`** | `5S3P` | `0x50` (`80`) | `8.0 Ah` | `0E 20` (G2) | **LiHD** | 15× 20700/21700 high-drain cells, three rows |
| **`0x53`** | `5S3P` | `0x64` (`100`) | `10.0 Ah` | `0E 20` (G2) | **LiHD** | 15× 21700 high-drain cells (`3333 mAh`), three rows |

### 5.3 Pack Voltage vs. State of Charge (5S Li-Ion Lookup Curve)

For 5S Li-Ion CAS packs (`15.0 V` cutoff to `20.8 V` / `21.0 V` full charge), open-circuit / rest pack voltage maps to State of Charge (`SoC`) as follows:

| Pack Voltage (`B+`) | Avg. Cell Voltage | Estimated SoC | Pack Voltage (`B+`) | Avg. Cell Voltage | Estimated SoC |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `≤ 15.00 V` | `≤ 3.00 V` | `0 %` | `19.00 V` | `3.80 V` | `60 %` |
| `16.50 V` | `3.30 V` | `5 %` | `19.45 V` | `3.89 V` | `70 %` |
| `17.25 V` | `3.45 V` | `10 %` | `19.95 V` | `3.99 V` | `80 %` |
| `17.80 V` | `3.56 V` | `20 %` | `20.40 V` | `4.08 V` | `90 %` |
| `18.15 V` | `3.63 V` | `30 %` | `≥ 20.80 V` | `≥ 4.16 V` | `100 %` |
| `18.40 V` | `3.68 V` | `40 %` | — | — | — |
| `18.65 V` | `3.73 V` | `50 %` | — | — | — |

---

## 6. Verified Command & Response Telegram Catalog

| Direction | Hex Frame | Command / Type | Decoding & Meaning |
| :--- | :--- | :--- | :--- |
| `> Master` | `80 00 00 80` | `get_status` | Periodic poll of BMS operational status (`0x80 + 0x80 = 0x00`). |
| `< Slave` | `80 02 00 7E` | Status: OK / Full | Normal operation / charging completed successfully (`DATA_1 = 0x02`, error code `0x00`). |
| `< Slave` | `80 06 01 79` | Status: Fault | BMS fault detected (`DATA_1 = 0x06` → bit 2 set, error code `DATA_2 = 0x01`). Charger aborts after diagnostic readout and indicates a battery fault. |
| `> Master` | `08 00 00 F8` | `get_info_08` | Queries protocol / BMS configuration information word. |
| `< Slave` | `08 D0 15 13` | BMS Info (Intact) | 16-bit little-endian `0x15D0` (decimal `5584`); bit 0 of `DATA_1` is `0` (undamaged factory battery pack). |
| `< Slave` | `08 D1 15 12` | BMS Info (History) | 16-bit little-endian `0x15D1` (decimal `5585`); bit 0 of `DATA_1` is `1` (observed after repairing water damage / broken PCB trace). |
| `> Master` | `30 00 00 D0` | `get_id` | Queries battery identifier / type ID (final register of the `0x04` through `0x30` diagnostic readout sequence). |
| `> Master` | `C0 0A 00 36` | `sync_C0` (Param `0x0A`) | End-of-charge / capacity synchronization query issued when bit 0 in register `0x08` is set. |
| `< Slave` | `C0 8A 01 B5` | Sync Value #1 | 16-bit little-endian `0x018A` (decimal `394`). |
| `> Master` | `C0 00 00 40` | `sync_C0` (Param `0x00`) | Follow-up synchronization query after topping-off charge. |
| `< Slave` | `C0 94 01 AB` | Sync Value #2 | 16-bit little-endian `0x0194` (decimal `404`; increased by `+10` counts after topping-off). |
| `> / <` | `C4 01 00 3B` | `end_ack` (Echo) | Session termination: Master transmits `C4 01 00 3B`, battery replies identically with `C4 01 00 3B`; the bus then enters idle. |

---

## 7. Bit Definitions of Status & Info Registers

* **Register `0x80` – Byte 1 (`DATA_1`, Status Flags):**
  * `Bit 1 (0x02)`: BMS ready / base operational flag active (set in both `0x02` and `0x06`).
  * `Bit 2 (0x04)`: **Summary Fault Flag**. Whenever `(DATA_1 & 0x04) != 0`, the charger treats the battery pack as defective.
* **Register `0x80` – Byte 2 (`DATA_2`, Error Code):** Holds `0x00` during fault-free operation and reports a specific diagnostic error code when the fault flag is set (e.g., `0x01` for an open cell/sensor sense line).
* **Register `0x08` – Byte 1 (`DATA_1`, Bit 0):** Distinguishes the unblemished reference pack (`0xD0` → `0x15D0`) from the repaired pack (`0xD1` → `0x15D1`). This flag controls whether the charger performs an additional `0xC0` synchronization exchange prior to terminating the session with `0xC4`.

---

## 8. Communication Sequences (State Machine)

### Scenario A: Healthy Battery Pack – Standard End of Charge

```text
> 80 00 00 80   (get_status)
< 80 02 00 7E   (Status OK / Full)
> 30 00 00 D0   (get_id)
< 30 xx xx yy   (Battery ID)
> C4 01 00 3B   (Session termination request)
< C4 01 00 3B   (Battery acknowledgment -> communication ends, bus goes idle)
```

### Scenario B: Battery Pack with BMS History Bit Set (`0x15D1`) at End of Charge

```text
> 80 00 00 80   (3x status poll)     ->  < 80 02 00 7E
> 30 00 00 D0   (get_id)            ->  < 30 xx xx yy
> C0 0A 00 36   (Sync query)        ->  < C0 8A 01 B5   (Value: 394; after topping off C0 00 00 40 -> 404)
> C4 01 00 3B   (Termination)       ->  < C4 01 00 3B   (Communication ends)
```

### Scenario C: Faulty Battery Pack (Fault Flag Set in `0x80`)

```text
> 80 00 00 80   (get_status)
< 80 06 01 79   (Fault flag 0x06 + error code 0x01)
> 04 .. 30      (Charger reads out full diagnostic and ID register range)
> 80 00 00 80   (2x repeated status check)  ->  < 80 06 01 79
[Abort]         (Charger stops communication and signals a defective battery pack)
```

---

## 9. Hardware Interface for Diagnostics & Bus Sniffing

* **Safety Note for Passive Sniffer Mode:** When connecting a diagnostic monitor in parallel between a battery pack and a charger or tool (via patch leads on `B−` and `D`), the microcontroller's `TX` pin must remain strictly high-impedance (`INPUT` / open-drain disabled) to prevent bus contention on the single-wire line.
* **RX Input Path (`R2 = 1 kΩ`, `DZ1 = 3.3 V`):** Current limiting and overvoltage clamping for the microcontroller UART RX pin (`GPIO16`).
* **Bus Pull-Up (`R1 = 10 kΩ` to `3.3 V`):** Establishes the idle `HIGH` logic level in stand-alone tester mode when no charger is attached.
* **TX Driver Path (`D1 = 1N4148`, cathode to TX):** Decouples the TX pin (`GPIO17`); pulls line `D` `LOW` only when TX outputs `LOW`, and blocks when TX is `HIGH`.
* **Voltage Divider (`R4 = 100 kΩ` / `R5 = 15 kΩ`):** Divider ratio `7.6667` for measuring `B+` up to `25.3 V` via the `3.3 V` ADC (`GPIO34`).
