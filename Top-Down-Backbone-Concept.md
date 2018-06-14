# Overview
![](https://github.com/DecentralizedAmateurPagingNetwork/core-ng/raw/master/concept/Concept%20Version%202.0.png)

# General description:
## Main Ideas:
* Seperation of data into two groups:
* * Group 1: "Database" "Static information"
* * * Account database
* * * RIC assigment
* * * Rubric-Number and Names assigment
* * * Rubric-Content assigment
* * * Transmitter configuration and Transmitter Telemetry storage
* * * Transmitter-Groups assigment
* * * Core configuration (members/Status/connected Transmitters)

* * Distribution Option 1
* * * Galera Cluster in Hamcloud is always right
* * * (Re-)Starting Core gets database dump and stores this into local SQL Database
* * * Update of local Database either via
* * * * SQL Replication Slave
* * * * This means Core Database is read only, updates on Database only in "online" mode with connection to HAMCLOUD possible.
* * * * In Offline Mode no changes to Database are possible
* * * * Network connection losses to HAMCLOUD are automatically recovered, as binlog of HAMCLOUD Galera Cluster is played back to Core upon reconnection (This may make the dump obsolet in other than first startup case)
* * Distribution Option 2
* * * Use of CouchDB as Database concept
* * * Document based, NoSQL
* * * Each Node rund CouchDB instance
* * * Writes to every Node possible
* * * In case of conflicts CouchDB-Instances in the HAMCLOUD are "always right"

* * Group 2: Data to be transmitted
* * Option 1 not suitable
* * * Use MQTT with brokers and bridges between brokers
* * * No loop prevention, thus only top-down concept possible
* * * No connections between distributed Core possible
* * * Discardes

* * Option 2 **promising**
* * * Use of RabbitMQ as more sofisticated Middleware
* * * Maybe RabbitMQ as Cluster in HAMCLOUD (Network connectivity mandatory, but that's possible)
* * * Other Cores are connected by federations (or showel?)
* * * Mesh topology seem possible without loops (TBC) (what is a suitable value for max-hop(TTL?) Depending on Topology?)
* * * Unipager acts as RabbitMQ Client
* * * Traffic to transmit by Unipager is organized by topic approach (e.g. <call>.txdata)
* * * Open issue: Queue for Transmitter is maintained at Node 1, what happens to that queue if TX moves to Node 2? Delete Queue? Move Queue?
* * * Open issue: 
* * * For Database updates coming from REST API a distr. Node, use Mode RPC to broadcast changes in data
* * * * Not nesessary for CouchDB
* * * * For Galera-Setup: Push change to Galera Cluster and get actual change via SQL-Replication Slave connection. (:-|)

* * Transmitters (Unipager, MMDVM and DAPNET-Proxy)
* * At start try to get valid Core IPs via fixed seed URLs on HAMCLOUD instances and via dapnet.afu.rwth-aachen.description
* * RabbitMQ Client connection to RabbitMQ Broker with failover
* * Data to transmit and Timeslot-Config is got by subscribing to topic (bidirectional with Status feedback to DAPNET)
* * Data to transmit is build up completly be emmiting Core; no need of database interactions afterwards on forwarding/distribution Cores


## SQL-Structure:
See [https://raw.githubusercontent.com/DecentralizedAmateurPagingNetwork/core-ng/master/sql/create_tables_h2.sql](https://raw.githubusercontent.com/DecentralizedAmateurPagingNetwork/core-ng/master/sql/create_tables_h2.sql) (tbc)

# MQTT Overview
MQTT is used for all real time data transfer between DAPNET-Cores and the Hamcloud-Cluster. The Hamcloud-Cluster is a single-entry-multiple-server MQTT broker. All DAPNET-Cores connect to this broker in order to exchange real time messages like calls and rubrik-content. Database-Changes (Users, TX, Nodes, Rubric-Numbers/Names/TXGroups) are made by
1. direct SQL-commands to the Galera Cluster 
2. Announcents via MQTT, so spread the information to all DAPENT Cores (like RPC)

In case of inconsitency, the Galera Cluster is always right.
If the connection between the DAPNET-Core an the Hamcloud-Cluster is lost, the DAPNET-Core will request a database dump from the Galera Cluster to be up-to-date again. Timeout watchdogs for CORE-HamCloud-Connections have to be implemented.

## MQTT Topic Structure
All real-time info is distributed by MQTT topics. All DAPNET-Cores subscribe to all MQTT-topics. Web-Interfaces thus can be run on each DAPNET-Core, as all the information is present.

Authentification for MQTT Subscribers and publishers is done by MQTT2SQL Interface https://github.com/jpmens/mosquitto-auth-plug

## Transmitter topics
````
transmitters/<call>/general/transmitterwritable/connstatus ENUM('ONLINE', 'OFFLINE', 'NON_GRACEFUL_OFFLINE') NOT NULL)
transmitters/<call>/general/transmitterwritable/ntp_sync (BOOLEAN NOT NULL)
transmitters/<call>/general/transmitterwritable/OS (LINXU/Windows/... tbd.)
transmitters/<call>/general/transmitterwritable/kernel_version (tbd.)
transmitters/<call>/general//transmitterwritable/device_type (VARCHAR(30))
transmitters/<call>/general//transmitterwritable/device_version (VARCHAR(30))

transmitters/<call>/general/last_update (DATETIME)
transmitters/<call>/general/last_connect (DATETIME)
transmitters/<call>/general/connected_since (DATETIME)
transmitters/<call>/general/ip_address (VARCHAR(45))

transmitters/<call>/telemetry/txstatus (ENUM('ONAIR', 'OFFAIR'))

transmitters/<call>/telemetry/queue (Total)
transmitters/<call>/telemetry/queue/prio1
...
transmitters/<call>/telemetry/queue/prio5

transmitters/<call>/telemetry/temperature/sensor1name
transmitters/<call>/telemetry/temperature/sensor1value
...
transmitters/<call>/telemetry/temperature/sensor4name
transmitters/<call>/telemetry/temperature/sensor4value

transmitters/<call>/telemetry/power/forward
transmitters/<call>/telemetry/power/reflected

transmitters/<call>/configuration/timeslots ([0-F])
transmitters/<call>/configuration/is_enabled (BOOLEAN NOT NULL)
transmitters/<call>/configuration/usage_type (ENUM('PERSONAL', 'WIDERANGE') NOT NULL)
transmitters/<call>/configuration/aprs_enabled (BOOLEAN NOT NULL)
transmitters/<call>/configuration/node_id (INT)
transmitters/<call>/configuration/latitude (DECIMAL(9, 6))
transmitters/<call>/configuration/longitude (DECIMAL(9, 6))
transmitters/<call>/configuration/location_name (VARCHAR(60))
transmitters/<call>/configuration/rf_power (FLOAT)
transmitters/<call>/configuration/antenna_agl (SMALLINT)
transmitters/<call>/configuration/antenna_gain_dbi (FLOAT)
transmitters/<call>/configuration/antenna_type (ENUM('OMNI', 'DIRECTIONAL'))
transmitters/<call>/configuration/antenna_direction (SMALLINT)

transmitters/<call>/transmissions/prio1
...
transmitters/<call>/transmissions/prio5
````
## Node topics
nodes/<nodename>/status
nodes/<nodename>/last_update
nodes/<nodename>/version
nodes/<nodename>/ip_address
nodes/<nodename>/latitude
nodes/<nodename>/longitude


