# ACM5.2.1BuildLAMP

This is step 5, branch 2, substep 1 of the workflow. This branch installs and tests a LAMP stack sample application. This branch, like all branches, is based on ansible sample code modified to meet our purposes. The application and the deployment test are samples only. They are intended as a basic example of what is possible rather than a definitive method for testing a content view. You are expected to modify the process to meet your environments specific requirements.

All plays for step 5 branches are located under the testcontent folder in the repo.

Substep 1 deploys the LAMP stack application. See the lamp_simple_rhel7 folder.

#lamp_simple_rhel7

The lamp_simple_rhel7 project uses several roles, all against the same system, to deploy a LAMP stack application where all tiers of the application run on the same system. This is a very simple test scenario. The variables that we supply in all.yml are time servers. The other variables are in the testcontent/lamp_simple_rhel7/group_vars/dbservers directory. The database credentials are stored in a vault file and the database configuration in main.yml

As part of the deployment, we loaded a database of national trade data - Gross Domestic Product, etc.. and other data in Home page and about page templates. There are some simple tests that occur to check these values in the next workflow step.