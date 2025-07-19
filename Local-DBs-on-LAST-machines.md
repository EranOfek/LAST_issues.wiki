# Why do we need local DBs

* Keeping auxiliary data, e.g., weather, to be considered by the observers before and in the process of observations

* Keeping science data employed by the data reduction pipeline in the real time (e.g., transient candidates) 

# ClickHouse DBs

* a ClickHouse DB is useful when:  

-- one needs to keep more than ~ 10(10) lines in a table  
-- there is no need to change the data once it is written to a table  

* currently a CH server runs as a system service on last0:  

checking the server status:  
`> systemctl status clickhouse-server`  
restarting the server:  
`> systemctl restart clickhouse-server`  

The server parameters are mostly concentrated in 3 configuration files:  
/etc/clickhouse-server/config.xml  
/etc/clickhouse-server/users.xml  
/etc/clickhouse-server/config.d/allow_attach.xml  

The allow_attach.xml file currently contains only 1 setting: _max_suspicious_broken_parts_= 100, which is important for auto-recovery of the server in case of a sudden machine reboot during DB operations.  

The server carries 2 DBs:  
-- _last_: science data  
-- _observatory_operation_: observatory performance data (in particular, employed for daily/weekly/monthly status reports)  

Ingestion of data to the CH DBs is done from the privileged (default) user from dedicated _Matlab_ and _python_ routines.
Queries can be issued either from _Matlab_ (with **db.Db** class objects) or from a command-line client from an unprivileged user with read permission only, e.g.:

`> clickhouse-client --user *** --password ***`  
`>> show databases `  
`>> use last`  
`>> show tables`  
`>> select top 3 * from diff_src where cropid == 2`  

## Syncing a DB table from LAST node to the WIS network






# Postgres DBs 

* currently employed for meteorological data  
