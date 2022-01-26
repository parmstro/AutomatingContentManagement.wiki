# ACM5.2.2TestLAMP

This is step 2 of the TestLAMP branch. This step calls deploymenttest.yml to run some tests against our LAMP deployment. The deploymenttest.yml file for any of the TestXXX branches is very specific to the sample app deployed. Of course, if you are modifying the deployment, you must modify the tests.

For our test we check on the deployment of our sample database and some web pages, we do the following:

- test get for the index.php
  - this will return the rendered database results page - in effect testing our database and php
  - we check to see that we can find Canada's results in the output
- test the home page
- test the about page
- if we can see all our data, all is well

If these basic functionality tests succeed, we can assume at this level the content view is sound.

We could perform a more tasks along this path, including data persistence, reboots, restarts, etc.. The extension of the tests is left as an exercise for the user.

### Ansible Job Template Configuration Values

Name: ACM5.2.2TestLAMP  
Description: Step 5 Path 2 Substep 2 - test the deployment of the LAMP stack test host  
Job Type: Run  
Inventory: ACMTestContent  
Project: AutomatingContentManagement  
Execution Environment: default  
Limit: LAMP  
Playbook: testcontent/lamp_simple_rhel7/deploymenttest.yml  
Enabled Options: Privilege Escalation  
Credentials:   
SSH:default   
Vault:ACM_vault  
Variables:  
```
---
# none
```

