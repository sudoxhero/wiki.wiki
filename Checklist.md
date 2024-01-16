Abaixo algumas queries que podem ser executados no banco para ver o básico de saúde do ambiente.

##Informação banco de dados

```
-- Informação Banco de Dados
set linesize 9999
select d.name, i.instance_number, i.instance_name,i.host_name,OPEN_MODE,d.database_role,to_char(STARTUP_TIME,'dd-mm-yyyy hh24:mm:mi') STARTUP_TIME , VERSION
from gv$database d, gv$instance i order by 2;

-- Database Size
select round(sum(used.bytes) / 1024 / 1024  ) as DB_Size_MB
, round(sum(used.bytes) / 1024 / 1024 ) - round(free.p / 1024 / 1024 ) as Used_space_MB
, round(free.p / 1024 / 1024 )  as Free_space_MB
from (select bytes
from v$datafile
union all
select bytes
from v$tempfile
union all
select bytes
from v$log) used
, (select sum(bytes) as p
from dba_free_space) free
group by free.p;

-- Memory usage  
 
select 
      round(tot.bytes /1024/1024 ,2) total_mb
     ,round(used.bytes /1024/1024 ,2) used_mb
     ,round(free.bytes /1024/1024 ,2) free_mb
from (select sum(bytes) bytes
        from v$sgastat
       where name != 'free memory') used,
     (select sum(bytes) bytes
        from v$sgastat
       where name = 'free memory') free,
     (select sum(bytes) bytes
        from v$sgastat) tot;

-- Undo SIZE

SELECT d.undo_size/(1024*1024) as UNDOSIZEMB,
       SUBSTR(e.value,1,25) as UNDORETENTIONSec,
       (TO_NUMBER(e.value) * TO_NUMBER(f.value) *
       g.undo_block_per_sec) / (1024*1024) as NEEDEDUNDOSIZEMB
  FROM (
       SELECT SUM(a.bytes) undo_size
         FROM v$datafile a,
              v$tablespace b,
              dba_tablespaces c
        WHERE c.contents = 'UNDO'
          AND c.status = 'ONLINE'
          AND b.name = c.tablespace_name
          AND a.ts# = b.ts#
       ) d,
      v$parameter e,
       v$parameter f,
       (
       SELECT MAX(undoblks/((end_time-begin_time)*3600*24))
         undo_block_per_sec
         FROM v$undostat
       ) g
 WHERE e.name = 'undo_retention'
  AND f.name = 'db_block_size';
  
--Resource Limit

col resource_name format a30
select inst_id, resource_name, current_utilization, max_utilization, limit_value
from gv$resource_limit
where resource_name in ('sessions', 'processes')
order by 1,2;

--PGA NEED

SELECT (select max_utilization from v$resource_limit where resource_name in ('sessions')) * (2048576+P1.VALUE+P2.VALUE)/(1024*1024) YOU_NEED_PGA_MB
FROM V$PARAMETER P1, V$PARAMETER P2
WHERE P1.NAME = 'sort_area_size'
AND P2.NAME = 'hash_area_size';

--Tablespace

select total.ts tablespace, DECODE(total.mb,null,'OFFLINE',dbat.status) status, total.mb total_mb,NVL(total.mb - free.mb,total.mb) used_mb, NVL(free.mb,0) free_mb, DECODE(total.mb,NULL,0,NVL(ROUND((total.mb - free.mb)/(total.mb)*100,2),100)) pct_used,CASE WHEN (total.mb IS NULL) THEN '['||RPAD(LPAD('OFFLINE',13,'-'),20,'-')||']' ELSE '['|| DECODE(free.mb, null,'XXXXXXXXXXXXXXXXXXXX',NVL(RPAD(LPAD('X',trunc((100-ROUND( (free.mb)/(total.mb) * 100, 2))/5),'X'),20,'-'),'--------------------'))||']' END as GRAPH from (select tablespace_name ts, sum(bytes)/1024/1024 mb
 from dba_data_files group by tablespace_name) total,(select tablespace_name ts, sum(bytes)/1024/1024 mb 
 from dba_free_space group by tablespace_name) free, dba_tablespaces dbat 
 where total.ts not in ('TEMP','TMP') AND total.ts=free.ts(+) and total.ts=dbat.tablespace_name 
 UNION ALL 
 select sh.tablespace_name,'TEMP', SUM(sh.bytes_used+sh.bytes_free)/1024/1024 total_mb, SUM(sh.bytes_used)/1024/1024 used_mb, SUM(sh.bytes_free)/1024/1024 free_mb,ROUND(SUM(sh.bytes_used)/SUM(sh.bytes_used+sh.bytes_free)*100,2) pct_used, '['||DECODE(SUM(sh.bytes_free),0,'XXXXXXXXXXXXXXXXXXXX', NVL(RPAD(LPAD('X',(TRUNC(ROUND((SUM(sh.bytes_used)/SUM(sh.bytes_used+sh.bytes_free))*100,2)/5)),'X'),20,'-'),'--------------------'))||']' 
FROM v$temp_space_header sh WHERE sh.tablespace_name NOT IN ('TEMP','TMP') GROUP BY tablespace_name order by 6;

-- check tablespace max

SELECT df.tablespace_name tablespace_name,
 (df.bytes - sum(fs.bytes)) / (df.maxbytes) * 100 max_ts_pct_used
FROM dba_free_space fs,
 (select tablespace_name,
 sum(bytes) bytes,
 sum(decode(maxbytes, 0, bytes, maxbytes)) maxbytes,
 max(autoextensible) autoextensible
 from dba_data_files
 group by tablespace_name) df
WHERE fs.tablespace_name (+) = df.tablespace_name
GROUP BY df.tablespace_name, df.bytes, df.maxbytes
order by 2 desc;

--ASM SIZE

select NAME,STATE,TOTAL_MB,USED_MB,FREE_MB,ROUND(SUM(USED_MB)/SUM(USED_MB+FREE_MB)*100,2) pct_used
	  ,'['||DECODE(SUM(FREE_MB),0,'XXXXXXXXXXXXXXXXXXXX', NVL(RPAD(LPAD('X',(TRUNC(ROUND((SUM(USED_MB)/SUM(USED_MB+FREE_MB))*100,2)/5)),'X'),20,'-'),'--------------------'))||']' GRAPH
from (select NAME,STATE,TOTAL_MB,(TOTAL_MB - FREE_MB) USED_MB,FREE_MB
         from V$ASM_DISKGROUP) a
group by NAME,STATE,TOTAL_MB,USED_MB,FREE_MB
ORDER BY 7;



--DataGuard GAP

SELECT ARCH.THREAD# "Thread", ARCH.SEQUENCE# "Last Sequence Received", APPL.SEQUENCE# "Last Sequence Applied", (ARCH.SEQUENCE# - APPL.SEQUENCE#) "Difference" 
FROM (SELECT THREAD# ,SEQUENCE# FROM V$ARCHIVED_LOG WHERE (THREAD#,FIRST_TIME ) IN (SELECT THREAD#,MAX(FIRST_TIME) 
FROM V$ARCHIVED_LOG GROUP BY THREAD#)) ARCH, (SELECT THREAD# ,SEQUENCE# FROM V$LOG_HISTORY WHERE (THREAD#,FIRST_TIME ) IN (SELECT THREAD#,MAX(FIRST_TIME) FROM V$LOG_HISTORY GROUP BY THREAD#)) 
APPL WHERE ARCH.THREAD# = APPL.THREAD# ORDER BY 1;

select inst_id, process, status, thread#, sequence#, block#, blocks from gv$managed_standby where process in ('MRP0');

--Query alto consumo

    SELECT username,a.sid,serial#,spid,module,status,logon_time,FIRST_LOAD_TIME,to_char(LAST_LOAD_TIME,'DD-MON-YYYY HH24:MI') LAST_LOAD_TIME,executions,rows_processed,CPU_TIME_MIN,elapsed_time_min,pga_max_mem_mb,pga_alloc_mem_mb,pga_used_mem_mb,pga_freeable_mem_mb,SQL_ID,sql_text
from
( select * from 
(SELECT NVL(s.username, '(oracle)') AS username,
       s.sid,s.paddr,
       s.serial#,
       p.spid,
       ROUND(p.pga_used_mem/1024/1024,2) AS pga_used_mem_mb,
       ROUND(p.pga_alloc_mem/1024/1024,2) AS pga_alloc_mem_mb,
       ROUND(p.pga_freeable_mem/1024/1024,2) AS pga_freeable_mem_mb,
       ROUND(p.pga_max_mem/1024/1024,2) AS pga_max_mem_mb,
       s.status,
       s.module,
       TO_CHAR(s.logon_Time,'DD-MON-YYYY HH24:MI') AS logon_time,
       s.last_call_et AS last_call_et_secs
FROM   v$session s,
       v$process p
WHERE  s.paddr = p.addr
and s.service_name <>'SYS$BACKGROUND'
)) a,
(SELECT 
      sid,paddr,
      FIRST_LOAD_TIME,
      LAST_LOAD_TIME,
      executions,
      rows_processed,
      elapsed_time_min, 
      CPU_TIME_MIN,
	  SQL_ID,
      substr(sql_text,1,70) sql_text
FROM (SELECT   sesion.sid sid,sesion.paddr paddr,
               sql_text,
               a.FIRST_LOAD_TIME,
               a.LAST_LOAD_TIME,
			   a.executions,
               a.rows_processed,
                trunc((elapsed_time/1000000)/60,3) elapsed_time_min,
                trunc((CPU_TIME/1000000)/60,3) CPU_TIME_min,
				a.sql_id
          FROM v$sqlarea a, dba_users b,v$session sesion
         WHERE sesion.sql_hash_value = a.hash_value
           and sesion.sql_address = a.address
           and sesion.username is not null
		   AND   a.parsing_user_id = b.user_id
           AND b.username NOT IN ('SYS', 'SYSTEM', 'RMAN','SYSMAN','DBSNMP','PMONIT')
           AND a.buffer_gets > 10000
		   )
 where ROWNUM <= 10 AND elapsed_time_min >= 1
) cs
where a.paddr=cs.paddr
order by CPU_TIME_MIN desc,elapsed_time_min desc;

--Query TOP 20

Select parsing_schema_name,inst_id,CHILD_NUMBER,sql_plan_baseline,sql_profile,plan_hash_value,
to_char(last_active_time,'DD/MM/YY HH24:MI:SS' ) last_active_time,executions, round(elapsed_time/executions/1000/1000,3) elapsed_time_executions,
rows_processed,sql_id,sql_fulltext
from gv$sql where last_active_time>sysdate-1/24 
and executions <> 0 
and rownum < 20 order by elapsed_time/executions desc;

-- Check Backup
set linesize 9999
col backup_size format a50
SELECT INPUT_TYPE BACKUP_TYPE, STATUS, TO_CHAR(START_TIME,'dd/mm/yyyy hh24:mi:ss') as START_TIME, 
TO_CHAR(END_TIME,'dd/mm/yyyy hh24:mi:ss') as END_TIME, TRUNC((ELAPSED_SECONDS/60),2) ELAPSED_TIME, 
OUTPUT_BYTES_DISPLAY BACKUP_SIZE, OUTPUT_DEVICE_TYPE OUTPUT_DEVICE FROM V$RMAN_BACKUP_JOB_DETAILS 
where start_time > SYSDATE -7 and INPUT_TYPE != 'ARCHIVELOG' ORDER BY END_TIME DESC ;
 
-- Check Backup ARC
 
SELECT INPUT_TYPE BACKUP_TYPE, STATUS STATUS, TO_CHAR(START_TIME,'dd/mm/yyyy hh24:mi:ss') as START_TIME, 
TO_CHAR(END_TIME,'dd/mm/yyyy hh24:mi:ss') as END_TIME, TRUNC((ELAPSED_SECONDS/60),2) ELAPSED_TIME, 
OUTPUT_BYTES_DISPLAY BACKUP_SIZE, OUTPUT_DEVICE_TYPE OUTPUT_DEVICE FROM V$RMAN_BACKUP_JOB_DETAILS 
where start_time > SYSDATE -1 and INPUT_TYPE = 'ARCHIVELOG' ORDER BY END_TIME  DESC;

-- Check FRA
col name format a10
SELECT  
NAME
,FLOOR (space_limit/1024/1024) Size_MB
,CEIL (space_used/1024/1024) Used_MB
,ROUND((space_used/space_limit)*100,2) pct_used
,'['||DECODE((space_limit-space_used),0,'XXXXXXXXXXXXXXXXXXXX', NVL(RPAD(LPAD('X',(TRUNC(ROUND((space_used/space_limit)*100,2)/5)),'X'),20,'-'),'--------------------'))||']' GRAPH
FROM    v$recovery_file_dest;

-- Check Alert Log
ALTER SESSION SET NLS_DATE_FORMAT = 'DD/MM/YY HH24:MI:SS';

set linesize 9999
col originating_timestamp format a18
col host_id format a40
col host_address format a15
col message_text format a150

select 
to_char(dae.originating_timestamp, 'DD/MM/YY HH24:MI:SS') as originating_timestamp,
i.instance_name,
dae.host_id,
dae.host_address,
case dae.message_type when 1 then 'UNKNOWN' when 2 then 'INCIDENT_ERROR' when 3 then 'ERROR' when 4 then 'WARNING' when 5 then 'NOTIFICATION' when 6 then 'TRACE' end as message_type, 
case dae.message_level when 1 then 'CRITICAL' when 2 then 'SEVERE' when 8 then 'IMPORTANT' when 16 then 'NORMAL' end as message_level, 
dae.message_text 
from v$diag_alert_ext dae, v$instance i
where dae.message_text like '%ORA-%'
and dae.originating_timestamp >= sysdate-1
order by 1 desc;





-- sessoes ativas
COLUMN username FORMAT A10
COLUMN osuser FORMAT A10
COLUMN spid FORMAT A10
COLUMN service_name FORMAT A15
COLUMN module FORMAT A60
COLUMN machine FORMAT A60
COLUMN logon_time FORMAT A20

SELECT s.inst_id,
	   NVL(s.username, '(oracle)') AS username,
       s.osuser,
       s.sid,
       s.serial#,
       p.spid,
       s.lockwait,
       s.status,
       s.machine,
       s.program,
       TO_CHAR(s.logon_Time,'DD-MON-YYYY HH24:MI:SS') AS logon_time,
       s.last_call_et AS last_call_et_secs,
       s.module,
       s.action,
       s.client_info,
       s.client_identifier
FROM   gv$session s,
       gv$process p
WHERE  s.paddr  = p.addr
AND    s.status = 'ACTIVE'
ORDER BY s.username, s.osuser;

-- usuarios ativos
COLUMN username FORMAT A30
COLUMN osuser FORMAT A20
COLUMN spid FORMAT A10
COLUMN service_name FORMAT A15
COLUMN module FORMAT A60
COLUMN machine FORMAT A60
COLUMN logon_time FORMAT A20

SELECT s.inst_id, NVL(s.username, '(oracle)') AS username,
       s.osuser,
       s.sid,
       s.serial#,
       p.spid,
       s.lockwait,
       s.status,
       s.machine,
       s.program,
       TO_CHAR(s.logon_Time,'DD-MON-YYYY HH24:MI:SS') AS logon_time,
       s.last_call_et AS last_call_et_secs,
       s.module,
       s.action,
       s.client_info,
       s.client_identifier
FROM   gv$session s,
       gv$process p
WHERE  s.paddr  = p.addr
AND    s.status = 'ACTIVE'
AND    s.username IS NOT NULL
ORDER BY s.username, s.osuser;

-- Sql em execução
set linesize 9999
COL SID FORMAT 99999
COL STATUS FORMAT A8
COL PROCESS FORMAT A10
COL SCHEMANAME FORMAT A16
COL OSUSER  FORMAT A16
COL SQL_TEXT FORMAT A120 HEADING 'SQL QUERY'
COL PROGRAM	FORMAT A60

SELECT s.sid,
       s.status,
       s.process,
       s.schemaname,
       s.osuser,
       a.sql_text,
       p.program
FROM   v$session s,
       v$sqlarea a,
       v$process p
WHERE  s.SQL_HASH_VALUE = a.HASH_VALUE
AND    s.SQL_ADDRESS = a.ADDRESS
AND    s.PADDR = p.ADDR;

-- all sessions
COLUMN username FORMAT A30
COLUMN osuser FORMAT A20
COLUMN spid FORMAT A10
COLUMN service_name FORMAT A15
COLUMN module FORMAT A45
COLUMN machine FORMAT A30
COLUMN logon_time FORMAT A20

SELECT NVL(s.username, '(oracle)') AS username,
       s.osuser,
       s.sid,
       s.serial#,
       p.spid,
       s.lockwait,
       s.status,
       s.service_name,
       s.machine,
       s.program,
       TO_CHAR(s.logon_Time,'DD-MON-YYYY HH24:MI:SS') AS logon_time,
       s.last_call_et AS last_call_et_secs,
       s.module,
       s.action,
       s.client_info,
       s.client_identifier
FROM   v$session s,
       v$process p
WHERE  s.paddr = p.addr
ORDER BY s.username, s.osuser;

set linesize 9999
col username format a30 
col service_name format a30
select * from (select s.inst_id, s.sid, s.serial#, s.username, s.machine, gv.sql_fulltext, gv.sql_id, s.last_call_et,
 s.logon_time, s.status, s.SERVICE_NAME from gv$sql gv, gv$session s where gv.sql_id=s.sql_id and gv.inst_id=s.inst_id and username is not null and s.status='ACTIVE' 
 order by s.last_call_et desc ) where rownum <=50;


select * from (select s.inst_id, s.sid, s.serial#, s.username, s.machine, gv.sql_fulltext, gv.sql_id, s.last_call_et,
 --gv.child_number, --gv.disk_reads, --gv.executions, --gv.first_load_time, --gv.last_load_time, 
 s.logon_time, s.status, s.SERVICE_NAME from gv$sql gv, gv$session s where gv.sql_id=s.sql_id and gv.inst_id=s.inst_id and username is not null and s.status='ACTIVE' 
 --and s.username='USERNAME' --and s.machine like '%lx93%' --and username<>'SYS' 
 order by s.last_call_et desc ) where rownum <=50;
 
 
 
select 
inst_id,
NVL(username, '(oracle)') AS username,
status,
count(*)
from gv$session
group by inst_id, username, status
order by 1,3 desc;

 
select 
machine,
status,
count(*)
from gv$session
group by machine, status
order by 1,2,3 desc;

###################

set linesize 9999
col host_name format a50
col uptime format a30
select  
host_name
,instance_name
,status
,to_char(startup_time,'DD-MON-YYYY HH24:MI') startime
,floor(sysdate - startup_time)|| ' Dias '||trunc( 24*((sysdate-startup_time)-trunc(sysdate-startup_time)))||' Horas '||
mod(trunc(1440*((sysdate-startup_time)-trunc(sysdate-startup_time))), 60)||' Minutos '  as "Uptime"
from gv$instance;

col resource_name format a30
select inst_id, resource_name, current_utilization, max_utilization, limit_value
from gv$resource_limit
where resource_name in ('sessions', 'processes')
order by 1,2;

set linesize 9999
col username format a30 
col service_name format a30
select * from (
select s.inst_id, s.sid, s.serial#, s.username, s.machine, gv.sql_fulltext, gv.sql_id, s.last_call_et, s.logon_time, s.status, s.SERVICE_NAME 
from gv$sql gv, gv$session s 
where gv.sql_id=s.sql_id 
and gv.inst_id=s.inst_id 
and username is not null 
and s.status='ACTIVE' 
order by s.last_call_et desc ) 
where rownum <=50;

select 
inst_id,
machine,
status,
count(*)
from gv$session
group by inst_id, machine, status
order by 3 desc, 2;


select 
machine,
count(*)
from gv$session
group by machine
order by 1,2 desc;

########################

ALTER SESSION SET NLS_DATE_FORMAT = 'DD/MM/YY HH24:MI:SS';

set linesize 9999
col originating_timestamp format a18
col host_id format a40
col host_address format a15
col message_text format a150

select 
to_char(dae.originating_timestamp, 'DD/MM/YY HH24:MI:SS') as originating_timestamp,
i.instance_name,
dae.inst_id,
dae.host_id,
dae.host_address,
case dae.message_type when 1 then 'UNKNOWN' when 2 then 'INCIDENT_ERROR' when 3 then 'ERROR' when 4 then 'WARNING' when 5 then 'NOTIFICATION' when 6 then 'TRACE' end as message_type, 
case dae.message_level when 1 then 'CRITICAL' when 2 then 'SEVERE' when 8 then 'IMPORTANT' when 16 then 'NORMAL' end as message_level, 
dae.message_text 
from v$diag_alert_ext dae, v$instance i
where dae.message_text like '%ORA-%'
and dae.originating_timestamp >= sysdate-1
order by 1 desc;

#####################

SELECT inst_id,DECODE(request,0,'Holder: ','Waiter: ')||sid sess, id1, id2, lmode, request, type FROM GV$LOCK WHERE (id1, id2, type) IN (SELECT id1, id2, type FROM gV$LOCK WHERE request>0) ORDER BY id1, request;

set linesize 1000
column waiting_session heading 'WAITING|SESSION'
column holding_session heading 'HOLDING|SESSION'
column lock_type format a15
column mode_held format a15
column mode_requested format a15
select
waiting_session,
holding_session,
lock_type,
mode_held,
mode_requested,
lock_id1,
lock_id2
from
dba_waiters;

column sid_ser format a12 heading 'session,|serial#'; 
column username format a12 heading 'os user/|db user'; 
column process format a9 heading 'os|process'; 
column spid format a7 heading 'trace|number'; 
column owner_object format a35 heading 'owner.object'; 
column locked_mode format a13 heading 'locked|mode'; 
column status format a8 heading 'status'; 
select 
    substr(to_char(l.session_id)||','||to_char(s.serial#),1,12) sid_ser, 
    substr(l.os_user_name||'/'||l.oracle_username,1,12) username, 
    l.process, 
    p.spid, 
    substr(o.owner||'.'||o.object_name,1,35) owner_object, 
    decode(l.locked_mode, 
             1,'No Lock', 
             2,'Row Share', 
             3,'Row Exclusive', 
             4,'Share', 
             5,'Share Row Excl', 
             6,'Exclusive',null) locked_mode, 
    substr(s.status,1,8) status 
from 
    v$locked_object l, 
    all_objects     o, 
    v$session       s, 
    v$process       p 
where 
    l.object_id = o.object_id 
and l.session_id = s.sid 
and s.paddr      = p.addr 
and s.status != 'KILLED';


select inst_id,sid, SOFAR, to_char(LAST_UPDATE_TIME,'DD-MON-RRRR:HH24:MI:SS') , to_char(start_time,'DD-MON-RRRR:HH24:MI:SS'),TIME_REMAINING from gV$SESSION_LONGOPS where time_remaining > 0 and TOTALWORK != 0;

col DTS format a22
col inst_sid heading "INST_ID|:SID" format a7
col username format a15
col machine format a12
col sql_exec_start   heading "SQL|START|D HH:MM:SS" format a11
col sql_id format a13
col module format a16
col event format a33
col SEQ# format 99990
col wait_sec heading "WAIT|(SEC)" format 99999

select inst_id||chr(58)||sid as inst_sid
   ,username
   ,case
      when machine like '%\%' then substr(machine,(instr(machine,'\',1)+1),length(machine)) -- WINDOWS HOST NAME FORMANT'
      when machine like '%.%' then substr(machine,1,(instr(machine,'.',1)-1))               -- UNIX HOST NAME FORMANT
      else machine
   end machine
   ,(sysdate - sql_exec_start) day(1) to second(0) as sql_exec_start
   ,sql_id
   ,substr(module,1,15) module
   ,substr
      (case time_since_last_wait_micro
         when 0 then (case wait_class when 'Idle' then '*IDLE* '||event else event end)
         else 'ON CPU'
         end
      ,1,33) event
   ,seq#
   ,(case time_since_last_wait_micro
      when 0 then wait_time_micro
      else time_since_last_wait_micro
      end) /1000000 wait_sec
from gv$session
where inst_id||chr(58)||sid <> sys_context ('USERENV','INSTANCE')||chr(58)||sys_context ('USERENV','SID')
   and username is not null
   and status='ACTIVE'
order by sql_exec_start,
   username,
   sql_id,
   machine,
   sid;

set serveroutput on size 999999
SELECT * FROM TABLE(DBMS_XPLAN.display_cursor('31ts7qayn2vbj')); 

select * from v$sql_plan where sql_id ='31ts7qayn2vbj';


-- check startup
set linesize 9999
col host_name format a50
col uptime format a30
select  
host_name
,instance_name
,status
,instance_role
,to_char(startup_time,'DD-MON-YYYY HH24:MI') startime
,floor(sysdate - startup_time)|| ' Dias '||trunc( 24*((sysdate-startup_time)-trunc(sysdate-startup_time)))||' Horas '||
mod(trunc(1440*((sysdate-startup_time)-trunc(sysdate-startup_time))), 60)||' Minutos '  as "Uptime"
from gv$instance;

-- Check DiskGroup

select 
NAME
,STATE
,TOTAL_MB
,USED_MB
,FREE_MB
,ROUND(SUM(USED_MB)/SUM(USED_MB+FREE_MB)*100,2) pct_used       
,'['||DECODE(SUM(FREE_MB),0,'XXXXXXXXXXXXXXXXXXXX', NVL(RPAD(LPAD('X',(TRUNC(ROUND((SUM(USED_MB)/SUM(USED_MB+FREE_MB))*100,2)/5)),'X'),20,'-'),'--------------------'))||']' GRAPH 
from (
select NAME
,STATE
,TOTAL_MB
,(TOTAL_MB - FREE_MB) USED_MB
,FREE_MB          
from V$ASM_DISKGROUP) a group by NAME,STATE,TOTAL_MB,USED_MB,FREE_MB ORDER BY 7;
 
-- Check FRA
col name format a10
SELECT  
NAME
,FLOOR (space_limit/1024/1024) Size_MB
,CEIL (space_used/1024/1024) Used_MB
,ROUND((space_used/space_limit)*100,2) pct_used
,'['||DECODE((space_limit-space_used),0,'XXXXXXXXXXXXXXXXXXXX', NVL(RPAD(LPAD('X',(TRUNC(ROUND((space_used/space_limit)*100,2)/5)),'X'),20,'-'),'--------------------'))||']' GRAPH
FROM    v$recovery_file_dest;


select INPUT_TYPE BACKUP_TYPE,status, TO_CHAR(START_TIME,'dd/mm/yyyy hh24:mi:ss') as START_TIME, TO_CHAR(END_TIME,'dd/mm/yyyy hh24:mi:ss') as END_TIME from V$RMAN_BACKUP_JOB_DETAILS
where start_time > SYSDATE -7 and INPUT_TYPE != 'ARCHIVELOG' ORDER BY END_TIME DESC ;


-- Check Backup
set linesize 9999
col backup_size format a50
SELECT INPUT_TYPE BACKUP_TYPE, STATUS, TO_CHAR(START_TIME,'dd/mm/yyyy hh24:mi:ss') as START_TIME, 
TO_CHAR(END_TIME,'dd/mm/yyyy hh24:mi:ss') as END_TIME, TRUNC((ELAPSED_SECONDS/60),2) ELAPSED_TIME, 
OUTPUT_BYTES_DISPLAY BACKUP_SIZE, OUTPUT_DEVICE_TYPE OUTPUT_DEVICE FROM V$RMAN_BACKUP_JOB_DETAILS 
where start_time > SYSDATE -7 and INPUT_TYPE != 'ARCHIVELOG' ORDER BY END_TIME DESC ;
 
-- Check Backup ARC
 
SELECT INPUT_TYPE BACKUP_TYPE, STATUS STATUS, TO_CHAR(START_TIME,'dd/mm/yyyy hh24:mi:ss') as START_TIME, 
TO_CHAR(END_TIME,'dd/mm/yyyy hh24:mi:ss') as END_TIME, TRUNC((ELAPSED_SECONDS/60),2) ELAPSED_TIME, 
OUTPUT_BYTES_DISPLAY BACKUP_SIZE, OUTPUT_DEVICE_TYPE OUTPUT_DEVICE FROM V$RMAN_BACKUP_JOB_DETAILS 
where start_time > SYSDATE -1 and INPUT_TYPE = 'ARCHIVELOG' ORDER BY END_TIME  DESC;

-- Check tablespace

select total.ts tablespace, DECODE(total.mb,null,'OFFLINE',dbat.status) status, total.mb total_mb,NVL(total.mb - free.mb,total.mb) used_mb, NVL(free.mb,0) free_mb, DECODE(total.mb,NULL,0,NVL(ROUND((total.mb - free.mb)/(total.mb)*100,2),100)) pct_used,CASE WHEN (total.mb IS NULL) THEN '['||RPAD(LPAD('OFFLINE',13,'-'),20,'-')||']' ELSE '['|| DECODE(free.mb, null,'XXXXXXXXXXXXXXXXXXXX',NVL(RPAD(LPAD('X',trunc((100-ROUND( (free.mb)/(total.mb) * 100, 2))/5),'X'),20,'-'),'--------------------'))||']' END as GRAPH from (select tablespace_name ts, sum(bytes)/1024/1024 mb from dba_data_files group by tablespace_name) total,(select tablespace_name ts, sum(bytes)/1024/1024 mb  from dba_free_space group by tablespace_name) free, dba_tablespaces dbat  where total.ts not in ('TEMP','TMP') AND total.ts=free.ts(+) and total.ts=dbat.tablespace_name  UNION ALL  select sh.tablespace_name,'TEMP', SUM(sh.bytes_used+sh.bytes_free)/1024/1024 total_mb, SUM(sh.bytes_used)/1024/1024 used_mb, SUM(sh.bytes_free)/1024/1024 free_mb,ROUND(SUM(sh.bytes_used)/SUM(sh.bytes_used+sh.bytes_free)*100,2) pct_used, '['||DECODE(SUM(sh.bytes_free),0,'XXXXXXXXXXXXXXXXXXXX', NVL(RPAD(LPAD('X',(TRUNC(ROUND((SUM(sh.bytes_used)/SUM(sh.bytes_used+sh.bytes_free))*100,2)/5)),'X'),20,'-'),'--------------------'))||']'  FROM v$temp_space_header sh WHERE sh.tablespace_name NOT IN ('TEMP','TMP') GROUP BY tablespace_name order by 6;

-- check tablespace max

SELECT df.tablespace_name tablespace_name,
 (df.bytes - sum(fs.bytes)) / (df.maxbytes) * 100 max_ts_pct_used
FROM dba_free_space fs,
 (select tablespace_name,
 sum(bytes) bytes,
 sum(decode(maxbytes, 0, bytes, maxbytes)) maxbytes,
 max(autoextensible) autoextensible
 from dba_data_files
 group by tablespace_name) df
WHERE fs.tablespace_name (+) = df.tablespace_name
GROUP BY df.tablespace_name, df.bytes, df.maxbytes
order by 2 desc;

-- alert log
select to_char (ORIGINATING_TIMESTAMP, 'DD-MM-YYYY HH24:MI') data,
 message_text
 from x$dbgalertext
 where ORIGINATING_TIMESTAMP > (SYSDATE -1)
 and message_text like 'ORA-%'
 order by 1 desc;
 
-- caso nao tenha a view acima precisar ver o alertlog e usar o filtro
/*
cat alert*log |
awk 'BEGIN{buf=""}
/[0-9]:[0-9][0-9]:[0-9]/{buf=$0}
/ORA-/{print buf,$0}'
*/

-- check dataguard
SELECT ARCH.THREAD# "Thread", ARCH.SEQUENCE# "Last Sequence Received", APPL.SEQUENCE# "Last Sequence Applied", (ARCH.SEQUENCE# - APPL.SEQUENCE#) "Difference"  FROM (SELECT THREAD# ,SEQUENCE# FROM V$ARCHIVED_LOG WHERE (THREAD#,FIRST_TIME ) IN (SELECT THREAD#,MAX(FIRST_TIME)  FROM V$ARCHIVED_LOG GROUP BY THREAD#)) ARCH, (SELECT THREAD# ,SEQUENCE# FROM V$LOG_HISTORY WHERE (THREAD#,FIRST_TIME ) IN (SELECT THREAD#,MAX(FIRST_TIME) FROM V$LOG_HISTORY GROUP BY THREAD#))  APPL WHERE ARCH.THREAD# = APPL.THREAD# ORDER BY 1;
 

```