# Betwixt Namespace 

## Classes
    
|Class | Description | 
|:-------------------------:|:-------------------------:|
Ease| Holder class namespace to store each ease type.  ||
Ease.Generic| Generic class can be used for creating a full IEase set from one or two scale functions, and also provides helper functions for creating these other ease types  |
Tweener<**T**>| Tweener to help tween between two values  |

## Interfaces
|   Interface | Description | 
|:-------------------------:|:-------------------------:|
IEase| Interface that provides easy use of In, Out, and InOut easing that a standard ease "set" provides  |

## Delegates
|   Delegate | Description | 
|:-------------------------:|:-------------------------:|
| EaseFunc| Ease function that takes a percent and returns a scaled (eased) percent  |
|LerpFunc<**T**>| Lerp function to designate how to interpolate between start and end |
|Tweener<**T**>.OnEndHandler| Delegate called when the Tweener is finished  |

Copyright Jewel 2014
