## Requirements
To add a vCenter cluster as target, you need to complete the following requisites:

* Administrator credentials on the vCenter cluster.
* Administrator access over Turbonomic platform.
* Communication through 80, 443 TCP (for monitoring), 7443, 10443 TCP (for tags), 88 TCP (for kubernetes) ports bidirectional from Turbonomic server to vCenter IP address.

## Service account
In case that you want to use a service account for the Turbonomic target, that account needs these permissions.


**To create the service account:**


