# ACM1PublishContent

This is the first step in the workflow. 

In this step we are using the list of content views and composite content views defined in content_views.yml in calls to Satellite to publish the content. Currently, each publication occurs in turn. If you would like, you can change the tasks to publish all the content views in parallel and then publish all the composite content views in parallel to try to speed things up. This is by far the longest running task of the workflow, taking about an hour. To work with any set of content and composite content views, all the the content views should be published first so that we are picking up complete and current views for our composites.

The ansible role cvpublisher performs the following actions.
- updates the Errata-by-date filter for the list of defined content views
- publishes each of the content view to the satellite Library in turn
- publishes each of the composite content views listed to the Library

Consuming both lists in one role allows us to ensure the order of processing, but in the current implementation makes parallelization harder.

The variables used in this step are kept in sat_server.yml and content_views.yml under group_vars/all. The sat_server.yml file makes use of vaulted variables for the satellite credentials. The vault_* variables are stored in vault.yml. Recreate this file with the appropriate variable names to populate our runtime variables.

vault_sat_publisher_username - is the name of the satellite account that has the permissions to build systems and publish content
vault_sat_publisher_password - is the password for the satellite account defined above

The content_views.yml is more complicated as it contains the yaml model of satellite content views - repositories, filters, filter rules and the life cycle environments that they will ultimately belong to. A complete discussion is not necessary here, but the important variables are 
- filter_enddate - override this in the controller to use dates in the past (or future)
- date_filter_name - you can name your date filters whatever you want as long as we let the code know here what it is.


If you are making multiple runs of the workflow as you set things up, there is a variable in content_views.yml called force_publish. Setting this to false will cause the code to jump over the publish step, assuming the content views are current. This is a shameless hack for testing the workflow. It doesn't ensure that we have a clean set of content views. Use at your own risk.

The content view definitions contain all the necessary attributes to create them using code. There is code lurking about that will read this and recreate the content views, however, the versions that use redhat.satellite collection don't entirely work yet as there is a bug that prevents creating more than one content filter rule. There is old hammer based stuff that is kludgy, but works. Peek at the cvcreator role if you are looking to find out more.

