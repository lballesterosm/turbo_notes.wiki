## Requirements
To add AWS as target, you need to complete the following requisites:
* Administrator credentials on the AWS portal.
* Administrator access on Turbonomic platform.
* Communication through 80, 443 TCP port bidirectional from Turbonomic server to Internet or specific AWS URLs:
> * autoscaling.{region-id}.amazonaws.com
> * {bucket-name}.s3.{region-containing-report}.amazonaws.com
> * monitoring.{region-id}.amazonaws.com
> * events.{region-id}.amazonaws.com
> * logs.{region-id}.amazonaws.com
> * ce.us-east-1.amazonaws.com
> * ec2.{region-id}.amazonaws.com
> * elasticloadbalancing.{region-id}.amazonaws.com
> * iam.amazonaws.com
> * organizations.{region-id}.amazonaws.com
> * pi.{region-id}.amazonaws.com
> * pricing.us-east-1.amazonaws.com
> * rds.{region-id}.amazonaws.com
> * resource-groups.{region-id}.amazonaws.com
> * savingsplans.amazonaws.com
> * servicecatalog.{region-id}.amazonaws.com
> * s3.{region-id}.amazonaws.com
> * storagegateway.{region-id}.amazonaws.com


# To add AWS as target
1. Login to the AWS portal
2. In the **Search** box, look for **IAM**.
3. In the left side, click on **Users**

![](https://github.com/lballesterosm/turbo_notes/blob/03e0e741ac3d6fc76db3f240cae7e3df1674ce70/images/AWS/01_AWS_IAM.png)

4. Create a turbonomic user, marking **Access key - Programmatic access** option.

![](https://github.com/lballesterosm/turbo_notes/blob/03e0e741ac3d6fc76db3f240cae7e3df1674ce70/images/AWS/02_Set_User_Details.png)

5. In the **Set permissions** window, click on **Attach existing policies directly** and click on **AdministratorAccess**.

![](https://github.com/lballesterosm/turbo_notes/blob/03e0e741ac3d6fc76db3f240cae7e3df1674ce70/images/AWS/03_User_permissions.png)

6. In the **Add users** window , save the **Access key ID** and the **Secret access key** values.

![](https://github.com/lballesterosm/turbo_notes/blob/03e0e741ac3d6fc76db3f240cae7e3df1674ce70/images/AWS/04_Access_key.png)

# Turbonomic AWS target configuration
To add AWS as target on the Turbonomic portal:

1. Login to the Turbonomic portal, using admin credentials.
2. In the left side, click on **Settings**

![](https://github.com/lballesterosm/turbo_notes/blob/586dcac3f59315e356bd7010ce913536d8065e72/images/Azure/11_Turbonomic_Settings.jpg)

3. In the **Turbonomic Settings Windows**, click on **Target Configuration**

![](https://github.com/lballesterosm/turbo_notes/blob/586dcac3f59315e356bd7010ce913536d8065e72/images/Azure/12_Turbonomic_Settings_Window.jpg)

4. At top-right, click on **New Target** button
5. In the **Choose Target Category**, click on **Public Cloud**

![](https://github.com/lballesterosm/turbo_notes/blob/586dcac3f59315e356bd7010ce913536d8065e72/images/Azure/13_Turbonomic_Target_list.jpg)

6. In the **Choose Target Type** windows, click on **AWS**

![](https://github.com/lballesterosm/turbo_notes/blob/03e0e741ac3d6fc76db3f240cae7e3df1674ce70/images/AWS/05_AWS_Target.png)

7. Enter the **Target name**, **access key** and **secret access key**, generated before and click in the **Add** button.

![](https://github.com/lballesterosm/turbo_notes/blob/03e0e741ac3d6fc76db3f240cae7e3df1674ce70/images/AWS/06_Turbonomic_AWS_Target_Configuration.png)


8. Wait until the validation process ends (green bar in the left) or check for errors (clicking in the arrow at the right). In case you need to edit/change this target, you can click on the name of the target and you will see the target configuration again.

![](https://github.com/lballesterosm/turbo_notes/blob/03e0e741ac3d6fc76db3f240cae7e3df1674ce70/images/AWS/07_Turbonomic_AWS_Target_Validation.png)



## Troubleshooting

If the validation process fail, you can see this link: [Troubleshooting](https://github.com/lballesterosm/turbo_notes/wiki/Troubleshooting)







