# EaseFunc Delegate 


Generic class can be used for creating a full IEase set from one or two scale functions, and also provides helper functions for creating these other ease types 

## Syntax
```C#
public delegate float EaseFunc(
	float percent
)
```

### Parameters
_percent_  
Type: [System.Single](https://docs.microsoft.com/en-us/dotnet/api/system.single?redirectedfrom=MSDN&view=net-5.0)  
Progress along ease function where 0-1 is 0%-100%  

### Return Value
Type: [Single](https://docs.microsoft.com/en-us/dotnet/api/system.single?redirectedfrom=MSDN&view=net-5.0)   
Scaled percent according to the ease function  