| [Source code](https://github.com/M4dNation/meteor-event/blob/master/src/EventListener.js) | [Classes List](https://github.com/M4dNation/meteor-event/wiki/Classes) |
| --------- | ----- |
## Description

`EventListener` is a Class which is meant to represent a listener able to handle multiple kind of `Event`.   
This class is _**abstract**_ and should be inherited to create specialized `EventListener` instance.

## Attributes
| Type | Name | Description |
| ---- | ---- | ----------- |
| `Dispatcher` | _dispatcher | The dedicated instance of the `Dispatcher` Singleton class |
| `String` | name | The name of the EventListener instance |
| `String[*]` | listenTo | The name of all the events the listener must trigger on |
| `Boolean` | shouldQueue | Whether or not the process should be queued |
| `Boolean` | hasBeforeHook | Whether or not the listener has a before hook method |
| `Boolean` | hasAfterHook | Whether or not the listener has an after hook method |

## register 
This function is used in order to alert the dispatcher he has to notify this `EventListener` whenever an event occurs.

### Parameters
This function does not take any parameter.

### Return 
This function does not return anything.

## isValid
This function is used in order to validate the `EventListener` description.

### Parameters
| Type | Name | Description |
| ---- | ---- | ----------- |
| `Object` | options | An object containing the description of the `EventListener` |

### Return 
| Type | Name | Description |
| ---- | ---- | ----------- |
| `Boolean` | valid | True if the `EventListener` description is valid, a Javascript `TypeError` otherwise. |

## isValidTarget
This function is used in order to validate the target(s) of the listener.

### Parameters
| Type | Name | Description |
| ---- | ---- | ----------- |
| `String[*]` | listenTo | An array containing the name of the events to monitor |

### Return 
| Type | Name | Description |
| ---- | ---- | ----------- |
| `Boolean` | valid | True if the event target is valid, false otherwise. |

## beforeHandle
This function is used in order to process things before handling the `Event`.   
This function is _**abstract**_ and should be overridden to create the expected behavior.

### Parameters
| Type | Name | Description |
| ---- | ---- | ----------- |
| `Event` | event | The fired event |

### Return 
This function does not return anything.

## handle
This function is used in order to handle the `Event`.   
This function is _**abstract**_ and should be overridden to create the expected behavior.

### Parameters
| Type | Name | Description |
| ---- | ---- | ----------- |
| `Event` | event | The fired event |

### Return 
| Type | Name | Description |
| ---- | ---- | ----------- |
| `Boolean` | stopPropagation | If true, the `Dispatcher` will not propagate the event to the next `EventListener` if any |

## afterHandle
This function is used in order to process things after the `Event` has been handled.   
This function is _**abstract**_ and should be overridden to create the expected behavior.

### Parameters
| Type | Name | Description |
| ---- | ---- | ----------- |
| `Event` | event | The fired event |

### Return 
This function does not return anything.

## Usage for regular EventListener

```
export const TestEventListener = class TestEventListener extends EventListener
{
	constructor()
	{
		super(
		{
			name: "TestEventListener", 
			listenTo: ["test"]
		});
	}

	beforeHandle(event)
	{
		console.log("I am the before handle hook!");
	}

	handle(event)
	{
		console.log("I am the handle method. I handle the event named " + event.name + ".");

		return true;
	}

	afterHandle(event)
	{
		console.log("I am the after handle hook !");
	}
};
```

## Usage for queued EventListener

```
export const QueuedEventListener = class QueuedEventListener extends EventListener
{
	constructor()
	{
		super(
		{
			name: "QueuedEventListener",
			listenTo: ["test"],
			shouldQueue: true,
		});
	}

	beforeHandle(event)
	{
		console.log("I am the before handle hook!");
	}

	handle(event)
	{
		console.log("I am the queued listener. I handle the event named " + event.name + ".");
		console.log(event.value);

		return true;
	}

	afterHandle(event)
	{
		console.log("I am the after handle hook !");
	}
}
```
