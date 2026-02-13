# Configure Supervisor
## Versions
* VCF 9.0


## References
* [vSphere Supervisor Platform](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-0/vsphere-supervisor-installation-and-configuration.html)

## Deployment Procedure

### 1. Login to vCenter
Login to vCenter with an account with administrator privileges. The account can either be local, or in VCF SSO. 

**Note**. For this lab, use the _'administrator@vsphere.local'_ account.

<details>
<summary>Images</summary>

![vSphere login with VCF SSO](images/img_1.png "vSphere Login")

</details>
<br>
<br>

### 2. Select Supervisor Management
From the main vCenter page, open the manu, and select **Supervisor Management**. On the Supervisor Management page, select **New Namespace**.

<details>
<summary>Images</summary>

![vSphere Supervisor Management](images/img_2.png "Supervisor Management")

![Adding a new supervisor namespace](images/img_3.png "New Namespace")
</details>
<br>
<br>

### 3. Create New Supervisor Namespace
On the Create Namespace window
1. On the **location** tab, select the available supervisor
2. On the **configuration** tab, enter a DNS compliant name and select the **wcp-workload-vds01-mgmt-01a** network.
3. On the **Add Zones** tab, select an available zone.
4. On the **Review** tab, ensure the information is correct, then click **Finish**.

Note. This step assumes the Supervisor Management is already deployed and configure.

<details>
<summary>Images</summary>

![vSphere add supervisor namespace - location](images/img_4.png "Location")

![vSphere add supervisor namespace - configuration](images/img_5.png "Configuration")

![vSphere add supervisor namespace - add zones](images/img_6.png "Add zones")

![vSphere add supervisor namespace - review](images/img_7.png "Review")

![vSphere add supervisor namespace - success](images/img_8.png "Success")
</details>
<br>
<br>


### 4. Configure Supervisor Namespace
In this step, we configure the new namespace with a minimal set of default options. Depending on the use case or environment, different or additional options may be required. 

1. Under **Namespaces**, select the new namespace.
2. On the new namespace summary page, locate the **Storage** panel, then select **Add Storage**.
3. In the **Select Storage Policies** window, select the **wcp-storage** policy.
4. Back on the new namespace summary page, the **Storage** panel should now indicate the selected storage policies.
5. On the new namespace summary page, locate the **VM Service** panel, then select **Add VM Class**.
6. In the **Add VM Class** window, select the following VM classes.
   * **best-effort-large**
   * **best-effort-small*![img.png](img.png)*
7. Back on the new namespace summary page, the **VM Class** panel should indicate the number of associated VM Classes.

<details>
<summary>Images</summary>

![vSphere Supervisor New Namespace](images/img_9.png "New Namespace")

![New namespace summary storage](images/img_10.png "Summary Storage")

![New namespace select storage policies](images/img_11.png "Select Storage Policies")

![New namespace summary storage with policies](images/img_12.png "Storage Policies")

![New namespace summary vm service](images/img_13.png "Summary VM Service")

![New namespace vm service add VM classes](images/img_14.png "Add VM Class")

![New namespace summary VM class with classes](images/img_15.png "VM Service")
</details>
<br>
<br>

### 5. Assign Permissions (Optional)

**Note**. This step is not required for this lab. The information is provided to demonstrate the basic steps required when creating a namespace for an unprivileged user or group.

If the user managing the namespace are not part of the administrators group, it is necessary to add them to the newly created namespace with the "Namespace Owner" role to allow them to deploy VKS clusters.

1. On the new namespace, select the permissions tab.
2. On the **Add Permission** window
   * Select the Domain
   * Select the user or group
   * Assign the **Namespace Owner** role
   * Select **Propagate to Children**
3. Ensure the user/group is listed in the permissions with the correct role.

<details>
<summary>Images</summary>

![New namespace permissions](images/img_16.png "Namespace Permissions")

![New namespace permissions add permissions](images/img_17.png "Add Permission")

![New namespace permissions with new user/group](images/img_18.png "Namespace Permissions with new user/group")
</details>
<br>
<br>