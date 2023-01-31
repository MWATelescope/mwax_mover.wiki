# Scenarios
M&C uses the /dump_voltages?start=X&end=Y endpoint on each MWAX box to signal we need to dump voltage buffers. Where `start` and `end` are GPS times of the buffers we want to dump. 
* NOTE: even though M&C asks MWAX for these GPS times, it may not be available (e.g. start GPS is before the first free file we have), but MWAX will do it's best to satisfy the request. 
* NOTE: `end` maybe be a GPS time in the future. However M&C will be scheduling a new VCS observation ON the `end` time, at which point we will just switch into a normal VCS mode.
* NOTE: when starting up, all of the ".free" files will be numbered without a gps time since they are just dummy files filled with 0's. We will never bother to dump these files.
* NOTE `start` can be 0. If so, start = oldest free file GPS time.

# Basic logic
## Web Service Endpoint
```
if `dump_start` module variable and `dump_end` module variables are not None then  # we already have a voltage dump in progress. Yikes!
   # for now lets reject it (we can implement a merge later?)
   return status code 401 (Nope)

# module level variables (this is one way for the normal processing loop to know we are in a buffer dump)
dump_start = start (param from web service call)
dump_end = end (param from web service call)

# Get a list of free files, sorted by GPS time (ascending) - Ignore MWAX_VCS mode free files as they are already archived
free_file_list = get_files_in_dir("/dev/shm/mwax/*.free")

# Remove the oldest 2 free files (to ensure there are 2 free files plus 1 active sub file available for normal MWAX operations)
free_file_list = free_file_list[0:-2]

# Rename all the free files in the list to *.keep" (at this point they are still in `/dev/shm/mwax`)
keep_file_queue = empty queue # (module level variable)
for free_filename in free_file_list:
    keep_filename = free_file.replace(".free", ".keep")
    mv free_file keep_filename

    # Add remaining keep file list to keep_file_queue 
    keep_file_queue.add(keep_filename)

return status code 200 (OK)
```

## Normal subfile processing loop (triggered by mwax_u2s renaming a .free to .sub):
```
# Due to the fact that as we approach 256T we will need the full use of the /voltdata disk in order to keep up with a 
# VCS (or even a correlator) observation, it's vital we only copy the .keep files to /voltdata/incoming when we are 
# not doing anything else. There is no other way to keep up. And since at 256T it takes ~6 seconds to write an 8 sec 
# subfile we can only deal with 1 keep file each 8 seconds.

get current_gps_of_subfile from subfile
get mode from subfile

if current_mode == "NO_CAPTURE"    
    if keep_file_queue_length > 0:
           cp oldest keep_file to /voltdata/incoming
           remove keep_file from keep_file_queue
           rename keep_file to *.free
           if keep_file_queue length == 0:
               dump_start = None
               dump_end = None

else if current_mode == "MWAX_CORRELATOR"
    if current_gps_of_subfile is within dump_start and dump_end:
        # We ignore that this is a correlator obs and treat it like VCS instead
        cp current_subfile /voltdata/incoming
        rename current_subfile to *.free

else if current_mode == "MWAX_VCS"
    # do normal VCS processing

if current_gps_of_subfile >= dump_end:
   # time to clear this voltage dump (but there still may be keep files remaining)
   dump_start = None
   dump_end = None
```