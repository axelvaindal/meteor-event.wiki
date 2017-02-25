| [Source code](https://github.com/M4dNation/meteor-event/blob/master/src/meteor-event.js) | [Classes List](https://github.com/M4dNation/meteor-event/wiki/Classes) |
| --------- | ----- |
## Description

`Event` is a Class which is meant to represent an `Event` instance thanks to its attribute.   
This class is _**abstract**_ and should be inherited to create specialized `Event` instance.

## Attributes
| Type | Name | Description |
| ---- | ---- | ----------- |
| `Dispatcher` | _dispatcher | The dedicated instance of the `Dispatcher` Singleton class |
| `String` | name | The name of the `Event` instance |

## fire 
This function is used in order to alert the dispatcher about an occurring event.

### Parameters
This function does not take any parameter.

### Return 
This function does not return anything.

## Usage

```
export const TestEvent = class TestEvent extends Event
{
	constructor(options)
	{
		super(options.name);
        // Provide as many parameters as you wish here
        // Any parameter of the specialized Event will be available in the EventListener process
		this.value = options.value;
	}
};
```
