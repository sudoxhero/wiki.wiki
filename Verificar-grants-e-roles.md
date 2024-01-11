# Verificar grants e roles

Para verificar quais roles tem usuário:
```
set linesize 9999
col grantee format a40
col granted_role format a30

select * from dba_role_privs where grantee = 'usuario';
```

# Para verificar quais privilégios tem objeto
```
set linesize 9999
col grantee format a40
col owner format a15
col table_name format a50
col grantor format a15
col privilege format a30

select * from dba_tab_privs where table_name = 'object_name';
```