# ACM5.3.2TestWordpress

This is step 2 of the TestWrodpress branch. This step calls deploymenttest.yml to run some tests against our WordPress Server. The deploymenttest.yml file for any of the TestXXX branches is very specific to the sample app deployed. Of course, if you are modifying the deployment, you must modify the tests.

For our test we check on the deployment of our sample database and some web pages, we do the following:

- supply a configuration file for the default wordpress site.
- check to see if the install was successful
- check to see if the default site configuration was picked up and we can find the site named in our config
- if we can see all our data, all is well

If these basic functionality tests succeed, we can assume at this level the content view is sound.

We could perform a more tasks along this path, including page publishing, reboots, restarts, etc.. The extension of the tests is left as an exercise for the user.

### Ansible Job Template Configuration Values

Name: ACM5.3.2TestWordPress  
Description: Step 5 Path 3 Substep 2 - test the deployment of the WordPress test host  
Job Type: Run  
Inventory: ACMTestContent  
Project: AutomatingContentManagement  
Execution Environment: default  
Limit: WordPress  
Playbook: testcontent/wordpress-nginx_rhel7/deploymenttest.yml  
Enabled Options: Privilege Escalation  
Credentials:   
SSH:default   
Vault:ACM_vault  
Variables:  
```
---
# none
```


