# ACM3CreateTestEnv

This is the third step in our workflow. The purpose of this job template is to create all the systems that we will use to test the code that we are publishing. The job template calls the CreateHostFromHostGroup.yml playbook. This playbook makes use of the Satellite system provisioning capability to create each of the hosts that we have defined. 

This step requires that you have a Satellite (or Foreman) server properly configured to provision systems using a compute resource. Our sample code assumes that the compute resource is a vmware hypervisor. We used this compute resource as it is still the most common hypervisor in enterprise deployments. We are simply referencing a satellite Hostgroup code for our system provisioning, so the configuration really independent of the hypervisor used and can even deploy on bare metal. The only code that relies on vmware specifically is the snapshot code that runs in the next step and the last step in the workflow. It is mentioned here because this is where we are specifying the compute resource used to deploy the test servers.

The CreateHostFromHostGroup play can perform the following tasks:
- deploy a bare metal or virtual host from a hostgroup 
- given search criteria, find a discovered bare metal host that meets the criteria and deploy it
- given a compute profile and compute resource, build a network boot provisioned VM
- given a compute profile and compute resource that specifies an image, provision an image based VM
- restarts the host to initiate the build of the VM or bare metal host

As you can see, the play can provide more features that we use in this example.

The variables used in this provisioning are defined in the test_hostlist.yml file. See the yaml file for the list of search variables and other values that we can provide. We override these values in an inventory within the ansible automation controller configuration. The variables in the configuration correspond to the host specific variables that are required to provision a host using the redhat.satellite collection's host module. As mentioned previously the satellite specific variables are stored in sat_server.yml file. A MAC address is required - we are providing the generic vmware mac. If you provide ff:ff:ff:ff:ff:ff with Baremetal as the compute resource, the play will use your search criteria to find a suitable discovered host, otherwise specify the specific MAC addresses of your bare metal test hosts in your satellite discovered host inventory.

### Sample hostlist
hostlist:
  - fqdn: "testjboss.parmstrong.ca"
    hostgroup: "baseRHEL8/JBossSOE"
    kickstart_repository: "Red Hat Enterprise Linux 8 for x86_64 - BaseOS Kickstart 8.5"
    compute_resource: "vcenter.parmstrong.ca"
    compute_profile: "2-Medium"
    mac: "00:50:56:ff:ff:ff"
    dhostname: ""
  - fqdn: "testlamp.parmstrong.ca"
    hostgroup: "baseRHEL8"
    kickstart_repository: "Red Hat Enterprise Linux 8 for x86_64 - BaseOS Kickstart 8.5"
    compute_resource: "vcenter.parmstrong.ca"
    compute_profile: "2-Medium"
    mac: "00:50:56:ff:ff:ff"
    dhostname: ""

### More on Provisioning with Satellite