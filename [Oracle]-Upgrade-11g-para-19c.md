Esse passo-a-passo tem o objetivo de demonstrar uma técnica utilizada para migrar banco de dados Oracle 11g para 19c, existem outras diversas maneiras de se efetuar este procedimento, essa foi a técnica escolhida e abordada por melhor se adaptar ao meu cenário atual.



Em construção.
--Origem
S.O
1. Configuração
1.1 Criar diretorio para os dumps
````
[oracle@scream01 ~]$ cd /u01
[oracle@scream01 ~]$ mkdir tts
````
Database
1. Configuração
1.1 Executar os scripts de usuário e roles para gerar os DDLs
````
select 'CREATE USER '||username||' IDENTIFIED BY test DEFAULT TABLESPACE SYSTEM;' from dba_users where username in ('<USER1>','<USERn>');
````
1.1.1
````
select 'ALTER USER ' ||username||' DEFAULT TABLESPACE '||default_tablespace||';' from dba_users where username in ('<USER1>','<USERn>');

select 'ALTER USER ' ||username||' QUOTA UNLIMITED ON '||tablespace_name||';' from DBA_TS_QUOTAS where username in ('<USER1>','<USERn>') and tablespace_name not in ('SYSTEM','SYSAUX','USERS') and MAX_BYTES=-1;
````
1.2 Criar o diretorios
````
CREATE OR REPLACE DIRECTORY DATA_PUMP_DIR as '/u01/tts';

CREATE DIRECTORY S_DIRECTORY as '<DISKGROUP_NAME>/<DB_NAME>/DATAFILE/';
````

1.3 Executar script de preparação do TTS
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
1.4 Gerar tts dump com expdp
````
vi tts_expdp.par

directory=DATA_PUMP_DIR
dumpfile=dp_tts.dmp
logfile=dp_ttsexp.log
transport_full_check=no
transport_tablespaces=<TABLESPACE_NAME_1>,<TABLESPACE_NAME_n>

expdp system parfile=tts_expdp.par
````
1.5 Enviar o dump para o servidor de destino
````
scp dp_tts.dmp oracle@<SERVIDOR_DE_DESTINO>:/u01/tts/
````

--Destino
S.O
1.Configuração
1.1 Criar diretorio para os dumps
````
cd /u01/
mkdir tts
````
1.2 Cadastrar entrada do TNSNAMES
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

Database
1. Configuração
1.1 Criar diretorio com full path para receber os datafiles e db link
````
CREATE DIRECTORY D_DIRECTORY AS '<DISKGROUP_NAME>/<DB_NAME>/DATAFILE';

CREATE PUBLIC DATABASE LINK OMIGTTS CONNECT TO SYSTEM IDENTIFIED BY ORACLE USING 'OMIGTTS';
````
1.2 Executar os ddls de usuários e roles gerados na origem
````
Executar script gerado em Origem > Database > Configuração > 1.1
````
1.2 Efetuar deploy e configurar a proc de clone dos datafiles, para mais informações clique [aqui](https://github.com/ralfsilvadba/dba-day-b-day/tree/master/scripts/migration_datafile)
````
INSERT INTO CONTROL_MIGRATION(ID_MIGRATION,S_DIRECTORY,D_DIRECTORY,S_DATABASE_LINK,NR_LOCK_FILES) VALUES(1,'S_DIRECTORY','D_DIRECTORY','OMIGTTS',3);

INSERT INTO CONTROL_MIGRATION_FILE VALUES (1,'TS_DAT_01.259.891670945','TS_DAT_01.259',0,0);
INSERT INTO CONTROL_MIGRATION_FILE VALUES (1,'TS_DAT_01.260.891670947','TS_DAT_01.260',0,0);

COMMIT;
````
1.3 Executar o clone dos datafiles
````
sqlplus -s / as sysdba @proc_migra_datafile &

````
1.4 Gerar import do TTS com os datafiles já migrados 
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
1.5 Colocar as tablespaces em RD
````
ALTER TABLESPACE <TABLESPACE_NAME> READ WRITE;
````
1.6 Alterar default tablespace e quota dos usuários
````
Executar script gerado em Origem > Database > Configuração > 1.1.1
````
1.7 Fazer o impdp de objetos com network link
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
1.8 Recompilar todos os objetos
````
@?/rdbms/admin/utlrp 4
````


/*Refs
Master Note for Transportable Tablespaces (TTS) -- Common Questions and Issues (Doc ID 1166564.1)
How to Move a Database Using Transportable Tablespaces (Doc ID 1493809.1)
*/

