# Scenarios
M&C uses the /dump_voltages?start=X&end=Y endpoint on each MWAX box to signal we need to dump voltage buffers. Where `start` and `end` are GPS times of the buffers we want to dump. 
* NOTE: even though M&C asks MWAX for these GPS times, it may not be available (e.g. start GPS is before the first free file we have), but MWAX will do it's best to satisfy the request. 
* NOTE: `end` maybe be a GPS time in the future. However M&C will be scheduling a new VCS observation ON the `end` time, at which point we will just switch into a normal VCS mode.
* NOTE: when starting up, all of the ".free" files will be numbered without a gps time since they are just dummy files filled with 0's. We will never bother to dump these files.
* NOTE `start` can be 0. If so, start = oldest free file GPS time.

# Basic logic
## Web Service Endpoint
* if previous start and end parameters are not None then we have overlapping voltage dumps
  * ?? 
* Store start and end dump parameters (this is one way for the normal processing loop to know we are in a buffer dump)
* Get a list of free files, sorted by GPS time (ascending)
  * Ignore MWAX_VCS mode free files as they are already archived
* Remove the oldest 2 free files (to ensure there are 2 free files plus 1 active sub file available for normal MWAX operations)
* Add remaining free file list to free_file_queue
* Return status code 200 (OK)

If current_mode == "NO_CAPTURE"

Else if current_mode == "MWAX_CORRELATOR"

Else if current_mode == "MWAX_VCS"

```