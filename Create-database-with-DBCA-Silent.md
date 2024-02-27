# Crie arquivo rsp com os dados abaixo

```
responseFileVersion=/oracle/assistants/rspfmt_dbca_response_schema_v19.0.0
gdbName=WLS
sid=WLS
databaseConfigType=SI
policyManaged=false
createServerPool=false
createAsContainerDatabase=false
templateName=/produtos/oracle/19.3.0.0/assistants/dbca/templates/General_Purpose.dbc
sysPassword=Copel2024
systemPassword=Copel2024
runCVUChecks=false
dvConfiguration=false
olsConfiguration=false
datafileJarLocation=
datafileDestination=+DATA/{DB_UNIQUE_NAME}
storageType=ASM
characterSet=AL32UTF8
nationalCharacterSet=UTF8
listeners=LISTENER
variables=ORACLE_BASE_HOME=/produtos/oracle/product/19.3.0.0,DB_UNIQUE_NAME=WLS,ORACLE_BASE=/produtos/oracle,PDB_NAME=,DB_NAME=WLS,ORACLE_HOME=/produtos/oracle/product/19.3.0.0,SID=WLS
initParams=undo_tablespace=UNDOTBS1,sga_target=1536M,db_block_size=8192BYTES,log_archive_dest_1='LOCATION=',nls_language=AMERICAN,dispatchers=(PROTOCOL=TCP) (SERVICE=WLSXDB),diagnostic_dest={ORACLE_BASE},control_files=("+DATA/{DB_UNIQUE_NAME}/control01.ctl", "+DATA/{DB_UNIQUE_NAME}/control02.ctl"),remote_login_passwordfile=EXCLUSIVE,audit_file_dest={ORACLE_BASE}/admin/{DB_UNIQUE_NAME}/adump,processes=1280,pga_aggregate_target=512M,nls_territory=AMERICA,local_listener=LISTENER_WLS,open_cursors=300,log_archive_format=%t_%s_%r.dbf,compatible=19.0.0,db_name=WLS,audit_trail=db
sampleSchema=false
memoryPercentage=
databaseType=MULTIPURPOSE
automaticMemoryManagement=false
totalMemory=0
```

# Executar DBCA

dbca -silent -createDatabase -responseFile /home/oracle/create_db.rsp