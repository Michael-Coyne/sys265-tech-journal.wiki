I installed DHCP via pfsense LAN
on the pfesnse webpage I set the scope to 10.0.5.150 to 10.0.5.175 and gave a subnet mask of 255.255.255.0
I set the gateway/router to 10.0.5.2 and DNS to 10.0.5.5
some problems I had was the ipconfig not showing DHCP as on so to fix this I went to server manager on mgmt01 and disabled manual IP and turned on automatic IP assigning which then gave the box the ip of 10.0.5.152