Wow, you had some error ? This page will help you.

## Q1. Do I need other libraries or settings to build CV Drone ?
   A1. No. You need only Visual Studio.

## Q2. Why the file size of cvdrone.zip is very large ?
   A2. Because it contains OpenCV libraries for VS2005/2008/2010/2012.

## Q3. But, why this program need all version of OpenCV libraries ?
   A3. Because some OpenCV 2.x functions which use std::vector<> for their argument need the same version of STL.

## Q4. VS2010 says there is an error : link 1223 ?COFF?. What is this ?
   A4. It is an error of linking ".Net Framework" objects. Please uninstall ".Net Framework 4.5" and install "4.0".

## Q5. How can I change the camera channel ?
   A5. You shold use ARDrone::setCamera() function to change the camera channel.

## Q6. I can't change AR.Drone 2.0 camera to channel 2 and 3 !
   A6. Unfortunately, AR.Drone 2.0 doesn't support channel 2 and 3.

## Q7. I want to change image resolution of AR.Drone 1.0 to 640x480 !
   A7. The firmware of AR.Drone 1.0 doesn't support sending 640x480 image.

## Q8. I want to get 720p image from AR.Drone 2.0 !
   A8. You can get 720p image by modifying ".\src\ardrone\config.cpp" . Take it easy !

## Q9. Can I get horizontal and vertical camera image at the same time ?
   A9. Only AR.Drone 1.0 can do it. Please use ARDrone::setCamera(2).

## Q10. My AR.Drone doesn't fly even if I send ARDrone::takeoff() !
   A10. AR.Drone doesn't fly when the battery percentage was less than 20%.

## Q11. How to unlock the emergency stop ?
   A11. Please restart your program or place your AR.Drone on a flat plane.

## Q12. Does CV Drone support SIFT of SURF ?
   A12. No. Neither is supported because of their patents.

## Q13. Please implement an autonomous algorithm to CV Drone.
   A13. Do it yourself, idiot. I'll cheer you up.

## Q14. How can I get AR.Drone's configurations ?
   A14. Please wait. I'll implement dumping configurations in next commit#22.

>
- [About](https://github.com/puku0x/cvdrone/wiki/About)
* [How to build](https://github.com/puku0x/cvdrone/wiki/How-to-build)
* [API reference](https://github.com/puku0x/cvdrone/wiki/API-reference)
* FAQ