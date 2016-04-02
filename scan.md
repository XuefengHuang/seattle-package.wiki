# scan(interface)
- Purpose:
  - Collect a list of access points found with one WiFi. For each access point we collect BSSID, SSID ,signal strength and channel.
- Arguments:
  - interface: the name of the interface to gather network information.
- Exceptions:
  - FileNotFoundError is raised if iw tool does not exist.
- Side Effects:
  - None.
- Returns:
  - A list of access points such as ['BSSID': 2c:3e:cf:a0:23:51,'SSID': nyu,'signal':
78.00 dBm,'Channel': 11].