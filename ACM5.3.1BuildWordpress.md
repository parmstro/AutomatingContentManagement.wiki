# ACM5.3.1BuildWordpress

This is step 5, branch 3, substep 1 of the workflow. This branch installs and tests a WordPress site. This branch, like all branches, is based on ansible sample code modified to meet our purposes. The application and the deployment test are samples only. They are intended as a basic example of what is possible rather than a definitive method for testing a content view. You are expected to modify the process to meet your environments specific requirements.

All plays for step 5 branches are located under the testcontent folder in the repo.

Substep 1 deploys the Wordpress application and a basic site. See the wordpress-nginx_rhel7 folder in the repo.

## wordpress-nginx_rhel7

The wordpress-nginx_rhel7 project deploys wordpress on RHEL8 with Extra Packages for Linux (EPEL). This is not a supported Red Hat repository and is used as an example of custom content. We are pulling MariaDB, PHP, and nginx from our RHEL repos and wordpress from the wordpress site. This will require that the system has access to pull from the internet. A future version of this will install wordpress from the file repo in the Satellite content view.  

There variables available are defined in the testcontent/wordpress-nginx_rhel7/group_vars/wordpress-server directory. Database credentials for variables are vaulted.

The main.yml play creates a wordpress server ready for configuration. 

### Ansible Job Template Configuration Values

Name: ACM5.3.1BuildWordPress   
Description: Step 5 Path 3 Substep 1 - build the WordPress test host  
Job Type: Run  
Inventory: ACMTestContent  
Project: AutomatingContentManagement   
Execution Environment: default  
Limit: WordPress  
Playbook: testcontent/wordpress-nginx_rhel7/main.yml  
Enabled Options: Privilege Escalation  
Credentials:   
SSH:default   
Vault:ACM_vault  
Variables:  
```
---
# none
```

