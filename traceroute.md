# traceroute(dest ip, port, max hops, waittime, ttl)
- Purpose:
  - Return the route packets take to network host.
- Arguments:
  - dest ip: The ip address to traceroute.
  - port: The port to traceroute.
  - max hops: Maximum number of hops.
  - waittime: Set the time to wait for a response to a probe.
  - ttl: Set what TTL to start.
- Exceptions:
  - RepyArgumentError when the arguments aren’t valid types or values.
  - ResourceForbiddenError when the local port isn’t allowed.
- Resource Consumption:
  - This operation consumes network bandwidth of 64 * max hops bytes netrecv, 64 * max hops bytes netsend.
- Side Effects:
  - None.
- Returns:
  - traceroute result as a dict, such as {1:'openrg.home (192.168.1.1)', 2:'10.240.161.249
(10.240.161.249)', 3:'67.59.231.17 (67.59.231.17)', 4:'ool4353dda4.dyn.optonline.net
(67.83.221.164)', 5:'451be0c5.cst.lightpath.net (65.19.99.197)', 6:'64.15.0.80
(64.15.0.80)', 7:'*', 8:'*',9:'*', 10:'*'}