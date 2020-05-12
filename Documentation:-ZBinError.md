Monitors each sensor’s status by counting every sensor’s failure, and updating whenever a sensor faults. This class is called at the start of the run() function of each bin and created as a Zstate.

### How It Works 
A ZState is broken down into three categories, sensor operation, # of sensor failures, and sensor tolerance. If a sensor fails past its tolerance levels, it’s operation is deemed faulty and will report it to the log and/or send a notification.

Here are the sensorID’s for the following sensors:
- Ultrasonic Sensor:	“ultra”
- Load Sensor:		“weight”
- Connection:		“tippers”

Note: ZBinError only stores the states of each sensor. The actual failure and sensor checking is triggered in the main class (in `run()`). Tracking instances of sensor failures can be found in the logs.

## Function Calls

### check()
Checks if a sensor has faulted by comparing a sensor’s number of failures with its tolerance level (sensorCount > sensorMax). If it has, it will update its status (sensorOn) and double its tolerance level before reporting it to the log.
Returns True if a fault has occurred.

If a fault has occurred, it will only report changes in the iState. If the sensor was not functional in the first place, it will ignore it.

### increment(sensorID,amount)
Increment the sensor’s number of failures by the amount.

### reset()
Restores the sensor’s status (sensorOn to True), resets the number of failures and tolerance levels. Reset is called after the main class has successfully sent valid data associated with the sensor

### notify()
Emails the user the error logs (Deprecated since server is updated to accept errors as a sensor data)

### report(id, msg)
Will receive an error and log it.

If there is a sensorID/errorID supplied, it will look for it’s message in a separate errorData.json. Otherwise a default message is logged.

### sensor_setup()
Initializes the dictionary of values for the ZBinError class to track. There are three distinct dictionaries that monitor sensor operationality, number of errors, and max tolerance for faults

## Logging Files
All the bin’s warnings and errors can be found in a directory “/logs”. Each error is marked with a timestamp, and a new error file is created every time a bin (re)starts. To maintain this transparency, make sure all warnings that are either captured using logging.exception(E) or catch(E);

The following files are used to configure each ZState's sensors and their sensitivities.

### binData.json
Contains the necessary set up information. File can be parsed as a dictionary (a set of pair values), with two categories, “binData” referring to bin parameters, and “user”, referring to email personalization.

- “binData” contains two fields, the first concerning data uploading parameters, and the latter concerning sensor setup parameters. You can access each one by calling binData[0] and binData[1] respectively.
- “user” refers to values used for sending notifications via email. The ZotBins email parameters can be found here, along with predetermined recipients for notifying.

Some of binData.json content (like emails and passwords) will be moved to a secure and more individualized config file. In the future, we can expect binData to be a flat dictionary only containing the calibration and sensor data needed to start each bin. Everything else can be set in a config file.


### errorData.json
Contains more details regarding errors that can happen while the code is running. File is parsed as a dictionary where each error code (key) is paired with an appropriate message (value). Files can be edited to add/modify error messages.

The file can be distinguished into two parts:
data: Contains the parameters for uploading the errors as observations. Also holds other parameters for data wrapping
messages: Contains a list of errors and their detailed messages. The level of generality of each error corresponds to their position in the list (i.e the first error message is the default message for the sensor if a specific scenario for failure is not traversed). Each error is paired with a list of messages. If an error does not have a message, a default error message is filled instead

Here are the following error codes:
- "default": "Sensor failure, {} faulty"
- "ultra": "Ultrasonic sensor faulty", " failed to restart", " could not receive feedback" 
- "weight": "Load sensor faulty", " failed to restart", " gave illegal readings"
- "tippers": "Online connection failed", " Pi could not connect online", " server refused to connect"

The following messages are handcrafted to reflect past sensor failures. It is highly recommended to modify error codes in this file when adding a new sensor.

If the sensor is not specified on the file, a default message is chosen
