# T0 Data lifetime
## 

## Data deletion:
Data that's no longer needed is deleted by [RucioInjector's deleteBlocks()](https://github.com/dmwm/WMCore/blob/7e6a0e5a8c9b75a8f8045c18d89cc362ff12dba0/src/python/WMComponent/RucioInjector/RucioInjectorPoller.py#L325). Deletable blocks are first fetched [querying the database](https://github.com/dmwm/WMCore/blob/master/src/python/WMComponent/RucioInjector/Database/MySQL/GetDeletableBlocks.py). The query checks for the following conditions:
* Block status is 'Closed'.
* Block's container has been subscribed.
* Block's container subscription is configured to delete its blocks (Always true for T0).
* Block has not been deleted.
* All workflows using the block are marked as completed in DBS Buffer.
* All workflows using the block have been archived.

Right now, there T0 uses an archive delay of 168h [(here)](https://github.com/dmwm/T0/blob/d977107c16320147734d6c14872e21473e4502d1/bin/00_deploy_prod.sh#L193), which means the data is not deleted for at least 7 days after it is created. Note that this delay starts counting after the last workflow that uses the file has been completed. This means that in practice, data stays at T0 Disk for more thatn 7 days. For example, RAW data is used for PromptReco workflows, which start 48h after a run is iserted, so RAW data is usually deleted at least 9 days after is created.


