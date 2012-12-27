This page introduces the APIs of CV Drone.

### ARDrone::open(const char *ardrone_addr)
* ardrone_addr: IP adrress of AR.Drone.
* Initialize the AR.Drone.
* When it succeed it returns 1, if it failed it returns 0.

### ARDrone::update(void)
* Updates all datas of the AR.Drone.
* When it succeed it returns 1, if it failed it returns 0.

### ARDrone::close(void)
* Finalize the AR.Drone.
* This function is automatically called.

### ARDrone::getImage(void)
* Obtains a frame from the camera of AR.Drone.
* When it succeed it returns IplImage*, if it failed it returns NULL.

### ARDrone::getVersion(void)
* Obtains AR.Drone's version.

### ARDrone::getRoll(void)
* Obtains AR.Drone's role angle (around the X-axis).

### ARDrone::getPitch(void)
* Obtains AR.Drone's pitch angle (around the Y-axis).

### ARDrone::getYaw(void)
* Obtains AR.Drone's yaw angle (around the Z-axis).

### ARDrone::getAltitude(void)
* Obtains AR.Drone's altitude.

### ARDrone::getVelocity(double *vx, double *vy, double *vz)
* *vx: The pointer to X (Front side of AR.Drone) velocity.
* *vy: The pointer to Y (Left  side of AR.Drone) velocity.
* *vz: The pointer to Z (Upper side of AR.Drone) velocity.
* Obtains AR.Drone's velocities.
* This function returns a norm[m/s] of velocity vectors.

### ARDrone::getBatteryPercentage(void)
* Obtains AR.Drone's battery percentage.

### ARDrone::takeoff(void)
* Take off the AR.Drone.

### ARDrone::landing(void)
* Land the AR.Drone.

### ARDrone::emergency(void)
* Emergency stop.
* Not recommended.

### ARDrone::move(double vx, double vy, double vr)
* vx: X velocity [m/s].
* vy: Y velocity [m/s].
* vr: Rotational speed [rad/s].
* Move the AR.Drone in 2D plane.

### ARDrone::move3D(double vx, double vy, double vz, double vr)
* vx: X velocity [m/s].
* vy: Y velocity [m/s].
* vz: Z velocity [m/s].
* vr: Rotational speed [rad/s].
* Move the AR.Drone in 3D space.

### ARDrone::onGround(void)
* Checks AR.Drone is on ground or not.
* If YES it returns 1, if NO it returns 0.

### ARDrone::setCamera(int channel)
* channel: Camera channel (0-3).
* Change the camera channel.

  ![Horizontal Camera](http://blog-imgs-45.fc2.com/p/u/k/pukulab/img0s.jpg)
  ![Horizontal Camera](http://blog-imgs-45.fc2.com/p/u/k/pukulab/img1s.jpg)
  ![Horizontal Camera](http://blog-imgs-45.fc2.com/p/u/k/pukulab/img2s.jpg)
  ![Horizontal Camera](http://blog-imgs-45.fc2.com/p/u/k/pukulab/img3s.jpg)

### ARDrone::setAnimation(int id, int duration)
* id: Flight animation ID
* duration: Duration [s]
* Run specified flight animation.

### ARDrone::setLED(int id, float freq, int duration)
* id: LED animation ID
* freq: Frequency [Hz]
* duration: Duration [s]
* Run specified LED animation.

### ARDrone::startVideoRecord(void)
* Start recording video in a USB key.
* You should set a USB key with > 100MB to your drone.
* This function is only for AR.Drone 2.0.

### void ARDrone::stopVideoRecord(void)
* Stop recording video.
* This function is only for AR.Drone 2.0.

### ARDrone::resetEmergency(void)
* Reset the emergency stop.
* Not recommended.

### ARDrone::resetWatchDog(void)
* Reset the Watch-Dog.
* Not recommended.

More details of ARDrone class are in ardrone.h.

>
- [About](https://github.com/puku0x/cvdrone/wiki/About)
* [How to build](https://github.com/puku0x/cvdrone/wiki/How-to-build)
* API reference
* [FAQ](https://github.com/puku0x/cvdrone/wiki/FAQ)
* [Contact](https://github.com/puku0x/cvdrone/wiki/Contact)