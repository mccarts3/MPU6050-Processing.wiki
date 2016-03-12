The MPU6050 is an accelerometer/gyroscope with an additional temperature sensor.  A picture of the actual sensor is below: 


![](http://robu.in/wp-content/uploads/2014/12/mpu_-_6050_gyro_sensor.png)


The input voltage is from 3V-5.1 V, and so I chose to use the 5V input directly from the Arduino to power the sensor.  GND is connected to Arduino's ground, and the only other three pins used are SDA, SCL, and INT.  The SDA pin is the data pin where the gyroscope, accelerometer, and temperature information is all sent to the Arduino using Serial communication. The SDA pin is connected to an analog input.  To regulate this data and contain it in usable packets, the SCL pin acts as a Serial clock that makes sure the timing for the sensor is correct, and is also an analog input.  The INT pin is an interrupt pin connected to a digital input port on the Arduino.  This is a picture of the circuit simulated in an Arduino circuit software online:


![](http://42bots.com/wp-content/uploads/2014/03/MPU6050-Arduino-Uno-Connections.jpg)


For the purposes of my midterm, I decided to use only the gyroscope information.  After researching the MPU6050 chip, I saw that the accelerometer values become unreliable and had cumulative error the longer you used it, but the gyroscope remained reliable throughout the process.


The cost of this sensor is relatively cheap for its extended capabilities.  On Amazon, it can be found for $3.35, and the Arduino Uno used for the microcontroller is $20.87.  The breadboard, wires, pushbuttons, and LEDs were all included in a kit I was given, and their cost per part is inconsequential.  Buying these parts though ended up being around $23, but may extra components are included.  All in all, the cost of my project was $24.22, but would be $47.22 total including those basic parts if you did not have them to begin with.