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

* **State**  
This object represents the current state of the robot. It contains the states and has accessors that return current state in vector form. It has a setter that parses a state vector and internalizes it. This class is meant to make the vectorizing and devectorizing of the state encapsulated. 

* **Position Controller**  
Inputs are desired position and current position and velocity. Outputs are desired acceleration vector, not including gravity. This output must be modified by the gravity vector before it can be used by the Attitude Controller class. 

* **QuadcopterAttitudeControllerNested**  
Takes desired thrust vector from position controller and outputs angular acceleration to match that thrust.

* **QeadcopterAttitudecontrollerSpin** 
This controller controls attitude directly based on desired angular velocities rather than desired  thrust vectors. It assumes hovering is desired. It outputs desired angular accelerations for the Mixer class

* **Mixer**  
Maps desired angular acceleration from attitude controller to motor force outputs 


[[https://github.com/PisterLab/coop-lighthouse-sim/blob/master/documentation/estimator.png]]