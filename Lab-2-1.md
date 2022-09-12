# Overview
* This lab focuses on setting up a subnet using cisco packet tracer
# Commands
* `(config)interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)
(config-if-range)switchport access vlan x (defines the vlan for all ports in the range)
# Notes
* In this lab we have separate subnets numbered using vlans as 1, 100, 110, 130, 140, 200 and 216. 100 is a faculty network, 110 is students, 120 and 140 are labs, and 200 and 210 act as wireless for students and faculty respectively. 
* First we need to configure our edge switches. We begin by adding the appropriate VLAN's to the appropriate router. In this case, 100 and 110 go to all while 130 is for East-02 only and 150 is West-02 only. We then need to assign the VLAN's to the ports we think we will need. 