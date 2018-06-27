### 01. Get the list of the network interfaces of the machine without displaying any detail for these interfaces. Only the list of names.

**Answer**

`ifconfig -l`

_Explanation_

`man ifconfig`:

> The ifconfig utility is used to assign an address to a network interface and/or configure network interface parameters.

> The `-l` flag may be used to list all available interfaces on the system, with no other additional information.  Use of this flag is mutually exclusive with all other flags and commands, except for `-d` (only list interfaces that are down) and `-u` (only list interfaces that are up).

### 02. Identify the IP address of the Ethernet interface

Two character prefixes based on the type of interface:

|Prefix|Type of interface|
|------|-----------------|
|en|ethernet|
|sl|serial line IP (slip)|
|wl|wlan|
|ww|wwan|

**Answer**

`ipconfig getifaddr en0`

_Explanation_

`man ipconfig`:

> `getifaddr interface-name` prints to standard output the IP address for the first network service associated with the given interface. The output will be empty if no service is currently configured or active on the interface.

**Alternative answer**

`ifconfig en0 | grep 'inet ' | awk '{print $2}'`

_Explanation_

`ifconfig en0` displays information about en0 interface.

`grep 'inet '` prints lines which contain 'inet '.

`awk '{print $2}'` prints only second column from the input field.

### 03. Identify the MAC address of the Bluetooth PAN.

PAN = Personal Area Network

**Answer**

`networksetup -getmacaddress 'Bluetooth PAN' | awk '{print $3}'` 

_Explanation_

`man networksetup`:

> `-getmacaddress hardwareport` displays ethernet (or Wi-Fi) address for hardwareport or device specified.

### 04. Identify the default gateway in the routing table

**Answer**

`netstat -nr | grep default | awk '{print $2}'`

_Explanation_



`grep default` prints lines which contain 'default'.

`awk '{print $2}'` prints only second column from the input field.
