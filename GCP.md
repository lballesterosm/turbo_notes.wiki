# Working Progress....

## Requirements
To add GCP as target, you need to complete the following requisites:
* Administrator rights on the GCP portal/Organisation.
* Administrator access on Turbonomic platform.
* Communication through 80, 443 TCP port bidirectional from Turbonomic server to Internet or specific GCP URLs:
> * 



## Configuration on GCP
### API Enablement
1. Login on the GCP portal with administrator rights.
2. Select a project in the combo box.
3. In the left side, click on **APIs and services** and then on **Library**.
4. On the search box type **Cloud Resource Management API**
5. Click on the **Enable** button
6. Repeat the process for:
> * Compute Engine API
> * Cloud Billing API
> * BigQuery Data Transfer API

### Service Account
1. Login on the GCP portal with administrator rights.
2. Select a project in the combo box.
3. In the left side, click on **IAM & Admin** and then click on **Service Account**.
4. In the **Service account name** type **svc-turbonomic** and then click in **Done**.

> **Important**

> Copy the email address of the service account, as we will need that in a later step.


5.  Click on the Service Account email address, click the KEYS tab, Add Key, select JSON, click CREATE

> **Important:** 

> This will automatically download a JSON file to your system.  We will need this in a later step for targeting

### Custom Role
1. Login on the GCP portal with administrator rights.
2. Select a project in the combo box.
3. In the left side, click on **IAM & Admin** and then click on **Roles**.




