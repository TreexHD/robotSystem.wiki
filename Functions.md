# All Funcitons

In this section all currently available functions are explained:
the function can be used with `Robot.FunctionName`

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



