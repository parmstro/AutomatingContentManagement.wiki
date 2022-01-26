# ACMMonthlyContentPublish

This is the main workflow template. In it we connect each of the job template components together to create our content publishing workflow. 
Here is a screen shot of the workflow in the AAP Workflow visualizer. Notice when you have set the convergence criteria in step ACM6PromoteToQA properly, you should see the tag ALL above the step in the visualizer.

![](https://github.com/parmstro/AutomatingContentManagement/blob/main/WorkflowVisualizer.png)

With modifications (e.g. parameterizing the deployment test code) this workflow could be used as to create a higher level workflow that controls promotion all the way to production.

For a simple method to configure the entire workflow in your Ansible Controller, see the [ACMExport](https://github.com/parmstro/ACMExport) repo

### Ansible Workflow Template Configuration Values

Name: ACMMonthlyContentPublish  
Description: Monthly publishing of Satellite content views  
Job Type: Workflow Job Template  
Inventory: TheAutomationController  
Variables:  
```
---
# none
```
