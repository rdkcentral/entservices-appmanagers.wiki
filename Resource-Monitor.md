# Overview
The Resource Monitor is responsible for reclaiming system RAM and GPU memory to launch a new application.  It achieves this by terminating running applications.

### Notification Methods
| Method Name | Arguments | Description |
|----------|----------|----------|
| onRequestReconciliationComplete | appInstanceId - uint_128 (UUID) <br><br> targetRamAchieved - boolean | Triggered when requestReconciliation is complete |
| onRequestReconciliationFailure | appInstanceId - uint_128 (UUID) <br><br> error - string | Triggered if there was a failure during the reconciliation phase |

### Interface Methods

| Method Name | In Parameters | Returns | Description |
|----------|----------|----------|----------|
| requestReconciliation | appId - string <br><br> appInstanceId - string (UUID) <br><br> ramTargetMB- integer <br><br> allowTerminate - boolean (default false) | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error| This API will check to see if there is enough RAM available to launch the application.  It will use MemAvailable to determine if there is enough RAM for the max amount of RAM the app is requesting (ramTargetMB).  If there is enough RAM then this API will do nothing.  If there is not enough RAM available then it will go through the process of suspending, hibernating, and terminating processes to free up system memory.<br><br> onRequestReconciliationComplete will be sent once this method is complete. <br><br> Asynchronous|
| requestReconciliationAndWait| appId - string <br><br> appInstanceId - string (UUID) <br><br> ramTargetMB- integer <br><br> allowTerminate - boolean (default false) | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error | This API will check to see if there is enough RAM available to launch the application.  It will use MemAvailable to determine if there is enough RAM for the max amount of RAM the app is requesting (ramTargetMB).  If there is enough RAM then this API will do nothing.  If there is not enough RAM available then it will go through the process of suspending, hibernating, and terminating processes to free up system memory.<br><br> onRequestReconciliationComplete will be sent once this method is complete. <br><br> Synchronous