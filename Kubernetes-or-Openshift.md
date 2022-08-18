To monitor Kubernetes or Openshift clusters you have to deploy 1 pod per cluster which is called KubeTurbo. The official documentation is in this site: [KubeTurbo](https://github.com/turbonomic/kubeturbo).
KubeTurbo has three deployment methods (Helm, YAML and Operator), in this guide i'll be describing only the YAML option.

If you want to deploy kubeturbo on Openshift 4.x+ for production, it's recommended use Operators: [KubeTurbo Operator](https://github.com/turbonomic/kubeturbo/wiki/OpenShift-Operator-Hub-Details)

## Requirements
Check all the requirements in this site: [Kubeturbo Requirements](https://github.com/turbonomic/kubeturbo/wiki/Prerequisites).

To use KubeTurbo you need at least the following requisites:
* Service Account with administrator rights on the Turbonomic platform.
* Cluster admin rights on the kubernetes or Openshift cluster to create objects such as service account, role, namespace, pod, etc.
* Communication through 443 TCP port from the Kubernetes cluster Worker nodes to the Turbonomic server IP address.

### Turbonomic Service Account

Create a user to connect to the Turbonomic platform

1. Login in the Turbonomic Web console with administrator rights
2. In the left side, click on Settings and then on User Management
3. Click on the New Local User button at right

![image](https://user-images.githubusercontent.com/61248571/181132928-1eeec6ca-d3d3-4a2e-a6d7-04bdd9e283f2.png)

4. In the New Local User windows, type:
> * Username: k8sturbo (or other name)
> * Password: "Some password you like"
> * Role: Site Administrator
5. Click on the Save User button

![image](https://user-images.githubusercontent.com/61248571/181133131-19974fda-fb1e-4456-8101-3d9ddca707b2.png)


### Prepare YAML files

Download the required YAML files. You will use these files to create:
* "turbo" namespace
* "turbo-user" service account on the turbo namespace
* A cluster admin Role Binding for the service account.
* KubeTurbo deployment

To download the YAML files:
In a command line console:

    mkdir kubeturbo
    
    cd kubeturbo
    
    wget https://raw.githubusercontent.com/turbonomic/kubeturbo/master/deploy/kubeturbo_yamls/step1_turbo_namespace.yaml
    
    wget https://raw.githubusercontent.com/turbonomic/kubeturbo/master/deploy/kubeturbo_yamls/step2_turbo_serviceAccount_sample.yaml
    
    wget https://raw.githubusercontent.com/turbonomic/kubeturbo/master/deploy/kubeturbo_yamls/step3_turbo_serviceAccountRoleBinding_admin_sample.yaml
    
    wget https://raw.githubusercontent.com/turbonomic/kubeturbo/master/deploy/kubeturbo_yamls/step4_turbo_configMap_sample.yaml
    
    wget https://raw.githubusercontent.com/turbonomic/kubeturbo/master/deploy/kubeturbo_yamls/step5_turbo_kubeturboDeploy.yaml

Modify the step4_turbo_configMap_sample.yaml file with your parameters

    vi step4_turbo_configMap_sample.yaml

Modify:
> * TurboServer: modify the IP address with the IP address of your Turbonomic server.
> * opsManagerUserName: k8sturbo
> * opsManagerPassword: "the k8sturbo password". Please consider using secrets for production deployments.
> * targetName: "the name of you kubernetes cluster, i.e: prod-web-banking"

![image](https://user-images.githubusercontent.com/61248571/181133937-2c5ff3a7-1b81-42c8-8ebf-725ffbd7adb4.png)

Modify the step5_turbo_kubeturboDeploy.yaml file with your Turbonomic version

    vi step5_turbo_kubeturboDeploy.yaml

![image](https://user-images.githubusercontent.com/61248571/181134079-eb0086e8-0e8c-4b34-a110-f91fcff54b78.png)


Execute the following commands

    kubectl apply -f step1_turbo_namespace.yaml
    kubectl -n turbo apply -f step2_turbo_serviceAccount_sample.yaml
    kubectl -n turbo apply -f step3_turbo_serviceAccountRoleBinding_admin_sample.yaml 
    kubectl -n turbo apply -f step4_turbo_configMap_sample.yaml
    kubectl -n turbo apply -f step5_turbo_kubeturboDeploy.yaml

to monitor the deployment process, execute kubectl -n turbo get pods -w
![image](https://user-images.githubusercontent.com/61248571/181134525-da2f9d76-9ad9-4683-b7fd-8ab8a79bb7d1.png)

At the end of the process, you will see something like this:
![image](https://user-images.githubusercontent.com/61248571/181134565-c9239b34-bdfa-4d10-a44a-c988c2186589.png)

After few seconds, you can see the new target on the Turbonomic web console.

![image](https://user-images.githubusercontent.com/61248571/181146728-cfe067c4-b2ae-4922-bb2b-a8baf451944a.png)


## Troubleshooting

If the validation process fail, you can see this link: [Troubleshooting](https://github.com/lballesterosm/turbo_notes/wiki/Troubleshooting)


