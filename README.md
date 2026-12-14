# Metabo CAS 18V Communication Protocol

## 1. System Overview & Pinout

The Metabo Cordless Alliance System (CAS) uses a 5-pin flat-blade connector interface (`6.3 × 0.8 mm` blades) between the battery pack, charger, and power tool. Digital communication between the battery pack's Battery Management System (BMS) and the host (charger or tool) operates bidirectionally in half-duplex mode over the shared data line **`D`** referenced to battery negative **`B−`**.

- **Pin 1 (`B+`):** Battery positive terminal (`18 V` nominal, 5S Li-Ion configuration, approx. `15.0 V` to `21.0 V`).
- **Pin 2 (`T+`):** Temperature sensor / analog monitoring (NTC branch positive / charge enable).
- **Pin 3 (`D`):** Bidirectional digital single-wire data line (UART framing, open-drain / diode-decoupled).
- **Pin 4 (`T−`):** Temperature sensor return line / analog reference.
- **Pin 5 (`B−`):** Battery negative terminal (common ground reference for power and the `D` signal).

---

## 2. Physical Layer & UART Framing

- **UART Configuration:** Standard asynchronous serial framing with **8 data bits, no parity, and 1 stop bit (`8N1`)**.
- **Logic Levels:** Idle state is logic `HIGH` (held via a pull-up to `3.3 V`); active nodes pull line `D` `LOW` toward `B−` via an open-drain driver or a decoupling diode (e.g., `1N4148`, cathode connected to the TX pin).
- **Standard Baud Rate:** `2400 bps` (bit period `≈ 416.7 µs`; common scan rates for diagnostic tools: `1200`, `2400`, `4800`, `9600`, `19200 bps`).
- **Single-Wire Echo Behavior:** Because transmit (`TX`) and receive (`RX`) paths share the same physical line `D`, an active transmitter immediately receives every byte it transmits as an echo on its own `RX` line.
- **Frame Synchronization:** Every valid telegram consists of **exactly 4 bytes**. Inter-byte delays within a single frame are well below `30 ms`; an inter-byte timeout of `≥ 30 ms` resets the receive buffer back to byte 0.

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

Multi-byte payloads in `DATA_1` and `DATA_2` are transmitted in **little-endian format**: `Value_16Bit = DATA_1 | (DATA_2 << 8)`.

---

## 4. Verified Command & Response Catalog

- **`> Master` | `80 00 00 80` (`get_status`):** Periodic poll of BMS operational status (`0x80 + 0x80 = 0x00`).
- **`< Slave` | `80 02 00 7E` (Status: OK / Full):** Normal operation / charging completed successfully (`DATA_1 = 0x02`, error code `0x00`).
- **`< Slave` | `80 06 01 79` (Status: Fault):** BMS fault detected (`DATA_1 = 0x06` → bit 2 set, error code `DATA_2 = 0x01`). Charger aborts after diagnostic readout and indicates a battery fault.
- **`> Master` | `08 00 00 F8` (`get_info_08`):** Queries protocol / BMS configuration information word.
- **`< Slave` | `08 D0 15 13` (BMS Info – Intact):** 16-bit little-endian `0x15D0` (decimal `5584`); bit 0 of `DATA_1` is `0` (undamaged factory battery pack).
- **`< Slave` | `08 D1 15 12` (BMS Info – History):** 16-bit little-endian `0x15D1` (decimal `5585`); bit 0 of `DATA_1` is `1` (observed after repairing water damage / broken PCB trace).
- **`> Master` | `30 00 00 D0` (`get_id`):** Queries battery identifier / type ID (final register of the `0x04` through `0x30` diagnostic readout sequence).
- **`> Master` | `C0 0A 00 36` (`sync_C0`, Param `0x0A`):** End-of-charge / capacity synchronization query issued when bit 0 in register `0x08` is set.
- **`< Slave` | `C0 8A 01 B5` (Sync Value #1):** 16-bit little-endian `0x018A` (decimal `394`).
- **`> Master` | `C0 00 00 40` (`sync_C0`, Param `0x00`):** Follow-up synchronization query after topping-off charge.
- **`< Slave` | `C0 94 01 AB` (Sync Value #2):** 16-bit little-endian `0x0194` (decimal `404`; increased by `+10` counts after topping-off).
- **`> / <` | `C4 01 00 3B` (`end_ack`, Echo):** Session termination: Master transmits `C4 01 00 3B`, battery replies identically with `C4 01 00 3B`; the bus then enters idle.

---

## 5. Bit Definitions of Status & Info Registers

- **Register `0x80` – Byte 1 (`DATA_1`, Status Flags):**
  - `Bit 1 (0x02)`: BMS ready / base operational flag active (set in both `0x02` and `0x06`).
  - `Bit 2 (0x04)`: **Summary Fault Flag**. Whenever `(DATA_1 & 0x04) != 0`, the charger treats the battery pack as defective.
- **Register `0x80` – Byte 2 (`DATA_2`, Error Code):** Holds `0x00` during fault-free operation and reports a specific diagnostic error code when the fault flag is set (e.g., `0x01` for an open cell/sensor sense line).
- **Register `0x08` – Byte 1 (`DATA_1`, Bit 0):** Distinguishes the unblemished reference pack (`0xD0` → `0x15D0`) from the repaired pack (`0xD1` → `0x15D1`). This flag controls whether the charger performs an additional `0xC0` synchronization exchange prior to terminating the session with `0xC4`.

---

## 6. Communication Sequences (State Machine)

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

## 7. Hardware Interface for Diagnostics & Bus Sniffing

- **Safety Note for Passive Sniffer Mode:** When connecting a diagnostic monitor in parallel between a battery pack and a charger or tool (via patch leads on `B−` and `D`), the microcontroller's `TX` pin must remain strictly high-impedance (`INPUT` / open-drain disabled) to prevent bus contention on the single-wire line.
- **RX Input Path (`R2 = 1 kΩ`, `DZ1 = 3.3 V`):** Current limiting and overvoltage clamping for the microcontroller UART RX pin (`GPIO16`).
- **Bus Pull-Up (`R1 = 10 kΩ` to `3.3 V`):** Establishes the idle `HIGH` logic level in stand-alone tester mode when no charger is attached.
- **TX Driver Path (`D1 = 1N4148`, cathode to TX):** Decouples the TX pin (`GPIO17`); pulls line `D` `LOW` only when TX outputs `LOW`, and blocks when TX is `HIGH`.
- **Voltage Divider (`R4 = 100 kΩ` / `R5 = 15 kΩ`):** Divider ratio `7.6667` for measuring `B+` up to `25.3 V` via the `3.3 V` ADC (`GPIO34`).
