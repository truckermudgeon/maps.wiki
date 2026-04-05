### 0. Install the telemetry plugin

If you haven't already, first make sure you've installed the telemetry plugin for ATS (directions [here](https://github.com/truckermudgeon/maps/wiki/Installing-the-telemetry-plugin-on-macOS)).

### 1. Download the macOS client

Download the disk image at https://downloads.truckermudgeon.com/stable-macos-arm64-TruckSimNavigator.dmg

Then double-click it to mount and open its contents. 

### 2. Install the client

The disk image's contents look like:

<img width="1032" height="576" alt="Screenshot 2026-04-05 at 10 25 59" src="https://github.com/user-attachments/assets/862808eb-b34f-41d3-9926-bf8ab6692bd1" />

Drag the `TruckSim Navigator` icon on top of the `Applications` icon to copy it to your `/Applications` folder.

### 3. Allow TruckSim Navigator to run

Because I don't yet have an Apple Developer account, the macOS builds of the client are unsigned. Trying to run an unsigned app on macOS leads to an error like:

<img width="372" height="392" alt="image" src="https://github.com/user-attachments/assets/af62a4c0-4f13-40db-ac5f-c81c48cc1930" />

which is not ideal 😕. You can workaround this by clearing the file's quarantine flag:

1. Open up `Terminal.app` (`Command-Space`, then type `Terminal` and press Enter)
2. In the Terminal window, type the following command and press Enter:
   ```
   xattr -d com.apple.quarantine "/Applications/TruckSim Navigator.app"
   ```

### 4. Run the TruckSim Navigator client

Open your `/Applications` folder and double-click the `TruckSim Navigator.app`. 

<img width="752" height="552" alt="image" src="https://github.com/user-attachments/assets/0e212a0f-e747-411c-8487-c3e51f4beac3" />

Make sure ATS is running and your truck is on the road, then visit https://navigator.truckermudgeon.com or scan the QR Code with your phone / tablet.

Happy trucking! 🚛💨

