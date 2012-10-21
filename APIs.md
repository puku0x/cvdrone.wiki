This page introduces the APIs of CV Drone.

### ARDrone::open(const char *ardrone_addr)
* ardrone_addr: IP adrress of AR.Drone
* Initialize the AR.Drone.
* When it succeed returns 1, failed return 0.

### ARDrone::update(void)
* Updates all datas of the AR.Drone.
* When it succeed returns 1, failed return 0.

### ARDrone::close(void)
* Finalize the AR.Drone.
* Automatically called.

### ARDrone::getImage(void)
### ARDrone::getVersion(void)
### ARDrone::getRoll(void)
### ARDrone::getPitch(void)
### ARDrone::getYaw(void)
### ARDrone::getAltitude(void)
### ARDrone::getVelocity(double *vx, double *vy, double *vz)
### ARDrone::getBatteryPercentage(void)
### ARDrone::takeoff(void)
### ARDrone::landing(void)
### ARDrone::move(double vx, double vy, double vr)
### ARDrone::move3D(double vx, double vy, double vz, double vr)
### ARDrone::onGround(void)
### ARDrone::setCamera(int mode)
### ARDrone::setLED(int id, float freq, int duration)
### ARDrone::emergency(void)
### ARDrone::resetEmergency(void)
### ARDrone::resetWatchDog(void)