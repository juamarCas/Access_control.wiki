# MQTT Class and methods
MQTT is a custom class derivated from the mqtt.js library for nodeJS. </br>

## Usage
This section describes how the MQTT class is used.

### Receiving data
1. (Optional) Create a folder called MQTT.
2. Inside the same folder (in case you created the MQTT folder, inside that folder) create a folder called _commands_.
3. Create a command in a .js file. Example: Access.js.
4. Export a JSON with the following format: 
```javascript
//Require the mqtt class here if needed
module.exports = {
    type: "access", 
    description: "grant access", 
    execute(topic, obj) {
       //This will be executed as an event when the MQTT receive data
       //This class receive data in JSON format, obj is a JSON format passed from the MQTT class 
       //obj contains all the information you sent
    }
}
```
_type_ is the command, it has to be unique.</br>
_description_ a little text detailing of what does this command.</br>
_execute_ is the method that is going to be triggered.</br>

Create as many commands as you need.

### Sending data
The data supported in the class has to be in JSON format, the following is an example of a JSON format that can be sent: 
```javascript
{
    "type": "access", //required!!! the other fields are optional
    "card": "123456789", 
    "room": "room_001"
}
```
_type_ describes the command the server will do with the information you parse to it, so it is mandatory that field.

### Initialize
in the main file require the class and create a new object from the class. Example: 

```javascript
//in the index.js file for example
const MQTT = require('../services/MQTT'); 

const mqtt = new MQTT();
```