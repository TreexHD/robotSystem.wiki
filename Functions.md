# All Funcitons

In this section all currently available functions are explained:
the function can be used with `Robot.FunctionName`


***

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

## Setup functions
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
> This function is only to be used during setup. Use this function to set the threshold value for the line sensor. All values that are greater than the threshold are classified as black. Otherwise, the sensor detects white. 
> The threshold value has to be different for all 5 sensors because they are all slightly different.
> Set the threshold for 1 sensor with the **pin** being the corresponding nickname e.g. `Robot.LL` or `Robot.R` and the threshold **value** somewhere between 0 and 4096



