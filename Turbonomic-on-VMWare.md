# Notes
You don't need to install any operating system. The Turbonomic OVA file contains all the files required and the operating system pre-installed.




# Requirements
Before you install Turbonomic in your environment, you have to complete the following requisites:
* VMWare admin credentials
* Capacity:
> * 8 vCPU.
> * 64 GB RAM (128GB for production).
> * 1.25 TB storage (thin provisioning allowed for testing purposes).
* Basic Linux knowledge.
* IP address definitions (static or DHCP, DNS, etc).
* Network access from you computer to the Turbonomic IP address through 80 and 443 TCP ports.
* Network access from the Turbonomic IP address to the targets as needed.
* Turbonomic OVA file downloaded. You must contact to the IBM/Turbonomic team to obtain the latest URL to the OVA file.


# Import OVA file
1. Login to the VMWare console using admin credentials.
2. Look for your VMWare cluster and right click on it.
3. Click on **Import OVF**
4. Wait for the process (15 mins average)

# Turbonomic configuration
## Set Passwords
1. Power on the Turbonomic virtual machine.
2. Connect to the command console and login with **user turbo and password vmturbo**.
3. Change the password for the turbo user.
> * Enter the default password (vmturbo)
> * Enter the new credential
> * Re-enter the new credential
4. Change the root user password 
5. Type **su -** and hit enter
6. Change the password for the user.
> * Enter the default password (vmturbo)
> * Enter the new credential
> * Re-enter the new credential

## Network configuration


