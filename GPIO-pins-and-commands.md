# GPIO on the Raspberry Pi
Some commands are useful for quick testing. For instance, to display all pins
```
gpio readall
```
To set a pin to output mode
```
gpio mode <PIN_NB> out
```
And to set it to high (3.3V)
```
gpio write <PIN_NB> 1
```
To read the state of any pin
```
gpio read <PIN_NB>
```
