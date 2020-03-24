A padronização dos ambientes é um fator de extrema importância, que tem a finalidade de facilitar a administração, manutenção e quem sabe até futuras migrações, portanto estou deixando aqui quais são os padrões que eu defini para a minha administração.

#### ASM - Discos

Usando o exemplo abaixo para entender como funciona a nomenclatura

```
NAME                           STATE    LABEL                           PATH                                               HEADER_STATU
------------------------------ -------- ------------------------------- -------------------------------------------------- ------------
DG_REDO_0000                   NORMAL   FD_REDO_DISK_00                 /dev/oracleasm/disks/FD_REDO_DISK_00               MEMBER
DG_ARCH_0000                   NORMAL   FD_ARCH_DISK_00                 /dev/oracleasm/disks/FD_ARCH_DISK_00               MEMBER
DG_DATA_0000                   NORMAL   FD_DATA_DISK_00                 /dev/oracleasm/disks/FD_DATA_DISK_00               MEMBER
```


O padrão para label de disco segue a seguinte divisão, os dois primeiros caracteres definem o tipo de disco, os quatro caracteres após o primeiro underscore definem o objetivo daquele disco, após o segundo underscore utilizo a palavra "DISK" para afimar que se trata de um disco e por final temos a numeração do disco.


```
Qual tipo de disco esta apresentado?

FD - FlashDisk
MC - MechanicalDisk

Qual a finalidade do disco?

DATA - Datafiles e Tempfiles
REDO - Redo logs
ARCH - Área de archive/FRA
HIST - Datafiles históricos
OCR -  Oracle Cluster Registry
VOTE - Informações sobre os nodes

```

#### ASM - Grupo de disco (Diskgroup)

A mesma padronização ocorre na criação dos grupos de discos, no entanto de uma maneira mais simplória. O padrão de grupo de discos é montando por "DG_" seguido do seu objetivo

```
DATA - Dados
REDO - Redo logs
ARCH - Archive/FRA
HIST - Dados históricos
OCR - Oracle Cluster Registry
VOTE - Informações sobre os nodes

Exemplo

NAME                           STATE         TOTAL_MB
------------------------------ ----------- ----------
DG_VOTE                        MOUNTED           5115
DG_OCR                         MOUNTED           5115
DG_DATA                        MOUNTED        1535980
DG_REDO                        MOUNTED          10239
DG_ARCHIVE                     MOUNTED         102398

```

#### DB - Tablespace

Para definir a nomenclatura das tablespaces utilizo a sigla "TS_" seguida por seu objetivo

```
DATA - Dados
INDX - Índices
HIST - Histórico
MGMT - Gerenciamento

Exemplo

TABLESPACE                STATUS                TOTAL_MB  
------------------------- ---------- ------------------- 
TEMP                      TEMP                 63,487.00  
TS_INDX_00                ONLINE              335,872.00  
TS_DATA_00                ONLINE              868,352.00  
SYSAUX                    ONLINE               12,264.00  
USERS                     READ ONLY                 5.00  
SYSTEM                    ONLINE               10,240.00  
UNDOTBS1                  ONLINE               32,205.00  
UNDOTBS2                  ONLINE               32,205.00  
TS_MGMT_00                ONLINE                1,024.00  

```


É de suma importância tentar manter esse padrões tanto em produção quanto em ambientes de Dev/QAs para facilitar por exemplo um restore que deve ser efetuado, onde nesse cenário padronizado não temos o retrabalho de renomear os arquivos. Possibilitando também restaurar qualquer banco de dados em qualquer servidor somente redimensionando os recursos já existentes e também não menos importante, facilitar a manutenção automatizada.
