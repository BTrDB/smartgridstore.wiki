## Accessing the Workbench
Run
```
bin/qs-wb.sh
```
This command will remotely log in to the cluster and allow you to access the workbench, running in a Docker container.

In the workbench, you will find the following scripts:
1. accounts - Allows you to manage user accounts for Mr. Plotter, and their respective permissions
2. upmu-adm - Allows you to manage data from uPMUs and create configuration files for interacting with uPMUs
3. manager - Allows you to interact with uPMUs using  the configuration files created by upmu-adm
4. mongo.sh - Allows you to interact directly with the Mongo database and manipulate the stream metadata in a raw format
5. set-selfsigned-certs.sh - If you did not use GEN_SSL when setting things up (for example, if you do not have a global IP Address), then you can generate a self-signed certificate to use with Mr. Plotter using this script. Run this script, and then restart Mr. Plotter.

## Interacting with uPMUs
upmu-adm can be used to generate and a configuration file (upmuconfig.ini), which describes a desired configuration (i.e., state) of all uPMUs known to the system. Creating this configuration file does not actually interact with the uPMUs; it simply produces a description of the desired state.

The manager2lite.py script, when run, reads the configuration file (upmuconfig.ini), and interacts with uPMUs and the metadata database (i.e. the local Mongo DB) to achieve the desired state. This may involve adding uPMUs to the system, removing uPMUs from the system, and modifying the metadata of existing uPMUs.

We now explain how to use upmu-adm to read and modify the configuration file. You must run ./manager2lite.py in order to actually change the state of the system.

# Using upmu-adm
There are the important commands