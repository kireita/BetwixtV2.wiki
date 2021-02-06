# Betwixt Namespace 

## Classes
    
|**Type**|**Class**| **Description**| 
|:-------------------------:|:-------------------------:|:-------------------------:|
|Public class|[Ease](xxx)| Holder class namespace to store each ease type.  ||
|Public class|[Ease.Generic](xxx)| Generic class can be used for creating a full IEase set from one or two scale functions, and also provides helper functions for creating these other ease types  |
|Public class Code example|[Tweener<**T**>](xxx)| Tweener to help tween between two values  |

## Interfaces
|**Type**|   **Interface** | **Description** | 
|:-------------------------:|:-------------------------:|:-------------------------:|
|Public interfaceCode example|[IEase](xxx)| Interface that provides easy use of In, Out, and InOut easing that a standard ease "set" provides  |

## Delegates
|**Type**|   **Delegate** | **Description** | 
|:-------------------------:|:-------------------------:|:-------------------------:|
|Public delegate| [EaseFunc](xxx)| Ease function that takes a percent and returns a scaled (eased) percent  |
|Public delegate|[LerpFunc<**T**>](xxx)| Lerp function to designate how to interpolate between start and end |
|Public delegate|[Tweener<**T**>.OnEndHandler](xxx)| Delegate called when the Tweener is finished  |

Copyright Jewel 2014
