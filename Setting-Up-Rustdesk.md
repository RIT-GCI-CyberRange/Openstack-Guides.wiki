# Windows Installation

1) Navigate to https://github.com/rustdesk/rustdesk/releases/tag/1.2.3-1
2) click on *Windows* next to x86-64.
![](https://raw.githubusercontent.com/RIT-GCI-CyberRange/Openstack-Guides/main/guide-images/Rustdesk-1.png)
3) once downloaded, run the executable.
4) when the window opens next to ID click the three vertical dots.

![](https://raw.githubusercontent.com/RIT-GCI-CyberRange/Openstack-Guides/main/guide-images/Rustdesk-2.png)

5) click on network and type in the following, then click apply.

![](https://raw.githubusercontent.com/RIT-GCI-CyberRange/Openstack-Guides/main/guide-images/Rustdesk-3.png)

Now Rustdesk is ready to be run on windows.

# Linux Installation

1) Ensure that the machine is connected to open internet to download the necessary packages.
2) copy the following commands into a bash script.
```
#!/bin/bash
wget https://github.com/rustdesk/rustdesk/releases/download/1.2.3/rustdesk-1.2.3-x86_64.deb -O /tmp/rustdesk.deb
apt-get update

apt-get install -fy /tmp/rustdesk.deb > null

apt-get install -yq pwgen screen

rustdesk_pw=`pwgen -1 -A -0 -B`

rustdesk_config="9JiI6ISeltmIsIiI6ISawFmIsICOzEjLzMjLxIjL5ITMiojI5FGblJnIsICOzEjLzMjLxIjL5ITMiojI0N3boJye"

/bin/bash -l -c "/usr/bin/rustdesk --password $rustdesk_pw"

/bin/bash -l -c "/usr/bin/rustdesk --config \"$rustdesk_config\""

systemctl restart rustdesk

sleep 15

/bin/bash -l -c "/usr/bin/rustdesk --password $rustdesk_pw"

/bin/bash -l -c "/usr/bin/rustdesk --config \"$rustdesk_config\""

/bin/bash -l -c "/usr/bin/rustdesk --password $rustdesk_pw"

rustdesk_id=$(rustdesk --get-id)

systemctl restart rustdesk

echo $rustdesk_id -- $rustdesk_pw

```
2) run chmod +x \<new bash script>
3) run  sudo ./\<script>
4) you should get the following:

![](https://raw.githubusercontent.com/RIT-GCI-CyberRange/Openstack-Guides/main/guide-images/Rustdesk-4.png)

5) each time this process is stopped the following part of the script will need to be re-run
```
rustdesk_pw=`pwgen -1 -A -0 -B`

rustdesk_config="9JiI6ISeltmIsIiI6ISawFmIsICOzEjLzMjLxIjL5ITMiojI5FGblJnIsICOzEjLzMjLxIjL5ITMiojI0N3boJye"

/bin/bash -l -c "/usr/bin/rustdesk --password $rustdesk_pw"

/bin/bash -l -c "/usr/bin/rustdesk --config \"$rustdesk_config\""

systemctl restart rustdesk

sleep 15

/bin/bash -l -c "/usr/bin/rustdesk --password $rustdesk_pw"

/bin/bash -l -c "/usr/bin/rustdesk --config \"$rustdesk_config\""

/bin/bash -l -c "/usr/bin/rustdesk --password $rustdesk_pw"

rustdesk_id=$(rustdesk --get-id)

systemctl restart rustdesk

echo $rustdesk_id -- $rustdesk_pw
```
6) the password will be randomly generated each time


# Creating a Rustdesk Network

During a competition scenario you may be required to disconnect the competition environment from the open internet. This is relatively easy using port security if you have an OpenStack routed network. If however you are using a pfSense routed network with port security disabled this becomes more diffficult. If the router is in scope of the competition, then it is possible that the router may go down. If this occurs we must ensure that Rustdesk can still be used to access the machines by doing the following:

## GUI Method

1) create a new network on openstack 

![](https://raw.githubusercontent.com/RIT-GCI-CyberRange/Openstack-Guides/main/guide-images/Rustdesk-5.png)

2) Ensure the subnet is available on your environment. Set the gateway to whatever won't interfere with your other network's traffic. In this example the internal network routes through 192.168.x.254 so leaving the gateway as default will set it to 192.168.10.1 which will work automatically.

![](https://raw.githubusercontent.com/RIT-GCI-CyberRange/Openstack-Guides/main/guide-images/Rustdesk-6.png)

3) we want to automatically add a new static route that will only be utilized for traffic being sent over our rustdesk server so we will add the following:

![](https://raw.githubusercontent.com/RIT-GCI-CyberRange/Openstack-Guides/main/guide-images/Rustdesk-7.png)
 
Make sure to change the ip after the comma to be the subnet of the new network in this case the gateway would be 192.168.10.1 because out network is 192.168.10.0/24. Click create. now every machine added to the network will receive the correct route for Rustdesk only. 

4) This Rustdesk network will have port security enabled. We will create a custom security group to be used for this network only.

![](https://raw.githubusercontent.com/RIT-GCI-CyberRange/Openstack-Guides/main/guide-images/Rustdesk-8.png)
![](https://raw.githubusercontent.com/RIT-GCI-CyberRange/Openstack-Guides/main/guide-images/Rustdesk-9.png)

5) Now we will create a router connected to external 249.

![](https://raw.githubusercontent.com/RIT-GCI-CyberRange/Openstack-Guides/main/guide-images/Rustdesk-10.png)

6) Now we will add an interface connected to the Rustdesk network. Click on the newly created router and navigate to interfaces. Click add interface and select the Rustdesk network. Unless specified the IP of the interface will be x.x.x.1 so change it if that is not the gateway you are using for the Rustdesk connections.

![](https://raw.githubusercontent.com/RIT-GCI-CyberRange/Openstack-Guides/main/guide-images/Rustdesk-11.png)

7) Edit the port you just created by clicking on it and in the top right click edit port. Check the port security box.

![](https://raw.githubusercontent.com/RIT-GCI-CyberRange/Openstack-Guides/main/guide-images/Rustdesk-12.png)

8) Click on security groups and ensure Rustdesk is selected, then click Update

![](https://raw.githubusercontent.com/RIT-GCI-CyberRange/Openstack-Guides/main/guide-images/Rustdesk-13.png)

9) Now you can add machines to the Rustdesk network by clicking on the dropdown for an instance and selecting Attach Interface.

![](https://raw.githubusercontent.com/RIT-GCI-CyberRange/Openstack-Guides/main/guide-images/Rustdesk-14.png)

## Common Issues
1) no route to 192.168.10.1
> most machines will automatically update to have the new route when added to the new network. If a machine does not auto update then you can run `sudo > > dhclient` on Linux and `ipconfig /release` followed by `ipconfig /renew` on Windows machines.

