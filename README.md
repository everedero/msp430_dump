# msp430_sbw_dump

Reads the flash of an MSP430 with the original CPU core (1xx/2xx/4xx, JTAG ID 0x89,
e.g. MSP430G2xx) over Spy-Bi-Wire. It runs on a Nucleo-F756ZG under Zephyr v4.4 and prints
the info memory (0x1000–0x10FF) and main flash (0xE000–0xFFFF) as Intel HEX on the
ST-Link virtual COM port.

This is a read-only port of TI SLAU320 Replicator430: no erase, no write, and no fuse blowing.

## Wiring

| Nucleo-F756ZG     | Target                 | Pad label (typical) |
|-------------------|------------------------|---------------------|
| D3 (PE13)         | TEST / SBWTCK          | TEST                |
| D2 (PF15)         | RST/NMI / SBWTDIO      | TDIO, RST           |
| 3V3               | DVCC                   | VCC                 |
| GND               | DVSS                   | GND                 |

- Power the target from the Nucleo's 3V3 only. Remove the target's battery or USB/charge
  supply so it is not powered from two sources. If the target must keep its own supply,
  connect only TEST, RST and GND, and add about 1 kΩ in series on TEST and RST when its
  VCC is below 3.3 V.
- SBW fails if RST has a capacitor larger than about 2.2 nF. Remove it if needed.
- To move the pins, edit `boards/nucleo_f756zg.overlay`.

## Build and flash

This app lives in the `zephyr_workspace` forest and builds against its shared Zephyr checkout
(v4.4). To make it the active manifest: `west config manifest.path msp430_sbw_dump && west update`.
Building does not require switching manifests. From the workspace root:

```bash
source ~/zephyrproject/.venv/bin/activate
ZEPHYR_BASE=$PWD/zephyr west build -p -b nucleo_f756zg msp430_sbw_dump \
    -- -DPython3_EXECUTABLE=$VIRTUAL_ENV/bin/python3
west flash -r openocd                       # or the default runner, if STM32CubeProgrammer is installed
```

## Capture a dump

The dump runs once at boot and takes about 25 s. Start capturing, then reset the Nucleo
(press its reset button, or reflash):

```bash
stty -F /dev/ttyACM0 115200 raw -echo
timeout 60 cat /dev/ttyACM0 > capture.txt
grep '^:' capture.txt | tr -d '\r' > dump.hex
objcopy -I ihex -O binary dump.hex dump.bin  # also validates the record checksums
```

Log lines (`device ID`, `reset vector`, `dump done`) share the UART with the dump. The `grep`
keeps only the HEX records.

## Checking the result

- **`device ID 0x....`**: the value read at 0x0FF0. Compare it with the datasheet.
- **`reset vector`**: it should point into main flash.
- **Two dumps**: take two and `cmp` them. Any difference means marginal SBW timing.
- **Info segment A checksum** (2xx): the stored word at 0x10C0 plus the XOR of the words
  0x10C2–0x10FF should be 0.

Error messages:

| Message                         | Meaning                                                     |
|---------------------------------|-------------------------------------------------------------|
| `no JTAG ID 0x89 (last read 0xff)` | SBWTDIO floats high: no target, or TEST not connected   |
| `no JTAG ID 0x89 (last read 0x00)` | SBWTDIO held low: target unpowered, or TEST/RST swapped |
| `JTAG fuse blown`               | flash cannot be read over JTAG/SBW                          |

## Tuning

`SBW_DELAY_LOOPS` in `src/jtag430.c` (default 30, about 1 µs at 216 MHz) sets the SBW
half-period. SBWTCK must never stay low longer than 7 µs, or the target leaves SBW mode.
IRQs are locked across each low phase for this reason. Check it with a logic analyser
on D3 and edit the define if needed.

To dump a part with more flash, extend `regions[]` in `src/main.c`.
