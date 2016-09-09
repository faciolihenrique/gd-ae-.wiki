# Rodando
## Script
Um script pra rodar o foi inserido no projeto. Para executá-lo torne-o em um executável com o comando `chmod +x run_script.sh` e o execute com:

```
./run_script
```
### first
essa opção executa um pequeno instalador que leva você a configurar o arquivo config.json mais as migrações do banco de dados
```
./run_script first
```

### config
essa opção executa um pequeno instalador que leva você a configurar o arquivo config.json mantendo todo o banco de dados atual
```
./run_script config
```


### reset
essa opção reseta o banco de dados sqlite do 0, mantendo o config.json intacto
```
./run_script reset
```

### clean
essa opção reseta apenas as migrações mantendo o arquivo sqlite e o config.json intacto
```
./run_script clean
```