Implemented for the prototype Pebble application is written in C and uses some Pebble SDK features.

It directly starts reading raw data batches from onboard accelerometer sensor once the central button is pressed and the state changes to "Sending data...". 

After pressing the button the app subscribes the handler for batch data event of the accelerometer service by calling accel_data_service_subscribe(). 

Then, each data batch received in the handler is stored in a Tuplet data structure and is sent to the smartphone by AppSync synchronization layer. The app implements some simple synchronization mechanism for preventing data loss.