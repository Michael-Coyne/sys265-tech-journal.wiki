first I went onto fw01 and set the eth10 wan interface to 10.0.17.114 and the upstream to 10.0.17.2 the the eth1 lan interface to 10.0.5.2.\
Then I went to wks01 and set the ip to 10.0.5.100 and the dns and gateway to 10.0.5.2 through "network connections' on windows
after that I opened an internet browser annd went to https://10.0.5.2  and logged into the pfsense page that I was taken to. 
Once logged into pfsense I changed the primary dns server to 8.8.8.8 and allowed private networks by Unchecking "block RFC1918 Private Networks"
after that I went onto the ad01 box and set the ip to 10.0.5.5 and the gateway and dns to 10.0.5.2 through sconfig in cmd
then on ad01 I brought up powershell and ran the command "Install-WindowsFeature AD-Domain-Services -IncludeManagementTools" and installed forest with the command "Install-ADDSForest -DomainName michael.local"
I then went on to mgmt01 vm and again used sconfig to change the ip to 10.0.5.10, the gateway to 10.0.5.2, and dns to 10.0.5.5 and joined it to michael.local
Then I downloaded DNS, DHCP, and file service tools in the server manager.
In active directory I added the users michael.coyne and michael.coyne-adm(admin) and added michael.coyne-adm to domain admins
I then added a reverse lookup zone for the 10.0.5 network and added ptr records for 10.0.5.5, 10.0.5.10, and 10.0.5.100

