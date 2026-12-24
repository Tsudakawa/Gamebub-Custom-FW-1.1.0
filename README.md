# Toady's Gamebub-Custom-FW-1.1.0
Its simply a Gamebub custom firmware merged with Soltan_G42's 'Color profile settings'
Permission was given by soltan_g42 to publish this. 

Soltan_g42's work in color calibration is unmatched in the gamebub sphere. Check out his other work @ https://github.com/ghogan42

# Backstory
People at the gamebub discord were in love with soltan_G42's color profle work and were begging for this work to be put into the current OFW gamebub build. 
because Eli is off till nearly the middle of next month, i felt the need to act.  

# The result
This CFW. 

### Flashing Firmware

This guide explains how to update the firmware on your **Game Bub Rev4** handheld using a UF2 firmware file.

### Requirements

- Game Bub Rev4 handheld
- USB-C data cable
- A computer running Windows, macOS, or Linux
- The latest Game Bub Rev4 `.uf2` firmware file

### Flashing Instructions

1. **Download the firmware**
   - Download the latest `gamebub-rev4_toadyM_soltan_G42.uf2` file from this page.
   - Save it somewhere easy to find on your computer.

2. **Connect the Game Bub**
   - Turn off your Game Bub.
   - Connect it to your computer using a USB-C data cable.

3. **Enter USB firmware update mode**
   - Hold the device's BOOT button while connecting or powering on the device.
   - Release the button once the USB firmware drive appears on your computer.

4. **Copy the firmware**
   - Open the USB firmware drive.
   - Copy `gamebub-rev4.uf2` onto the drive.
   - Wait for the transfer to finish.

5. **Restart the device**
   - The device will automatically begin updating and may disconnect from the computer.
   - Once the update is complete, the Game Bub should restart and load the new firmware.

### Important Notes

- Do not disconnect the USB cable while the firmware is being transferred.
- Always use firmware built for your hardware revision. This file is intended for **Game Bub Rev4**.
- Your device may restart automatically after flashing.
- If the USB firmware drive does not appear, disconnect the device and try entering firmware update mode again.

### Troubleshooting

**The USB drive does not appear**
- Try another USB-C cable. Some cables support charging only.
- Try a different USB port.
- Make sure the device is entering firmware update mode.

**The firmware does not update**
- Confirm that you downloaded the correct Rev4 UF2 file.
- Try entering firmware update mode again and copying the file once more.

**The device does not boot after flashing**
- Re-enter firmware update mode and retry with a known-good Rev4 firmware release.

Enjoy, 
Toady M
