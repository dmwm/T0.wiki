# Running a Unit test on Tier0

For a proper run of the existing unit tests, a virtual machine should be used, such as vocms015 or vocms047.

You need to wipe out the database that you are going to use for it, and that process can be done by using 00_wipe_t0ast on a virtual machine.

Then you need to export your certifications and keys. Also you will need to locate the database, the couch url and the wmagent configuration file.

There are some necessary variables that will be defined by exporting host and user certifications.
Some very convenient variables can be obtained by exporting routes for installation, configuration and management.
And some special Tier0 variables are created when you define a Python path and source the initial variables.

These variables are summarized on env_unit.sh located on vocms015
After you created them you should go to the folder that contains the desired unit test, such as RunConfig_t.py and run it directly with Python like this:
$ Python RunConfig_t.py
Or you can run a nosetest by using:
$ nosetests RunConfig_t 

### Changing configuration settings for unit tests

For any change on T0 or WMCore configuration involving the tests, patches should be deployed after the changes have been done to ensure that they affect the tests. 