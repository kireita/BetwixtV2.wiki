Create a full IEase set from a full set of ease functions, and an optional InOut ease. 

## Syntax
```C#
public static IEase Create(
	EaseFunc easeInFunc,
	EaseFunc easeOutFunc,
	EaseFunc easeInOutFunc = null
)
```

**Parameters**  
_easeInFunc_  
Type: [Betwixt.EaseFunc](xxx)  
In ease function  

_easeOutFunc_  
Type: [Betwixt.EaseFunc](xxx)  
Out ease function  

_easeInOutFunc_ (**Optional**)  
Type: [Betwixt.EaseFunc](xxx)  
Optional InOut ease function  

Return Value  
Type: [IEase](xxx)  
A full IEase set  

### Remarks  
Filling in all 3 arguments might be better off as you creating your own class inheriting from IEase But there's no real downside to doing it this way  