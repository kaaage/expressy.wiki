Android-side application

As an example of an application that could use described in the paper approaches was implemented a simple activity with "puzzle-like" image cut into 9 pieces.

![](https://github.com/kaaage/expressy/blob/master/android/Expressy/Screenshot_20160930-194741.png)

<video src="https://github.com/kaaage/expressy/blob/master/android/Expressy/expressy.mp4" width="640" height="360" controls preload></video>

Each piece of the image can be freely moved in "drag-and-drop" style. While being moved a fragment of the image can be transformed according to roll and pitch data calculated from raw accelerometer data received from Pebble smartwatch. For these purposes the ExpressyDataReceiver class extended from PebbleKit.PebbleDataReceiver is used. It runs the Expressy application on Pebble watch, receives data from it, calculates roll and pitch values and provides abstract onReceiveData(roll, pitch) method for parent Activity that finally decide how to handle received data.