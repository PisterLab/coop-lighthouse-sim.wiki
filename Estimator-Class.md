# 6Dof Estimator
## Inputs
* IMU measurements

## Estimator Psuedocode

Kalman predict  
1. Linearize A matrix  
2. attitude dynamics for A matrix
3. covariance update
4. dynamics update   
    1. accelerometer measures thrust
    2. euler integration
    3. position update
    4. rotate body position change by attitude (body->earth)
    5. update body velocity with coriolis effect (-omega x v)
    6. update attitude from gyro measurements
Kalman Update