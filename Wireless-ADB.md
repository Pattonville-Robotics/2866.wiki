# How to Set Up Wireless ADB

1. Navigate to your /Android/sdk/platform-tools/ directory in a command prompt/terminal. It is located under /Applications on Macs.
2. Run the ADB executable (`adb`) to verify it works. Typing `./adb` on a Mac.
3. Plug in your Android device. You should be able to download applications to it through the wired connection.
4. Connect your Android device and your computer to the same network.
5. Go to the advanced Wifi settings on your Android device and find the IP address of the device.
6. Run the command `./adb kill-server`.
7. Run the command `./adb usb`.
8. Run the command `./adb tcpip 5555`.
9. Run the command `./adb connect device_ip_address`, where `device_ip_address` is the IP address you found earlier.
10. You should now be able to unplug your device from the USB connection and send applications to it as normal.

These steps **need** to be performed every time the phone loses connection.

# An Easier Way

1. Download Android Studio and install the ADB WIFI plugin
2. Connect your phone to your computer using USB
3. Ensure the computer and phone are on the same network
4. Press the ADB USB to WIFI button
5. Disconnect the phone and test the wireless connection