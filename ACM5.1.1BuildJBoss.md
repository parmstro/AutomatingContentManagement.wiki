# ACM5.1.1BuildJBoss

This is step 5, branch 1, substep 1 of the workflow. This branch installs and tests a JBoss standalone sample application. This branch, like all branches, is based on ansible sample code modified to meet our purposes. The application and the deployment test are samples only. They are intended as a basic example of what is possible rather than a definitive method for testing a content view. You are expected to modify the process to meet your environments specific requirements. 

All plays for step 5 branches are located under the testcontent folder in the repo.

Substep 1 deploys the JBoss application. See the jboss-standalone folder. 

## jboss-standalone
The jboss-standalone project uses a role to deliver an rpm based deployment of Red Hat JBoss Enterprise Application Platform 7.4 on a RHEL 8 server. These versions are based on the underlying content views defined in previous steps. Your content views will vary. The code should work equally well for RHEL7 versions should you be deploying older content. The code is very straight forward. It deploys the defined sample application based on variables defined in testcontent/jboss-standalone/group_vars/all. The values in this file are typically overridden in the extra vars (variables) attribute of the job template in AAP.

The workflow step uses the testcontent/jboss-standalone/main.yml playbook. The inventory is defined in AAP. There are no secrets in this particular deployment.

For our example, we are overriding the values for sample_app_root, sample_app_dir, etc. to deploy the kitchensink sample application. 

```
---
http_port: 8080
https_port: 8443
sample_app_git_repo: "https://github.com/parmstro/jboss-eap-quickstarts.git"
sample_app_root: "/samples/jboss"
sample_app_dir: "kitchensink/"
app_fingerprint: "{{ sample_app_root }}/c0df90d8-5173-4e65-bc82-88b6033fc6a0"
```

### Ansible Job Template Configuration Values

Name: ACM5.1.1BuildJBoss  
Description: Step 5 Path 1 Substep 1 - build JBoss Standalone test host   
Job Type: Run  
Inventory: ACMTestContent  
Project: AutomatingContentManagement  
Execution Environment: default  
Limit: JBoss  
Playbook: testcontent/jboss-standalone/main.yml  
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