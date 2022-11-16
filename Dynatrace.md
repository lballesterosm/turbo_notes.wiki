# To add Dynatrace as target
Adding Dynatrace as target makes possible to obtain recommendations from the application level and its performance.

## Requirements
To add Dynatrace as target, you need to complete the following requisites:
* Administrator credentials on the Dynatrace.
* Dynatrace capturing information on the same infrastructure as Turbonomic.
* SaaS or On-premises Dynatrace.
* Administrator access over Turbonomic platform.
* Communication through 80, 443 TCP port from Turbonomic server to Dynatrace.
* Enable API access on Dynatrace


## Dynatrace API access configuration:
1. Login to the Dynatrace portal
2. in the left side click on Manage and then on Access Tokens

![image](https://user-images.githubusercontent.com/61248571/202277913-3d845afc-c77f-40c0-a04e-9196f2f7e05e.png)

3. In the access tokens page, click on the **Generate new token button** (at the right side).

![image](https://user-images.githubusercontent.com/61248571/202278193-d6c41d1e-add5-4eba-9f70-7da3be4e0388.png)

4. In the name box type **turbonomic**
5. In the search box type **Read metrics** and then mark it.
![image](https://user-images.githubusercontent.com/61248571/202278540-cc6eb260-379c-4133-a0f3-ed6b79ac9964.png)

6. In the search box type **Access problem and event feed, metrics, and topology** and then mark it.
![image](https://user-images.githubusercontent.com/61248571/202278930-a5437e64-3ffb-46dc-96de-48e0cf594c73.png)

7. click on the **Generate token** button



# Turbonomic Dynatrace target configuration
To add Dynatrace as target on Turbonomic portal:

1. Login to the Turbonomic portal, using admin credentials.
2. In the left side, click on **Settings**

![](https://github.com/lballesterosm/turbo_notes/blob/586dcac3f59315e356bd7010ce913536d8065e72/images/Azure/11_Turbonomic_Settings.jpg)

3. In the **Turbonomic Settings Windows**, clic on **Target Configuration**

![](https://github.com/lballesterosm/turbo_notes/blob/586dcac3f59315e356bd7010ce913536d8065e72/images/Azure/12_Turbonomic_Settings_Window.jpg)

4. At top-right, click on **New Target** button
5. In the **Choose Target Category**, click on Public Cloud

![](https://github.com/lballesterosm/turbo_notes/blob/586dcac3f59315e356bd7010ce913536d8065e72/images/Azure/13_Turbonomic_Target_list.jpg)

6. In the **Choose Target Type** windows, click on **Applications and Database**

![image](https://user-images.githubusercontent.com/61248571/202281011-3c052ae4-91ac-442e-bfb9-5c3cbeffbfac.png)

7. Enter the dns name or ip address of dynatrace and the api token value.

![image](https://user-images.githubusercontent.com/61248571/202281393-c2e87194-57bd-4855-8003-f18cf42f1a66.png)


8. Wait until the validation process ends (green bar in the left) or check for errors (clicking in the arrow at the right). In case you need to edit/change this target, you can click on the name of the target and you will see the target configuration again.



## Troubleshooting

If the validation process fail, you can see this link: [Troubleshooting](https://github.com/lballesterosm/turbo_notes/wiki/Troubleshooting)