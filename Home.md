# Getting Started!
The ROS Bridge here is designed to be run on an Android device (Watch, Mobile) and connect back to a ROS Bridge running on a ROS Master node on the network.

## ROS Master
On your ROS Master (Developed with Ubuntu 18.04 and Melodic), [Install ROS Bridge Suite](./Install-ROS-Bridge-Suite).
1. Run ROS Core  
  `roscore`
2. Run ROS Bridge (websocket)  
  `roslaunch rosbridge_server rosbridge_websocket.launch`
3. Run ROS Node API  
  `rosrun rosapi rosapi_node`

## Android Client
Add the library to your manifest

Here's an example code to get you started...

`/** Initialise the connection **/
private void setupROSBridge()
{
    mROSBridge = ROSBridge.getROSBridge();
    String url = "ws://" + getString(R.string.ROS_BRIDGE_IP) + ":" + getResources().getInteger(R.integer.ROS_BRIDGE_PORT);
    mROSBridge.connectROSBridge(url);
    mTopic = new Topic("HR", Message.MessageType.STRING);
    mROSBridge.addTopic(mTopic);
    mTopic.advertise();
}

/** Publish new information **/
@Override
public void onSensorChanged(SensorEvent event) {
    Log.d(TAG, "SensorEvent: " + event.values[0]);
    StringMessage msg = new StringMessage(""+event.values[0]);
    mTopic.publish(msg);
}`