Estou deixando aqui nesta página quais são as atividades que no meu ponto de vista julgo necessário efetuar a configuração após a criação do banco de dados usando o utilitário DBCA. Lembrando que, a configuração mostrada aqui não é uma recomendação, apenas demonstro quais são os pontos importantes para a minha administração.

#### 1. Parâmetros
```
ALTER SYSTEM SET FILESYSTEMIO_OPTIONS=SETALL SCOPE=SPFILE SID='*';
ALTER SYSTEM SET SEC_CASE_SENSITIVE_LOGON=FALSE SCOPE=SPFILE SID='*';
ALTER SYSTEM SET TIMED_STATISTICS=TRUE SCOPE=SPFILE SID='*';
ALTER SYSTEM SET STATISTICS_LEVEL=TYPICAL SCOPE=SPFILE SID='*';
ALTER SYSTEM SET OPTIMIZER_INDEX_CACHING=20 SCOPE=SPFILE SID='*';
ALTER SYSTEM SET OPTIMIZER_INDEX_COST_ADJ=50 SCOPE=SPFILE SID='*';
ALTER SYSTEM SET OPTIMIZER_MODE=ALL_ROWS SCOPE=SPFILE SID='*';
ALTER SYSTEM SET AUDIT_TRAIL=DB SCOPE=SPFILE SID='*';
ALTER SYSTEM SET CURSOR_SHARING=EXACT SCOPE=SPFILE SID='*';
ALTER SYSTEM SET DB_FILES=1024 SCOPE=SPFILE SID='*';
ALTER SYSTEM SET DISK_ASYNCH_IO=TRUE SCOPE=SPFILE SID='*';
ALTER SYSTEM SET FAST_START_MTTR_TARGET=300 SCOPE=SPFILE SID='*';
ALTER SYSTEM SET FAST_START_PARALLEL_ROLLBACK=LOW SCOPE=SPFILE SID='*';
ALTER SYSTEM SET JOB_QUEUE_PROCESSES=1000 SCOPE=SPFILE SID='*';
ALTER SYSTEM SET OPEN_CURSORS=1000 SCOPE=SPFILE SID='*';
ALTER SYSTEM SET PARALLEL_DEGREE_POLICY=MANUAL SCOPE=SPFILE SID='*';
ALTER SYSTEM SET PROCESSES=1024 SCOPE=SPFILE SID='*';
ALTER SYSTEM SET RECYCLEBIN=ON SCOPE=SPFILE SID='*';
ALTER SYSTEM SET SESSIONS=1560 SCOPE=SPFILE SID='*';
ALTER SYSTEM SET WORKAREA_SIZE_POLICY=AUTO SCOPE=SPFILE SID='*';
ALTER SYSTEM SET USE_LARGE_PAGES=ONLY SCOPE=SPFILE SID='*';
ALTER SYSTEM SET MEMORY_MAX_TARGET=0 SCOPE=SPFILE SID='*';
ALTER SYSTEM SET MEMORY_TARGET=0 SCOPE=SPFILE SID='*';
ALTER SYSTEM SET SGA_MAX_SIZE=8G SCOPE=SPFILE SID='*';
ALTER SYSTEM SET SGA_TARGET=8G SCOPE=SPFILE SID='*';
ALTER SYSTEM SET PGA_AGGREGATE_TARGET=2G SCOPE=SPFILE SID='*';
ALTER SYSTEM SET DG_BROKER_START=TRUE SCOPE=SPFILE SID='*';
```

#### 2. Estatísticas de I/O

Consultar se os datafiles se encontram com o ASYNCH_IO habilitado, a coluna "ASYNCH_IO" da consulta abaixo deve retornar para todos os datafiles o valor "ASYNC_ON";

```
COL NAME FORMAT A50
SELECT NAME,ASYNCH_IO FROM V$DATAFILE F,V$IOSTAT_FILE I
WHERE  F.FILE#=I.FILE_NO;
```

Consultar qual a quantidade de discos disponíveis no ambiente, o resultado da consulta será utilizado como parâmetro do pacote "DBMS_RESOURCE_MANAGER.CALIBRATE_IO" para coletar as estatísticas

```
SELECT COUNT(*) FROM V$ASM_DISK;
```

