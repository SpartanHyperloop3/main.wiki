## Outputs
The outputs JSON file contains control information that is used to activate outputs and functions corresponding to the current state.
***
_Ex 1. Outputs are set corresponding to state 1_
***
```json
{
	"1" : {
		"function" : [{ 
			"name" : "printState",
			"arguments" : [1,2,3],
			"threaded" : 0
			},
			{
			"name" : "PWMtest",
			"arguments" : [],
			"threaded" : 1
			}],
		"GPIO" : 
		[
			[18, 1],
			[8, 0],
			[24, 0]
		],
		"PWM" : 
		[
			[14, 55, 10],
			[12, 130, 50]
		]
	}
}
```
The initial key is the current state and is used by the state machine to find the corresponding outputs that should be activated. The value is a dictionary that contains keys that denote the type of output. Valid output types are __function__, __GPIO__, and __PWM__.

The __function__ output contains a list of dictionaries corresponding to a function that should be activated upon entering the state. Each dictionary should contain 3 keys:

|Key|Use|
|---|---|
|name| The name of the function in code|
|arguments| The arguments to be passed to the function|
|threaded| If the function should be ran in its own thread|

The __GPIO__ output contains a list of two element lists which denote a GPIO and the corresponding state to set the GPIO to. The first element is the number corresponding to the GPIO output in BCM notation. eg. `[18, 1]` will set GPIO 18 to high. Its is important that the desired output for each GPIO is set for each state.

The __PWM__ output contains a list of three element lists which denote a GPIO that is to be used for as PWM signal. The first element in the list is the GPIO output number in BCM notation. The second element is the frequency of the PWM signal, and the third elements is the duty cycle. eg. [14, 55, 10] sets pin 14 to a frequency of 55 Hz with a 10% duty cycle. The PWM signals are initiated at startup with an initial duty cycle of 0 Hz.

## Sensors
The sensors JSON file is used to initiate threads for sensor readings. Different threads should be used for different sampling rates and data which comes from the same sensor and should be concurrent should occur in the same thread. All readings are sent to the master with the corresponding sensor name. The sensor data is also stored in a local global storage for possible use in post-processing. The master must be aware of the sensor names being sent to it, meaning they should exist is the master's input state logic JSON file.
***
_Ex 1. A thread is created for a sensor reading on the I2C bus._
***
```json
{ 
	"thread1" : [	
		{
			"bus" : "i2c",
			"sample_rate" : 0.01
		},
		{
			"PI_1_U1_CH1" : {
				"location" : 105, 
				"write" : [],
				"read" : [16],
				"data_length" : "block",
				"data_type" : "pos",
				"operations" : "R",
				"data_processing_callback" : {
					"function" : "ADCtoVolts12Bit",
					"args" : []
				}
			}
		}
	]
}
```
## Buttons