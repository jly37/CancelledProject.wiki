## Recommended Solutions

This incident showcases the importance of proper standardized procedures and rules that need to be implemented for a cyber-safe environment. This applies more so in an industrial setting because of the dangerous materials and processes that are being used in these environments. The implemented solutions for this plant in 2003 would have been to:
Document all external connections (IEC 62443-2-5)
Apply security patches for the SQL server vulnerability (IEC 62443-2-3)
Install a firewall between the control network and enterprise network (IEC 62443-3-1 or 3?)
Monitor incoming traffic to the control network and filter to the same standard as the corporate firewall (IEC 62443-3-1 or 3?)
Add requirements for security patches to computer systems within acceptable time frames (IEC 62443-2-3)

## Explanation for Network Model

A network diagram that could have been adopted to be implemented into the power plant could have been the Tofino Zone Level Security model. This model developed by the Tofino Security company follows the IEC 62443-3-2 standard to create and separate the network into specific security zones. With the defense in-depth mentality, it is easier and safer to monitor and control the traffic between the different zones. The Tofino Zone Level Security also places network traffic monitors in front of each zone to identify potential dangers and attacks that could be going on within the plant. This type of model is useful because if an attack like the slammer worm occurred again since the attack would require infection of the device initially, the network sniffers placed in front of each zone can isolate the zone from other zones and then contain the attacks that are occurring to the one zone only, limiting further damages across the network, and ease in restoring the zone that was compromised. [9]

