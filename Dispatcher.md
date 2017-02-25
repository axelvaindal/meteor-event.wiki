| [Source code](https://github.com/M4dNation/meteor-event/blob/master/src/meteor-event.js) | [Classes List](https://github.com/M4dNation/meteor-event/wiki/Classes) |
| --------- | ----- |
## Description

The Dispatcher is a Singleton Class which allow the meteor-event package to implement the [**Mediator**](https://en.wikipedia.org/wiki/Mediator_pattern) in an efficient way.   
You should never use this class in your project because it is only used internally in order to create a link between `Event` and `EventListener`.

NOTE: This class could be implemented by the `DDPServer` object of the **Meteor** framework.   
Discussion ongoing [**here**](https://github.com/meteor/meteor/issues/8269).

## Attributes
| Type | Name | Description |
| ---- | ---- | ----------- |
| **[_static_]** Dispatcher | _dispatcher | The dedicated instance of the Dispatcher Singleton class |
| EventListener[*]| listeners | An array of all registered listeners |
 
## constructor          
**This `constructor` should never be used.** Please consider using `getInstance` instead.

### Parameters
This function does not take any parameter.

## [_static_] getInstance 
This function is used in order to implement the Singleton pattern in the following classes.   
**NOTE:** This behavior suggests this class should actually be handled by the Meteor object considering it only registers the different listeners.

### Parameters
This function does not take any parameter.

### Return 
| Type | Name | Description |
| ---- | ---- | ----------- |
| Dispatcher | _dispatcher | The dedicated instance of the Dispatcher Singleton class |

## addListener
This function is used in order to register a new `EventListener`.

### Parameters
| Type | Name | Description |
| ---- | ---- | ----------- |
| EventListener| listener | An instance of an EventListener |

### Return 
This function does not return anything.

## notify
This function is used in order to notify every `EventListener` registered an `Event` has been fired.

### Parameters
| Type | Name | Description |
| ---- | ---- | ----------- |
| Event| listener | An instance of an Event |

### Return 
This function does not return anything.
