The MPU6050 has a helpful library online that was written by Jeff Rowberg.  The code is included in my "Example Code"/Arduino folder in my Github code page here: https://github.com/mccarts3/MPU6050-Processing/tree/master/ExampleCode/Arduino.  The original code from Jeff Rowberg is here: https://github.com/jrowberg/i2cdevlib/tree/master/Arduino/MPU6050.  

The complete library of my code can be found [here.](https://github.com/mccarts3/MPU6050-Processing)  This includes my attempted work to integrate the sensor within Unity and Processing, as well as most of the default libraries that I was given or found.  Most of my work though for my final midterm was located in the LevelerSensor.ino Arduino file located [here.](https://github.com/mccarts3/MPU6050-Processing/blob/master/CreatedCode/Arduino/LevelerSensor/LevelerSensor.ino)  

Here, I gathered the sensor data, established the outputs, and worked with the sensor information to output LEDs accordingly.  The basis of the sensor data was received using Jeff Rowberg's MPU6050 library.  From there, I converted that data to useful Euler degrees using the code below.
    // display Euler angles in degrees
            mpu.dmpGetQuaternion(&q, fifoBuffer);
            mpu.dmpGetEuler(euler, &q);
            int xDeg = euler[0] * 180/M_PI;
            int yDeg = euler[1] * 180/M_PI;
            int zDeg = euler[2] * 180/M_PI;    

Now that I had the orientation in degree values I could understand, my work and debugging became much simpler.