Executar a coleta informando a quantidade atual de discos e o máximo de latência aceita

```
SET SERVEROUTPUT ON

DECLARE

lat  INTEGER;

iops INTEGER;

mbps INTEGER;

num_disk INTEGER;

BEGIN

SELECT COUNT(*) INTO num_disk from v$asm_disk;
--DBMS_RESOURCE_MANAGER.CALIBRATE_IO (<NUM_DISKS>, <MAX_LATENCY>, iops, mbps, lat);
DBMS_RESOURCE_MANAGER.CALIBRATE_IO (18, 10, iops, mbps, lat);     

DBMS_OUTPUT.PUT_LINE ('max_iops = ' || iops);

DBMS_OUTPUT.PUT_LINE ('latency  = ' || lat);

DBMS_OUTPUT.PUT_LINE('max_mbps = ' || mbps);

DBMS_OUTPUT.PUT_LINE('num_disk = ' || num_disk);
end;

/
```

Após execução conseguimos consultar os valores coletados utilizando a consulta abaixo

```
SELECT TO_CHAR(start_time, 'DD/MM/YYYY hh24:mi:ss') as start_time,
	   TO_CHAR(end_time, 'DD/MM/YYYY hh24:mi:ss') as end_time,
	   max_iops,
	   max_mbps,
	   max_pmbps,
	   latency,
	   num_physical_disks as disks
	FROM dba_rsrc_io_calibrate;

```

#### 3. Datafiles, Tempfiles & Tablespace

Alterar os arquivos de dados e temporário habilitando o crescimento automático para as tablespaces SYSTEM, SYSAUX, TEMPs e UNDOs. 

Identificando os arquivos de dados e undo

```
SELECT DT.NAME FROM V$DATAFILE DT INNER JOIN V$TABLESPACE TB ON DT.TS# = TB.TS# WHERE TB.NAME IN ('SYSTEM','SYSAUX')  OR TB.NAME LIKE '%UNDO%';
```

Habilitando o crescimento automático para cada arquivo listado na consulta acima

```
ALTER DATABASE DATAFILE '&FILE_NAME' AUTOEXTEND ON NEXT 1G MAXSIZE 30G';
```

Agora faço o mesmo para os arquivos temporários no entanto utilizando uma outra consulta

```
SELECT TF.NAME FROM V$TEMPFILE TF INNER JOIN V$TABLESPACE TB ON TF.TS# = TB.TS# WHERE TB.NAME LIKE '%TEMP%';
```

Habilitando o crescimento automático para cada arquivo temporário listado na consulta acima

```
ALTER DATABASE TEMPFILE '&TEMP_FILE_NAME' AUTOEXTEND ON NEXT 1G MAXSIZE 30G;
```

Alterar a tablespace USERS para somente leitura

```
ALTER TABLESPACE USERS READ ONLY;
```

#### 4. Profile
```
ALTER PROFILE DEFAULT LIMIT PASSWORD_LIFE_TIME UNLIMITED;
```

#### 5. Redo Log

Aqui identifico os arquivos de log e seus respectivos tamanhos, este é um processo que passa por revisão de acordo com um calendário definido por mim pois, assim consigo garantir que o banco de dados segue com o tamanho correto de log para atender a carga de trabalho sem causar problemas de performance.

Adicionando novos grupos de redo log, normalmente defino 4 grupos com dois logs cada.

```
ALTER DATABASE  ADD LOGFILE THREAD 1 GROUP 5 ('+DG_REDO','+DG_FRA') SIZE 500M;
```

Após criação dos novos logs utilizo a consulta abaixo para identificar os logs que não possuem o mesmo tamanho e apagar.

```
COMPUTE SUM OF SIZE_MB ON REPORT
BREAK ON REPORT
SET LINES 1000
COLUMN REDOLOG_FILE_NAME FORMAT A50
SELECT
    A.GROUP#,
    A.THREAD#,
    A.SEQUENCE#,
    A.ARCHIVED,
    A.STATUS,
    B.MEMBER    AS REDOLOG_FILE_NAME,
  (A.BYTES/1024/1024) AS SIZE_MB
FROM V$LOG A
JOIN V$LOGFILE B ON A.GROUP#=B.GROUP#
ORDER BY A.GROUP# ASC;
```

