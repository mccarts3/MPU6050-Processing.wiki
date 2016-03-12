My end goal of this project is to create a processing sketch in which you can draw based off the movement of the MPU6050 accelerometer/gyroscope sensor.  The rotating of the sensor in a person's hand will cause the cursor to move in the sketch and draw a picture, and different colors should be implemented.  These different colors will be decided by push buttons on the breadboard, and will then be indicated by red, yellow, and green LEDs outputted through the Arduino.


![An example Processing drawing](http://creativecan.com/wp-content/uploads/2012/03/Noise-Field.jpg)


The Arduino program will convert the raw values from the MPU6050 of the orientation in the X, Y, and Z planes into readable and usable Euler values.  I can then use those values and integrate them into Processing to simply draw brushstrokes based off of the difference between the X and Y coordinates and the origin of the sketch.  The 3rd Z dimension orientation will not be necessary for the 2D Processing sketch.  


![](http://i.imgur.com/PcLK7bS.png)


[Click here to watch a demo of Arduino MPU6050 in Processing](https://www.youtube.com/watch?v=tQY_auOqeK0)


Also in the Arduino program, the inputs of three different push buttons will change the color of the paint/drawing tool in Processing.  The current color will be indicated by three different colored LEDs, specifically red, yellow, and green since those are the color LEDs I have.  I can also try to include a button that will enable/disable the drawing tool in Processing, which should allow the user to make complicated, multi-colored drawings in Processing based off the changing orientation of the MPU6050.  