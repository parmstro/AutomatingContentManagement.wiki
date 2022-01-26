# ACM2PromoteToDev

This job template is the second job in the workflow. It is used to promote the content views and composite content views published in the first step to the Satellite life cycle environment that you first use to test the OS code. 

The cvpromotor role performs the following tasks:
- promote the configured content views from the source life cycle environment to the target life cycle environment
- promote the configured composite content views from the source life cycle environment to the target life cycle environment

In our step 2, the source is the Library and the target is called SOE_Development. We override the appropriate variables in the 'variables' section of our job template on ansible automation platform controller. This is a relatively quick running job taking just over a minute to run in my environment. 

If your execution environment for your jobs does not contain a certificate for the https connection to your satellite, you can set sat_validate_certs = false, as below. 

The current_lce variable sets the life cycle environment (lce) that is the source of our content views
The target_lce variable sets the life cycle environment that we will be promoting our content views to
The target_lce variable can be specified as a list to promote to more than one environment at a time. This is beneficial if you have complex life cycle promotion paths in Satellite with forking OS and App development paths. As an example, I may want to make my SOE available to my Dev team before it is completely tested to get their feedback included early in the process.
content_views and composite_content_views are the lists of those entities to be promoted.

### Example extra vars
```
---
sat_validate_certs: false

# To control the promotion, override your current life cycle environment 
# and target life cycle environment here
# remember target_lce can be a list!
current_lce: "Library"
target_lce: "SOE_Development"

# To limit the content views and composite content views, override them here
# e.g. 
content_views:
- name: "RHEL7_SOE"
- name: "RHEL8_SOE"

composite_content_views:
- name: "JBoss_SOE"
- name: "RHEL8wEPEL"
```

NOTE: If you have custom certificates for your satellite or want to enable validate_certs, you will need to create a custom container for your execution environment that includes the public certificate for the satellite server. Check out the Ansible Automation Platform documentation for steps to create execution environment containers.


### Ansible Job Template Configuration Values
Name: ACM2PromoteToDev  
Description: Step 2 - Promote the configured content views and composite content views to Dev  
Job Type: Run  
Inventory: TheAutomationController  
Project: AutomatingContentManagement  
Execution Environment: default  
Playbook: PromoteOnly.yml  
Enabled Options: Privilege Escalation  
Credentials:  
SSH:default  
Vault:ACM_vault  
Variables:  
```
---
sat_validate_certs: false
# To control the promotion, override your current life cycle environment 
# and target life cycle environment here. Remember - target_lce can be a list!
current_lce: "Library"
target_lce: "SOE_Development"
# To limit the content views and composite content views, override them here
# e.g. 
content_views:
- name: "RHEL7_SOE"
- name: "RHEL8_SOE"

composite_content_views:
- name: "JBoss_SOE"
- name: "RHEL8wEPEL"
```
NOTE: You will be responsible for your target satellite to have appropriate content views and filters. Edit the variables to suit your needs.
