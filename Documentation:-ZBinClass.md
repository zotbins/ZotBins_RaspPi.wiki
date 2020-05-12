# ZBinClassDev.py
Manages and controls the bin’s action and data collection. Each ZotBins can take measurements, store and report data. To start, just create a new ZotBins, then call its run() function. Additional arguments can customize which sensors are active, whether data is collected or simulated for testing purposes, or how frequently it can send data (or never).

## How It Works
When a ZotBins runs, it iteratively takes measurements, saves and uploads data. Here are the steps to run a ZotBins:
1) First it creates a ZState to monitor how well its sensors are doing, then it jumps into a system loop.
2) Here it will (default) measure weight, fullness, and store its data locally. It will only upload the data online once the timer overflows (frequencySec).
3) In the meantime, the bin will sleep momentarily.
4) After it wakes, it will check it’s sensors (ZState) to see if anything went wrong.
5) If the timer reaches its capacity, it will take the bunch data and upload it to the Tippers website.
6) It restarts the loop to take measurements again.

Each ZotBins can configure which sensors are on it through the `_Collect`, and `_Sim` parameters. Both are dictionary of sensorID and boolean values pairs to represent which sensors are present on the bin (True for yes, False otherwise). `_Sim` is used to pump in fake measurement values, mostly for debugging purposes. The default, `_Collect` is set to True and `_Sim` to False.

Additionally each sensor has a timed limit to take measurements to prevent the ZotBin from being stuck if the sensor is faulty (especially the ultrasonic sensor)

## Specific Function Calls

### init(self,sendData,frequencySec)
Sets up the pins to connect with the sensor, reads in binData to configure it’s upload packaging (headers), and initializes other variables for sensor detection.

sendData determines if the bin uploads it’s data to the server, and `frequencySec` is how often.

### measure_(self,collect,simulate)
Methods for evoking a sensor’s measurement. The sensor can either simulate fake values (simulate is True) or, in the case a sensor does not exist, can be passive (collect is False).

measure_weight: takes the average of 11 weight measurements for better precision. If there is a negative weight reading, either the sensor has failed, or is not calibrated. It reports this fault to the ZState. Default will return “NULL”.

measure_dist: waits to reset the ultrasonic sensor, pings, waits to receive a reading, then reports the distance based on the difference of time between the ping. If the sensor fails to reset or receive a ping, it has faulted. Default will return “NULL”.

### parseJSON
Reads the binData.json file for parameters necessary to configure the server’s connection.

### add_data_to_local(timestamp, [measurements])
Saves data recorded from measurements into a local database. Uses SQL to INSERT values into a BINS table (if not existing will CREATE a table).

### update_tippers([measurements])
Retrieves and uploads data from the local database to the TIPPERS server. If the server is offline, the bin will skip uploading. Once uploaded, the bin will DROP all the data its committed. If the Pi is unable to upload after multiple times, it’s connection is faulted.

Note that our servers only accept a fixed amount of sensor data, so the code must be changed to accommodate those changes (future update will make it work for all sensors)

### log_setup
Initializes the logging directory and a log file marked with the start date and time to monitor the bin's status.
Note that the logging sensitivity is set to capture every warning; this option changed for errors only.

### null_check_convert(value)
*Deprecated* Converts a faulty sensor measurement, "NULL", and converts it to a corresponding null integer that the server can accept.
Updated servers can now accept "NULL" as a response.

### time_limit(seconds)
This is for the timed signal to limit the amount of time it takes for a function to run.

