To run ImpalaToGo over nested data (like JSON)
----

ImpalaToGo started support of nested data with JSON format support. The only difference is CREATE TABLE statement where JSON fields path is mapped to table column's as described below.
(Example data residing in [s3n://partitioned-data/jsonGen/](s3n://partitioned-data/jsonGen/))

0. ####New "CREATE TABLE" statement:
    ```sql
    create external table json_gen_nested_file
    (
    i_id            char(50) nested_path 'identity.id',
    i_name          char(50) nested_path 'identity.name'
    ) ROW FORMAT JSON lines terminated BY '\n' location '/data/';
    ```
    > Note the **JSON** format for rows.

 
1. ####Consider next JSON datafile:
    ```json
    { "identity" : { "id" : "GUID1", "name" : "Kate"},
      "actions"  : []
    }LF
    { "identity" : { "id" : "GUID2"},
      "actions"  : []
    }LF
    { "actions"  : []
    }
    ```

    Here, we have 2 rows according to table definition:
    ```sh
    i_id       |   i_name
    ___________|_________
    GUID1      |   Kate
    GUID2      |
    ```

2. ####Run regular query

    ```sql
    select * from json_gen_nested_file order by i_id limit 100;
    select count(i_id) from json_gen_nested_file where i_name LIKE 'Kate%' limit 10;
    ```

    > Note, instead **SELECT COUNT(*)**, consider running **SELECT COUNT(any_field)** (see issue [#71](../issues/71) for details).
    
    