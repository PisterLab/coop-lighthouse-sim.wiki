# Variables
* estimated_pos
* estimated_vel
* estimated_att
* estimated_omega
* curr_time
* estimator
* controller
* measurement_handler
* state_hist
* imu_measurements

# Functions

* _run_  
  * Inputs  
    * motor thrust commands  
    * dt: timestep length  
  * Operation  
    steps ground truth of dynamics forward based on motor thrust command inputs

* _get_imu_measurements(true_acceleration, true_attitude, true_omega)  
  Generates noisy IMU measurements based on dynamics 
 
* _estimate(available_measurements)_   
  Uses a Kalman filter to estimate the current state of the robot

* _obtain_local_measurements_  
  Checks to see if local measurements (optical flow, z height) are available based on their update frequency.