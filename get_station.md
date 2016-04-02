# get station(interface)
- Purpose:
  - To get station statistic information such as the amount of tx/rx bytes, the last
TX bitrate (including MCS rate) you can do.
- Arguments:
  - interface: the name of the interface to gather network information.
- Exceptions:
  - RepyArgumentError is raised if the argument isn’t valid types or values.
  - FileNotFoundError is raised if iw tool does not exist.
- Side Effects:
  - None.
- Returns:
  - station statistic information as a dict such as {['signal':'77[78,83] dBm','station':
'54:4e:90:06:f3:6f','tx bitrate':'57.8 MBit/s MCS 5 short GI','rx bitrate':'1.0 MBit/s',
'signal avg':'88[90,92] dBm','ip':'192.168.1.109'], ['signal':'40[42,44] dBm','station':
'ac:81:12:53:8e:0f','tx bitrate':'65.0 MBit/s MCS 6 short GI’,'rx bitrate':'18.0
MBit/s','signal avg':'42[44,48]dBm','ip':'192.168.1.143']}.