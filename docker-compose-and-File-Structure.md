The app creates a custom directory in the home directory to store the various files needed for running a node, called `nautilus-core`.

Inside, there will be a different directory for every node that has not been deleted from the system. Each directory has its own `docker-compose.yml` file, which contains the configuration for the setup. It might also contain a directory for node data, if the user chose to bootstrap that node off of a snapshot.

_**It is recommended not to manually delete or start these docker-compose scripts. This will cause problems with the status of the nodes being shown in the UI.**_

