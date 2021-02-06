Generic class can be used for creating a full IEase set from one or two scale functions, and also provides helper functions for creating these other ease types 

## Syntax
```C#
public static class Generic
```
The Ease.Generic type exposes the following members.

## Methods
|Type|Name| Description |
| ------------- |:-------------:|:-------------:|
|Public methodStatic member| [Create](xxx)| Create a full IEase set from a full set of ease functions, and an optional InOut ease.|
|Public methodStatic member| [CreateFromIn](xxx)|Create a full IEase set from an In ease, and an optional InOut ease. |
|Public methodStatic member| [CreateFromOut](xxx)|Create a full IEase set from an Out ease, and an optional InOut ease.|
|Public methodStatic member| [InOut](xxx)|Transform an ease function by reversing it and appending it to itself to create an InOut from an Out.|
|Public methodStatic member| [Reverse](xxx)|Reverse an ease function to go from Out -> In, or In -> Out.|