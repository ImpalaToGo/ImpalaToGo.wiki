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
    ) ROW FORMAT JSON lines terminated BY '\n' location 's3n://partitioned-data/jsonGen/data/';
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

3. ####Consider more complex example, with a mapping to an element of a nested collection. Suppose next JSON datafile:
    ```json
    {"details":{"last_name":"Evans","email":"revans8r@wiley.com", "country":"Bulgaria",   
                "ip_address":"215.89.211.109", 
                "skills":[{"lang":"cplus","level":10},{"lang":"java"},{"lang":"scala"}]
               }, 
     "id":316
    } LF 
    {"id":317,
     "details":{"first_name":"Kelly","last_name":"Day","email":"kday8s@virginia.edu", 
                "country":"China","ip_address":"236.42.28.199",
                "skills":[{"lang":"java","level":8}]
               }
    } LF
    {"id":318,
     "details":{"first_name":"Ralph","last_name":"Wagner","email":"rwagner8t@bing.com", 
                "country":"United States","ip_address":"36.33.231.123"
               }
    }
    ```
    And the entity of interest is the {"details.skills.lang";"details.skills.level"}.

4. #### Corresponding "CREATE TABLE" statement:
    ```sql
    create external table json_gen_collection_element_map_file
    (
    i_language   char(10) nested_path 'details.skills.lang',
    i_level      int      nested_path 'details.skills.level'
    ) ROW FORMAT JSON lines terminated BY '\n' location 's3n://partitioned-data/jsonGen/data/';
    ```
    Here, we'll have 2 rows according to table definition:
    ```sh
    i_language |   i_level
    ___________|_________
    cplus      |   10
    java       |   NULL
    scala      |   NULL
    java       |   8
    ```
5. ####Run some query

    ```sql
    select count(i_language) from json_gen_collection_element_map_file; 
    select count(i_level) from json_gen_collection_element_map_file;
    ```
    
    ```bash
    Query 1 : rows = 4
    Query 2 : rows = 2
    ```

    > Note, instead **SELECT COUNT(*)**, consider running **SELECT COUNT(any_field)** (see issue [#71](../issues/71) for details).
    
    