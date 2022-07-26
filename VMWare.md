## Requirements
To add a vCenter cluster as target, you need to complete the following requisites:

* Administrator credentials on the vCenter cluster.
* Administrator access over Turbonomic platform.
* Communication through 80, 443 TCP (for monitoring), 7443, 10443 TCP (for tags), 88 TCP (for kubernetes) ports **bidirectional** from Turbonomic server to vCenter IP address.

## Service account
In case that you want to use a service account for the Turbonomic target, that account needs these permissions.

To monitor usage and obtain recommendations, you need at least the three first rights, **Read-only for all entity types and Browse Datastore permissions**.

![](https://github.com/lballesterosm/turbo_notes/blob/1b7afc4f63d4c9dceca79053a796f2993402c7f4/images/vCenter/01_user_permissions_required.png)


**VMWare target configuration**
Once you have the service account, it's time to configure your target in Turbonomic.
You have to repeat this process for each vCenter.

1. Login to the Turbonomic portal, using admin credentials.
2. In the left side, click on **Settings**

![](https://github.com/lballesterosm/turbo_notes/blob/586dcac3f59315e356bd7010ce913536d8065e72/images/Azure/11_Turbonomic_Settings.jpg)

3. In the **Turbonomic Settings Windows**, click on **Target Configuration**

![](https://github.com/lballesterosm/turbo_notes/blob/586dcac3f59315e356bd7010ce913536d8065e72/images/Azure/12_Turbonomic_Settings_Window.jpg)

4. At top-right, click on **New Target** button
5. In the **Choose Target Category**, click on **Hypervisor**



![](https://github.com/lballesterosm/turbo_notes/blob/09b620e1943dbb9f47110d36e8f25a117fc8601d/images/vCenter/Turbonomic_Target_list.jpg)

6. In the **Choose Target Type** windows, click on **vCenter**

![](https://github.com/lballesterosm/turbo_notes/blob/09b620e1943dbb9f47110d36e8f25a117fc8601d/images/vCenter/Target_type.png)

7. Enter the IP address or FQDN for the vCenter cluster, username and password, generated before. If your vSphere version is 6.5RU3+, it's recommended to mark **Enable guest metrics (vSphere 6.5RU+)**, and click **ADD**.

![](https://github.com/lballesterosm/turbo_notes/blob/09b620e1943dbb9f47110d36e8f25a117fc8601d/images/vCenter/vCenter_Target_Configuration.png)


8. Wait until the validation process ends (green bar in the left) or check for errors (clicking in the arrow at the right). In case you need to edit/change this target, you can click on the name of the target and you will see the target configuration again.

![](https://github.com/lballesterosm/turbo_notes/blob/09b620e1943dbb9f47110d36e8f25a117fc8601d/images/vCenter/vCenter_Target_Validation.png)


## Troubleshooting

If the validation process fail, you can see this link: [Troubleshooting](https://github.com/lballesterosm/turbo_notes/wiki/Troubleshooting)
