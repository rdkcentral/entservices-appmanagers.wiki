# Overview
The Victim Selector is responsible for determining which application to terminate based on scoring and then terminating it. 

### Notification Methods
| Method Name | Arguments | Description |
|----------|----------|----------|
| onEvictComplete | appId - string <br><br> errorReason - enum | Triggered when evict is complete.  Error reason will include an error code if the victim selector was not able to evict an app.  Reasons include: NONE, NO_CANDIDATE_FOUND, TERMINATION_FAILED, TIMEOUT |

### Interface Methods

| Method Name | In Parameters | Returns | Description |
|----------|----------|----------|----------|
| evict| reason - enum (RAM, GPU, FLASH) <br><br> type - enum (HARD or SOFT) | returns: Core::ERROR_NONE on success and Core::ERROR_GENERAL on error| This API will determine the best application to terminate determine based on the app priority algorithm based on the reason for eviction. <br><br> synchronous|

<br>

**System Memory Victim Selection** <br><br>
When system memory must be reclaimed, the following applications are considered eligible for termination: <br><br>

- all apps in one of the inactive states according to the following order: <br> 
  - the only app in paused state 
  - apps in suspended state
    - terminate apps in reverse priority order [2] → [1]
    - sorted by the ones that use more system memory first.
  - apps in hibernated state
    - terminate apps in reverse priority order [2] → [1]
    - sorted by the ones that use more system memory first

<br>

**GPU Memory Victim Selection** <br><br>
When GPU memory must be reclaimed, the following applications are considered eligible for termination:

- all apps in one of the inactive states
  - terminate apps in reverse priority order [2] → [1]
  - sorted by the ones that use more GPU memory first.