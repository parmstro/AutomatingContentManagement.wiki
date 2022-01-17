# ACM6PromoteToQA

This is step 6 in the workflow. This is a convergence step. Ansible Automation Platform will check to see if all of the converging branches completed successfully before executing this step. This is controlled by the convergence configuration in the workflow step configuration. Change from the default value of ANY to the value ALL. This ensures that all previous steps need to be successful before promoting our content to the next life cycle environment in Satellite. 

The play for the step is the same as for step 2 - ACM2PromoteToDev - except in this step we override our life cycle environment (lce) variables to indicate our new starting point and endpoint. In our sample we demonstrate providing a list to our promotion play. This allows use to promote the content to 2 or more life cycle environments with one call. 

```
---
# Change your life cycle environment names and 
# content view names to match your deployment
current_lce: "SOE_Development"
target_lce: 
- "SOE_Qualification"
- "App_Development"
content_views:
- name: "RHEL7_SOE"
- name: "RHEL8_SOE"
composite_content_views:
- name: "JBoss_SOE"
- name: "RHEL8wEPEL"
```