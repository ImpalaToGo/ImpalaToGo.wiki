Disclaimer : although some TPCDS data and queries where used - these results do not adhere to TPC rules, were not audited and should not be seen as official TPCDS results.

The goal of this benchmark is to give you some idea what performance to expect from ImpalaToGo and give some idea if it makes sense to try migration from the hive.
 
Setup: 
Hive : 
Version : 0.13 (EMR) 
Machines: 1 m3.xlarge master + 3 m3.xlarge

ImpalaToGo : 0.94 (based on Impala 2.0) on single m3.large machine.

(so hardware strength is about x6 in favor of Hive).

Data: TPCDS scale 1. (1 GB of data). You can find it on s3://impalatogo/tpcds1

Methodology:
For hive we run queries one after another. For ImpalaToGo - before each query we clear the cache and restart cluster. Then we run query twice - to measue work with s3 and then again to measure effect of the cache.

Results:
Query Q96:  
Hive : 42 seconds.
ImpalaToGo  : First run 14 seconds. Second run 4.9 seconds. 

Q



Queries: 
Q96.


select  count(*) 
from store_sales
    ,household_demographics 
    ,time_dim, store
where ss_sold_time_sk = time_dim.t_time_sk   
    and ss_hdemo_sk = household_demographics.hd_demo_sk 
    and ss_store_sk = s_store_sk
    and time_dim.t_hour = 8
    and time_dim.t_minute >= 30
    and household_demographics.hd_dep_count = 5
    and store.s_store_name = 'ese'
order by count(*) limit 100

hive:
select  count(*) as c
from store_sales
    ,household_demographics 
    ,time_dim, store
where ss_sold_time_sk = time_dim.t_time_sk   
    and ss_hdemo_sk = household_demographics.hd_demo_sk 
    and ss_store_sk = s_store_sk
    and time_dim.t_hour = 8
    and time_dim.t_minute >= 30
    and household_demographics.hd_dep_count = 5
    and store.s_store_name = 'ese'
order by c desc limit 100


Hive (1+3 m3.xlarge : 42 seconds)
Impala (1 m3.large)  First run:  14 sec; Second run  4.9











