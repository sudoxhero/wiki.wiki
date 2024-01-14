Para executar queries via nohup basta seguir os passos abaixo:

## Criar arquivo sh
1. Criar um arquivo chamado `run_sqlplus.sh` ou com um nome que desejar com a seguinte informação:

```bash
#!/bin/bash
sqlplus / as sysdba <<EOF
<query>
EXIT;
EOF

```

2. Dar permissão de execução para o arquivo

```bash
chmod +x run_sqlplus.sh
```

3. Agora basta executar o comando no nohup

```bash
nohup ./run_sqlplus.sh > /caminho/para/arquivo_de_log.out &
```

4. Execute o tail para ficar visualizando o log