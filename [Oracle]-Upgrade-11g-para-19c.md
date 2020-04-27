Esse passo-a-passo tem como objetivo demonstrar uma técnica utilizada para migrar banco de dados Oracle 11g para 19c, existem outras diversas maneiras de se efetuar este procedimento, essa foi a técnica escolhida e abordada por melhor se adaptar ao meu cenário atual.

Resumo do procedimento

#### Origem
Sistema Operacional
1. Criar um diretório para receber os dumps.

Banco de dados 

1. Gerar DDLs dos usuários e roles;
2. Gerar script de default tablespace e quotas;
3. Criar os diretórios;
4. Executar o script de validação das tablespaces;
5. Gerar o dump com os metadados das tablespaces;
6. Enviar o dump para o servidor de destino.

#### Destino
Sistema Operacional
1. Criar diretório para os dumps;
2. Cadastrar no arquivo "TNSNAMES" a entrada do banco de dados de origem.

Banco de dados

1. Criar os diretórios e database link;
2. Executar os DDLs de usuários e roles gerados na origem;
3. Configurar a procedure de copia de arquivos de dados, para mais informações clique [aqui](https://github.com/ralfsilvadba/dba-day-b-day/tree/master/scripts/migration_datafile);
4. Executar a procedure para copiar os arquivos de dados;
5. Gerar o parfile para importa os metadados das tablespaces ;
6. Alter as tablespaces de Read Only para Read Write;
7. Executar script de configuração de default tablespace e quotas;
8. Importar os metadados dos usuários utilizando NETWORK_LINK;
9. Recompilar todos os objetos.

Com base no resumo acima vamos dar inicio ao procedimento.

#### Origem
Sistema Operacional

1. Criar um diretório para receber os dumps
````
[oracle@scream01 ~]$ cd /u01
[oracle@scream01 ~]$ mkdir tts
````
Banco de dados
1. Gerar DDLs dos usuários e roles;
````
select 'CREATE USER '||username||' IDENTIFIED BY test DEFAULT TABLESPACE SYSTEM;' from dba_users where username in ('<USER1>','<USERn>');

select 'CREATE ROLE '||name||';' Stmt from dba_roles;
````
2. Gerar script de default tablespace e quotas;
````
select 'ALTER USER ' ||username||' DEFAULT TABLESPACE '||default_tablespace||';' from dba_users where username in ('<USER1>','<USERn>');

select 'ALTER USER ' ||username||' QUOTA UNLIMITED ON '||tablespace_name||';' from DBA_TS_QUOTAS where username in ('<USER1>','<USERn>') and tablespace_name not in ('SYSTEM','SYSAUX','USERS') and MAX_BYTES=-1;
````
3. Criar os diretórios;
````
CREATE OR REPLACE DIRECTORY DATA_PUMP_DIR as '/u01/tts';

CREATE DIRECTORY S_DIRECTORY as '<DISKGROUP_NAME>/<DB_NAME>/DATAFILE/';
````
4. Executar o script de validação das tablespaces
````
BEGIN
I := 0;
	FOR TS IN
	(SELECT TABLESPACE_NAME
	FROM DBA_TABLESPACES
	WHERE TABLESPACE_NAME NOT IN ('SYSTEM','SYSAUX','USERS') AND CONTENTS = 'PERMANENT')
	LOOP
	IF (I=0) THEN
	CHECKLIST := TS.TABLESPACE_NAME;
	ELSE
	CHECKLIST := CHECKLIST||','||TS.TABLESPACE_NAME;
	END IF;
	I := 1;
	END LOOP;
	DBMS_TTS.TRANSPORT_SET_CHECK(CHECKLIST,TRUE,TRUE);
END;
/

SELECT * FROM TRANSPORT_SET_VIOLATIONS;

ALTER TABLESPACE <TABLESPACE_NAME> READ ONLY;
````
5. Gerar o dump com os metadados das tablespaces
````
vi tts_expdp.par

directory=DATA_PUMP_DIR
dumpfile=dp_tts.dmp
logfile=dp_ttsexp.log
transport_full_check=no
transport_tablespaces=<TABLESPACE_NAME_1>,<TABLESPACE_NAME_n>

expdp system parfile=tts_expdp.par
````
6. Enviar o dump para o servidor de destino.
````
scp dp_tts.dmp oracle@<SERVIDOR_DE_DESTINO>:/u01/tts/
````

#### Destino
Sistema Operacional

1. Criar diretório para os dumps
````
cd /u01/
mkdir tts
````
2. Cadastrar no arquivo "TNSNAMES" a entrada do banco de dados de origem
````
cd $ORACLE_HOME/network/admin/
vi tnsnames.ora

OMIGTTS =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = origem.example)(PORT = 1521))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = MIGTTS)
    )
  )

