# High Level Structure
[[https://github.com/PisterLab/coop-lighthouse-sim/blob/master/documentation/high_level_block.png]]
# List of Classes
* **Vehicle Class**   
Handles update of ground truth dynamics of quadcopter. Contains Motor objects.   
* **Motor Class**    
Simulates motor thrust  

* **Estimator Class**    
Contains Kalman filter estimator for vehicle class. Estimator is based off of crazyflie implementation 
  * Robot Lighthouse Update
  * Beacon Lighthouse Update
  * Anchor Update
  * Kalman Prediction
  * Kalman Update

* **IMU Class**    
Generates magnetometer, acceleration, and gyroscope measurements

* **MeasurementHandler Class**  
Generates lighthouse measurements based on locations of all robots in simulation. Keeps a dictionary of all robots and robots check with handler to see if there is a measurement available for them

* **MeasurementObjects**  
Object of lighthouse measurement

[[https://github.com/PisterLab/coop-lighthouse-sim/blob/master/documentation/estimator.png]]