O procedimento a seguir tem como objetivo criar uma replicação entre dois ou mais banco de dados que utilizam a tecnologia Oracle RAC. O método relatado aqui foi utilizado para migrar ambientes entre on-premises e Oracle Cloud.

Para que a replicação seja feita devemos seguir alguns pré-requisitos e boas práticas recomendadas pelo fabricante do produto, para evitar erros na configuração vamos seguir uma "receita".

É valido ressaltar que o procedimento realizado aqui foi aplicado na versão Oracle Database 12c Enterprise Edition Release 12.1.0.2.0.

### Resumo
1. Aplicar os pré-requisitos e boas práticas
2. Efetuar a configuração da comunicação inicial entre os bancos de dados
3. Duplicar o banco de dados
4. Habilitar o Broker e cadastrar os bancos de dados
4. Corrigir a configuração de comunicação para definitivo
5. Validar a configuração

Sabendo agora dessa receita vamos listar e aplicar as necessidades.

###  Pré-requisitos
````
1. ARCHIVELOG habilitado
2. A instância deve ser iniciada utilizando SPFILE
3. FORCE LOGGING habilitado
4. LOG_BUFFER => 256 MB a partir da versão 12.1+
5. DB_BLOCK_CHECKSUM setado como TYPICAL
6. STANDBY_FILE_MANAGEMENT setado como AUTO
7. DB_LOST_WRITE_PROTECT setado como TYPICAL
8. FAST_START_MTTR_TARGET setado com valor 300
9. DB_CREATE_ONLINE_LOG_DEST_1 setado com o diskgroup de dados
10. DB_CREATE_FILE_DEST setado com o diskgroup de dados
11. DB_RECOVERY_FILE_DEST setado com o diskgroup de recuperação
12. DB_RECOVERY_FILE_DEST_SIZE setado com um valor que atenda a necessidade
13. Online Redo logs com tamanho mínimo de 1GB para não Exadata e 4GB para Exadata. Mínimo de três grupos por thread
14. Standby Redo logs com tamanho igual ao Online Redo logs, mesma quantidade de grupos por thread que o Online Redo Logs
````

###  Boa práticas
````
1. USE_LARGE_PAGES setado como ONLY
2. RECYCLEBIN setado como ON
3. DG_BROKER_START setado como TRUE
4. DG_BROKER_CONFIG_FILEn configurado
5. FLASHBACK habilitado
6. DB_FLASHBACK_RETENTION_TARGET setado com valor mínimo de 120
7. COMPATIBLE setado com 4 decimais em todos os bancos
8. DB_FILES maior ou igual a 1024
9. DB_BLOCK_CHECKING setado para MEDIUM ou FULL
10. PARALLEL_THREADS_PER_CPU setado para 1
````