Com base no resultado da consulta acima apago os logs que não possuem o novo tamanho que eu defini

```
ALTER DATABASE DROP LOGFILE GROUP &1;
```

#### 6. Controlfile

Valido apenas se os controlfiles se encontram multiplexados

```
SHOW PARAMETERS CONTROL_FILES;
```

#### 7. Flashback

Alguns pontos importantes sobre o flashback, o parâmetro "_DB_FLASHBACK_LOG_MIN_SIZE" deve ter o mesmo tamanho dos redo logs, o valor do parâmetro "DB_FLASHBACK_RETENTION_TARGET" é definido em minutos. Também neste ponto aproveito para habilitar o force logging do banco de dados

```
ALTER SYSTEM RESET LOG_ARCHIVE_DEST SID='*' SCOPE=SPFILE;
ALTER SYSTEM SET DB_RECOVERY_FILE_DEST='+DG_FRA' SID='*' SCOPE=SPFILE;
ALTER SYSTEM SET DB_RECOVERY_FILE_DEST_SIZE=450G SID='*' SCOPE=SPFILE;
ALTER SYSTEM SET DB_FLASHBACK_RETENTION_TARGET=720 SID='*' SCOPE=SPFILE;
ALTER SYSTEM SET "_DB_FLASHBACK_LOG_MIN_SIZE"=524288000 SID='*' SCOPE=SPFILE;
ALTER SYSTEM SET "_DB_FLASHBACK_LOG_MIN_TOTAL_SPACE"=25G SID='*' SCOPE=SPFILE;
```

Utilizo o comando abaixo para habilitar a feature de flashback

```
ALTER DATABASE FLASHBACK ON;
```

Habilitando o force logging

```
ALTER DATABASE FORCE LOGGING;
```

#### 8. HugePages

Esta configuração depende de cada versão de sistema operacional utilizado no seu ambiente, então estou deixando aqui o método que eu utilizo para efetuar esta configuração.

Utilizo a formula abaixo para calcular quantas paginas tenho que alocar no HugePages sem ultrapassar 75% da memória física total disponível no host, para efetuar o cálculo eu converto todos os valores para bytes. Estou considerando aqui também que cada página tem um tamanho de 2048 kB

```
SGA + PGA + (Número de processos * 25 MB)
8 GB + 2 GB + (300 * 50 ) = 18 GB
```

Para efetuar a configuração eu arredondei o cálculo acima para 18 GB sendo assim podemos dividir este valor por dois e configurar os arquivos necessários no Oracle Linux 7. Um ponto importante, é necessário desabilitar o transparent hugepages para tal feito acessamos o arquivo "/etc/default/grub" com o usuãrio "root" e no parâmetro "GRUB_CMDLINE_LINUX" adicionamos o seguinte texto "transparent_hugepage=never" como demonstro abaixo

```
18 GB / 2048 kB = 9000

vi /etc/sysctl.conf

vm.nr_hugepages = 9000

vi /etc/security/limits.conf --Adicionar no final do arquivo

oracle  hard    memlock 18432000
oracle  soft    memlock 18432000

vi /etc/default/grub

GRUB_TIMEOUT=5
GRUB_DISTRIBUTOR="$(sed 's, release .*$,,g' /etc/system-release)"
GRUB_DEFAULT=saved
GRUB_DISABLE_SUBMENU=true
GRUB_TERMINAL_OUTPUT="console"
GRUB_CMDLINE_LINUX="crashkernel=auto rd.lvm.lv=sisOperacional/root rd.lvm.lv=sisOperacional/swap rd.lvm.lv=sisOperacional/usr rhgb quiet transparent_hugepage=never numa=off"
GRUB_DISABLE_RECOVERY="true"

```

#### 9. Catalogo de backup

Neste ponto eu cadastro a entrada do catalogo de backup no arquivo de tnsnames do usuário oracle e registro o banco de dados no mesmo

```
vi $ORACLE_HOME/network/admin/tnsnames.ora

CATALOG =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = dbcatalog.example)(PORT = 1521))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = catalog)
    )
  )

rman target / catalog catalog/catalog@CATALOG

rman> register database;

```

Após toda a configuração realizada acima é necessário reiniciar o banco de dados e o servidor.