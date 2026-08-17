# Battery Display for LILYGO T-Display-S3

This Wiki explains how to install and use the independent LILYGO T-Display-S3 wireless monitor for Battery Emulator.

![Battery Emulator dashboard](https://raw.githubusercontent.com/sort282-rgb/battery-display-t-display-s3/main/docs/images/dashboard-cropped.jpg)

## Overview

The display receives live Battery Emulator data over ESP-NOW and shows it on four switchable screens. ESP-NOW allows the display and Battery Emulator to communicate directly without a router.

This community project is an optional external monitor. It does not modify Battery Emulator control functions.

## Hardware

- LILYGO T-Display-S3
- USB-C data cable
- A Battery Emulator device configured to transmit the supported ESP-NOW data

## Where to buy

- [LILYGO official store](https://lilygo.cc/products/t-display-s3)
- [AliExpress — LILYGO T-Display-S3](https://www.aliexpress.com/wholesale?SearchText=LILYGO%20T-Display-S3)
- [Amazon — LILYGO T-Display-S3](https://www.amazon.com/dp/B09J112YR7)

Choose the 1.9-inch ST7789 T-Display-S3 and confirm the board variant with the seller before ordering.

## Screen overview

### Main dashboard

SOC, power, current, pack voltage, cell delta and temperature.

![Main dashboard](https://raw.githubusercontent.com/sort282-rgb/battery-display-t-display-s3/main/docs/images/dashboard-cropped.jpg)

### Capacity and cell data

Minimum and maximum cell voltage, remaining energy, total energy, SOH and charge/discharge counters.

![Capacity screen](https://raw.githubusercontent.com/sort282-rgb/battery-display-t-display-s3/main/docs/images/capacity-cropped.jpg)

### System diagnostics

Wi-Fi status, Battery CAN status, inverter CAN status and last-reset information.

![System diagnostics](https://raw.githubusercontent.com/sort282-rgb/battery-display-t-display-s3/main/docs/images/system-status-cropped.jpg)

### Cell-voltage graph

Graphical overview of all cell voltages with highlighted minimum and maximum cells and the voltage delta.

![Cell graph](https://raw.githubusercontent.com/sort282-rgb/battery-display-t-display-s3/main/docs/images/cell-graph-cropped.jpg)

## Web installation

1. Use Google Chrome or Microsoft Edge on a computer.
2. Open the [Battery Display Web Installer](https://sort282-rgb.github.io/battery-display-t-display-s3/).
3. Connect the T-Display-S3 with a USB data cable.
4. Choose **Update firmware** to keep current settings, or **Factory install** for a new board or full recovery.
5. Select the T-Display-S3 serial port.
6. Wait until the progress indicator reaches 100% and the board restarts.

## First-time setup from a phone

When the display shows `PHONE SETUP ACTIVE`:

1. Open Wi-Fi settings on the phone.
2. Join `BatteryDisplay-Setup`.
3. Enter password `123456789`.
4. Open `http://192.168.4.1` in the phone browser.
5. Select direct ESP-NOW mode or enter the local Wi-Fi settings and save.

The display reports `PHONE CONNECTED` after the phone joins its setup network.

## Web controls

When the display is connected to a local Wi-Fi network, open its shown IP address in a browser. The web interface provides basic controls such as display brightness, start screen, color theme and SOC badge visibility.

## Buttons

Use the T-Display-S3 buttons to move between the four information screens. Button handling is debounced so a normal short press advances one screen.

## Troubleshooting

### The installer cannot see the board

- Use a USB data cable, not a charge-only cable.
- Close serial monitors and other programs using the same COM port.
- Reload the installer page and reconnect the board.

### Phone setup does not open

- Confirm the phone is connected to `BatteryDisplay-Setup`.
- Disable mobile-data switching temporarily if the phone leaves networks without internet access.
- Enter `http://192.168.4.1` directly; do not use `127.0.0.1`.

### Saved settings disappeared

Use **Update firmware** for routine updates. **Factory install** intentionally resets stored configuration.

### No live data

- Confirm the Battery Emulator is running and transmitting ESP-NOW data.
- Check the System diagnostics screen.
- Verify the ESP-NOW peer/channel settings in phone setup.

## Links

- [Web installer](https://sort282-rgb.github.io/battery-display-t-display-s3/)
- [Source code](https://github.com/sort282-rgb/battery-display-t-display-s3)
- [Battery Emulator](https://github.com/dalathegreat/Battery-Emulator)
- [Battery Emulator Wiki](https://dalathegreat.github.io/Battery-Emulator-Wiki/)

## Disclaimer

This is an independent community project and is not an official part of Battery Emulator. Verify the displayed values against the Battery Emulator interface before relying on them for diagnostics.

