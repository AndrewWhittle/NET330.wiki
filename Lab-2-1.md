# Overview
* This lab focuses on setting up a subnet using cisco packet tracer
# Commands
* `(config)interface range FastEthernet 0/x-y`: let's you configure multiple ports at one time
* `(config-if-range)switchport access vlan x`: defines the vlan for all ports in the range
* `(config)ip routing`: turns on routing on multilayer switches
* `(config)interface vlan VLAN`: brings you into vlan interface config mode for given vlan
* `(config-if)ip address 10.25.100.1 255.255.255.0`: set the ip address of 10.25.100.1 for vlan 100 on a routing switch
# Notes
* In this lab we have separate subnets numbered using vlans as 1, 100, 110, 130, 140, 200 and 216. 100 is a faculty network, 110 is students, 120 and 140 are labs, and 200 and 210 act as wireless for students and faculty respectively. 
* First we need to configure our edge switches. We begin by adding the appropriate VLAN's to the appropriate router. In this case, 100 and 110 go to all while 130 is for East-02 only and 150 is West-02 only. We then need to assign the VLAN's to the ports we think we will need. 
* The next step is to configure our end user devices. Add their appropriate IP's and remember that if it isn't from the same subnet then its not in the same vlan. After connecting the switches and end devices with copper you should be able to ping devices on the same vlan andswitch but not different vlans or switches.
* To connect the switches we need to configure trunking. On the core switches add all your vlans then configure the ethernet ports as trunks for the appropriate vlan. Then create cross-over cables to connect the edge switches and core switch trunk ports. After you've done this you should be able to ping two systems on the same VLAN on different switches.
* We then need to enable routing. In this case our east-core swithc is acting as our router. To do this we enable routing and assign the the aprpriate address to the appropriate vlan. When finsihed you should be able to ping two systems on differnt in VLANS
* lastly we need to connect the core switches and use copper cross-over connectors to connect the trunk ports