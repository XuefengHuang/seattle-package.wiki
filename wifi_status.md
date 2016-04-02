# wifi status(interface)
- Purpose:
  - Collect a list of WiFi channel information.
- Arguments:
  - interface: the name of the interface to gather network information.
- Exceptions:
  - FileNotFoundError is raised if iw tool does not exist.
- Side Effects:
  - None.
- Returns:
  - A list of WiFi channel information such as [{'transmit time':'0 ms','frequency':
'2412 MHz','busy time':'16 ms','receive time':'11 ms','active time':'24 ms'},
{'transmit time':'1070113 ms','frequency':'2462 MHz [in use]','busy time':'22421480
ms','receive time':'20057267 ms','active time':'74024524 ms'}]