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

`man netstat`:

> `-n` — Show network addresses as numbers (normally netstat interprets addresses and attempts to display them symbolically).

> `-r` — Show the routing tables.

Format of network addresses is not important in current task. But `netstat` command works slowly without `-n` flag.

`grep default` prints lines which contain 'default'.

`awk '{print $2}'` prints only second column from the input field.

### 05. Identify the IP address of the DNS that responds to the following url: slash16.org.

**Answer**

`nslookup slash16.org | grep 'Server' | awk '{print $2}'`

_Explanation_

Result of execution command `nslookup slash16.org`:

```
Server:		10.51.1.253
Address:	10.51.1.253#53

Non-authoritative answer:
Name:	slash16.org
Address: 52.84.197.107
Name:	slash16.org
Address: 52.84.197.10
Name:	slash16.org
Address: 52.84.197.139
Name:	slash16.org
Address: 52.84.197.41
```

The first line contains the IP address of the DNS that responded.

We need to get IP address only, so we also use these commands:

`grep 'Server'` prints lines which contain 'Server'.

`awk '{print $2}'` prints only second column from the input field.

### 06. Get the complete path of the file that contains the IP address of the DNS server you’re using.

**Answer**

`/etc/resolv.conf`

### 07. Query an external DNS server on the slash16.org domain name (ie. : google 8.8.8.8)

**Answer**

`nslookup slash16.org 8.8.8.8`
