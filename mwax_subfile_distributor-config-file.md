# mwax_subfile_distributor config file

## [mwax mover] section
This section of the config file is global for all MWAX hosts.

### log_path
* A relative (to the current working dir) or absolute path to a directory where logs will be written. The directory must exist. Any existing log file will be appended to.
* `Example: log_path=./logs`

### webserver_port=9999
* The http port that the inbuilt web service will listen.
* `Example: webserver_port=9999`

### health_multicast_interface_name
* The network interface name that will be used to send multicast UDP health packets.
* `Example: health_multicast_interface_name=eth0`

### health_multicast_ip
* The multicast IP address to send health packets.
* `Example: health_multicast_ip=224.234.0.0`

### health_multicast_port
* The multicast port to send health packets.
* `Example: health_multicast_port=8005`

### health_multicast_hops
* The number of hops the multicast should be allowed to traverse. Include all switches and routers when counting.
* `Example: health_multicast_hops=1`

### subfile_incoming_path
* The directory where mwax_u2s will deposit new .sub files. The directory must exist.
* `Example: subfile_incoming_path=/data/dev/shm`

### voltdata_incoming_path
* The directory to place .sub files so they can be archived. The directory must exist.
* `Example: voltdata_incoming_path=/data/voltdata/incoming`

### voltdata_outgoing_path
* The directory where .sub files are moved once they have been checksummed and added to the data_files table in the MWA database. From here they will be transferred to the mwacache servers via xrootd. The directory must exist.
* `Example: voltdata_outgoing_path=/data/voltdata/outgoing`

### visdata_dont_archive_path
* 
`Example: visdata_dont_archive_path=/tmp`

### voltdata_dont_archive_path
* 
`Example: voltdata_dont_archive_path=/tmp`

### archive_command_timeout_sec
* 
`Example: archive_command_timeout_sec=300`

### psrdada_timeout_sec
* 
`Example: psrdada_timeout_sec=32`

### copy_subfile_to_disk_timeout_sec
* 
`Example: copy_subfile_to_disk_timeout_sec=120`

### archiving_enabled
* 
`Example: archiving_enabled=1`
