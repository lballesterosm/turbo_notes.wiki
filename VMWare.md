## Requirements
To add a vCenter cluster as target, you need to complete the following requisites:

* Administrator credentials on the vCenter cluster.
* Administrator access over Turbonomic platform.
* Communication through 80, 443 TCP (for monitoring), 7443, 10443 TCP (for tags), 88 TCP (for kubernetes) ports bidirectional from Turbonomic server to vCenter IP address.

## Service account
In case that you want to use a service account for the Turbonomic target, that account needs these permissions.

![](https://github.com/lballesterosm/turbo_notes/blob/1b7afc4f63d4c9dceca79053a796f2993402c7f4/images/vCenter/01_user_permissions_required.png)

**To create the service account:**


