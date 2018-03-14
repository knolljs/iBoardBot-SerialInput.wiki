For initial setup, JJRobots has provided a thorough instruction set that can be found by using the link in the references page or by searching "iBoardBot Instructions" and using the first link. In that link, there are also directions for how to download their code. There are plenty of trouble shooting suggestions if you run into any problems. 

The JJRobots brain shield has many different chips, inputs, and outputs. The code I wrote uses the A4988 stepper motor drivers. JJRobots code heavily relies on the ESP12-E wifi module but I didn't use that chip so I will not go into much detail about that here.

The A4988 stepper motor driver:

![A4988 Stepper Motor Driver](https://i.imgur.com/lVZKgEw.png)

The enable pin is active low. This means that in order to enable the stepper motors, you must set this pin to LOW. The direction pin will set the direction that the motor rotates. The step pin should be alternated between HIGH and LOW with delays in between. The length of the delays will control the speed of the motor. The micro step pins(ms1-ms3) are very important for allowing the motor to run smoothly. Setting them all high will allow the motor to go into 16th step mode. This means that for every one step, the motor will actually step 16 times. Full step mode makes the motors very noisy. The different micro step modes can be created by setting the pins according to the truth table below.

Truth Table for Micro Step pins:

![Micro Step Truth Table](https://i.imgur.com/C3Wnfr8.png)

As far as the code design goes, I wrote different functions for drawing horizontal, vertical, and diagonal lines. I then used them in combination to create the different characters. I also created functions to set the servos to draw, move and erase mode. All of these functions would be useful if more characters needed to be added.