
#### Recursos utilizados
```
Sistema Operacional: Oracle Linux Server release 7.7 x64
vCPU: 8
Memória: 20 GB
Swap: 16 GB
Oracle Database 19c (19.3)
Oracle Database 19c Grid Infrastructure (19.3) 
Discos
1x 50 GB -> Dados
```
#### Variáveis de ambiente dos usuários oracle e grid
```
Incluir no ".bash_profile" localizado no home de cada usuário.

#Oracle
#export ORACLE_SID=
export ORACLE_BASE=/u01/app/oracle
export ORACLE_HOME=$ORACLE_BASE/product/19.3.0.0/dbhome_1
export LD_LIBRARY_PATH=$ORACLE_HOME/lib:/lib:/usr/lib
export CLASSPATH=$ORACLE_HOME/JRE:$ORACLE_HOME/jlib:$ORACLE_HOME/rdbms/jlib
export PATH=$PATH:$HOME/bin:$ORACLE_HOME/bin:$ORACLE_HOME/lib:$OEM13C_BASE/bin:$OEM13C_BASE/lib:$ORACLE_HOME/OPatch

#Grid
#export ORACLE_SID=
export ORACLE_BASE=/u01/app/grid
export ORACLE_HOME=/u01/app/19.3.0.0/grid
export LIBPATH=$ORACLE_HOME/lib
export LD_LIBRARY_PATH=$ORACLE_HOME/lib:/lib:/usr/lib
export CLASSPATH=$ORACLE_HOME/JRE:$ORACLE_HOME/jlib:$ORACLE_HOME/rdbms/jlib
export PATH=$PATH:$HOME/bin:$ORACLE_HOME/bin:$ORACLE_HOME/OPatch

```
#### Configuração do Sistema Operacional
```
#Todos os comandos deste trecho são executados com o usuário root.

#Instalar o pacote pré-install do Oracle 19c
yum install -y oracle-database-preinstall-19c

#Adicionar o usuário grid
useradd -u 54321 -g oinstall -G dba,asmdba,asmoper,asmadmin,racdba grid

#Incluir o servidor no final do arquivo hosts
#Obtendo o IP
ifconfig

#Obetendo o hostname
hostname

#Incluindo no arquivo
vi /etc/hosts

192.168.100.5 example.domain example

#Desabilitar o firewall
systemctl stop firewalld
systemctl disable firewalld

#Criar os diretórios
mkdir -p /u01/app/19.3.0.0/grid
mkdir -p /u01/app/grid
chown -R grid:oinstall /u01
mkdir -p /u01/app/oracle/product/19.3.0.0/dbhome_1/
chown -R oracle:oinstall /u01/app/oracle
mkdir -p /u01/admin/log
chown -R oracle:oinstall /u01/admin

#Os binários de instalação podem ser obtidos no site da Oracle. Os mesmos devem ser enviados para o servidor que será instalado e devem estar no ORACLE_HOME de cada usuário.

#Oracle
scp LINUX.X64_193000_db_home.zip oracle@example.domain:/u01/app/oracle/product/19.3.0.0/dbhome_1/

cd $ORACLE_HOME
unzip LINUX.X64_193000_db_home.zip

#Grid
scp LINUX.X64_193000_grid_home.zip oracle@example.domain:/u01/app/19.3.0.0/grid/

cd $ORACLE_HOME

unzip LINUX.X64_193000_grid_home.zip

#Instalar o pacote cvu 
rpm -ivh /u01/app/19.3.0.0/grid/cv/rpm/cvuqdisk-1.0.10-1.rpm

#Instalar o oracleasm-support
yum install -y oracleasm-support

#Configurar o oracleasm
oracleasm configure -i

Configuring the Oracle ASM library driver.

Default user to own the driver interface []: grid
Default group to own the driver interface []: asmadmin
Start Oracle ASM library driver on boot (y/n) [y]: 
Scan for Oracle ASM disks on boot (y/n) [y]: 
Writing Oracle ASM library driver configuration: done

#Identificar os discos particionar e entregar para o oracleasm
#Estou utilizando o "grep" no comando abaixo para filtrar a saída trazendo somente os discos de 50 GB existentes no ambiente.
fdisk -l |grep 53.7

Disk /dev/sdh: 53.7 GB, 53687091200 bytes, 104857600 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disk label type: dos
Disk identifier: 0x00000000

fdisk /dev/sdh

Command (m for help): n
Select (default p): p
Partition number (1-4, default 1): 1
First sector (2048-2097151, default 2048): 
Command (m for help): w

oracleasm createdisk FD_DATA_DISK_00 /dev/sdh1

```
#### Configurando o ResponseFile do Oracle Database 19c Grid Infrastructure
```
#Vamos configurar as sessões A, B, G e Management Options no arquivo "gridsetup.rsp" localizado em "/u01/app/19.3.0.0/grid/install/response/".

#Sessão A
INVENTORY_LOCATION=/u01/app/oraInventory
oracle.install.option=HA_CONFIG
ORACLE_BASE=/u01/app/grid

#Sessão B
oracle.install.asm.OSDBA=asmdba
oracle.install.asm.OSOPER=asmoper
oracle.install.asm.OSASM=asmadmin
oracle.install.crs.config.scanType=LOCAL_SCAN
oracle.install.crs.config.ClusterConfiguration=STANDALONE
oracle.install.crs.config.configureAsExtendedCluster=false

#Sessão G
oracle.install.asm.SYSASMPassword=ORACLE
oracle.install.asm.diskGroup.name=DG_DATA
oracle.install.asm.diskGroup.redundancy=EXTERNAL
oracle.install.asm.diskGroup.AUSize=4
oracle.install.asm.diskGroup.disks=/dev/oracleasm/disks/FD_DATA_DISK_00
oracle.install.asm.diskGroup.diskDiscoveryString=/dev/oracleasm/disks/*
oracle.install.asm.monitorPassword=ORACLE

#Management Options
oracle.install.crs.rootconfig.executeRootScript=true
oracle.install.crs.rootconfig.configMethod=ROOT

```
##### No final irei deixar o RespondeFile deste passo.


