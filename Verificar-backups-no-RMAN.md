Para verificar se tem backup no RMAN podemos utilizar o comando LIST. 

## Listar todos os backups existentes:
```RMAN> LIST BACKUP;```

## Listar todos os backups banco de dados:
```RMAN> LIST BACKUP OF DATABASE;```

## Listar todos os backups de um datafile:
```RMAN> LIST BACKUP OF DATAFILE <file#>;```

## Listar todos os backups de archivelog:
```RMAN> LIST BACKUP OF ARCHIVELOG ALL```

## Listar todos os backups de archivelog em 24h:
```RMAN> LIST BACKUP OF ARCHIVELOG FROM TIME 'sysdate-1';```

## Listar todos os backups de archivelog sequencia:
```RMAN> LIST BACKUP OF ARCHIVELOG FROM SEQUENCE <seq_no> thread <thread_no>;```

## Listar todos os backups de controlfile:
```RMAN> LIST BACKUP OF CONTROLFILE```

## Listar todos os backups de spfile:
```RMAN> LIST BACKUP OF SPFILE```






