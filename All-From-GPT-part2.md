how to make jdbc connection from spark job in java give proper code and configuration details for cluster mode

<pre>
import java.sql.*;
import java.util.*;
import org.apache.spark.*;
import org.apache.spark.api.java.*;
import org.apache.spark.api.java.function.*;
import org.apache.spark.sql.*;

public class JDBCExample {
    public static void main(String[] args) {
        // Set connection properties
        Map<String, String> options = new HashMap<>();
        options.put("url", "jdbc:postgresql://db-host:5432/mydb");
        options.put("dbtable", "mytable");
        options.put("user", "user");
        options.put("password", "password");

        // Create SparkConf and SparkContext
        SparkConf conf = new SparkConf().setAppName("JDBC Example");
        JavaSparkContext sc = new JavaSparkContext(conf);

        // Read data from JDBC
        Dataset<Row> jdbcDF = spark.read().format("jdbc").options(options).load();

        // Perform operations on the DataFrame
        // ...

        // Close SparkContext
        sc.close();
    }
}

</pre>

This example shows how to use the spark.read().format("jdbc") method to read data from a JDBC data source in a Spark job. The options map contains the connection properties such as the JDBC URL, the table name, the user name, and the password.

When running this job on a cluster, you need to make sure that the JDBC driver is available on all the worker nodes. You can do this by including the JDBC driver as a dependency in your project and packaging it with your job, or by making the JDBC driver available on the classpath of the worker nodes.

You also need to configure the SparkConf with the appropriate master URL and configuration options for your cluster. For example, if you are running on a standalone cluster, you can set the master URL to "spark://master:7077". If you are running on a cluster managed by a cluster manager such as YARN or Mesos, you will need to configure the cluster manager's URL and other settings.


--------------------------------

modify above code if iam using yarn cluster and oracle database 


Here is an example of how to make a JDBC connection from a Spark job in Java in a yarn cluster mode using Oracle database:

<pre>
import java.sql.*;
import java.util.*;
import org.apache.spark.*;
import org.apache.spark.api.java.*;
import org.apache.spark.api.java.function.*;
import org.apache.spark.sql.*;

public class JDBCExample {
    public static void main(String[] args) {
        // Set connection properties
        Map<String, String> options = new HashMap<>();
        options.put("url", "jdbc:oracle:thin:@//db-host:1521/service");
        options.put("dbtable", "mytable");
        options.put("user", "user");
        options.put("password", "password");
        options.put("driver", "oracle.jdbc.OracleDriver");

        // Create SparkConf
        SparkConf conf = new SparkConf().setAppName("JDBC Example");
        conf.setMaster("yarn");
        conf.set("spark.submit.deployMode", "client");
        conf.set("spark.yarn.jars", "path/to/ojdbc8.jar");

        // Create SparkContext
        JavaSparkContext sc = new JavaSparkContext(conf);

        // Read data from JDBC
        Dataset<Row> jdbcDF = spark.read().format("jdbc").options(options).load();

        // Perform operations on the DataFrame
        // ...

        // Close SparkContext
        sc.close();
    }
}

</pre>
This example is similar to the previous one, but with a couple of key differences:

Instead of options.put("url", "jdbc:postgresql://db-host:5432/mydb");, you should use `options.put("url", "jdbc:oracle:thin:@//db-host:1521/service");`

Instead of options.put("driver", "org.postgresql.Driver");, you should use options.put("driver", "oracle.jdbc.OracleDriver");
In addition, you need to configure the SparkConf to run on a yarn cluster. You set the master url to "yarn" and also set the deploy mode to client and add the path of the jdbc driver jar "path/to/ojdbc8.jar" to the spark.yarn.jars property, so that the driver is available on all the worker nodes.

When running the job, make sure that the oracle jdbc driver jar is present on all the worker nodes. You can do this by including the driver jar in the classpath of the worker nodes or by specifying the path to the jar file in the spark.yarn.jars configuration property, so it gets distributed to the worker nodes when the job is submitted.

It's important to note that the above code snippet is a simplified example, in a real-world scenario, you may have to handle the exceptions and close the resources properly.