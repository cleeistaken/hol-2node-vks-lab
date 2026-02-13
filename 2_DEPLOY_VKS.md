# VKS Deployment
## Versions
* vSphere Kubernetes 3.6.0 / VKR 1.35.0

## References
* [Command line tool (kubectl)](https://kubernetes.io/docs/reference/kubectl/)
* [Installing and Using VCF CLI v9.0](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-0/building-your-cloud-applications/getting-started-with-the-tools-for-building-applications/installing-and-using-vcf-cli-v9.html)
* [Add-on Packages for VKS (e.g. cert-manager)](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vsphere-supervisor-services-and-standalone-components/latest/managing-vsphere-kuberenetes-service-clusters-and-workloads/managing-add-ons-in-vks-clusters.html)

## Requirements
### Linux CLI Tools

**Note**. The CLI tools are installed on the lab system. The information here is provided as a reference. 

* [kubectl cli v1.35](https://dl.k8s.io/release/v1.35.0/bin/linux/amd64/kubectl)
* [vcf cli v9.0.1](https://packages.broadcom.com/artifactory/vcf-distro/vcf-cli/linux/amd64/v9.0.1/)
* [helm cli v4.1.1](https://get.helm.sh/helm-v4.1.1-linux-amd64.tar.gz)

### Required vSphere Steps
These steps require access to vCenter and typically handled by an infrastructure administrator.

1. In WCP, the supervisor namespace is created
   * _my-supervisor-namespace_
2. Storage policy added to supervisor namespace
   * _wcp-storage_
3. Add VM classes to supervisor namespace
   * _best-effort-small_
   * _best-effort-large_

**Note**: We are using the previous storage policies and VM classes as an example and based on the resources available in this lab. 


## Deployment Procedure

### 1. Set environment variables
To facilitate the creation of multiple deployments in different environments we create and use variables throughout this sample deployment procedure.
```bash
# These reference entities in the environment
export VCENTER_IP="vc-mgmt-a.site-a.vcf.lab"
export SUPERVISOR_IP="10.1.7.2"          
export SUPERVISOR_USERNAME="administrator@vsphere.local"
export SUPERVISOR_NAMESPACE_NAME="my-supervisor-namespace"

# These reference entities that will be created
export SUPERVISOR_CONTEXT="my-supervisor-ctx"
export CLUSTER_NAME="my-vks"
export CLUSTER_CONTEXT="my-vks-ctx"
export CLUSTER_NAMESPACE_NAME="my-vks-ns"
```
<br>
<br>


### 2. Clean kubectl and vcf configs
**Note**. This step is not required for this lab. It is provided as a reference or for troubleshooting purposes. If this command is run, the VCF contexts will need to be recreated.

```shell
rm ~/.kube/config
rm -rf ~/.config/vcf/
```
<br>
<br>


### 3. Install vCenter certificates 
**Note**: This step is not required for this lab and only provided as a reference. Running this command multiple times does not have a detrimental effect and the update command will simply report that no new certificates have been added if the certificate is already present.

This step simplifies communication with the vCenter and eliminates the need to add the ```--insecure-skip-tls-verify``` flag.

```shell
# Get vCenter certs & install
# Download the zip file to /tmp using curl (insecure mode required)
curl -k -fsSL -o /tmp/vccert.zip https://${VCENTER_IP}/certs/download.zip

# Unzip and copy to SSL directory
unzip /tmp/vccert.zip -d /tmp
sudo cp /tmp/certs/lin/* /etc/ssl/certs

# Update system certs
sudo update-ca-certificates
```
<br>
<br>


### 4. Create supervisor context 
```bash
vcf context create "$SUPERVISOR_CONTEXT" \
  --endpoint "$SUPERVISOR_IP" \
  --username "$SUPERVISOR_USERNAME"
```

<details>
<summary>Expected output</summary>

```bash
[i] Some initialization of the CLI is required.
[i] Lets set things up for you.  This will just take a few seconds.

[i] 
[i] Initialization done!
[i] ==
[i] Auth type vSphere SSO detected. Proceeding for authentication...
Provide Password: 

Logged in successfully.

You have access to the following contexts:
   my-supervisor-ctx
   my-supervisor-ctx:my-supervisor-namespace

If the namespace context you wish to use is not in this list, you may need to
refresh the context again, or contact your cluster administrator.

To change context, use `vcf context use <context_name>`
[ok] successfully created context: my-supervisor-ctx
[ok] successfully created context: my-supervisor-ctx:my-supervisor-namespace
```
</details>
<br>
<br>


### 6. Set supervisor context
```bash
vcf context use "$SUPERVISOR_CONTEXT":"$SUPERVISOR_NAMESPACE_NAME"
```

<details>
<summary>Expected output</summary>

```shell
[ok] Token is still active. Skipped the token refresh for context "my-supervisor-ctx:my-supervisor-namespace"
[i] Successfully activated context 'my-supervisor-ctx:my-supervisor-namespace' (Type: kubernetes) 
[i] Fetching recommended plugins for active context 'my-supervisor-ctx:my-supervisor-namespace'...
[i] No image repository override information was found
[ok] All recommended plugins are already installed and up-to-date. 
```
</details>
<br>
<br>


### 7. Create VKS cluster
In this step we create a VKS cluster as defined in vks.yaml. 
```bash
sed "s/cluster-vks/$CLUSTER_NAME/" vks.yaml | kubectl apply -f -
```

<details>
<summary>Expected output</summary>

```shell
cluster.cluster.x-k8s.io/my-vks created
```
</details>
<br>
<br>


### 8. Wait for VKS cluster creation
Wait until output shows "Available: True" 
```bash
kubectl get cluster "$CLUSTER_NAME" --watch
```

<details>
<summary>Expected output</summary>

```shell
NAME         CLUSTERCLASS             AVAILABLE   CP DESIRED   CP AVAILABLE   CP UP-TO-DATE   W DESIRED   W AVAILABLE   W UP-TO-DATE   PHASE         AGE   VERSION
my-vks   builtin-generic-v3.6.0   False       1            0              1               4           0             4              Provisioned   67s     v1.35.0+vmware.2
[...]
my-vks   builtin-generic-v3.6.0   False       1            1              1               4           3             4              Provisioned   3m18s   v1.35.0+vmware.2
my-vks   builtin-generic-v3.6.0   True        1            1              1               4           3             4              Provisioned   3m18s   v1.35.0+vmware.2
```
</details>
<br>
<br>


### 9. Connect to VKS cluster
```shell
vcf context create "$CLUSTER_CONTEXT" \
  --endpoint "$SUPERVISOR_IP" \
  --username "$SUPERVISOR_USERNAME" \
  --workload-cluster-namespace="$SUPERVISOR_NAMESPACE_NAME" \
  --workload-cluster-name="$CLUSTER_NAME" 
```

<details>
<summary>Expected output</summary>

```shell
[i] Logging in to Kubernetes cluster (my-vks) (my-supervisor-namespace)
[i] Successfully logged in to Kubernetes cluster 10.138.216.200

You have access to the following contexts:
    my-supervisor-namespace
    my-supervisor-namespace:my-vks

If the namespace context you wish to use is not in this list, you may need to
refresh the context again, or contact your cluster administrator.
 
To change context, use `vcf context use <context_name>`
[ok] successfully created context: my-supervisor-namespace
[ok] successfully created context: my-supervisor-namespace:my-vks
```
</details>
<br>
<br>


### 10. Set VKS Cluster Context
```bash
vcf context use "$CLUSTER_CONTEXT":"$CLUSTER_NAME"
```

<details>
<summary>Expected output</summary>

```shell
[ok] Token is still active. Skipped the token refresh for context "my-supervisor-namespace:my-vks"
[i] Successfully activated context 'my-supervisor-namespace:my-vks' (Type: kubernetes) 
[i] Fetching recommended plugins for active context
```
</details>
<details>
<summary>Test Command: Get nodes</summary>

```shell
# Get Nodes
kubectl get nodes -o wide

# Expected output: 
NAME                                       STATUS   ROLES           AGE   VERSION            INTERNAL-IP   EXTERNAL-IP   OS-IMAGE             KERNEL-VERSION     CONTAINER-RUNTIME
my-vks-node-pool-1-8jzgf-bhrz2-vmnw7   Ready    <none>          36m   v1.35.0+vmware.2   172.26.0.5    <none>        Ubuntu 24.04.3 LTS   6.17.0-14-generic   containerd://2.2.1+vmware.2-fips
my-vks-node-pool-2-zd45h-59jlx-mrr64   Ready    <none>          36m   v1.35.0+vmware.2   172.26.0.6    <none>        Ubuntu 24.04.3 LTS   6.17.0-14-generic   containerd://2.2.1+vmware.2-fips
f5-vks-trdx9-gmtbm                     Ready    control-plane   38m   v1.35.0+vmware.2   172.26.0.3    <none>        Ubuntu 24.04.3 LTS   6.17.0-14-generic   containerd://2.2.1+vmware.2-fips

```
</details>
<br>
<br>

### 11. (Optional) Create Secret with Docker.io Credentials
May be required if the deployment hits errors about the site hitting image pull limits.
```bash
# Create secret with Docker login credentials in Kubernetes
kubectl create secret docker-registry regcred \
  --docker-server=docker.io \
  --docker-username=<docker_username> \
  --docker-password=<docker_password> \
  --docker-email=<docker_email> 
  --namespace=$CLUSTER_NAMESPACE_NAME

# Automatically use credentials for all pods in namespace 
kubectl patch serviceaccount default \
  -p '{"imagePullSecrets": [{"name": "regcred"}]}'
```


## Cleanup Procedure

```shell
# Switch to supervisor context 
vcf context use "$SUPERVISOR_CONTEXT":"$SUPERVISOR_NAMESPACE_NAME"

# Delete VKS cluster
kubectl delete cluster "$CLUSTER_NAME"
```


## Troubleshooting

### Useful Commands
```shell
# List all
kubectl get all

# Get detailed pod information
kubectl get pods -o wide

# Get container logs
kubectl logs -f <container name>

# Get all services
kubectl get svc

# Expose a service
kubectl expose service <service_name>  --type=LoadBalancer --name=<service_name>-external

# Get the external IP
kubectl get svc <service_name>-external

# Get TKR releases
kubectl get tkr -l '!kubernetes.vmware.com/kubernetesrelease'

# Get TKR releaase specs
# e.g. kubectl get tkr 'v1.34.1---vmware.1-vkr.4' -o yaml
kubectl get tkr TKR_NAME -o yaml  
```


