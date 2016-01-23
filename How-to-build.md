Let's start hacking your drone with CV Drone !

## For Windows (Visual Studio)
1. Download CV Drone from "Code" page.

 ![Download from github](http://blog-imgs-45.fc2.com/p/u/k/pukulab/download_cvdrone.jpg)

2. Extract the .zip file in any directory.

 ![Extract CV Drone](http://blog-imgs-45.fc2.com/p/u/k/pukulab/extract_cvdrone.jpg)

3. Open .\build\vs20xx\test.sln.

 ![Extract CV Drone](http://blog-imgs-45.fc2.com/p/u/k/pukulab/build_folder.jpg)

4. Press F7 to build. "Release" build is recommended.

 ![Release build](http://blog-imgs-45.fc2.com/p/u/k/pukulab/release_build.jpg)

5. Connect your AR.Drone.

 ![Wifi](http://blog-imgs-45.fc2.com/p/u/k/pukulab/wifi_ardrone_connect.jpg)

6. Press F5 to run the program.

 You can see AR.Drone's camera image.

 ![AR.Drone 2.0 camera image](http://blog-imgs-45.fc2.com/p/u/k/pukulab/360p.jpg)

## For Macintosh (Homebrew)
1. Download CV Drone from "Code" page.

2. Extract the .zip file in any directory.

3. Install FFmpeg and OpenCV by MacPorts.

  `$ brew update`

  `$ brew install ffmpeg`

  `$ brew tap homebrew /science`

  `$ brew install opencv`
  
  NOTE: You may need to set PATHs to build.

  `$ export LIBRARY_PATH=/usr/local/lib:$LIBRARY_PATH`

  `$ export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH`

  `$ export C_INCLUDE_PATH=/usr/local/include:$C_INCLUDE_PATH`

  `$ export CPLUS_INCLUDE_PATH=/usr/local/include:$CPLUS_INCLUDE_PATH`

4. Go to linux directory and execute the makefile.

  `$ cd cvdrone-master/build/linux`

  `$ make`

5. Connect your AR.Drone.

6. Run the program.

  `$ ./test.a`

 ![AR.Drone 2.0 camera image](http://blog-imgs-43.fc2.com/p/u/k/pukulab/360p_mac.jpg)

## For Macintosh (MacPorts)
1. Download CV Drone from "Code" page.

2. Extract the .zip file in any directory.

3. Install FFmpeg and OpenCV by MacPorts.

  `$ sudo port selfupdate`

  `$ sudo port install opencv`

  `$ sudo port install ffmpeg`
  
  NOTE: You may need to set PATHs to build.

  `$ export LIBRARY_PATH=/opt/local/lib:$LIBRARY_PATH`

  `$ export LD_LIBRARY_PATH=/opt/local/lib:$LD_LIBRARY_PATH`

  `$ export C_INCLUDE_PATH=/opt/local/include:$C_INCLUDE_PATH`

  `$ export CPLUS_INCLUDE_PATH=/opt/local/include:$CPLUS_INCLUDE_PATH`

4. Go to linux directory and execute the makefile.

  `$ cd cvdrone-master/build/linux`

  `$ make`

5. Connect your AR.Drone.

6. Run the program.

  `$ ./test.a`

 ![AR.Drone 2.0 camera image](http://blog-imgs-43.fc2.com/p/u/k/pukulab/360p_mac.jpg)

## For Linux
1. Download CV Drone from "Code" page.

2. Extract the .zip file in any directory.

3. Install FFmpeg and OpenCV by apt-get.

  `$ sudo apt-get install ffmpeg`

  `$ sudo apt-get install libopencv-dev`

  NOTE: Do `$ sudo apt-get install libav-tools` if ffmpeg is not available. (true for recent ubuntu releases due to a rename of the packages)

  NOTE: You may need `$ sudo apt-get install build-essential` for g++.

4. Go to linux directory and execute the makefile.

  `$ cd cvdrone-master/build/linux`

  `$ make`

5. Connect your AR.Drone.

6. Run the program.

  `$ ./test.a`

 ![AR.Drone 2.0 camera image](http://blog-imgs-43.fc2.com/p/u/k/pukulab/360p_linux.jpg)


For more details, please see API reference.


>
- [About](https://github.com/puku0x/cvdrone/wiki/About)
* How to build
* [API reference](https://github.com/puku0x/cvdrone/wiki/API-reference)
* [FAQ](https://github.com/puku0x/cvdrone/wiki/FAQ)