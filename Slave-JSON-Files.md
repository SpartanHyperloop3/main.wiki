Info on slave JSON files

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
			[14, 55],
			[12, 130]
		]
	}
}
```
The initial key is the current state and is used by the state machine to find the corresponding outputs that should be activated. The value is a dictionary that contains keys that denote the type of output. Valid output types are __function__, __GPIO__, and __PWM__.

The __function__ output contains a list of dictionaries that contain 3 keys:

|Key|Use|
|---|---|
|name| The name of the function in code|
|arguments| The arguments to be passed to the function|
|threaded| If the function should be ran in its own thread|



## Sensors


## Buttons