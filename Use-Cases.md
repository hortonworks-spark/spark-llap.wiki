### Assumption

For all use cases, make it sure that the permission of Hive warehouse is 700.
It means non-`hive` user like `spark` can not access the secured tables.

```bash
$ hadoop fs -ls /apps/hive/
Found 1 items
drwx------   - hive hdfs          0 2017-02-01 20:52 /apps/hive/warehouse
```

In addition, make it sure that `hive.warehouse.subdir.inherit.perms=true`.
Newly created tables will inherit the permission by default.

### Case 1: Secure Spark Thrift Server with Fine-Grained Access

Run Spark Thrift Server with LLAP as `hive`. Then, Apache Ranger policies
rule Spark Thrift Server and Hive Thrift Server together seamlessly
as a single control center.

In the building section, we will describe
how to patch and how to build. For testing, refer the
[test document](https://github.com/hortonworks-spark/spark-llap/blob/master/src/test/python/README.md).

### Case 2: Shells (`spark-shell` or `pyspark`)

A non-Hive user also runs `spark-shell` or `pyspark` like the followings.
The user can see only the accessible data.

```bash
$ bin/spark-shell --jars spark-llap_2.11-1.0.3-2.1.jar --conf spark.sql.hive.llap=true
scala> sql("show databases").show()
+------------+
|databaseName|
+------------+
|    db_spark|
+------------+
```

```bash
$ bin/pyspark --jars spark-llap_2.11-1.0.3-2.1.jar --conf spark.sql.hive.llap=true
>>> sql("show databases").show()
+------------+
|databaseName|
+------------+
|    db_spark|
+------------+
```

### Case 3: Applications

A non-Hive user also can submit his spark job like the following.
Note that it will fail without `spark.sql.hive.llap=true` configuration.
You can find the full examples at `examples/src/main/python/spark_llap_sql.py`.

```python
spark = SparkSession \
    .builder \
    .appName("Spark LLAP SQL Python") \
    .master("yarn") \
    .enableHiveSupport() \
    .config("spark.sql.hive.llap", "true") \
    .getOrCreate()
spark.sql("show databases").show()
spark.sql("select * from db_spark.t_spark").show()
spark.stop()
```