#### Iniciando a instalação do Oracle Database 19c Grid Infrastructure utilizando o modo silencioso com o usuário grid
```
cd $ORACLE_HOME

./gridSetup.sh -silent -ignorePrereqFailure -responseFile /u01/app/19.3.0.0/grid/install/response/gridsetup.rsp

#O resultado do comando deve ser semelhante a saída abaixo

Launching Oracle Grid Infrastructure Setup Wizard...

[WARNING] [INS-30011] The SYS password entered does not conform to the Oracle recommended standards.
   CAUSE: Oracle recommends that the password entered should be at least 8 characters in length, contain at least 1 uppercase character, 1 lower case character and 1 digit [0-9].
   ACTION: Provide a password that conforms to the Oracle recommended standards.
[WARNING] [INS-30011] The ASMSNMP password entered does not conform to the Oracle recommended standards.
   CAUSE: Oracle recommends that the password entered should be at least 8 characters in length, contain at least 1 uppercase character, 1 lower case character and 1 digit [0-9].
   ACTION: Provide a password that conforms to the Oracle recommended standards.
[WARNING] [INS-32047] The location (/u01/app/oraInventory) specified for the central inventory is not empty.
   ACTION: It is recommended to provide an empty location for the inventory.

 Enter password for 'root' user: 
[WARNING] [INS-13014] Target environment does not meet some optional requirements.
   CAUSE: Some of the optional prerequisites are not met. See logs for details. gridSetupActions2020-03-30_01-19-12PM.log
   ACTION: Identify the list of failed prerequisite checks from the log: gridSetupActions2020-03-30_01-19-12PM.log. Then either from the log file or from installation manual find the appropriate configuration to meet the prerequisites and fix it manually.
The response file for this session can be found at:
 /u01/app/19.3.0.0/grid/install/response/grid_2020-03-30_01-19-12PM.rsp

You can find the log of this install session at:
 /tmp/GridSetupActions2020-03-30_01-19-12PM/gridSetupActions2020-03-30_01-19-12PM.log
You can find the log of this install session at:
 /u01/app/oraInventory/logs/UpdateNodeList2020-03-30_01-19-12PM.log
Successfully Setup Software with warning(s).
Moved the install session logs to:
 /u01/app/oraInventory/logs/GridSetupActions2020-03-30_01-19-12PM
```

#### Configurando o ResponseFile do Oracle Database 19c
```
#As configurações devem ser feitas no arquivo "db_install.rsp" localizado em "/u01/app/oracle/product/19.3.0.0/dbhome_1/install/response/".

oracle.install.option=INSTALL_DB_SWONLY
UNIX_GROUP_NAME=oinstall
INVENTORY_LOCATION=/u01/app/oraInventory
ORACLE_BASE=/u01/app/oracle
oracle.install.db.InstallEdition=EE
oracle.install.db.OSDBA_GROUP=dba
oracle.install.db.OSOPER_GROUP=oper
oracle.install.db.OSBACKUPDBA_GROUP=backupdba
oracle.install.db.OSDGDBA_GROUP=dgdba
oracle.install.db.OSKMDBA_GROUP=kmdba
oracle.install.db.OSRACDBA_GROUP=racdba
oracle.install.db.rootconfig.executeRootScript=true
oracle.install.db.rootconfig.configMethod=ROOT
```
##### No final irei deixar o RespondeFile deste passo.


#### Iniciando a instalação do Oracle Database 19c utilizando o modo silencioso com o usuário oracle
```
cd $ORACLE_HOME

./runInstaller -silent -ignorePrereqFailure -responseFile /u01/app/oracle/product/19.3.0.0/dbhome_1/install/response/db_install.rsp
Launching Oracle Database Setup Wizard...


 Enter password for 'root' user: 
[WARNING] [INS-13014] Target environment does not meet some optional requirements.
   CAUSE: Some of the optional prerequisites are not met. See logs for details. /u01/app/oraInventory/logs/InstallActions2020-03-30_02-00-18PM/installActions2020-03-30_02-00-18PM.log
   ACTION: Identify the list of failed prerequisite checks from the log: /u01/app/oraInventory/logs/InstallActions2020-03-30_02-00-18PM/installActions2020-03-30_02-00-18PM.log. Then either from the log file or from installation manual find the appropriate configuration to meet the prerequisites and fix it manually.
The response file for this session can be found at:
 /u01/app/oracle/product/19.3.0.0/dbhome_1/install/response/db_2020-03-30_02-00-18PM.rsp

You can find the log of this install session at:
 /u01/app/oraInventory/logs/InstallActions2020-03-30_02-00-18PM/installActions2020-03-30_02-00-18PM.log
Successfully Setup Software.
```

#### Arquivos
[db_response](https://github.com/ralfsilvadba/dba-day-b-day/blob/master/responsefile/db_response.rsp) e 
[grid_response](https://github.com/ralfsilvadba/dba-day-b-day/blob/master/responsefile/grid_response.rsp)