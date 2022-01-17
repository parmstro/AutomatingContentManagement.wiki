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

With this step our workflow is complete. 