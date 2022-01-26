# ACM5.1.2TestJBoss

This is step 2 of the TestJBoss branch. This step calls deploymenttest.yml to run some tests against our Kitchensink sample app instance. The deploymenttest.yml file for any of the TestXXX branches is very specific to the sample app deployed. Of course, if you are modifying the deployment, you must modify the tests. 

For our test of kitchensink, we do the following:
- test get (i.e. the site was deployed)
- test post by adding an entry (i.e. the site persists new content)
- test to see that we can retrieve the new entry (i.e. the site persisted the content with fidelity)
- if we can, all good

If the basic functionality of kitchensink works, we can assume at this level the content view is sound.

We could perform a whole slew of tasks along this path, including reboots, restarts, etc.. The extension of the tests is left as an exercise for the user.

### Ansible Job Template Configuration Values

Name: ACM5.1.2TestJBoss  
Description: Step 5 Path 1 Substep 2 - Test the deployed JBoss Standalone test host  
Job Type: Run  
Inventory: ACMTestContent  
Project: AutomatingContentManagement  
Execution Environment: default  
Limit: JBoss  
Playbook: testcontent/jboss-standalone/deploymenttest.yml  
Enabled Options: Privilege Escalation  
Credentials:   
SSH:default   
Variables:  
```
---
http_port: 8080
https_port: 8443
sample_app_git_repo: "https://github.com/parmstro/jboss-eap-quickstarts.git"
sample_app_root: "/samples/jboss"
sample_app_dir: "kitchensink/"
app_fingerprint: "{{ sample_app_root }}/c0df90d8-5173-4e65-bc82-88b6033fc6a0"
```
