# Notes
* You don't need to install any operating system. The Turbonomic OVA file contains all the files required and the operating system pre-installed.
* You have to configure ip address only using the ipsetup Turbonomic tool, as this tool prepare other files needed by the installation process.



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

![](https://github.com/lballesterosm/turbo_notes/blob/412a2665986d03bd5c89ada1b275716434a588f2/images/Turbonomic_Installation/01_OVA_Import.png)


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
7. Keep this session to execute the next steps.

## Network configuration
1. On the command console type **cd /opt/local/bin**.
2. Type **ipsetup** and hit enter.
3. In **Do you want to use DHCP or set a static IP (DHCP is for test environments only) (dhcp/static) ::**, type **static** and hit enter.
4. In **Please enter the IP Address for this machine (Mandatory)::** enter a valid ip address for your production environment.
5. In **Please enter the network mask for this machine (Mandatory)::** enter a valid network mask for your production environment.
6. In **Please enter the Gateway Address for this machine (Mandatory)::** enter a valid network gateway for your production.
6. In **Please enter the DNS Server(s) IP Address for this machine (separated from each other by a space) (Mandatory)::** enter the DNS servers that can resolve internal and Internet names.
7. In **Enter Domain Name for this machine ::**, enter the domain name.
8. In **Are you sure you want to use these settings? (y/n) ::* type **y**
9. In **Do you want to configure a proxy server? (y/n) ::**, type **y** only if the server need a proxy server to Internet access, in other case, type **n**.
10. In **Do you want to configure a Network Time Source? (y/n) ::** type **n**
11. In  **Do you want to restart the network now? (y/n) ::** type **y**

![](https://github.com/lballesterosm/turbo_notes/blob/412a2665986d03bd5c89ada1b275716434a588f2/images/Turbonomic_Installation/03_Network_Configuration.png)

## Turbonomic deployment
1. Access to the command line console as root.
2. Type **cd /opt/local/bin** and hit enter.
3. Type **./tc8Install.sh** and hit enter.
4. In the line **Have you run the ipsetup script to setup networking yet?**, type **y**.
5. At this point the automated deployment installation starts and it can take up to 30 mins. You only need to watch the progress.

5. At the end of the process, type **kubectl get pods** and hit enter. You have to see all the pods up and runnning.

![](https://github.com/lballesterosm/turbo_notes/blob/412a2665986d03bd5c89ada1b275716434a588f2/images/Turbonomic_Installation/05_Get_pods.png)

## Optional
You can install an optional reporting module based on Grafana and build your own reports.
### To Install the reporting module.
1. Access to the command line console as root.
2. Type **cd /opt/local/bin** and hit enter.
3. Type **./enable_reporting.py** and hit enter.
4. Type the admin password.
5. Type the DB password.
6. Wait for the process end.


## Turbonomic Console
1. Open your browser and enter **http://_Turbonomic ip address_** and hit enter
2. In the Welcome page, enter a new password for the administrator account. This password is different from the root and turbo users.

![](https://github.com/lballesterosm/turbo_notes/blob/412a2665986d03bd5c89ada1b275716434a588f2/images/Turbonomic_Installation/06_Welcome_screen.png)

3. Upload the license file (license.lic) provided by the IBM/Turbonomic team.

![](https://github.com/lballesterosm/turbo_notes/blob/412a2665986d03bd5c89ada1b275716434a588f2/images/Turbonomic_Installation/07_license.png)

# There you go!
Next step: Add targets and start optimizing your environments!.

# Troubleshooting
Please go to [Troubleshooting](https://github.com/lballesterosm/turbo_notes/wiki/Troubleshooting)


