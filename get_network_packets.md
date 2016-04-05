# get_network_packets(interface)
- Purpose:
  - Return the number of packets received and transmitted from an interface.
The information returned is looked up in the /proc file system.
- Arguments:
  - interface: the name of the interface to gather network information.
- Exceptions:
  - RepyArgumentError is raised if the interface aren’t valid types or values.
  - FileNotFoundError is raised if the file does not exist.
- Side Effects:
  - None.
- Resource Consumption:
  - Consumes 4K of procfsread.
- Returns:
  - Network usage info as a dict such as {'trans':'598602','recv':
'1262217','rx error':'0','tx error':'0','rx drop':'0','tx drop': '0'}.