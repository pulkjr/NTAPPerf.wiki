Below are the main Cluster Components subject to resource contention, the counters that this tool looks at and their required permissions, per NetApp [ECMP 1653272](https://library.netapp.com/ecmdocs/ECMP1653272/html/GUID-6B3E55C3-BD76-4B3D-A9CC-FA0128B60D19.html):

| ObjName | Name | USE | PrivilegeLevel | Unit |
| :------------ | :------------ | :------------ | :------------ | :------------ |
| aggregate | total_transfers | utilization | admin | per_sec |
| aggregate | total_transfers_hdd | utilization | admin | per_sec |
| aggregate | total_transfers_ssd | utilization | admin | per_sec |
| aggregate | user_reads|utilization|admin|per_sec |
| aggregate | user_reads_hdd|utilization|admin|per_sec |
| aggregate | user_reads_ssd|utilization|admin|per_sec |
| aggregate | user_writes|utilization|admin|per_sec |
| aggregate | user_writes_hdd|utilization|admin|per_sec |
| aggregate | user_writes_ssd|utilization|admin|per_sec |
| volume|read_latency|Saturation|admin|microsec |
| volume|read_ops|Utilization|admin|per_sec |
| volume|write_latency|saturation|admin|microsec |
| volume|write_ops|utilization|admin|per_sec |
| qtree|cifs_ops|Utilization|admin|per_sec |
| qtree|nfs_ops|Utilization|admin|per_sec |
| lun|avg_latency|Saturation|admin|millisec |
| lun|avg_read_latency|Saturation|admin|millisec |
| lun|avg_unmap_latency|Saturation|admin|millisec |
| lun|avg_write_latency|Saturation|admin|millisec |
| lun|read_ops|Utilization|admin|per_sec |
| lun|total_ops|Utilization|admin|per_sec |
| lun|write_ops|Utilization|admin|per_sec |
| ext_cache_obj|readio_avg_latency|Saturation|admin|millisec |
| ext_cache_obj|writeio_avg_latency|Saturation|admin|millisec |
| system|cifs_ops|Utilization|admin|per_sec |
| system|fcp_ops|Utilization|admin|per_sec |
| system|http_ops|Utilization|admin|per_sec |
| system|interrupt|Error|admin|percent |
| system|iscsi_ops|Utilization|admin|per_sec |
| system|nfs_ops|Utilization|admin|per_sec |
| system|partner_ops|Utilization|admin|per_sec |
| system|read_ops|Utilization|admin|per_sec |
| system|sys_avg_latency|Saturation|admin|millisec |
| system|sys_read_latency|Saturation|admin|millisec |
| system|sys_write_latency|Saturation|admin|millisec |
| system|system_ops|Utilization|admin|per_sec |
| system|total_ops|Utilization|admin|per_sec |
| system|write_ops|Utilization|admin|per_sec |
| smb1|latency|Saturation|admin|microsec |
| smb1|ops|Utilization|admin|per_sec |
| smb1|read_class_ops|Utilization|admin|per_sec |
| smb1|write_class_ops|Utilization|admin|per_sec |
| smb2|latency|Saturation|admin|microsec |
| smb2|ops|Utilization|admin|per_sec |
| smb2|read_class_latency|Saturation|admin|microsec |
| smb2|read_class_ops|Utilization|admin|per_sec |
| smb2|write_class_latency|Saturation|admin|microsec |
| smb2|write_class_ops|Utilization|admin|per_sec |
| cifs|cifs_latency|Saturation|admin|microsec |
| cifs|cifs_ops|Utilization|admin|per_sec |
| cifs|cifs_read_ops|Utilization|admin|per_sec |
| cifs|cifs_write_ops|Utilization|admin|per_sec |
| nfsv3|access_avg_latency|Saturation|admin|microsec |
| nfsv3|access_error|Error|admin|none |
| nfsv3|access_total|Error|admin|none |
| nfsv3|commit_avg_latency|Saturation|admin|microsec |
| nfsv3|commit_error|Error|admin|none |
| nfsv3|commit_total|Error|admin|none |
| nfsv3|create_avg_latency|Saturation|admin|microsec |
| nfsv3|create_error|Error|admin|none |
| nfsv3|create_total|Error|admin|none |
| nfsv3|fsinfo_avg_latency|Saturation|admin|microsec |
| nfsv3|fsinfo_error|Error|admin|none |
| nfsv3|fsinfo_total|Error|admin|none |
| nfsv3|fsstat_avg_latency|Saturation|admin|microsec |
| nfsv3|fsstat_error|Error|admin|none |
| nfsv3|fsstat_total|Error|admin|none |
| nfsv3|getattr_avg_latency|Saturation|admin|microsec |
| nfsv3|getattr_error|Error|admin|none |
| nfsv3|getattr_total|Error|admin|none |
| nfsv3|link_avg_latency|Saturation|admin|microsec |
| nfsv3|link_error|Error|admin|none |
| nfsv3|link_total|Error|admin|none |
| nfsv3|lookup_avg_latency|Saturation|admin|microsec |
| nfsv3|lookup_error|Error|admin|none |
| nfsv3|lookup_total|Error|admin|none |
| nfsv3|mkdir_avg_latency|Saturation|admin|microsec |
| nfsv3|mkdir_error|Error|admin|none |
| nfsv3|mkdir_total|Error|admin|none |
| nfsv3|mknod_avg_latency|Saturation|admin|microsec |
| nfsv3|mknod_error|Error|admin|none |
| nfsv3|mknod_total|Error|admin|none |
| nfsv3|nfsv3_ops|Utilization|admin|per_sec |
| nfsv3|nfsv3_read_ops|Utilization|admin|per_sec |
| nfsv3|nfsv3_write_ops|Utilization|admin|per_sec |
| nfsv3|null_avg_latency|Saturation|admin|microsec |
| nfsv3|null_error|Error|admin|none |
| nfsv3|null_total|Error|admin|none |
| nfsv3|pathconf_avg_latency|Saturation|admin|microsec |
| nfsv3|pathconf_error|Error|admin|none |
| nfsv3|pathconf_total|Error|admin|none |
| nfsv3|raidprop_error|Error|admin|none |
| nfsv3|read_avg_latency|Saturation|admin|microsec |
| nfsv3|read_error|Error|admin|none |
| nfsv3|read_symlink_avg_latency|Saturation|admin|microsec |
| nfsv3|read_symlink_error|Error|admin|none |
| nfsv3|read_symlink_total|Error|admin|none |
| nfsv3|read_total|Error|admin|none |
| nfsv3|readdir_avg_latency|Saturation|admin|microsec |
| nfsv3|readdir_error|Error|admin|none |
| nfsv3|readdir_postop_error|Error|admin|none |
| nfsv3|readdir_total|Error|admin|none |
| nfsv3|readdirplus_avg_latency|Saturation|admin|microsec |
| nfsv3|readdirplus_error|Error|admin|none |
| nfsv3|readdirplus_postop_error|Error|admin|none |
| nfsv3|readdirplus_total|Error|admin|none |
| nfsv3|remove_avg_latency|Saturation|admin|microsec |
| nfsv3|remove_error|Error|admin|none |
| nfsv3|remove_total|Error|admin|none |
| nfsv3|rename_avg_latency|Saturation|admin|microsec |
| nfsv3|rename_error|Error|admin|none |
| nfsv3|rename_total|Error|admin|none |
| nfsv3|rmdir_avg_latency|Saturation|admin|microsec |
| nfsv3|rmdir_error|Error|admin|none |
| nfsv3|rmdir_total|Error|admin|none |
| nfsv3|setattr_avg_latency|Saturation|admin|microsec |
| nfsv3|setattr_error|Error|admin|none |
| nfsv3|setattr_total|Error|admin|none |
| nfsv3|symlink_avg_latency|Saturation|admin|microsec |
| nfsv3|symlink_error|Error|admin|none |
| nfsv3|write_avg_latency|Saturation|admin|microsec |
| nfsv3|write_error|Error|admin|none |
| nfsv3|write_total|Error|admin|none |
| nfsv4|access_avg_latency|Saturation|admin|microsec |
| nfsv4|close_avg_latency|Saturation|admin|microsec |
| nfsv4|commit_avg_latency|Saturation|admin|microsec |
| nfsv4|compound_avg_latency|Saturation|admin|microsec |
| nfsv4|create_avg_latency|Saturation|admin|microsec |
| nfsv4|delegpurge_avg_latency|Saturation|admin|microsec |
| nfsv4|delegreturn_avg_latency|Saturation|admin|microsec |
| nfsv4|getattr_avg_latency|Saturation|admin|microsec |
| nfsv4|getfh_avg_latency|Saturation|admin|microsec |
| nfsv4|link_avg_latency|Saturation|admin|microsec |
| nfsv4|lock_avg_latency|Saturation|admin|microsec |
| nfsv4|lockt_avg_latency|Saturation|admin|microsec |
| nfsv4|locku_avg_latency|Saturation|admin|microsec |
| nfsv4|lookup_avg_latency|Saturation|admin|microsec |
| nfsv4|lookupp_avg_latency|Saturation|admin|microsec |
| nfsv4|nfsv4_ops|Utilization|admin|per_sec |
| nfsv4|null_avg_latency|Saturation|admin|microsec |
| nfsv4|nverify_avg_latency|Saturation|admin|microsec |
| nfsv4|open_avg_latency|Saturation|admin|microsec |
| nfsv4|open_confirm_avg_latency|Saturation|admin|microsec |
| nfsv4|open_downgrade_avg_latency|Saturation|admin|microsec |
| nfsv4|openattr_avg_latency|Saturation|admin|microsec |
| nfsv4|putfh_avg_latency|Saturation|admin|microsec |
| nfsv4|putpubfh_avg_latency|Saturation|admin|microsec |
| nfsv4|putrootfh_avg_latency|Saturation|admin|microsec |
| nfsv4|read_avg_latency|Saturation|admin|microsec |
| nfsv4|readdir_avg_latency|Saturation|admin|microsec |
| nfsv4|readlink_avg_latency|Saturation|admin|microsec |
| nfsv4|release_lock_owner_avg_latency|Saturation|admin|microsec |
| nfsv4|remove_avg_latency|Saturation|admin|microsec |
| nfsv4|rename_avg_latency|Saturation|admin|microsec |
| nfsv4|renew_avg_latency|Saturation|admin|microsec |
| nfsv4|restorefh_avg_latency|Saturation|admin|microsec |
| nfsv4|savefh_avg_latency|Saturation|admin|microsec |
| nfsv4|secinfo_avg_latency|Saturation|admin|microsec |
| nfsv4|setattr_avg_latency|Saturation|admin|microsec |
| nfsv4|setclientid_avg_latency|Saturation|admin|microsec |
| nfsv4|setclientid_confirm_avg_latency|Saturation|admin|microsec |
| nfsv4|verify_avg_latency|Saturation|admin|microsec |
| nfsv4|write_avg_latency|Saturation|admin|microsec |
| logical_replication_destination|last_transfer_size|Error|admin|none |
| logical_replication_source|last_transfer_size|Error|admin|none |
| logical_replication_source|num_files|Error|admin|none |
| logical_replication_source|total_num_files|Error|admin|none |
| lif|recv_errors|Error|admin|per_sec |
| lif|sent_errors|Error|admin|per_sec |
| fcp_lif|avg_latency|Saturation|admin|microsec |
| fcp_lif|avg_read_latency|Saturation|admin|microsec |
| fcp_lif|avg_write_latency|Saturation|admin|microsec |
| fcp_lif|read_ops|Utilization|admin|per_sec |
| fcp_lif|total_ops|Utilization|admin|per_sec |
| fcp_lif|write_ops|Utilization|admin|per_sec |
| iscsi_lif|avg_latency|Saturation|admin|microsec |
| iscsi_lif|avg_read_latency|Saturation|admin|microsec |
| iscsi_lif|avg_write_latency|Saturation|admin|microsec |
| iscsi_lif|data_digest_errors|Error|admin|none |
| iscsi_lif|error_status_cdb|Error|admin|none |
| iscsi_lif|header_digest_errors|Error|admin|none |
| iscsi_lif|iscsi_read_ops|Utilization|admin|per_sec |
| iscsi_lif|iscsi_write_ops|Utilization|admin|per_sec |
| iscsi_lif|login_authentication_errors|Error|admin|none |
| iscsi_lif|login_authorization_errors|Error|admin|none |
| iscsi_lif|login_negotiation_errors|Error|admin|none |
| iscsi_lif|login_other_errors|Error|admin|none |
| iscsi_lif|protocol_errors|Error|admin|none |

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

##System
	mbuf                                               diag
	processor                                          admin
	processor:node                                     admin
	system                                             admin
	system:constituent                                 admin
	system:node                                        admin