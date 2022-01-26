# ACM1PublishContent

This is the first step in the workflow. In this step we are using the list of content views and composite content views defined in content_views.yml in calls to Satellite to publish the content. 

The ansible role cvpublisher performs the following actions.
- updates the Errata-by-date filter for the list of defined content views
- publishes each of the content view to the satellite Library in turn
- publishes each of the composite content views listed to the Library

To work with any set of content and composite content views, all the the content views should be published first so that we are picking up complete and current content views when publishing our composite content views. Consuming both lists in one role allows us to ensure the order of processing, but is slower and makes parallelization harder. This is by far the longest running task of the workflow, taking about an hour. Currently, each publication occurs in turn. If you would like, you can modify the code in your fork to create tasks to publish all the content views in parallel and then publish all the composite content views in parallel to try to speed things up. 

The variables used in this job template are defined in sat_server.yml and content_views.yml under group_vars/all. The sat_server.yml file makes use of vaulted variables for the satellite credentials. The vault_* variables are stored in vault.yml. Recreate this file with the appropriate variable names to populate our runtime variables.

vault_sat_publisher_username - is the name of the satellite account that has the permissions to build systems and publish content
vault_sat_publisher_password - is the password for the satellite account defined above

The variable values for publishing the content views and composite content views are provided in the extra vars section of our job template. This overrides some of the information that is provided in content_views.yml. Overriding the variables in the job template allows us to minimize the code changes and variable files that would have to managed for changes at the project level. 

In our publication model for Satellite, the *_SOE content views get promoted and used outside of the Satellite Library, other content views that are only used as part of composite content views and do not get promoted beyond the Library. 

The sample set of overrides is provided below. You place this code in the variables section of your job template:

### Sample job template extra vars
```
---
content_views:
- name: "RHEL7_SOE"
  date_filter_name: "ErrataByDate"
- name: "RHEL8_SOE"
  date_filter_name: "ErrataByDate"
- name: "JBossEAP73"
  date_filter_name: "ErrataByDate"
- name: "EPEL8"
  date_filter_name: "ErrataByDate"

composite_content_views:
- name: "JBoss_SOE"
- name: "RHEL8wEPEL"
```
### Creating the content views in Satellite

The content_views.yml is more complicated as it contains the yaml model of satellite content views - repositories, filters, filter rules and the life cycle environments that they will ultimately belong to. A complete description of the variables is provided below. 

There are complete content view definitions containing all the necessary attributes to create the content views and composite content views using code located in the content_views.yml file. There is code lurking about that will read this and recreate the content views, however, the versions that use redhat.satellite collection don't entirely work yet as there is a bug that prevents creating more than one content filter rule. There is also old hammer based stuff that is kludgy, but works. Peek at the cvcreator role if you are looking to find out more.

In the example content_views.yml file below is the structure that defines a content view and a composite content view. These definitions do not account for every attribute of a content view or all permutations, but gives a good functional definition of the most commonly used attributes in an SOE.

