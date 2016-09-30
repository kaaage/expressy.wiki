**Other features described in the original paper**

Definitely the next will be the implementation of _Acceleration_ feature to be able to track the rate at which smartwatch changes its speed.

As well as the described temporal model with three clear-cut periods of touch interaction: _before, between and after touch events_. For this purpose we are going to implement composite event listener in the ExpressyDataReceiver to be able to register it from the main activity for any kind of event.

**Integration with Android Wear**

In order to provide in the future some more or less universal solution we would encapsulate transmitting tasks into a subclass and implement the connection layer with any kind of device based on Android Wear. We have a clear idea on details of this implementation using such Google Android APIs as SensorApi and MessageApi.