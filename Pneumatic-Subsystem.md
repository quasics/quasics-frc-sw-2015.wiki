Generate and use compressed air to generate powerful and fast, binary state actuation
   * **[[Pneumatic Control Module (PCM)| Pneumatic Control Module]]**
      * Central Controller for all things Pneumatic

   * [[Analog Pressure Sensor]]
      * Allows for the code to monitor tank Pressure

   * **Pressure Switch**
      * Automatically turns off the compressor to prevent over-pressure situations
      * Plugs into the "PRESSURE SW." leads on the [[PCM| Pneumatic Control Module]]

   * **Pressure Gage**
      * Allows anyone to check robot pressure without powering up the robot
      * A simple black dial

   * **[[Air Compressor]]**
      * Compresses air for use in the pneumatic sub-system
      * Can be on board or off board, but must always be powered from the "COMPRESSOR OUT" leads on the [[PCM| Pneumatic Control Module]] for safety reasons

   * [[Solenoids]]
      * Come in [single](http://www.andymark.com/product-p/am-2344.htm) and [double](http://www.andymark.com/CKD-4GA120-M5-E01-4-double-solenoid-valve-p/am-2343.htm) variants
      * Controlled from the [[PCM| Pneumatic Control Module]], and control the flow of air from the tanks to the actuators (analogous to [Motor Controllers](https://github.com/quasics/quasics-frc-sw-2015/wiki/Robot-Systems#motor-controllers))

   * **[[Pneumatic Tanks]]**
      * Store air, allowing working pressure to be maintained even while the [[Air Compressor]] is recharging the system

   * [[Pneumatic Actuators (Pistons)]]
      * Mainly pistons anyways. These actually turn the compressed air stored in the [[tanks | Pneumatic Tanks]] into motion.

   * **[[Downstream Flow Regulator]]**
      * Limits air to actuators, allows rationing of air power (this is a good thing), and prevents the actuators from self-destructing ([this is a bad thing](https://youtu.be/jbreKn4PoAc?t=77))

   * **[[Pneumatic Fittings and Tubing]]** 
      * The veins of the pneumatic system, hold in the compressed air (this is a good thing)
      

   _NOTE: **Bold lines are safety requirements**_