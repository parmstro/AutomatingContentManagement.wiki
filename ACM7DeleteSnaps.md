# ACM7DeleteSnaps

This is the last step in the workflow. Clean-up the snapshots. As mentioned in step 4, the example uses vmware and alternate methodologies are welcome via pull request.

The play called in this step is vmw_delete_snapshot.yml. It sets the current_state variable to absent and calls snapshot_action.yml to implement. We could just as easily called snapshot_action.yml directly and specify current_state as an override variable in the job template.

We are passing our hostlist that we have been using all along.

```
---
host_list:
- name: testjboss.parmstrong.ca
  snap_name: testjboss.original
  snap_description: "test base jboss build - delete me"
  quiesce: true
- name: testlamp.parmstrong.ca
  snap_name: testlamp.original
  snap_description: "test base LAMP build - delete me"
  quiesce: true
- name: testwordpress.parmstrong.ca
  snap_name: testwordpress.original
  snap_description: "test base WordPress build - delete me"
  quiesce: true
```

This is the final step in our workflow. A workflow type template is created and edited using the Workflow Visualizer in the Ansible Automation Controller web UI to bring together all of the job templates in the proper order.

### Ansible Job Template Configuration Values

Name: ACM7DeleteSnaps  
Description: Step 7 - Delete the test system snapshots using virtualization platform  
Job Type: Run  
Inventory: TheAutomationController  
Project: AutomatingContentManagement  
Execution Environment: default  
Playbook: vmware/vmw_delete_snapshot.yml  
Enabled Options: Privilege Escalation  
Credentials:   
SSH:default   
Vault:ACM_vault  
Variables:  
```
---
host_list:
- name: testjboss.parmstrong.ca
  snap_name: testjboss.original
  snap_description: "test base jboss build - delete me"
  quiesce: true
- name: testlamp.parmstrong.ca
  snap_name: testlamp.original
  snap_description: "test base LAMP build - delete me"
  quiesce: true
- name: testwordpress.parmstrong.ca
  snap_name: testwordpress.original
  snap_description: "test base WordPress build - delete me"
  quiesce: true
```

NOTE: In a more sophisticated example, we would let the snapshots remain and simply roll back the systems to the existing snapshots instead of deleting the snaps. This could be used to save us the build time for multiple runs, environments using the same SOEs with different application content views or for testing upgrade scenarios.   



