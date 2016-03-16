The MPU6050 has a helpful library online that was written by Jeff Rowberg.  The code is included in my "Example Code"/Arduino folder in my Github code page here: https://github.com/mccarts3/MPU6050-Processing/tree/master/ExampleCode/Arduino.  The original code from Jeff Rowberg is here: https://github.com/jrowberg/i2cdevlib/tree/master/Arduino/MPU6050.  

The complete library of my code can be found [here.](https://github.com/mccarts3/MPU6050-Processing)  This includes my attempted work to integrate the sensor within Unity and Processing, as well as most of the default libraries that I was given or found.  Most of my work though for my final midterm was located in the LevelerSensor.ino Arduino file located [here.](https://github.com/mccarts3/MPU6050-Processing/blob/master/CreatedCode/Arduino/LevelerSensor/LevelerSensor.ino)  

Here, I gathered the sensor data, established the outputs, and worked with the sensor information to output LEDs accordingly.  The basis of the sensor data was received using Jeff Rowberg's MPU6050 library.  From there, I converted that data to useful Euler degrees using the code below.
    
    // display Euler angles in degrees
    mpu.dmpGetQuaternion(&q, fifoBuffer);
    mpu.dmpGetEuler(euler, &q);
    int xDeg = euler[0] * 180/M_PI;
    int yDeg = euler[1] * 180/M_PI;
    int zDeg = euler[2] * 180/M_PI;    

Now that I had the orientation in degree values I could understand, my work and debugging became much simpler.  These values were not stable though, so I had to initiate a calibration period using the code below.


        if(count < calibrateCount) {
          count++;
          if(count%100 < 50) {
            digitalWrite(tilted, HIGH);
            digitalWrite(moving, HIGH);
            digitalWrite(level, HIGH);
          } else {
            digitalWrite(tilted, LOW);
            digitalWrite(moving, LOW);
            digitalWrite(level, LOW);
          }
        } else if (!setRef) {
          // Play a speaker tone when calibrated for feedback?
          refX = xDeg;
          refY = yDeg;
          refZ = zDeg;
          digitalWrite(tilted, LOW);
          digitalWrite(moving, LOW);
          digitalWrite(level, LOW); 
          setRef = true;       
        } else {
          if(abs(dx) > 20 || abs(dy) > 20 || abs(dz) > 20) {
            digitalWrite(tilted, LOW);
            digitalWrite(moving, HIGH);
            digitalWrite(level, LOW);
          } else if(abs(abs(zDeg)-abs(refZ)) < 8) {       //abs(abs(xDeg)-abs(refX)) < 8 && 
            digitalWrite(tilted, LOW);
            digitalWrite(moving, LOW);
            digitalWrite(level, HIGH);
          } else {
            digitalWrite(tilted, HIGH);
            digitalWrite(moving, LOW);
            digitalWrite(level, LOW);
          }

count started at 0, and went up to calibrateCount which was arbitrarily chosen to last until the device was calibrated, in my case 1250.  During this calibration, the LEDs would all flash at a given interval.  Once count reached calibrateCount, the reference orientation values were set, and setRef was made true so that they would not be set again.  Also, all the LEDs were then turned off.  From now on, only the final if-elseif-else statement was executed.  The first measured the acceleration (noted later) to see if the device was moving/shaking.  If so, the yellow LED would be lit.  Next, the current Z-orientation was compared to the reference value to see if they were larger than an arbitrarily chosen error value.  If so, the red LED was lit to indicate tilt.  If none of the above were true, the green LED indicated the device was level.  The X-Y orientations were not used because a tilt around the center axis would change those values despite remaining level on the table.  The Z-orientation would only change if tilted forward or backward, which is what I wanted to measure.

The acceleration values were somewhat simple because they were unreliable and I didn't want to do too much with them.  I measured the current acceleration, compared it to the previous acceleration, and if the difference between the two was larger than an allowed error, it meant the device was moving.  Despite remaining still, the acceleration values could be in the thousands, which is why I attempted to measure the difference.  This worked out well, and the yellow LED by the end of my project would stay lit if the device was on a continuously shaky service.  The code for the acceleration values are below.

    mpu.dmpGetQuaternion(&q, fifoBuffer);
            mpu.dmpGetAccel(&aa, fifoBuffer);
            mpu.dmpGetGravity(&gravity, &q);
            mpu.dmpGetLinearAccel(&aaReal, &aa, &gravity);

        // Set acceleration values here
        accelX = aaReal.x;
        accelY = aaReal.y;
        accelZ = aaReal.z;
        dx = abs(accelX) - abs(tempx);
        dy = abs(accelY) - abs(tempy);
        dz = abs(accelZ) - abs(tempz);
        
        dx = (dx/10);               
        int modx = dx%10;
        dx = dx-modx;
        dy = (dy/10);
        int mody = dy%10;
        dy = dy-mody;
        dz = (dz/10);
        int modz = dz%10;
        dz = dz-modz;
    
        tempx = accelX;
        tempy = accelY;
        tempz = accelZ;