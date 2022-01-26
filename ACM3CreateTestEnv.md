# ACM3CreateTestEnv

This is the third step in our workflow. The purpose of this job template is to create all the systems that we will use to test the code that we are publishing. The job template calls the CreateHostFromHostGroup.yml playbook. This playbook makes use of the Satellite system provisioning capability to create each of the hosts that we have defined. 

The play requires that you have a Satellite (or Foreman) server properly configured to provision systems using a hostgroup and a compute resource. We are simply referencing a satellite hostgroup for system provisioning. The play supports any compute resource that satellite can deploy to and can deploy bare metal systems. The sample configuration variables assume that the compute resource is a vmware hypervisor. We used this compute resource as it is still the most common hypervisor in enterprise deployments. The only code that relies on vmware specifically are the snapshot plays that run in the ACM4CreateSnaps and ACM7DeleteSnaps steps in the workflow. These steps can be omitted or you can replace the existing plays with snapshot plays specific to your environment.

The CreateHostFromHostGroup play can perform the following tasks:
- deploy a bare metal, virtual machine, or instance from a hostgroup 
- given search criteria, find a discovered bare metal host that meets the criteria and deploy it
- given a compute profile and compute resource, build a network boot provisioned VM
- given a compute profile and compute resource that specifies an image, provision an image based VM
- restarts the host to initiate the build of the VM or bare metal host

As you can see, the play can provide more features that we use in this example.

The variables used in this provisioning are defined in the test_hostlist.yml file. See the yaml file for the list of search variables and other values that we can provide. We override these values in an inventory within the ansible automation controller configuration. The variables in the configuration correspond to the host specific variables that are required to provision a host using the redhat.satellite collection's host module. As mentioned previously the satellite specific variables are stored in sat_server.yml file. A MAC address is required - we are providing the generic vmware mac. If you provide ff:ff:ff:ff:ff:ff with Baremetal as the compute resource, the play will use your search criteria to find a suitable discovered host, otherwise specify the specific MAC addresses of your bare metal test hosts in your satellite discovered host inventory.

### Sample hostlist
```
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
```

### Ansible Job Template Configuration Values   

Name: ACM3CreateTestEnv  
Description: Step 3 - Create the test systems using Satellite provisioning  
Job Type: Run  
Inventory: ACMTestContent  
Project: AutomatingContentManagement  
Execution Environment: default  
Limit: JBoss:LAMP:WordPress  
Playbook: CreateHostFromHostGroup.yml  
Enabled Options: Privilege Escalation  
Credentials:   
SSH:default   
Vault:ACM_vault  
Variables:  
- none

### More on Provisioning with Satellite

The code in this repo assumes that you have configured system provisioning in Satellite. Provisioning setup for Satellite is beyond the scope of this discussion. At minimum you will need to have configured:
- content management configuration including life cycle environments, content views and composite content views
- activation keys for the subscriptions and content access
- installation media, partition tables, operating systems and architectures
- domains and subnets
- and compute resources

In other words, if you can successfully deploy a new system from your Satellite using a hostgroup, the CreateTestEnv code in the repository should work for you with the proper variables assigned. If you have not yet configured your satellite for provisioning, please see the [Red Hat Satellite Provisioning Guide](https://access.redhat.com/documentation/en-us/red_hat_satellite/6.10/html/provisioning_guide/index)