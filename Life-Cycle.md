#### life cycle manager 
 - open a port as a dslink responder server
 - starts broker
 - connects to broker as a dslink client
 - starts dslinks, and tell dslinks to connect to broker


#### broker
 - loads dll/so modules
   - permission module
   - storage module
   - etc
 - load data from storage
   - broker configs
   - node structure
   - qos queue data
 - open tcp port and start beast web server
