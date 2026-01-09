1. Raspberry Pi Pico SDK Tools Installer

2. Start VSC

3. Click Clone Git Repository...
https://github.com/raspberrypi/pico-sdk.git

4. Install Raspberry Pi Pico plugin

5. Setup plugin with paths to SDK executables
<img width="872" height="799" alt="image" src="https://github.com/user-attachments/assets/acd7e927-a2a1-4be5-b811-6c96cf4262a3" />

6. Go to gethub <developer settings> in settings, make a new personal access token with public_repo scope, add it to plugin settings

7. Close, click pico icon in tool bar at left
<img width="43" height="444" alt="image" src="https://github.com/user-attachments/assets/06798081-9203-4e40-a70f-b20b537ce735" />

8. Click new C/C++ project fiil in details
Console over USB for debugging if you want it
uncheck Run the program from RAM rather than flash, can always put specific functions in ram, otherwise ram access for instructions causes bus contention with DMA

