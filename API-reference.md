# API reference 

This Wiki page describe the API (Application Protocol Interface), which means how the Raspberry pi and PC-based applications can communicate. The communication is mostly done via JSON (JavaScript Object Notation) strings send as UDP (User Datagram Protocol) packages. The only exception is the camera feed which is sent over TCP (Transmission Control Protocol).

## UDP based JSON messages from Raspberry to PC 

The python code which runs on the Raspberry sends a python dictionary (`sendDict`) converted to JSON string. It is roughly done like this:

```python
sendDict = {"Time": 0}
sendDict["Time"] = elapsedTime
sockS.sendto((json.dumps(sendDict)).encode('utf-8'), (udpIpSend, udpPortSend))
# {"Time": 6.527378082275391}
```

Example JSON strings to be send: 
```python
{"Time": 7.0030522346497}
{"Time": 614.1327295303345, "LapNumber": 2}
{"Time": 789.8465895652771, "LapNumber": 2, "MotorPositionDrive": 292}
```


|Name|Type|Description|
|---|---|---|
|`Time`|`float`| This is the only `object : value` pair which is sent by default. The time starts when the Raspberry python script is started.|
|`TimeRaceS`|`float`| The race time starts when an actual race starts. |
|`LapNumber`|`int`| Actual number of lap.  |
|`Distance`|`float`| The actual distance the vehicle has taken.  |
|`DistanceRaceM`|`float`| Only the race distance. |
|`VehicleSpeedDyna`|`float`| The speed according to dynamixel standards.  |
|`VehicleSpeedKmph`|`float`| The speed in km/h.  |
|`VehicleSpeedMps`|`float`| The speed in m/s.  |
|`PowerMotorW`|`float`| Electric power of the motor.|
|`EnergyMotorJ`|`float`| Electric energy of the motor in Joule.|
|`MotorPositionDrive`|`int`| Actual position of the wheel (drive) motor.|
|`MotorLoadDrive`|`int`| Actual load of the wheel (drive) motor.|
|`AccXG`|`float`| The X axes acceleration. |
|`AccYG`|`float`| The Y axes acceleration. |
|`AccZG`|`float`| The Z axes acceleration. |
|`BmsBatteryVoltageV`|`float`| The sum of all the cell voltages. |
|`BmsMaxCellVoltageV`|`float`| The maximum cell voltage. |
|`BmsMinCellVoltageV`|`float`| The minimum cell voltage. |
|`BmsMaxCellId`|`float`| The Id of the maximum cell. |
|`BmsMinCellId`|`float`| The Id of the minimum cell. |

## UDP based JSON from PC to Raspberry 
The python code converts the received string from JSON to python dictionary (`readDict`) as follows:

```python
readDict = json.loads(str(readData,'utf-8'))
```

Here are some examples what the JSON string looks like (most of them starts with _Set_ or _Send_): 
```python
{"Exit": true}
{"SendMotorPosition": true}
{"SetDelay": 0.5}
{"SendCamera1": false}
{"SendImportant": true}
{"SetSpeedSignalReferenceDrive": 174}
{"SetAngleReferenceSteering": 512}
{"SetSpeedSignalReferenceDrive": 176, "SetAngleReferenceSteering": 512}
```

|Name|Type|Description|
|---|---|---|
|`Exit`|`bool`| If this is true the Raspberry python script will be stopped.  |
|`SetDelay`|`float`| `{"SetDelay": 1.2}` means the new frequency is 0.83 Hz |
|`SetUdpIpSend`|`string`| Set the IP adress where to send the messages. (Default: `192.168.0.10`) |
|`SetLoadSignalReferenceDrive `|`int`| The drive motor load signal reference. |
|`SetSpeedSignalReferenceDrive`|`int`| The drive motor speed signal reference according the dynamixel standards. (`0-1023` forward and `1024-2047` backwards)|
|`SetSpeedSignalReferenceDriveKmph`|`float`| Set the drive motor speed signal reference in km/h. |
|`SetSpeedSignalReferenceDriveMps`|`float`| Set the drive motor speed signal reference in m/s. |
|`SetAngleReferenceSteering`|`int`| The steering wheel angle reference. |
|`SendMotorPositionDrive`|`bool`| Sending / stop sending the motor position. |
|`SendMotorSpeedDrive`|`bool`| Sending / stop sending the motor speed according the dynamixel standards. |
|`SendMotorSpeedDriveKmph`|`bool`| Sending / stop sending the motor speed in km/h. |
|`SendMotorSpeedDriveMps`|`bool`| Sending / stop sending the motor speed in m/s. |
|`SendMotorLoadDrive`|`bool`| Sending / stop sending the motor load according the dynamixel standards. |
|`SendLapNumber`|`bool`| Sending / stop sending the lap number. |
|`SendCamera1`|`bool`| Sending / stop sending camera 1 feed. |
|`SendCamera2`|`bool`| Sending / stop sending camera 2 feed. |
|`SendBmsBatteryVoltageV`|`float`| Sending / stop sending the sum of all the cell voltages. |
|`SendBmsMaxCellVoltageV`|`float`| Sending / stop sending the maximum cell voltage. |
|`SendBmsMinCellVoltageV`|`float`| Sending / stop sending the minimum cell voltage. |
|`SendBmsMaxCellId`|`float`| Sending / stop sending the Id of the maximum cell. |
|`SendBmsMinCellId`|`float`| Sending / stop sending the Id of the minimum cell. |
|`SendAll`|`bool`| Sending / stop sending all values.  |
|`SendImportant`|`bool`| Sending / stop sending important values.|

