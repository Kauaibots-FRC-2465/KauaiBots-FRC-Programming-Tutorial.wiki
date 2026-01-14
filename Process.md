1. Install WPI Lib, each year is a separate folder so you can install on top of each other no problem
download installer from https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html

2. Double click .iso to mount it
if you get a smart app control error, you will need to go to start->smart app control->disable
<img width="518" height="451" alt="image" src="https://github.com/user-attachments/assets/e9501fcc-0e1e-414d-ae8e-149a0dfb28d5" />

3. Run WPULibInstaller

If you get Windows protected your PC, click More info and then Run anyway
<img width="541" height="502" alt="image" src="https://github.com/user-attachments/assets/bf1541f9-63cd-4047-a4ce-3773cab00b26" />
<img width="540" height="501" alt="image" src="https://github.com/user-attachments/assets/2de03dab-439c-491a-baba-a3f55286793b" />

4. Install everything for all users (or this user if you dont want other accounts to see it)

5. Choose "Download for this computer only"

6. Finish install, approving access when required

7. Install this year's NI FRC Game Tools from https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/frc-game-tools.html

8. Get to Roborio 2.0 SD card flash image: open Roborio Imaging Tool, click sd folder icon
<img width="180" height="142" alt="image" src="https://github.com/user-attachments/assets/a4ba5cdb-1644-451e-a7be-465a9a833409" />

9. Flash image using Balena Etcher

10. Power up radio, attach via ethernet to DS port

11. http://192.168.69.1 see https://frc-radio.vivid-hosting.net/overview/quick-start-guide, there is a Network assistant tool there if you can't get connected

12. Check firmware at bottom of page against current firmware at [firmware releases](https://frc-radio.vivid-hosting.net/overview/firmware-releases), update if needed

13. Set up radio.  Choose "Robot Radio mode" if you wish to connect via a second radio (this is how you would do it at a competition.)  If you wish to connect with a 6 Ghz radio, choose "Access Point Mode".  In Robot Radio Mode, the robot _connects to an access point_ (at a competition, the FMS has the access point, at home, we have the access point.)  In "Access Point Mode", you are providing the access point that the robot connects to like it would at a competition.  HOWEVER --- the ROBOT can actually connect to the radio in EITHER mode, and if you put it in access point mode you can connect to the access point using any old windows WIFI adapter as long as it supports the band in question.  The FRC robot is on Wi-Fi 6E (802.11ax in 6 GHz).  Not all 802.11ax are 6 ghz.

14. Use team 2465, use 'kauaibots' for password, disable 2.4 Ghz
<img width="751" height="797" alt="image" src="https://github.com/user-attachments/assets/1f62017d-a380-4dd9-b9f7-ec7bb8750bb7" />

IP is 10.24.64.2 for robot
IP is 10.24.64.4 for radio (radio in ap mode)
IP is 10.24.64.20 for connected computer via wifi adapter (radio in ap mode)