tnsping OMIGTTS
````

Banco de dados

1. Criar os diretórios e database link
````
CREATE OR REPLACE DIRECTORY DATA_PUMP_DIR as '/u01/tts';

CREATE DIRECTORY D_DIRECTORY AS '<DISKGROUP_NAME>/<DB_NAME>/DATAFILE';

CREATE PUBLIC DATABASE LINK OMIGTTS CONNECT TO SYSTEM IDENTIFIED BY ORACLE USING 'OMIGTTS';
````
2. Executar os DDLs de usuários e roles gerados na origem
````
Executar o script gerado em Origem > Banco de dados > 1. Gerar DDLs dos usuários e roles
````
3. Configurar a procedure de copia de arquivos de dados, para mais informações clique [aqui](https://github.com/ralfsilvadba/dba-day-b-day/tree/master/scripts/migration_datafile)
````
INSERT INTO CONTROL_MIGRATION(ID_MIGRATION,S_DIRECTORY,D_DIRECTORY,S_DATABASE_LINK,NR_LOCK_FILES) VALUES(1,'S_DIRECTORY','D_DIRECTORY','OMIGTTS',3);

INSERT INTO CONTROL_MIGRATION_FILE VALUES (1,'TS_DAT_01.259.891670945','TS_DAT_01.259',0,0);
INSERT INTO CONTROL_MIGRATION_FILE VALUES (1,'TS_DAT_01.260.891670947','TS_DAT_01.260',0,0);

COMMIT;
````
4. Executar a procedure para copiar os arquivos de dados
````
sqlplus -s / as sysdba @proc_migra_datafile &

````
5. Gerar o parfile para importa os metadados das tablespaces
````
SET SERVEROUTPUT ON
DECLARE
FNAME VARCHAR(513);
I NUMBER := 0;
BEGIN
DBMS_OUTPUT.PUT_LINE('DIRECTORY=DATA_PUMP_DIR');
DBMS_OUTPUT.PUT_LINE('DUMPFILE=DP_TTS.DMP');
DBMS_OUTPUT.PUT_LINE('LOGFILE=DP_TTSIMP.LOG');
DBMS_OUTPUT.PUT('TRANSPORT_DATAFILES=');
FOR DF IN
(SELECT DIRECTORY_PATH ||'/'|| D_FILE_NAME FILE_NAME FROM DBA_DIRECTORIES DD INNER JOIN CONTROL_MIGRATION CM ON DD.DIRECTORY_NAME = CM.D_DIRECTORY INNER JOIN CONTROL_MIGRATION_FILE CMF ON CM.ID_MIGRATION = CMF.ID_MIGRATION)
LOOP
IF (I!=0) THEN
DBMS_OUTPUT.PUT_LINE(''''||FNAME||''',');
END IF;
I := 1;
FNAME := DF.FILE_NAME;
END LOOP;
DBMS_OUTPUT.PUT_LINE(''''||FNAME||'''');
DBMS_OUTPUT.PUT_LINE('');
END;
/

cd /u01/tts

vi tts_impdp.par

DIRECTORY=DATA_PUMP_DIR
DUMPFILE=DP_TTS.DMP
LOGFILE=DP_TTSIMP.LOG
TRANSPORT_DATAFILES='+DG_DATA/NFEDEV/DATAFILE/TS_DAT_01.259','+DG_DATA/NFEDEV/DATAFILE/TS_DAT_01.260'

impdp system parfile=tts_impdp.par
````
6. Alter as tablespaces de Read Only para Read Write
````
ALTER TABLESPACE <TABLESPACE_NAME> READ WRITE;
````
7. Executar script de configuração de default tablespace e quotas;
````
Executar script gerado em Origem > Banco de dados > 2. Gerar script de default tablespace e quotas
````
8. Importar os metadados dos usuários utilizando NETWORK_LINK
````
vi user_metadata.par

directory=DATA_PUMP_DIR
logfile=user_metadata.log
schemas=<USER1>,<USERn>
CONTENT=METADATA_ONLY
network_link=OMIGTTS
parallel=8
CLUSTER=N

````
9. Recompilar todos os objetos
````
@?/rdbms/admin/utlrp 4

select count(*), status from dba_objects group by status;
````


#### Referências

Master Note for Transportable Tablespaces (TTS) -- Common Questions and Issues (Doc ID 1166564.1)

How to Move a Database Using Transportable Tablespaces (Doc ID 1493809.1)

[DBMS_FILE_TRANSFER](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_FILE_TRANSFER.html)

[Upgrade / Migrate / Consolidate to 19c](http://apex.oracle.com/pls/apex/f?p=202202:2:::::P2_SUCHWORT:upgrade19c)