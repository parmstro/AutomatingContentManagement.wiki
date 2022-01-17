# ACM5.1.2TestJBoss

This is step 2 of the TestJBoss branch. This step calls deploymenttest.yml to run some tests against our Kitchensink sample app instance. The deploymenttest.yml file for any of the TestXXX branches is very specific to the sample app deployed. Of course, if you are modifying the deployment, you must modify the tests. 

For our test of kitchensink, we do the following:
- test get (i.e. the site was deployed)
- test post by adding an entry (i.e. the site persists new content)
- test to see that we can retrieve the new entry (i.e. the site persisted the content with fidelity)
- if we can, all good

If the basic functionality of kitchensink works, we can assume at this level the content view is sound.

We could perform a whole slew of tasks along this path, including reboots, restarts, etc.. The extension of the tests is left as an exercise for the user.