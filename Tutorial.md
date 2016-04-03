# Executing programs remotely on home wireless router
- 1. Set up SOAR (Seattle on access router) on home wireless router (OpenWrt):</br>
Please take a look at [this link](https://github.com/XuefengHuang/seattle-package/tree/newapi)
- 2. Access your router:</br>
In this step, you will set up seash on your laptop so as to access your home wireless router's SOAR install.
```
git clone https://github.com/XuefengHuang/seash.git -b test
cd seash
cd scripts
python initialize.py
python build.py -t
cd ../RUNNABLE
python seash.py
- You can press the Tab key to enable tab complete when typing commands.

Enabled modules: factoids, geoip, modules, uploaddir, variables 
```
Seash needs your key pair now in order to contact your device. For testing, we have provided a key pair(test) and some example codes with you. 

```
 !> loadkeys test
 !> as test
test@ !> browse
['7563041c6e00c8c7ada1a8149584fdc3d8c743fa:1224']
Added targets: %1(7563041c6e00c8c7ada1a8149584fdc3d8c743fa:1224:v1)
Added group 'browsegood' with 1 targets
test@ !> on %1
```
- 3. Run experiment:</br>
The fun part! Let's run some code that actually uses your home wireless router.
```
test@%1 !> upload example-get_station.r2py 
test@%1 !> run example-get_station.r2py
test@%1 !> show log
Running program: example-get_station.r2py
Arguments: []
========================================
[{'tx packets': '6190', 'signal': '-36 [-51, -36] dBm', 'rx packets': '55268', 'station': 'ac:81:12:53:8e:0f', 'tx bytes': '948077', 'tx retries': '32', 'rx bytes': '2303662', 'tx failed': '0', 'signal_avg': '-38 [-53, -38] dBm'}] 
The number of station: 1 
ac:81:12:53:8e:0f-36 [-51, -36] dBm 
```

# Library for home wireless router
## Station example
- Using station as an example. The call `get_station(interface)` returns real-time station data from the router. we highly recommend that you include some error handling in your code, such as
```
try:
  station = get_station('wlan0')
except:
  sleep(0.02)
for i in range(len(station)):
  log(station[i]['station'] + station[i]['signal'], '\n')
```
- The information of the connected station can then be extracted from the data returned:
```
ip = get_station('wlan0')[0]['ip']
tx_bytes = get_station('wlan0')[0]['tx bytes']
rx_bytes = get_station('wlan0')[0]['rx bytes']
tx_retries = get_station('wlan0')[0]['tx retries']
```
- The number of connected stations can be returned:
```
station = get_station('wlan0')
log("The number of station: " + str(len(station)), '\n')
```

## network statistics example
- get_network_bytes will return the network traffic from an interface, such as
```
result = get_network_bytes('wlan0')
trans = result['trans']
recv = result['recv']
rx_error = result['rx_error']
tx_error = result['tx_error']
rx_drop = result['rx_drop']
tx_drop = result['tx_drop']
```

## Traceroute example
- Traceroute get the route packets take to network host.
```
log("The route packets take to www.google.com")
ip = gethostbyname('www.google.com')
result = traceroute(ip, 33434, 10, 1, 1)
log(result,'\n')
num = 0
for i in range(1,11):
  if(result.get(i) is not '*'):
    num = num + 1
log("The hop times: " + str(num),'\n')
```

# File operation:
- Write hello world to result.txt and then read it.
```
# Repy V2 uses openfile(filename, create)
# Boolean value decide whether creating file if such file doesn't exist
myfileobject = openfile("result.txt", True)
  
# Use fileobject.writeat(data, offset) to write data into file
myfileobject.writeat("hello world\n", 0)
myfileobject.close()

newfileobject = openfile("hello.file", False)
  
# Use fileobject.readat(sizelimit, offset) to read data from file
myfilecontent = newfileobject.readat(None, 0)

log(myfilecontent)
newfileobject.close()
```

# Network operation:
- Sending tcp packets to a connected client.
```
  data = "a"*50000
  port = 63101
  socketobject = openconnection('192.168.1.143', 55556, "192.168.1.1", port, 5)
  t_start = getruntime()
  while True:
    try:
      socketobject.send(data)
    except SocketWouldBlockError:
      sleep(0.005)
```

# Get current time
```
time = dy_import_module("time.r2py")
random = dy_import_module("random.r2py")
timeport = list(getresources()[0]["connport"])[0]
time.time_updatetime(timeport)
t = time.time_getunixtime()
log(t)
```
# Implementing security Layers
## What is a security Layer?
- In SOAR, a security Layer is a layer between a user program and the set of API provided by SOAR testbed. It is used to control the access or use of the interface. It typically blurs the returned data in order to meet a certain privacy requirement.
- For example, some SOAR interface can return sensitive data from a router, such as the WiFi MAC address, IP address, etc. These data is obtained from the device OS. When a user program uses these interface, if a security Layer is in place, the security Layer will interpose on the call, and manipulate the data returned by the OS before it is returned to the user program.

## An example to blur router MAC Address:
```
def reduced_scan():
  wifi_list = scan()
  reduced_wifi_list = []

  # Truncate router MAC addresses to the manufacturer ID
  wifi["BSSID"] = wifi["BSSID"][0:8] + 3*":00"
  reduced_wifi_list.append(wifi)
  return reduced_wifi_list

CHILD_CONTEXT_DEF["scan"] = {
    "type": "func",
    "args": None,
    "return": list,
    "exceptions": "any",
    "target": reduced_scan,
}

secure_dispatch_module()
```
# API Documentation:
For detailed information, please see [here](API Documentation)