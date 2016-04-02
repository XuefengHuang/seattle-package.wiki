- Comparing wireless performance between 2.4 GHz and 5 GHz: In this scenario, wireless router support dual band and both are enabled. `wlan0` is 2.4 GHz interface and `wlan1` is 5 GHz interface. Then we can use TCP socket to generate similar network traffic between router and connected clients, and then observe wireless performance metrics via API calls. Here is an example code: 
```
time = dy_import_module("time.r2py")
random = dy_import_module("random.r2py")

def passive_monitor():
  timeport = list(getresources()[0]["connport"])[0]
  time.time_updatetime(timeport)
  myfileobject = openfile("result.txt", True)

  while True:
    myfilecontent = myfileobject.readat(None, 0)
    offset = len(myfilecontent)
    t = time.time_getunixtime()
    result1 = get_network_bytes('wlan0')
    result2 = wifi_status('wlan0')[1]
    result3 = get_station('wlan0')[0]
    result4 = get_network_bytes('wlan1')
    result5 = wifi_status('wlan1')[0]
    result6 = get_station('wlan1')[0]
    content = str(t) + ' ' + str(result1['trans']) + ' ' + str(result2['busy_time']) + ' ' + str(result2['transmit_time']) + ' ' + str(result2['receive_time']) + ' ' + str(result3['tx retries']) + ' ' + str(result3['signal_avg']) + ' ' + str(result4['trans']) + ' ' + str(result5['busy_time']) + ' ' + str(result5['transmit_time']) + ' ' + str(result5['receive_time']) + ' ' + str(result6['tx retries']) + ' ' + str(result6['signal_avg'])

    try:
      myfileobject.writeat(content + "\n", offset)
    except IOError:
      pass
    sleep(1)
  myfileobject.close()


def sendpacket1():
  data = "a"*50000
  port = 63101
  socketobject = openconnection('192.168.1.143', 55556, "192.168.1.1", port, 5)
  t_start = getruntime()
  while True:
    try:
      socketobject.send(data)
    except SocketWouldBlockError:
      sleep(0.005)

def sendpacket2():
  data = "a"*50000
  port = 63101
  socketobject = openconnection('192.168.1.136', 55556, "192.168.1.1", port, 5)
  t_start = getruntime()
  while True:
    try:
      socketobject.send(data)
    except SocketWouldBlockError:
      sleep(0.005)

createthread(passive_monitor)
createthread(sendpacket1)
createthread(sendpacket2)
```

- Home Wireless Environment: In this scenario, we study the channel usage pattern in the neighbourhood. We can get channel information about nearby access points via API calls. Here is an example code:  
```
time = dy_import_module("time.r2py")
random = dy_import_module("random.r2py")  

timeport = list(getresources()[0]["connport"])[0]
time.time_updatetime(timeport)
myfileobject = openfile("result.txt", True)
numof1 = 0
numof6 = 0
numof11 = 0
while True:
  myfilecontent = myfileobject.readat(None, 0)
  offset = len(myfilecontent)
  t = str(time.time_getunixtime())
  result = scan('wlan0')
  number = len(result)
  for i in range(number):
    if (int(result[i]['channel']) == 1):
      numof1 +=1
    if (int(result[i]['channel']) == 6):
      numof6 +=1
    if (int(result[i]['channel']) == 11):
      numof11 +=1
  content = t + ' ' + str(number) + ' ' + str(numof1) + ' ' + str(numof6) + ' ' + str(numof11)
  myfileobject.writeat(content + "\n",offset)
  numof1 = 0
  numof6 = 0
  numof11 = 0
  sleep(60)
myfileobject.close()
```