# get_network_bytes(interface)
- Purpose:
  - Return the number of bytes received and transmitted from an Interface.The
information returned is looked up in the /proc file system.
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
  - Network usage info as a dict such as {'trans': '59528148','recv':'1366399094',
'rx error':'0','tx error':'0','rx drop':'0','tx drop': '0'}.