The content_views element has a list of content views. The attributes correspond to the variables that are needed by the [redhat.satellite collection's](https://console.redhat.com/ansible/automation-hub/repo/published/redhat/satellite/docs) [content_view](https://console.redhat.com/ansible/automation-hub/repo/published/redhat/satellite/content/module/content_view), [content_view_version](https://console.redhat.com/ansible/automation-hub/repo/published/redhat/satellite/content/module/content_view_version), and [content_view_filter](https://console.redhat.com/ansible/automation-hub/repo/published/redhat/satellite/content/module/content_view_filter) modules to create or update the content view. They are described here:
```
- name: the name of the content view in Satellite
- desc: the description of the content view
- org: the Satellite Organization to which the content view belongs
- repositories: the list of repositories that make up the content view. All the products and repositories must exist in Satellite.
  - name: the name of the repository
  - product: the Red Hat or custom product to which the repository belongs 
- filters: the list of filters that are applied to the repositories. 
           There are different filters in Satellite and not all have the same attributes...
  - name: Name of the filter
  - type: One of rpm, module, erratum
  - inclusion: true for an include filter, false for an exclude filter. All include filters are processed first
  - description: a description of the filter
  - original_packages: when true include all packages/streams with no errata, otherwise only those packages listed
  - repositories: the list of repositories to apply the filter to or an empty set for all repos
  - rules: the list of rules attached to the filter - the list of packages or date ranges, etc that make the rule.
    - name: name of the filter, or for package filters the name of the package (wildcard *)
    - end_date: the end date for a date range filter for errata
    - date_type: controls how the date values are checked. 
      - updated (default), the date the erratum was last updated or; 
      - issued, the date the erratum was last issued
    - types: the list of errata type to apply the rule to: enhancement, bugfix, security
    - basearch: base architecture to which the filter applies
- date_filter_name: identifies the date filter that we will be updating when publishing.
- environments: a list of environments that the cv is eventually to be promoted to.
```
    
### Example content_views.yml
```
---
description: "Published by ansible-tower on {{ ansible_date_time.date }}"
filter_enddate: "{{ ansible_date_time.date }}"
num_cvs_to_keep: 3
force_publish: true
content_views:
  - name: "RHEL7_SOE"
    desc: "Red Hat Enterprise Linux 7 Standard Operating Environment Content"
    org: "{{ sat_organization }}"
    repositories:
    - name: "Red Hat Enterprise Linux 7 Server Kickstart x86_64 7.9"
      product: "Red Hat Enterprise Linux Server"
    - name: "Red Hat Ansible Engine 2.9 RPMs for Red Hat Enterprise Linux 7 Server x86_64"
      product: "Red Hat Ansible Engine"
    - name: "Red Hat Satellite Tools 6.10 for RHEL 7 Server RPMs x86_64"
      product: "Red Hat Enterprise Linux Server"
    - name: "Red Hat Enterprise Linux 7 Server - Extras RPMs x86_64"
      product: "Red Hat Enterprise Linux Server"
    - name: "Red Hat Enterprise Linux 7 Server - Optional RPMs x86_64 7Server"
      product: "Red Hat Enterprise Linux Server"
    - name: "Red Hat Enterprise Linux 7 Server - RH Common RPMs x86_64 7Server"
      product: "Red Hat Enterprise Linux Server"
    - name: "Red Hat Enterprise Linux 7 Server RPMs x86_64 7Server"
      product: "Red Hat Enterprise Linux Server"
    - name: "Red Hat Enterprise Linux 7 Server - Supplementary RPMs x86_64 7Server"
      product: "Red Hat Enterprise Linux Server"
    filters:
    - name: "AllPackagesNoErrata"
      type: "rpm"
      inclusion: "true"
      description: "Include all packages with no errata for all repositories"
      original_packages: true
      repositories: "[]"
    # No Streams in RHEL7
    - name: "ErrataByDate"
      type: "erratum"
      inclusion: "true"
      description: "Include all errata updated as of {{ filter_enddate }}"
      repositories: "[]"
      rules:
      - name: "errata-by-date-{{ filter_enddate }}"
        end_date: "{{ filter_enddate }}"
        date_type: "updated"
        types:
        - "enhancement"
        - "bugfix"
        - "security"
    - name: "NoFireFox"
      type: "rpm"
      inclusion: "false"
      description: "Do not provide Firefox to servers"
      original_packages: true
      repositories: "[]"
      rules:
      - name: "firefox*"
        basearch: "x86_64"
    date_filter_name: "ErrataByDate"
    environments:
    - "SOE_Development"
    - "SOE_Qualification"
    - "SOE_Production"
    - "App_Development"
    - "App_Qualification"
    - "App_Production"


composite_content_views:
  - name: "RHEL79to84Upgrade"
    desc: "RHEL 7.9 to 8.4 Upgrade Content"
    org: "{{ sat_organization }}"
    components:
    - "UpgradeFromRHEL79"
    - "UpgradeToRHEL84"
    environments:
    - "SOE_Development"
    - "SOE_Qualification"
    - "SOE_Production"
    - "App_Development"
```

NOTE: If you have custom certificates for your satellite or want to enable validate_certs, you will need to create a custom container for your execution environment that includes the public certificate for the satellite server. Check out the Ansible Automation Platform documentation for steps to create execution environment containers. 
### Ansible Job Template Configuration Values

Name: ACM1PublishContent  
Description: Step 1 - Publish configured content views and composite content views to Library  
Job Type: Run  
Inventory: TheAutomationController  
Project: AutomatingContentManagement  
Execution Environment: default 
Playbook: PublishOnly.yml  
Enabled Options: Privilege Escalation  
Credentials:   
   SSH:default   
   Vault:ACM_vault  
Variables:  
```
---
#To limit content to a previous date, override filter_enddate here
#e.g. 
#filter_enddate: "2021-10-01"
#To limit content views and composite content views, override the values here
#e.g. 
content_views:
- name: "RHEL7_SOE"
  date_filter_name: "ErrataByDate"
- name: "RHEL8_SOE"
  date_filter_name: "ErrataByDate"
- name: "JBossEAP73"
  date_filter_name: "ErrataByDate"
- name: "EPEL8"
  date_filter_name: "ErrataByDate"

composite_content_views:
- name: "JBoss_SOE"
- name: "RHEL8wEPEL"
```

NOTE: You will be responsible for your target satellite to have appropriate content views and filters. Edit the variables to suit your needs.

NOTE: If you see ACM_vault listed in the credentials section, make sure you are checking the vault files in the project and variables named vault_XXX are defined.
