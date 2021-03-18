# Running the project 

## Table of contents
 1. Introduction
 2. Components Required    
   2.1 Hardware   
     2.1.1. Connections   
   2.2 Software

3. How the firmware of the ESP is done  
  3.1. Library dependencies  
  3.2. Setting up

4. How the Database is done  
  4.1 Tables  
  4.2 Example
5. How the software/Backend is done
6. Using Docker
7. Setting up the broker

## 1. Introduction
An access control systems are pretty useful when you want to have a registry about who passed to which room and having control of who can pass to which room. The circuit is connected via the internet, so when a person uses an access control point, it stays saved in the database, so the administrator or other persons can see all the logs of who passed through any door, this is important in terms of security. Another technology used in this project is MQTT, this is a data transfer protocol very fast and reliable.</br>

Download the project from here: [Access Control](https://github.com/juamarCas/Access_control)

## 2. Components required

### 2.1. Hardware
1. NodeMCU
2. Card reader RC522 (RFID)
3. Card compatible with the card reader (be sure to have the same working frequency)
4. Jumpers
5. 2 Resistors 220 Ohms
6. LEDs

#### 2.1.1. Connections

| NodeMCU | RFID     |
|---------|:--------:|
|   D0    | Green LED|
|   D1    | Red LED  |
|   D3    | RST      |
|   D4    | SDA      |
|   D5    | SCK      |
|   D6    | MISO     |
|   D7    | MOSI     |
### 2.2. Software
1. any Linux OS distribution (if you want to work with Docker)
2. NodeJS
3. Visual studio code with platformIO IDE to code the NodeMCU

## 3. How the firmware is done
As described earlier, this project uses MQTT as the data transfer protocol but, how the data is sent? Well, the firmware uses the ArduinoJson library to convert the information I need to send to a JSON format, but what is JSON? JSON is a text format for data exchange, pretty easy to read and to understand. For example, this is the data sent from the microcontroller: 

```javascript

{
  "type":"access", 
  "card":"1234567", 
  "room": "room_001"
}

```
Where the "card" parameter is the ID of the card that was read by the card reader and "room" is the ID of that device.</br>

When you pass the card to the RFID the microcontroller sends the data via MQTT to a NodeJS client, who asks in the database if this card exists, is assigned to a person, and if it is permitted to enter that room.</br>

### 3.1 Library dependencies
All the library dependencies of the firmware are: 
1. PubSubClient v2.8
2. ArduinoJson v5.13.4
3. SPI

### 3.2 Setting up
1. Go to the Access_Control folder and then go to the src folder, there will be a SecretExample.h file.
2. Copy the content of SecretExample.h and create a file called secret.h and fill in the data needed, for example: 
```c
#ifndef SECRETS_H   
#define SECRETS_H
#define _SSID "your ssid"
#define _PASS "your pass"
#define MQTT_SERVER "your PC ip"
#define MQTT_PORT 1883
#define MQTT_SUBSCRIBE_TOPIC "bld1/apt6/room1/acc"
#define MQTT_PUBLIS_TOPIC "bld1/apt6/room1"
#define MQTT_USER "device"
#define MQTT_PASS "123123"
#define ROOM_ID "room1_001"
#define DEBUG 1
#endif

```
In this experiment, just modify MQTT_SERVER, _SSID, _PASS.

3. The main file is main.cpp, upload the code after setting up the values of section '2' process

## 4. How the Database is done
The database used is MySQL, a relational database. See the Database design and SQL commands: [Database](https://github.com/juamarCas/Access_control/tree/main/DataBase)

### 4.1 Tables
-Cards, this table contain all the RFID cards registered (you have to look for the ID using the RFID module).</br>

-Admin, the admin of all the system.</br>

-Persons, the people who have a card.</br>

-Rooms, the device (microcontroller that reads the card).</br>

-Room_cards, which card is permitted to enter to which room.</br>

-Logs, a log system of all the people who pass to a room.</br>

You can see the table properties and queries here: 
[SQL queries](https://github.com/juamarCas/Access_control/blob/main/DataBase/DB/db.sql)

### 4.2 Example
Let's suppose you have a card with id 123456 and two rooms with id 'room1' and 'room2' and you want to grant access to that card in the two rooms, this is the following query: 

```SQL
INSERT INTO `Room_cards`(room_in, card_id) VALUES('room1', '123456'); 
INSERT INTO `Room_cards`(room_in, card_id) VALUES('room2', '123456'); 
```

To set an admin: 
```SQL
INSERT INTO Admin (admin_user, admin_pass) VALUES ('admin', 'admin'); 
```
To register a card: 
```SQL
INSERT INTO Cards (card_id, model) values ('123456', 'card'); 
```

To register a person: 
```SQL
INSERT INTO Persons (person_name, person_lastname, card_id, admin_id) VALUES ('Juan', 'Juliao', '123456', 1);
```
Note: The admin is the admin that is created in the last query and the card_id has to exist.

To register a room: 
```SQL
INSERT INTO Rooms (room_id, room_name, room_location) VALUES ('room1_001', 'Room', 'Lobby'); 
```
Note: the room id is the id that set in the device (look when the ESP code was set up in section 3.2). 
Note: The card id shown here is just an example.

To link a card with a room: 
```SQL
INSERT INTO Rooms_cards (room_id, card_id) VALUES ('room1_001','123456');
```

## 5. How the Software/Backend is made
The backend was made using NodeJS, it receives all the information via MQTT and answers depending on the information provided.

## 6. Using Docker
1. Copy the content of _broker.env.example_ and paste it in a new file called _broker.env_ with this information: 
```
EMQX_AUTH__MYSQL__SERVER=db:3306
EMQX_AUTH__MYSQL__PASSWORD=123
EMQX_AUTH__MYSQL__USERNAME=root 
EMQX_AUTH__MYSQL__DATABASE=acl
EMQX_AUTH__MYSQL__PASSWORD_HASH=plain
```

2. Copy the content of _db.env.example_ and paste it in a new file called _db.env_ with the following information: 
```
MYSQL_ROOT_PASSWORD=123
MYSQL_DATABASE=acl
```

3. Copy the content of _app.env.example_ and paste it in a new file called _app.env> with the following information: 
```
PORT=3000

DB_HOST=db
DB_PORT=3306
DB_USER=root
DB_PASS=123
DB=acl

MQTT_HOST=broker
MQTT_PORT=1883
MQTT_USERNAME=server
MQTT_PASS=123server
```

4. Go to the main folder, there will be a file called _docker-compose.yml_ 
5. run the following command in the terminal: 
```
sudo docker-compose build
```
6. Then start running the containers with the following command in the terminal: 
```
sudo docker-compose up -d
```
 This will set up three containers, one for the Server, another for the MQTT broker, and the last one for the Database, this automatically creates the tables necessary ready to use.

## 7. Setting up the broker
When the containers have initialized go to the following link in your browser: _localhost:18083_ this will show you a login panel. In username type _admin_ and password _public_ when you are logged in look in the left side list an option called _plugin_, look for the mysql_auth plugin, and press _start_ button that is in the right side

