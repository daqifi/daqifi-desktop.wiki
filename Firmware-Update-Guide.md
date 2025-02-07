DAQiFi devices' firmware can be updated through the [DAQiFi Dekstop Application](https://github.com/daqifi/daqifi-desktop).
Users can choose between automatically updating device firmware to the latest release or providing a binary file to update to a specific or custom firmware.

## Connecting DAQiFi Device to Perform Firmware Update
These are the required first steps to update firmware automatically or manually.
1. Connect device via USB cable to host PC.
2. Open DAQiFi desktop application, click the Devices icon in the left sidebar and press the + icon in the bottom right corner.
3. Select the USB tab, click the COM port of the DAQiFi device, then click Connect.

## Automatic Firmware Updates
1. Connect to a device as described above.  
2. If the device's firmware is behind the latest published release, a notification will be visible by clicking the notification bell icon in the upper title bar shown below.

   ![DAQiFi Firmware Update Notification](https://github.com/user-attachments/assets/55e69895-56e0-4944-a4e4-04cfc7637995)

3. Click the Update Firmware icon in the devices window.

   ![DAQiFi Automatic Firmware Update Icon](https://github.com/user-attachments/assets/4cc39c31-2642-477c-bdaa-d7fc07d9a4f9)

4. Click the Update button in the Firmware Update screen.

   ![DAQiFi Automatic Firmware Update Begin](https://github.com/user-attachments/assets/83faee01-aea1-4cdf-a86a-97663fc62eb6)

5. The firmware update should start and take approximately 45s to complete.  During this time, the device will reboot in bootloader mode with the blue LED solid and the white LED flashing at 1 Hz.  When complete, the device will reboot and the white LED will remain solid.
6. Next, if necessary, the WiFi module's firmware will be updated.  This process should take another 60s.
7. Please be patient during the update as the progress bars might appear to stall.  Rest assured knowing the update is still processing!  When finished, the desktop application will provide a notification as shown below:

   ![image](https://github.com/user-attachments/assets/a58e1d86-701e-4625-b267-180383483959)

8. **Once the process is complete, disconnect the USB cable from the device for 10s.  The white LED should extinguish.  Reconnect the USB cable and the device should be ready to connect with the new firmware.**

## Manual Firmware Update
A manual firmware update feature is also provided as a means to flash a different version of the firmware for debugging or custom applications.

1. Connect to a device as described in the first section above. 
2. Click the device settings icon in the devices window.

   ![DAQiFi Device Settings Icon](https://github.com/user-attachments/assets/1f0172a1-4abb-4640-b786-80ffbb8ae2c8)

3. Browse or enter the filepath for the compiled firmware binary.  Then, click the update button.
   
   ![DAQiFi_Manual_Firmware_Update](https://github.com/user-attachments/assets/196f0a6d-94f1-4b0e-a566-d7f70533c84e)

4. The firmware update process should begin and notify when complete.  NOTE: This does not update the WiFi module firmware!


