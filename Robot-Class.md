# All Funcitons

In this section all currently available functions are explained:
the function can be used with `Robot.FunctionName` like in the [BasicExample](https://github.com/TreexHD/robotSystem/blob/main/examples/basic_example.py) file:
```python
from robotsystem.robot import *



def setup():
    """
    your setup code here
    """
    Robot.set_motor_driver(False) # Using the tc1508a driver chip
    Robot.Debug.msg("Hello World")


def loop():
    """
    your logic code here
    """


if __name__ == "__main__":
    Robot = Robot_()
    setup()
    Robot.Debug.okblue("Setup Complete...")
    try:
        while True:
            Robot.update()
            loop()
    except BaseException as e:
        Robot.Debug.error_imp("Stopped: " + str(e))
        Robot.terminate()
        exit(42)
```

***
<br/><br/>

## Utility functions
### delay
```python
    def delay(self, delay_in_ms: int) -> None:
        """
        wait milliseconds
        :param delay_in_ms:
        :return:
        """
```
> Wait **delay_in_ms** seconds

### Debug
```python
    Robot.Debug.msg(content: str) -> None
```
> Print a simple message to the console.
```python
    Robot.Debug.info(content: str) -> None
```
> Print a **green** info message to the console.
```python
    Robot.Debug.okblue(content: str) -> None
```
> Print a **blue** ok message to the console
```python
    Robot.Debug.warning(content: str) -> None
```
> Print a **yellow** warning message to the console
```python
    Robot.Debug.error(content: str) -> None
```
> Print a **red** error message to the console

***
<br/><br/>
## Setup functions
Those functions should only be used during setup !!!
### set_threshold
```python
    def set_threshold(self, pin: int, value: int) -> None:
        """
        set the thresholds of the sensors
        :param pin: the pin of the sensor (LL, L, M, ...)
        :param value: the threshold value, use function test example?
        :return:
        """
```
>Use this function to set the threshold value for the line sensor. All values that are greater than the threshold are classified as black. Otherwise, the sensor detects white. 
> The threshold value has to be different for all 5 sensors because they are all slightly different.
> Set the threshold for 1 sensor with the **pin** being the corresponding nickname e.g. `Robot.LL` or `Robot.R` and the threshold **value** somewhere between 0 and 4096

### load_calibration
```python
     def load_calibration(self) -> None:
     """
     load the threshold values from the data.json file
     :return:
     """
```
>Use this function to load the sensor threshold values stored in the data.json file.
> That file can be created with the start_calibration function!

### set_motor_driver
```python
    def set_motor_driver(self, chip: bool) -> None:
        """
        select the motor driver type l293 or tc1508a
        :param chip: is l293?
        """
```
> Select the motor driver chip you are using. Use True if you are using the l293 **chip** and False if you are using the tc1508a chip.

### set_motor_invert
```python
    def set_motor_invert(self, motor1: bool, motor2: bool, motor3: bool, motor4: bool) -> None:
        """
        select the motors where the value should be inverted with true
        :return:
        """
```
> You can invert the values you use in the _move_ function automatically.

### set_restart_callback
```python
    def set_restart_callback(self, func) -> None:
        """
        set the callback function on reset button press
        :param func: the function name
        :return:
        """
```
> Parse only the NAME of your function as **func** Attribute. This function is called if the reset switch is pressed.

### set_mode_callback
```python
    def set_mode_callback(self, func) -> None:
        """
        set the callback function on mode button press
        :param func: the function name
        :return:
        """
```
> Parse only the NAME of your function as **func** Attribute. This function is called if the mode switch is pressed.

### set_pca_address
```python
    def set_pca_address(self, address: hex) -> None:
         """
         change the address of the pca9685 ic. use(hex value)
         :return:
         """
```
> if the pca9685 has a different i2c address than 0x60 change it with this function

***
<br/><br/>
## Standard functions
Those functions can be used every time.

### move
```python
    def move(self, motor_1: int, motor_2: int, motor_3: int, motor_4: int) -> None:
        """
        move the motors, values from
        :param motor_1:
        :param motor_2:
        :param motor_3:
        :param motor_4:
        :return:
        """
```
> Set the speed of all 4 motors individually.
> Use values from -4096 to 4096

### stop
```python
    def stop(self) -> None:
        """
        stop all movement of the robot
        :return:
        """
```

### get_distance
```python
    def get_distance(self, pin: int) -> int:
        """
        get and await the distance of the TOF sensor
        :param pin: with the pin of 1-4
        :return: returns the distance
        """
```
> get the distance for one of the 4 TOF Sensors. select the correct **pin** of the sensor.
> WARNING: this function needs at least 10ms to complete!

### set_servo_degree
```python
    def set_servo_degree(self, pin: int, degree: int) -> None:
        """
        set the angle of a specific servo with the pin 0-4
        :param pin: the pin of the servo
        :param degree: angle in degree
        :return:
        """
```

### start_calibration
```python
    def start_calibration(self) -> None:
        """
        start the sensor calibration sequenz
        :return:
        """
```
> This function is used to create the sensor threshold values automatically. After that, they are stored in the file data.json

### set_mode_led_on
```python
    def set_mode_led_on(self, on: bool=True) -> None:
        """
        set the mode led, to on or off
        :param on: led on?
        :return:
        """
```
> Turn the Status LED on the PCB on or Off

### set_digital
```python
    def set_digital(self, pin: int, value: int) -> None:
        """
        set the pwm value of D1-D3
        :param pin: pin 1-3
        :param value: 0-4096
        :return:
        """
```

### get_grayscale
```python
    def get_grayscale(self, pin: int) -> int:
        """
        get the grayscale data of one sensor
        :param pin: the pin of the sensor (LL, L, M, ...)
        :return: returns the value
        """
```
> Get the exact value of a specific sensor. Use the nickname for the sensor e.g. `Robot.LL` for the **pin** attribute.

### set_sensor_leds
```python
    def set_sensor_leds(self, colour: int) -> None:
        """
        set the colour of the sensor leds
        :param colour: 0=off 1=red 2=green
        :return:
        """
```

### get_switch_value
```python
    def get_switch_value(self, sw_pin: int) -> int:
        """
        get the state of the switch
        :param sw_pin: pin number (3 or 4)
        :return: 1 or 0
        """
```

# All Variables

***

### grayscale
```python
Robot.grayscale: int
```
> This Variable contains the current grayscale info for all Sensors from LL to RR in a compact int. It uses the following format
> 1 = to black
> 0 = to white
> example: LL detects black all others white = 10000 <br/>
> or: LL detects white all others black = 01111 = 1111 <br/>
> LL L M R RR <br/>
>  0  1  1  1  1

### distances
```python
Robot.distances: int[None, -1, -1, -1, -1]
```
> This variable contains the constantly updating distances measured by the TOF sensors.
> example: `Robot.distances[1]` returns the distance measured by the sensor on pin 1.  

### LL
> This is the nickname for most left Sensor
### L 
> This is the nickname for the left Sensor
### M 
> This is the nickname for the middle Sensor
### R
> This is the nickname for the right Sensor
### RR
> This is the nickname for the most right Sensor




