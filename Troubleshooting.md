#Troubleshooting
This section is a working progress and will be continuously updated with the issues that i experiencied. In case you need more details, i strongly recommend check all the requirements in the official documentation.


## Target Validation Error
In the target validation process you can have different issues, in this list you'll see some of theses issues.

### Connectivity
A common issue is the communication between the Turbonomic server to the target in case you have firewall between them. To validate if the ports are open, you can use nc (as telnet is not enabled in the Turbonomic OVA) from the Turbonomic server to the target ip address or fqdn.
Use **nc -vz "target ip address" "port"**, if the communication is enabled, you will have a "connected" message, if not, you can see time outs or other similar messages.

To test the connectivity:
1. Login in the Turbonomic server using command console (you can use turbo account as root privileges are not required)
2. Type **nc -vz "target ip address" "port"** and hit enter.
You can see the required port in the "requirements" section of each target in this site or in the official documentation: [Port Configuration](https://docs.turbonomic.com/docApp/doc/index.html?config=UG_Pnt#!/Latest/_Target_Configuration_Topics/TargetsAppendix_Port_Configuration.xml)


This is a sample of success connection:

![](https://github.com/lballesterosm/turbo_notes/blob/a53b3912882bdd253e334fdd63bd0b7b774fc285/images/Troubleshooting/connectivity_test_success.png)

This is a sample of failed connection:

![](https://github.com/lballesterosm/turbo_notes/blob/a53b3912882bdd253e334fdd63bd0b7b774fc285/images/Troubleshooting/connectivity_test_fail.png)




