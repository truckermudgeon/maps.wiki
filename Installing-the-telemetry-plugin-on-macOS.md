### 1. Download the plugin

Download the plugin at https://github.com/truckermudgeon/scs-sdk-plugin/releases/download/v1.12.1/build-macos-latest.zip

The zip contains a single file: `libscs-telemetry.dylib`

<br/>
<img width="762" height="105" alt="image" src="https://github.com/user-attachments/assets/b17b91cc-5b43-457e-98fb-ad4a272f4f1a" />
<br/>
<br/>

### 2. Find the ATS application

In Steam, navigate to ATS, click the gear icon, then select `Manage > Browse local files`

<img width="479" height="411" alt="image" src="https://github.com/user-attachments/assets/577171fa-f282-4068-83a8-ab29067847b2" />
<br/>
<br/>

A Finder window showing ATS will open


### 3. Open the application's package

Right-click the ATS icon and select `Show package contents`

<img width="922" height="576" alt="image" src="https://github.com/user-attachments/assets/df72ad91-696c-4e62-8b49-f25dc55d2ecd" />

### 4. Make a `plugins` folder

Double-click `Contents`, then `MacOS`. You should see something like:

<img width="1032" height="548" alt="image" src="https://github.com/user-attachments/assets/942a2a75-795e-4c28-883b-c95e1a3be27c" />

Go to `File > New Folder` and add a folder named `plugins`

### 5. Move `libscs-telemetry.dylib` to the `plugins` folder

Move the `.dylib` file to the `plugins` folder:

<img width="1032" height="548" alt="image" src="https://github.com/user-attachments/assets/5a77b6cb-6803-445a-b406-3fa6cd5f1083" />


You'll know you've installed it correctly when you start ATS and see a message about advanced SDK features:

<img width="1246" height="878" alt="image" src="https://github.com/user-attachments/assets/5274e44b-236d-42bd-ac80-9212b556bb97" />

