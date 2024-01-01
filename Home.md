# Executar comandos sql via nohup

Para executar queries via nohup basta seguir os passos abaixo:

1. Criar um arquivo chamado `run_sqlplus.sh` ou com um nome que desejar com a seguinte informação:

```bash
#!/bin/bash
sqlplus / as sysdba <<EOF
ALTER TABLE nome_da_tabela MOVE TABLESPACE nome_do_tablespace;
EXIT;
EOF

```

1. Dar permissão de execução para o arquivo

```bash
chmod +x run_sqlplus.sh
```

1. Agora basta executar o comando no nohup

```bash
nohup ./run_sqlplus.sh > /caminho/para/arquivo_de_log.out 2>&1 &
```

1. Execute o tail para ficar visualizando o log

```bash
tail -f /caminho/para/arquivo_de_log.out
```