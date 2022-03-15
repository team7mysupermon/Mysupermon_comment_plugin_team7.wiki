## Comment syntax SQL

```sql
--Single line comment, will comment the entire line after the symbol eg:
SELECT * --FROM x
/*
Also a comment
on more than one line.
Can also be used in the middle of a line eg:
*/
SELECT /*A select statement */ * FROM x
```

## Appending comment

- Method 1: treat query and comment as a string and concatenate the two:

```java
String query = " SELECT *
		 FROM x
		 WHERE id < 100 ";

String comment = "-- Query to select id's larger than 100";

String queryWithComment = query + comment;

jdbcTemplate.query(queryWithComment, ...);
```

```sql
---normal query
SELECT  address_id, address 
FROM public.address

---comment is added
SELECT  address_id, address 
FROM public.address  /*{"METHODNAME":"run",
			 "HOST_NAME":"LAPTOP-75RC5TDB",
			 "LOCALHOST":"LAPTOP-75RC5TDB/198.18.15.122",
			"IP_ADDRESS":"198.18.15.122",
			 "CLASSNAME":"StartStopRepository",
		      "CURRENT_TIME":"2021-12-2209:16:05.949",
		       "PACKAGENAME":"com.supermon.mongodb.config"}*/;

-- here is available on pg_stat_statements what our agent is readings
SELECT calls,rows ,query 
FROM pg_stat_statements 
WHERE query LIKE '%address_id%';
```