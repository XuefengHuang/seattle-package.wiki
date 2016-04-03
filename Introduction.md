As one of the most economically significant and fastest growing sectors of the Internet, broadband networks have attracted interest from researchers. To better understand broadband networks, we developed SOAR, an open research and educational testbed that utilizes computational resources provided by end users on their home wireless routers with custom firmware (OpenWrt). Unlike most other platforms, SOAR provides a privacy protection of embedded device data and maintains the security of donated device from potentially buggy experiment codes. We find that our platform is flexible enough to implement a variety of network measurements despite its security restrictions.
![](https://github.com/XuefengHuang/Master-thesis/blob/master/figure/home-network.png)
#Overview
- SOAR is composed of three separate parts: home wireless router, SOAR provider
and experimenter. Router owner donates computational resources to our platform,
SOAR provider enables experimenter to pool and share resources, experimenter
is seeking to run experiments on remote router. 
- Before conducting any network measurement experiments, owner first downloads
installer package from SOAR provider which is a testbed server that keep
track of routers and allow researcher to access available routers. To run experiment
code on owner’s router, experimenter needs to download an experiment manager
to his own laptop. Experimenter uses the experiment manager to access the remote
router directly, upload experiment codes and start or stop the execution of the
experiment.
![](https://github.com/XuefengHuang/Master-thesis/blob/master/figure/soar-arch.png)

# Platform Components
## Home wireless router
Home wireless routers provide computing resources for experimenters to use in their network measurements. To isolate experiment code from home wireless router, experiment code executes in a **sandbox environment**. The default sandbox in SOAR is a SOAR-Repy, a subset of the Linux Kernel API constructed with the Restricted Python sandbox. When experimenters want to deploy their code on a remote router, they need a way to upload code into a sandbox and start it. The **node manager** listens for remote commands and mediates access to the sandboxes to ensure that only authorized experimenters can execute code in them. Finally, the **software updater** handles software updates. Once installed, any updates are pushed to nodes automatically instead of searching for new releases of the software manually.
## Platform provider
The platform provider helps experimenters to pool and share platform resources. An experimenter can distribute a SOAR installer with his credentials inside and share it with router owners. To join SOAR, a router owner first acquire an SOAR installer. The sandbox, nodemanager, software updater and a set of public keys are packaged into this installer by a **package builder**. After an installation, experimenter uses the public keys to register this node in a **lookup service** so that this node will be discovered by experimenters.
## Experiment manager
Experimenters use their local machines to initiate and control experiments on a router running SOAR . The **experiment manager** allows experimenters deploy code into the sandbox and debug the result on router running SOAR . The experiment manager first looks up the set of routers running SOAR associated with an experimenter via the lookup service and then communicates with these nodes, executing commands on the behalf of the experimenter.