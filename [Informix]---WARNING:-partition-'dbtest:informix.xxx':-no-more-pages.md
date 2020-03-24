Especificamente na data de ontem 23/04/2020, um erro foi apresentado em uma rotina que é executada todos os dias em um banco de dados Informix, investigando encontrei no log a seguinte mensagem:

 ```WARNING: partition 'dbtest:informix.xxx': no more pages```

A tabela chegou a seu limite de páginas alocadas/utilizadas, quando esse fato acontece não conseguimos mais inserir dados na tabela. 

Estou deixando aqui o procedimento caso seja necessário utiliza-lo em um momento futuro.

#### 1. Checar a quantidade de paginas alocadas e usadas
```
oncheck -pt <database>:<table_name>

TBLspace Report for dbtest:informix.table_name

    Physical Address               4:2376
    Creation date                  01/25/2015 08:10:30
    TBLspace Flags                 802        Row Locking
                                              TBLspace use 4 bit bit-maps
    Maximum row size               322       
    Number of special columns      0         
    Number of keys                 0         
    Number of extents              122       
    Current serial value           1         
    Current SERIAL8 value          1         
    Current BIGSERIAL value        1         
    Current REFID value            1         
    Pagesize (k)                   4         
    First extent size              394052    
    Next extent size               3072000   
 ** Number of pages allocated      16777215  
 ** Number of pages used           16777215  
    Number of data pages           16773053  
    Number of rows                 201276636 
    Partition partnum              4194473   
    Partition lockid               4194473
```

#### 2. Gerar o dll da tabela com problema
```
dbschema -d <database> -t <table_name> -ss

{ TABLE "informix".table_name row size = 322 number of columns = 13 index size = 25 }

create table "informix".table_name 
  (
    cd_est char(4) not null ,
    cd_prod char(12) not null ,
    dt_proc date not null ,
    tp_processo char(1) not null ,
    idt_recal char(1),
    qtd_estoque integer not null ,
    qtd_transito integer,
    vl_custo decimal(16,2) not null ,
    vl_custo_recal decimal(16,2) not null ,
    dt_recal datetime year to second,
    dt_atu_custo datetime year to second,
    mt_inclusao char(8) not null ,
    ms_erro char(250)
  ) extent size 1576208 next size 12000 lock mode row;

revoke all on "informix".table_name from "public" as "informix";

create unique index "informix".index_name on "informix".table_name 
    (cd_estab,cd_prod,dt_proc) using btree  in dbs_index8k;

```
#### 3. Efetuar unload dos dados
```
unload to table_name.unl
select * from table_name;

```
#### 4. Recriar a tabela alterando nome e dbspace
```
create table "informix".table_name_new 
  (
    cd_est char(4) not null ,
    cd_prod char(12) not null ,
    dt_proc date not null ,
    tp_processo char(1) not null ,
    idt_recal char(1),
    qtd_estoque integer not null ,
    qtd_transito integer,
    vl_custo decimal(16,2) not null ,
    vl_custo_recal decimal(16,2) not null ,
    dt_recal datetime year to second,
    dt_atu_custo datetime year to second,
    mt_inclusao char(8) not null ,
    ms_erro char(250)
  ) in dbsdata16k lock mode row;

revoke all on "informix".table_name_new from "public" as "informix";

create unique index "informix".index_name on "informix".table_name_new 
    (cd_estab,cd_prod,dt_proc) using btree  in dbsindex16k;
```
#### 5. Carregar os dados na nova tabela
```
load from table_name.unl
insert into table_name_new;
```
#### 6. Apagar a tabela de origem e renomear a nova
```
DROP TABLE TABLE_NAME;

RENAME TABLE TABLE_NAME_NEW TO TABLE_NAME;
```

Este procedimento foi executado em um banco de dados Informix versão 12.10. Essa foi a minha abordagem para corrigir o problema. No entanto, temos outra técnicas que poderiam ser utilizadas, facilitando o caminho e o tempo gasto.