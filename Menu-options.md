### 1
This option creates a session to the serial port automatically with a supported USB serial adapter. Only supported devices are accepted here. Asks if you want to do a factory default on the switch. Removes configuration and vlan database. Will not automatically reboot the switch.
### 2
This option creates a session to the serial port automatically with a supported USB serial adapter.  
Used to provision new or old switches completely devoid of previous configuration (see 1).  
The script clears flash if the free space is insufficient. The script will also upgrade the switch if needed with an interactive dialog.
The script solves the problem of the buffer in a serial console becoming full and losing characters. This by adapting the speed according to the serialization on the serial port.  
You must determine the vlan before starting the script! The script will allocate and reserve a free IP address for you.
Can be used on all of the models of switches that we use in our environment.  
Afterwards, you have a switch that is upgraded, configured and ready to use. It has vlan 53 and management vlan (40-46). The others you must add and name correctly and add to any KBN trunk.  
It is posted as a "network device" in ISE and IP address is allocated in IPAM. Before that happens, the switch's name and IP address are verified so that it is not already in use.  
In order to work, the script must make certain assumptions. One is that all classic access ports are precisely access ports. This means that, for example, on a 24-port switch, all RJ45 ports are access ports and the other SFP ports are trunks.  
The name of the device is entered into DNS for easy access.  
Everything in the CLI is logged to the file "My Documents"\SecureCRT\Logs\Provisioning_YYMMDD.log
### 3
Adds a switch to Solarwinds and Catalyst Center. You just need to put it on a map.
Takes some time without dialogue if everything works.
### 4
Remove a switch from Solarwinds, ISE, Catalyst Center and DNS
### 5
Renames a device. Happens via ssh to the device but also ISE and Catalyst Center. Solarwinds does a rediscovery every 30 minutes, so it doesn't need to be synced manually.
### 6
Checks all unmanaged nodes with ping, and those responding will be set as managed again.  
### 7
Coming soon
### 8
Adds a broadband device to ISE as a network device
### 9
Manual upgrade and scheduled reboot of switch via SSH
### 10
Clear any port and make it a local trunk
### 11
Clear any port and make it an ISE access port
### 12
Clear any port and make a trunk to KBN
### 13
Clear any port and make it an external access port
### 14
Make an ISE exception for vlan on an ISE access port
### 15
Default of a port and mark as free
### 20
"MAB" an entity or comma separated list of entities
### 21
Create a new device without it being connected before
### 30
View endpoint details from macaddress
### 31
Show "auth sess" for all access ports
### 32
Display "last input" for all access ports
### 40
Connects all serial ports with 9600 baud
### 41
Connects all serial ports with 115200 baud
### 42
Connect an SSH session
### 43
Save active session to root of Session Manager
### 50
A function we call quickfix, reads a file of addresses and one of commands to run on each device specified in the list of addresses.
The first dialog asks for a file with IP addresses, one per line. The second dialog takes a list of commands, one per line. The list of commands is exactly what you would type yourself including "config terminal" and "write memory"
Some verification takes place, which stops further execution if a command should not work.
### 98
Opens a browser window to the documentation of the script

### 100
Used for testing
Only visible to developers
### 101
Retrieves id used by 20 above.
Only visible to developers
### 102
Backup of Passbolt's shared resources
### 200
Create new CSR with private key
Only visible to developers
### 201
Create PFX from existing certificate
Only visible to developers
