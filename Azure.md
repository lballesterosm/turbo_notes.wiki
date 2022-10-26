# To add Azure as target
Adding Azure as target makes possible to obtain recommendations about the infrastructure and the costs. It strongly recommended to add Enterprise Agreement as target as well.

## Requirements
To add Azure as target, you need to complete the following requisites:
* To have administrator credentials over the Azure Subscriptions.
* Administrator access over Turbonomic platform.
* Communication through 80, 443 TCP port bidirectional from Turbonomic server to Internet or specific Azure URLs:
> * ratecard.azure-api.net
> * management.core.windows.net
> * management.azure.com
> * login.microsoftonline.com
> * ratecard.blob.core.windows.net
> * api.loganalytics.io
> * consumption.azure.com


## Get the tenant ID:
1. Login to the Azure portal
2. Click on the up-right gear
3. Get the directory ID value and save it.

![](https://github.com/lballesterosm/turbo_notes/blob/765b2b2a163adebb0f927be00a737253ec349dc3/images/Azure/01_DirectoryID.jpg)

## App registration creation
1. Go to Azure Active Directory
2. Click on App Registration

![](https://github.com/lballesterosm/turbo_notes/blob/765b2b2a163adebb0f927be00a737253ec349dc3/images/Azure/02_App_Registrations.jpg)

3. Click on **New Registration** and create **turbonomic** (or any other name)
4. In the **Overview** window, get the Directory (tenant) ID and Application (client) ID

![](https://github.com/lballesterosm/turbo_notes/blob/765b2b2a163adebb0f927be00a737253ec349dc3/images/Azure/03_Turbonomic_registration.jpg)

5. On the right, click on **Add a certificate or secret**
![](https://github.com/lballesterosm/turbo_notes/blob/765b2b2a163adebb0f927be00a737253ec349dc3/images/Azure/03_Turbonomic_registration_b.jpg)

6. Click on **New client secret**
7. Type the name "turbonomic access" (or any other name)
8. Set the expiration time (6 months is the default duration)
![](https://github.com/lballesterosm/turbo_notes/blob/765b2b2a163adebb0f927be00a737253ec349dc3/images/Azure/04_Client_Secret.jpg)

9. Copy the secret ID value. **Important: You can see this value only this time, after you close the page, you cannot view it again.**

![](https://github.com/lballesterosm/turbo_notes/blob/765b2b2a163adebb0f927be00a737253ec349dc3/images/Azure/05_SecretID_Value.jpg)

## Add permissions to the subscription
1. In the Azure portal, go to **home**
2. Click en the **Subscriptions** icon
3. In the Subscriptions page, click on the name of the subscription where you want to give access. (In this case: **Visual Studio Ultimate con MSDN**)

![](https://github.com/lballesterosm/turbo_notes/blob/765b2b2a163adebb0f927be00a737253ec349dc3/images/Azure/06_Subscription_list.jpg)

4. In the left side, click on **Access Control**

![](https://github.com/lballesterosm/turbo_notes/blob/765b2b2a163adebb0f927be00a737253ec349dc3/images/Azure/07_Subscription_Access_Control.jpg)

5. In the **Grant access to this resources** box, Click on **Add role assignment**

![](https://github.com/lballesterosm/turbo_notes/blob/765b2b2a163adebb0f927be00a737253ec349dc3/images/Azure/08_Subscription_Role_Assignement.jpg)

6. In the **Add role assignment**, click on the contributor or reader role, and click Next. **Note:** If you want to use Turbonomic automation capabilities, Contributor role is required, but if you only want to use the analysis and recommendations features, reader works well.

![](https://github.com/lballesterosm/turbo_notes/blob/69ccea9d42866432f14aa15cdbe4c9b17596fce8/images/Azure/09_Add_role_assignment.jpg)

7. In the members tab, click on **select members**, and in the right side, search for tubonomic and clic **select**

![](https://github.com/lballesterosm/turbo_notes/blob/69ccea9d42866432f14aa15cdbe4c9b17596fce8/images/Azure/10_Add_role_assignment_member.jpg)
 
8. At the bottom, click on **Review + assign** button.

# Turbonomic Azure target configuration
To add Azure as target on Turbonomic portal:

1. Login to the Turbonomic portal, using admin credentials.
2. In the left side, click on **Settings**

![](https://github.com/lballesterosm/turbo_notes/blob/586dcac3f59315e356bd7010ce913536d8065e72/images/Azure/11_Turbonomic_Settings.jpg)

3. In the **Turbonomic Settings Windows**, clic on **Target Configuration**

![](https://github.com/lballesterosm/turbo_notes/blob/586dcac3f59315e356bd7010ce913536d8065e72/images/Azure/12_Turbonomic_Settings_Window.jpg)

4. At top-right, click on **New Target** button
5. In the **Choose Target Category**, click on Public Cloud

![](https://github.com/lballesterosm/turbo_notes/blob/586dcac3f59315e356bd7010ce913536d8065e72/images/Azure/13_Turbonomic_Target_list.jpg)

6. In the **Choose Target Type** windows, click on **Azure Service Principal**

![](https://github.com/lballesterosm/turbo_notes/blob/586dcac3f59315e356bd7010ce913536d8065e72/images/Azure/14_Turbonomic_Target_Type.jpg)

7. Enter the tenantID, clientID and the key, generated before.

![](https://github.com/lballesterosm/turbo_notes/blob/586dcac3f59315e356bd7010ce913536d8065e72/images/Azure/14_Turbonomic_Azure_Target_Configuration.jpg)


8. Wait until the validation process ends (green bar in the left) or check for errors (clicking in the arrow at the right). In case you need to edit/change this target, you can click on the name of the target and you will see the target configuration again.

![](https://github.com/lballesterosm/turbo_notes/blob/586dcac3f59315e356bd7010ce913536d8065e72/images/Azure/15_Turbonomic_Azure_Target_Validation.jpg)


## Enterprise Agreement
Adding the Azure Enterprise Agreement allows you to get and analyze information about special prices and reserved instances. This improves the analysis 


## Troubleshooting

If the validation process fail, you can see this link: [Troubleshooting](https://github.com/lballesterosm/turbo_notes/wiki/Troubleshooting)
