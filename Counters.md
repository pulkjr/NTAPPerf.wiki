Below are the main Cluster Components subject to resource contention, the counters that this tool looks at and their required permissions, per NetApp [ECMP 1653272](https://library.netapp.com/ecmdocs/ECMP1653272/html/GUID-6B3E55C3-BD76-4B3D-A9CC-FA0128B60D19.html):
##Network
	fcp_lif                                            admin
	fcp_lif:node                                       admin
	fcp_lif:port                                       admin
	fcp_lif:vserver                                    admin
	iscsi_lif                                          admin
	iscsi_lif:node                                     admin
	iscsi_lif:vserver                                  admin
	lif                                                admin
	lif:vserver                                        admin

##Network Processing
	cifs_latency                                       admin
	cifs_ops                                           admin
	cifs_read_ops                                      admin
	cifs_write_ops                                     admin
	logical_replication_destination                    admin
	logical_replication_source                         admin
	nfsv3                                              admin
	nfsv3:constituent                                  admin
	nfsv3:cpu                                          admin
	nfsv3:node                                         admin
	nfsv4                                              admin
	nfsv4:constituent                                  admin
	nfsv4:cpu                                          admin
	nfsv4:node                                         admin
	nfsv4_1                                            admin
	nfsv4_1:constituent                                admin
	nfsv4_1:cpu                                        admin
	nfsv4_1:node                                       admin
	smb1                                               admin
	smb1:node                                          admin
	smb1:vserver                                       admin
	smb2                                               admin
	smb2:node                                          admin
	smb2:vserver                                       admin
##Policy Group
	fpolicy_server                                     diag
	fpolicy_server:constituent                         diag
	fpolicy_stats_policy                               diag
	offbox_scan_status                                 diag
	offbox_vscan                                       diag
	offbox_vscan:constituent                           diag
	offbox_vscan_server                                diag
##Cluster Interconnect
	spinnp                                             diag
	spinhi                                             admin
##Data Processing
	ext_cache                                          admin
	ext_cache_doneq                                    diag
	ext_cache_obj                                      admin
	lun                                                admin
	lun:constituent                                    admin
	lun:node                                           admin
	qtree                                              admin
	quota                                              admin
	sis                                                diag
	volume                                             admin
	volume:node                                        admin
	volume:vserver                                     admin
##Aggregate or SSD Aggregate
	aggregate                                          admin
##System
	mbuf                                               diag
	processor                                          admin
	processor:node                                     admin
	system                                             admin
	system:constituent                                 admin
	system:node                                        admin

| Left-Aligned  | Center Aligned  | Right Aligned |
| :------------ |:---------------:| -----:|
| col 3 is      | some wordy text | $1600 |
| col 2 is      | centered        |   $12 |
| zebra stripes | are neat        |    $1 |