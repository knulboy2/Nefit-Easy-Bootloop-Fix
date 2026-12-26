# Nefit Easy boot loop fix

My Nefit Easy would get as far as the three icons and firmware version `02.22.00`, then restart about 16 seconds later. **Flashing WiFly 4.83 onto the RN131 Wi-Fi module fixed it.** I left the module on the board and the thermostat firmware untouched.

## What went wrong?

The first clue was on the serial port. Every time the thermostat sent `$$$`, the module echoed it back instead of replying `CMD`. The thermostat tried to reset the module, crashed during Wi-Fi setup and started all over again.

Even with the main processor halted, the RN131 kept booting into `WiFly WebConfig v1.06`. The original WiFly 4.00 image (`wifly-GSX-400`) was still listed in slot 2, but trying to select it gave me `Set Boot Image 2,= FAIL`.

My best guess is that I hit an old WiFly bug. Microchip’s [4.40 release notes, page 2](https://ww1.microchip.com/downloads/en/DeviceDoc/WiFly%204.40%20release%20notes%20ver%201.00r.pdf#page=2) describe two fixes. A bad power-up could invalidate the boot image, and unstable power while saving settings could corrupt the configuration.

The [Smart Citizen team reported similar problems with 4.00.1](https://forum.smartcitizen.me/t/wifly-module-problems-some-connectivity-issues/745) back in 2014. Scroll down to **post #5**. Different hardware, same WebConfig loop and the exact same error when selecting image 2.

I couldn’t confirm what originally triggered it on this thermostat. If yours also gets stuck in WebConfig with the old 4.00 image, a fresh copy of 4.83 is likely to help. A reboot loop alone isn’t enough to diagnose it.

## Check yours first

With the thermostat disconnected from the boiler and all power off, connect a **3.3 V USB-to-TTL adapter** to the board. For this check, connect only RX to RN131 pin 13 and GND to board ground. Power the thermostat from an isolated bench supply. I used 15 V at the thermostat input.

Listen at **9600 baud, 8N1**. On mine, these lines kept coming back.

```text
WiFly WebConfig v1.06
*READY*
AP mode
```

WebConfig had no FTP update command, so I used the module’s separate programming port.

## Wiring

The yellow wires in the photo are from the serial **diagnosis**. For flashing, look at the **top left corner** of the module. Pin 22 is the first pad along the top. Pin 23 is just around the corner on the left edge.

<p>
  <a href="assets/board.png"><img src="assets/board.png" width="36%" alt="Nefit Easy board with yellow diagnostic wires on the regular UART"></a>
  <a href="assets/rn131.svg"><img src="assets/rn131.svg" width="61%" alt="RN131C/RM pinout with the antenna at the bottom and programming pins 22 and 23 at the top left"></a>
</p>

My module was an **RN131C/RM (G2M5477)**. The [Microchip pinout on page 5](https://ww1.microchip.com/downloads/en/DeviceDoc/rn-131-ds-v3.2r.pdf#page=5) is rotated 180° compared with the photo.

| FT232RL | RN131 |
|---|---|
| RX | Pin 22 · DMA-TX |
| TX | Pin 23 · DMA-RX |
| GND | Board ground or pin 19 |
| VCC, DTR, RTS, CTS | Leave disconnected |

Disconnect USB and bench power before soldering. Check for shorts and verify that the adapter’s TX uses 3.3 V logic. The board powers the RN131.

I used a Raspberry Pi Pico as an SWD probe to halt the thermostat’s main processor while flashing. Otherwise it kept resetting the Wi-Fi module. Check that the board isn’t driving the wake and reset lines against you before proceeding.

## Flash WiFly 4.83 on Windows

Download [WiFly 4.83](https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/SoftwareLibraries/Firmware/wifly3-483.zip) and [RN-ISP Software](https://www.microchip.com/en-us/development-tool/rn-isp) from Microchip. Put **`release/wifly3-483.bin`** in the same folder as `flash_load.exe` and `cygwin1.dll`. The loader needs the raw `.bin` file.

> Flashing overwrites the RN131 firmware and settings. I didn’t have a full backup of the module. If the calibration check fails, stop. The `-c` option skips that check.

1. Power the thermostat on the bench and halt the main processor.
2. Hold pin 9 (`FORCE_AWAKE`) high using the board’s verified 3.3 V rail.
3. Briefly pull pin 5 (`RESET_N`) to ground through a resistor, then release it.
4. Open PowerShell in the folder with the three files. Replace `com10` with your adapter’s port number and run the command below.

```powershell
.\flash_load.exe -d /dev/com10 -i wifly3-483.bin -v
```

Keep power connected throughout the write. My log showed `Calibration present.` near the start and ended with `Load complete.`

After the write, I reset the RN131 once more, disconnected power and USB, removed the temporary wiring and restored the original serial connection to the thermostat.

On the next boot the module replied with `<4.83>` and `AOK`. The Easy set up the Wi-Fi module by itself and went straight to the temperature screen.

Before putting it back into service, check a few cold starts, the temperature reading, Wi-Fi and boiler control.
