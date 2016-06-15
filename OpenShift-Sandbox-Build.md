# OpenShift Sandbox Build Feb 2016

## D1 Open Shift Workshop Notes

### Monday, February 1, 2016 2:54 PM

Hiccups:

Monitor dies :) Solution: pull the plug

Servers 004, 005 cannot reach internet Solution: HPAS working on issue

Storage distribution: 
-003: 50g  Master
-004: 50g
-005: 50g
-006: 50g
-007: 100g NFS (80g vol and 4 X 5g vol)

Host authentication with key to self access root, root auth was turned off completely

-003 inbound port 8443  on 142.34.217.42 connection refused caused Ansible script to fail. This seemed to be a false error? Retried, failed again

-policykit causing issue?? Not sure seems like->

-we have a ip conflict with the private network
Solution: alter the RHOS private network
Not 172, now 182.
Not 10, now 11.

So 182.30.0.0
And 11.1.0.0

[Config Details](https://docs.openshift.com/enterprise/3.1/welcome/index.html)

* Control of Libraries: that can be accesses (Docker hub is setup by default [baked in] and needs to be blocked after setup)
* Docker Storage Setup: Option A: use an additional block device 
* Key auth set to "yes" for self access of root

## D2 Open Shift Workshop Notes
### Tuesday, February 2, 2016 9:29 AM

-003 we are keeping going. Problems with user add and group add.
Change Se-linux permissive so user add works, once install completed and new users were crated then SE-linux was re set to enforcing.
Edited ip:
172.16.0.0/16
10.16.0.0/16

Make sure we have private and public IP's to protect the VM (only router should be exposed through software defined network)

Those measures allowed the complete install on OCIOPF-D-003

There was some discussion around mounted storage and some confusion 

We hit some inconsistencies with the servers that we were using for the install of Open Shift. We are now going back to the standard minimal RHEL 7.2 iso for the pathfinder servers.
 
Servers to be rebuilt:
 
OCIOPF-D-004
OCIOPF-D-005
OCIOPF-D-006
 
We understand this will not be backed up or monitored.
Also we will configure another server that will be configured with the HPAS management tools.
 
Call it:
OCIOPF-D-008


We completed deployment of 3 test applications:
Welcome.pathfinder.gov.bc.ca
Time.pathfinder.gov.bc.ca
BCA-API

![whiteboard-tie](https://github.com/BCDevOps/issues-and-solutions/blob/master/whiteboard-tue.png)