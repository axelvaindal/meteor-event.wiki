## ABOUT
An event based declaration package for [**Meteor**](https://www.meteor.com).

## DESCRIPTION

If you have ever worked with some PHP frameworks such as Symphony or Laravel before using Meteor, you must have notice
a lot of things are handled thanks to Event Based Declaration.

The idea is simple: you fire an event and you have a class which is able to handle it and process things.   
This is very useful when you have to process similar treatments in different part of your application whenever something occurs.   
For example, you may have to send a notification email each time a user is doing some specific treatment.

This is exactly what you can do thanks to this package.

![Use Case Diagram](https://github.com/M4dNation/meteor-event/blob/master/docs/diagrams/UseCases.png)

## API Summary
- [Designing](https://github.com/M4dNation/meteor-event/blob/master/docs/diagrams/)
- [Classes](https://github.com/M4dNation/meteor-event/wiki/Classes)
    - [Dispatcher](https://github.com/M4dNation/meteor-event/wiki/Dispatcher)
    - [Event](https://github.com/M4dNation/meteor-event/wiki/Event)
    - [EventListener](https://github.com/M4dNation/meteor-event/wiki/EventListener)